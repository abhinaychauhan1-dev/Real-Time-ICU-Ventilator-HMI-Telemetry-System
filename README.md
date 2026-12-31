# Real-Time ICU Ventilator HMI & Telemetry System

Real-Time ICU Ventilator HMI & Telemetry System is a desktop respiratory-therapy simulation and monitoring UI built with C++20, Qt 6, Qt Quick, Qt Graphs, and Qt Quick 3D. It generates in-process telemetry, calculates completed-breath metrics, evaluates local alarm conditions, and presents the result in an ICU-style dashboard.

> [!WARNING]
> This project is a software simulation and UI demonstration. It is not a medical device and must not be used for diagnosis, treatment, patient monitoring, or control of clinical equipment.

## Current implementation status

| Area | Status |
| --- | --- |
| 10 ms simulation worker | Implemented; generates timestamped airway pressure, flow, volume, FiO2, and inspiration/expiration phase |
| Telemetry handoff | Implemented with a 1024-frame SPSC ring buffer and dropped-frame counting |
| Time-series waveforms | Implemented for pressure, flow, and volume in a 10-second sweep |
| Respiratory loops | Implemented pressure-volume and flow-volume live traces, completed-breath snapshots, and a frozen reference trace |
| Completed-breath metrics | Implemented peak/mean pressure, measured PEEP, tidal volume, minute volume, respiratory rate, and a normalized compliance index |
| Adjustable setpoints | Implemented in the UI for PEEP, FiO2, tidal volume, rate, and I:E ratio |
| Safety entry | Implemented hard/soft limits, cancellation, and an explicit soft-limit override in a modal keypad |
| Alarm evaluation | Implemented high airway pressure, low tidal volume, and low PEEP priorities |
| Alarm audio | Implemented Windows `winmm` playback; non-Windows builds use `QApplication::beep()` |
| Audio silence | Implemented as a 120-second UI action backed by a 0-3600 second view-model API |
| 3D lung view | Implemented procedurally with Qt Quick 3D spheres/cylinders; it animates from volume and compliance |
| Pressure-control simulation | Backend mode and parameter routing exist, but no pressure-control selector is connected to the QML UI |
| Compliance/resistance editing | Backend setters and engine bounds exist; they are not exposed by the current parameter panel |
| Automated tests | Not present; CMake defines no test target or CTest registration |
| External 3D assets/shaders | Not present; the lung uses built-in `#Sphere` and `#Cylinder` primitives and QML materials |

The main window contains a tabbed/SwipeView interface for Waveforms, Loops, and 3D Lung. The header also shows a static `VCV  ACTIVE` label; it does not currently reflect a selectable ventilation mode.

## Architecture

```text
main.cpp
  -> creates SimulationEngine, DashboardViewModel, and WaveformPlotViewModel
  -> injects both view models into VentilatorHMI/Main.qml

SimulationEngine (std::jthread worker)
  -> 10 ms physiological waveform generation
  -> lock-free SPSC telemetry queue

WaveformPlotViewModel (Qt UI thread)
  -> drains telemetry
  -> maintains circular waveform and loop buffers
  -> emits telemetrySample and waveformsUpdated

DashboardViewModel
  -> consumes telemetrySample
  -> BreathMetricsCalculator accumulates completed-breath metrics
  -> AlarmEvaluator chooses alarm priority
  -> exposes QObject properties/Q_INVOKABLE actions to QML

QML
  -> Main.qml composes the dashboard
  -> components provide parameter entry and alarm controls
  -> views render Qt Graphs charts and the procedural Quick 3D lung
```

### C++/QML boundary

The CMake target packages QML as the `VentilatorHMI` module (version 1.0). `main.cpp` injects `dashboardViewModel` and `waveformPlotViewModel` as initial properties before loading `VentilatorHMI.Main`.

- `SimulationEngine` owns a C++20 `std::jthread`, atomics, and a single-producer/single-consumer ring buffer.
- `DashboardViewModel` exposes measured values, alarm state, and silence countdown properties plus `silenceAudioAlarm()` and `setVentilationParameter()`.
- `WaveformPlotViewModel` adapts telemetry to `QXYSeries` objects and maintains the charts and loops.
- Parameter names are normalized by `VentilationParameterRouter`; finite values are forwarded to the engine, unknown names are rejected, and mode values use `0` for volume control and nonzero for pressure control.

