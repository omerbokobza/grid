# Grid_OpenDSS Code Guide

This guide is a practical map for approaching the repository: what each directory means, where execution starts, how data flows through the app, and which files to read first.

## 1. Big Picture

`Grid_OpenDSS` is a desktop application for simulating and analyzing electrical distribution grids with OpenDSS. The Python app provides the UI, test runners, plotting, grid editing, and diagnostic algorithms. The `.dss` folders contain OpenDSS feeder models and simulation input/output files.

At a high level:

1. The user launches the Grid+ desktop app.
2. The app selects an OpenDSS grid folder.
3. A simulation test modifies/runs the active `Master_temp.dss`.
4. OpenDSS exports monitor CSV files.
5. UI windows and `grid_analysis_engine` read those outputs for plots, event detection, distance estimation, DLR, radar/health views, and Excel/JSON exports.

```mermaid
flowchart LR
    User[User] --> App[Grid+ desktop app]
    App --> DSS[Active OpenDSS grid folder]
    DSS --> MasterTemp[Master_temp.dss]
    App --> TestUI[Test selector UI]
    TestUI --> Runner[tests/OpenDssTest.py]
    Runner --> OpenDSS[py-dss-interface / OpenDSS]
    OpenDSS --> CSV[Monitor CSV exports]
    CSV --> Results[results/ plotting + Excel]
    CSV --> Engine[grid_analysis_engine]
    Engine --> Analysis[Events, distance, power step, health]
```

## 2. Repository Layout

```text
Grid_OpenDSS/
├── README.md
├── CODE_GUIDE.md
├── PythonProject/
│   ├── app/
│   ├── grid_management/
│   ├── tests/
│   ├── results/
│   ├── grid_analysis_engine/
│   ├── ui/
│   ├── grid_drawing/
│   ├── radar/
│   ├── dlr/
│   ├── distance_analysis/
│   ├── tap_changer/
│   ├── filters/
│   ├── sources/
│   ├── yeartest/
│   ├── functions/
│   └── requirements/
├── TestSiteGridV2/
└── Test Site 2 Substation/
```

### Main folders

| Path | What it is | Start reading here |
|---|---|---|
| `PythonProject/app/` | Desktop app entry point and main screen | `master.py`, then `main.py` |
| `PythonProject/grid_management/` | Active grid path/config, edit/add/system overview UI | `config.py`, `common.py` |
| `PythonProject/tests/` | Simulation test UIs and OpenDSS runner | `OpenDssTest.py`, `test_step_loads.py` |
| `PythonProject/results/` | Load monitor CSVs, build plots, write Excel outputs | `result_data_loader.py`, `results_window.py` |
| `PythonProject/grid_analysis_engine/` | Core PMU/event/distance/health algorithms | `grid_info.py`, `__init__.py`, `config.py` |
| `PythonProject/ui/` | Additional UI windows | `grid_analysis_window.py` |
| `PythonProject/grid_drawing/` | Grid map parsing and drawing | `main_grid_view.py`, `grid_mapping_parser.py` |
| `PythonProject/radar/` | Radar / threshold dashboards | `radar_stats.py`, `radar_line_snapshot.py` |
| `PythonProject/dlr/` | Dynamic Line Rating thermal logic | `runtime.py`, `thermal.py`, `integration.py` |
| `PythonProject/distance_analysis/` | Distance-analysis UI and estimators | `distance_analysis_window.py` |
| `PythonProject/tap_changer/` | Tap-changer analysis UI | `tap_changer_log_window.py` |
| `PythonProject/filters/` | Signal filtering tools and filter UI | `pipeline.py`, `frame.py` |
| `PythonProject/sources/` | Source/order configuration UI and event logs | `frame.py` |
| `PythonProject/yeartest/` | Seasonal/yearly batch simulation scripts | `run_yearly_simulation.py` |
| `TestSiteGridV2/` | Default OpenDSS feeder model | `Master.dss`, `Monitors.dss`, `Exports.dss` |
| `Test Site 2 Substation/` | Alternate larger two-substation grid | `Master.dss` |

## 3. How To Run It

The README says the intended environment is Windows with Python 3.13.x and OpenDSS access through `py-dss-interface`.

From the full app folder:

```powershell
cd C:\Users\USER\Desktop\Grid_OpenDSS\PythonProject
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements\requirements.txt
pip install customtkinter Pillow
python app\master.py
```

Important: `PythonProject/requirements/requirements.txt` currently contains a single `pip install ...` command line, not a standard one-package-per-line requirements file. If `pip install -r requirements\requirements.txt` fails, install the packages from that line manually or convert it to normal requirements format.

## 4. Execution Entry Points

### Main app

The application starts in:

```text
PythonProject/app/master.py
```

What it does:

- Adds `PythonProject/` to `sys.path`.
- Applies CustomTkinter theme settings.
- Creates the root `App`.
- Shows a welcome screen, then a grid selection menu, then the main app screen.
- Prepares the active DSS file by copying `Master.dss` to `Master_temp.dss` if needed.

The main workspace is:

```text
PythonProject/app/main.py
```

What it contains:

- Left sidebar buttons.
- Grid map panel.
- Test selector panel.
- Floating windows for Results, Excel, Radar, Tap Changer, Distance Analysis, Grid Analysis, Sources, Filters, and DLR Analysis.
- Load/save grid logic.

### Simulation runner

Most simulation UI screens eventually call:

```text
PythonProject/tests/OpenDssTest.py
```

The key function is:

```python
run_test(params: dict)
```

It dispatches by `test_num`:

| Test | Meaning |
|---|---|
| `1` / `load_ramp` | Linear load ramp |
| `2` / `power_step` / `step_loads` | Power Step / multi-part load-storage timeline |
| `3` / `multi_element` | Multi-element test |
| `4` / `custom` | Custom test |
| `5` / `yearly` | Yearly simulation |

## 5. Main Data Flow

```mermaid
sequenceDiagram
    participant UI as app/main.py
    participant TestUI as tests/test_*.py
    participant Runner as tests/OpenDssTest.py
    participant DSS as OpenDSS
    participant Files as Grid folder files
    participant Loader as results/result_data_loader.py
    participant Engine as grid_analysis_engine/GridInfo

    UI->>Files: Select active grid folder
    UI->>Files: Ensure Master_temp.dss exists
    UI->>TestUI: User chooses and configures test
    TestUI->>Runner: run_test(params)
    Runner->>DSS: Redirect Master_temp.dss
    Runner->>DSS: Set mode, stepsize, loads/storage/DLR
    DSS->>Files: Export monitor CSVs
    UI->>Loader: Fetch element result data
    Loader->>Files: Read monitor CSVs
    Loader->>UI: Return time-series arrays
    UI->>Engine: Load PMU-like data
    Engine->>UI: Return detected/enriched events
```

## 6. OpenDSS Grid Folders

The grid folders are not Python packages. They are data/model folders used by OpenDSS.

### Common file meanings

| File | Purpose |
|---|---|
| `Master.dss` | Source circuit model |
| `Master_temp.dss` | Runtime working copy, ignored by git |
| `Monitors.dss` | Defines OpenDSS monitor channels |
| `Exports.dss` | Exports monitor outputs after solve |
| `grid_map.dss` | Simplified topology for drawing the map |
| `yearly_load_mult.csv` | Yearly load shape |
| `yearly_pv_mult.csv` | Yearly PV shape |

### Default grid

`TestSiteGridV2/` is the primary/default feeder. The README describes it as a 161/22 kV feeder with buses roughly arranged:

```text
S → A → B → C → D → E → F → G
```

It contains load, PV, BESS, DLR input CSV files, monitor exports, and analysis result workbooks.

### Alternate grid

`Test Site 2 Substation/` is a larger two-substation model mainly used for yearly/seasonal scripts under `PythonProject/yeartest/`.

## 7. Grid Configuration

The global path logic is in:

```text
PythonProject/grid_management/config.py
```

Important concepts:

- `GRID_OPEN_DSS_ROOT` points to the folder that contains `PythonProject/`, `TestSiteGridV2/`, and `Test Site 2 Substation/`.
- `get_current_grid_folder()` returns the active grid folder.
- `set_current_grid_folder()` updates the active grid when the user loads another `Master.dss`.
- `get_current_circuit_name()` is used to construct monitor CSV filenames.

If the app cannot find files, this is one of the first places to check.

## 8. Results And Monitor Files

Result loading starts in:

```text
PythonProject/results/result_data_loader.py
```

The loader reads OpenDSS monitor CSVs using this naming pattern:

```text
{CircuitName}_Mon_{element}_{monitor_type}_1.csv
```

Example:

```text
TestSiteGridV2_Mon_line.c_d_v_i_before_and_after_1.csv
```

The loader then creates Python arrays for:

- Time
- Voltage
- Current
- Apparent power
- Active/reactive power
- Frequency
- Power factor, if available

It also writes per-element Excel result files under the grid folder’s `Results/` directory.

## 9. Grid Analysis Engine

The algorithm library lives in:

```text
PythonProject/grid_analysis_engine/
```

The best starting files are:

1. `__init__.py` — public API and quick-start example.
2. `grid_info.py` — central orchestrator.
3. `config.py` — all analysis thresholds and tuning knobs.
4. `results.py` — result dataclasses.
5. `power_step.py`, `impedance.py`, `shared_distance.py`, `oltc_detector.py` — core algorithms.