### State and protocol behavior

There is no external IPC, socket, serial, or clinical-device protocol. Telemetry stays inside the process:

- Worker thread: atomically reads setpoints and publishes `TelemetryFrame` values.
- UI thread: invokes `renderSweepBatch()` and `renderActiveLoops()` to drain and render data.
- Completed breaths are detected at expiration-to-inspiration transitions.
- Alarm priority is deterministic: high pressure (3), low tidal volume (2), low PEEP (1), then normal (0).

## Build and run

### Requirements

- CMake 3.21 or newer
- C++20-compatible compiler
- Qt 6.8 or newer
- Qt modules: Core, Quick, Quick3D, Graphs, and Widgets
- Windows: `winmm` is linked automatically when `WIN32` is true

The CMake project declares one executable target:

```text
SmartIcuVentilator
```

It enables C++20, `-Wall -Wextra` on non-MSVC compilers, and `/W4` on MSVC.

### Qt Creator

1. Open `CMakeLists.txt`.
2. Select a Qt 6.8+ desktop kit containing Core, Quick, Quick3D, Graphs, and Widgets.
3. Configure and build `SmartIcuVentilator`.
4. Run the target from Qt Creator.

### Command line on Windows

Set `CMAKE_PREFIX_PATH` to the Qt kit directory that matches the selected compiler. For a MinGW kit:

```powershell
cmake -S . -B build/min-gw -G "MinGW Makefiles" -DCMAKE_PREFIX_PATH=C:/Qt/6.8.3/mingw_64
cmake --build build/min-gw
.\build/min-gw\SmartIcuVentilator.exe
```

For a Visual Studio kit:

```powershell
cmake -S . -B build/msvc -G "Visual Studio 17 2022" -A x64 -DCMAKE_PREFIX_PATH=C:/Qt/6.8.3/msvc2022_64
cmake --build build/msvc --config Debug
.\build\msvc\Debug\SmartIcuVentilator.exe
```

The Qt version and generator in these examples must match the installed Qt kit; Qt 6.8 is only a minimum requirement. Verify the Qt kit path before configuring.

## Runtime configuration

The application currently has no command-line options, settings file, localization catalog, or runtime configuration file.

- Theme: a fixed dark QML palette is authored directly in QML; no OS theme switching or user theme setting is implemented.
- Language: UI strings are authored directly in QML/C++ and are not loaded through `QTranslator`.
- Startup: default setpoints are PEEP `5 cmH2O`, tidal volume `0.5 L`, rate `12 breaths/min`, inspiratory time `1 s`, FiO2 `40%`, compliance `0.05 L/cmH2O`, resistance `10 cmH2O/(L/s)`.
- The UI exposes PEEP, FiO2, tidal volume, rate, and I:E ratio. Values outside the engine's finite parameter bounds are clamped in `SimulationEngine`.

Alarm thresholds are P≥`40 cmH2O`, tidal volume <`0.2 L`, or measured PEEP <`3 cmH2O`, as defined in `src/domain/VentilatorConfig.h`.

## Tests and verification

There is currently no test suite, CTest configuration, or test target. A build is the available repository-level verification:

```powershell
cmake --build build/min-gw
```

Then launch the executable and manually verify:

- pressure, flow, and volume sweep updates;
- pressure-volume and flow-volume loops update and complete;
- 3D lung expansion/scale changes;
- alarm banner and audio behavior;
- parameter confirmation and hard/soft-limit behavior.

## Known limitations and troubleshooting

- `CMakeLists.txt` requires Qt 6.8+ components Core, Quick, Quick3D, Graphs, and Widgets. Missing modules or a wrong compiler-specific Qt prefix will fail configuration.
- CMake 3.21+ is required.
- Windows audio is WinMM-specific; other platforms use `QApplication::beep()`, whose behavior depends on the desktop/audio environment.
- No persisted settings or reset-to-default action is implemented.
- No external data source or device interface is implemented.
- The static `VCV  ACTIVE` label is not tied to the backend mode.
- There is no test/CI target and no automated clinical-validation evidence.
- The 3D lung is a procedural geometric approximation, not an anatomical asset or medical model.
- Simulation parameters and alarm thresholds are demonstration values, not clinically validated settings.