The existing technical reference is:

```text
PythonProject/docs/grid_analysis_engine.md
```

The core class is:

```python
GridInfo
```

Typical usage:

```python
from grid_analysis_engine import GridInfo, AnalysisConfig

engine = GridInfo(config=AnalysisConfig())
engine.load_element_data("line.c_d", simulation_data)
events = engine.detect_oltc_events(bus_index=2)
enriched = engine.enrich_oltc_results(
    events,
    bus_index=2,
    element="line.c_d",
    dss_path="TestSiteGridV2/Master_temp.dss",
)
```

Conceptually, the engine does not run OpenDSS. It analyzes time-series data that already exists.

## 10. UI Windows And Their Roles

The main sidebar in `app/main.py` opens these windows:

| Button/window | Main implementation | Role |
|---|---|---|
| Results / Graphs | `results/results_window.py` | Plot exported monitor data |
| Excel | `ui/excel_window.py` | View generated Excel results |
| Radar | `radar/radar_stats.py` | Radar/threshold dashboard |
| Tap Changer | `tap_changer/tap_changer_log_window.py` | Tap event detection view |
| Distance Analysis | `distance_analysis/distance_analysis_window.py` | Distance estimator UI |
| Grid Analysis | `ui/grid_analysis_window.py` | Runs `GridInfo` event/health analysis |
| Grid Mapping | `grid_drawing/grid_mapping_window.py` | Edit/view grid map data |
| Sources | `sources/frame.py` | Source/order configuration |
| Filters | `filters/frame.py` | Signal filtering UI |
| DLR Analysis | `dlr/dlr_analysis_window.py` | Dynamic Line Rating analysis |

## 11. Recommended Reading Order

Use this path if you are new to the project:

1. `README.md` — installation, folders, and app purpose.
2. `CODE_GUIDE.md` — this file, for the mental model.
3. `PythonProject/app/master.py` — app startup.
4. `PythonProject/app/main.py` — main UI and sidebar flow.
5. `PythonProject/grid_management/config.py` — path assumptions.
6. `PythonProject/tests/test_step_loads.py` — representative simulation UI.
7. `PythonProject/tests/OpenDssTest.py` — OpenDSS execution logic.
8. `PythonProject/results/result_data_loader.py` — how outputs become arrays/Excel.
9. `PythonProject/ui/grid_analysis_window.py` — how analysis is triggered from the UI.
10. `PythonProject/grid_analysis_engine/grid_info.py` — algorithm orchestration.
11. `PythonProject/docs/grid_analysis_engine.md` — detailed algorithm reference.

## 12. Where To Make Changes

| Goal | Likely files |
|---|---|
| Change startup behavior | `PythonProject/app/master.py` |
| Add a sidebar button/window | `PythonProject/app/main.py` |
| Add/edit a simulation test | `PythonProject/tests/test_*.py`, `PythonProject/tests/OpenDssTest.py` |
| Change active grid paths | `PythonProject/grid_management/config.py` |
| Change DSS parsing helpers | `PythonProject/functions/dss_helpers.py` |
| Change monitor/result loading | `PythonProject/results/result_data_loader.py` |
| Change event detection thresholds | `PythonProject/grid_analysis_engine/config.py` |
| Change event analysis pipeline | `PythonProject/grid_analysis_engine/grid_info.py` |
| Change grid drawing/map logic | `PythonProject/grid_drawing/` |
| Change DLR thermal behavior | `PythonProject/dlr/`, `PythonProject/grid_analysis_engine/dlr_thermal.py` |

## 13. Things To Watch Out For

- The code has Windows-specific path assumptions in `grid_management/config.py`.
- `Master_temp.dss` is generated at runtime and should not be treated as source.
- Monitor CSVs and many Excel files are generated outputs; do not assume they are hand-authored.
- `tests/` contains both UI test runners and pytest-style tests, so the folder name is slightly overloaded.
- Some folders have spaces in their names, so quote paths in shell commands.
- OpenDSS monitor filenames depend on the circuit name read from `Master.dss`.
- The core analysis engine is separate from OpenDSS; it consumes data, it does not solve circuits.

## 14. Quick Mental Model

If you feel lost, remember this:

```text
app/                 = desktop shell
tests/OpenDssTest.py = simulation execution
TestSiteGridV2/      = default electrical model
results/             = exported monitor data -> plots/Excel
grid_analysis_engine/ = PMU/event/distance algorithms
```

Most user-visible features are one of two things:

1. A UI window that gathers parameters and displays results.
2. A backend function that reads/writes DSS, CSV, Excel, or algorithm dictionaries.

