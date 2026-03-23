# ampere — Battery Monitor Context

## Project Overview
A real-time macOS battery charging speed monitor CLI tool written in Python.

## File
- `battery_monitor.py` — main (and only) script

## Usage
```bash
python battery_monitor.py           # default 1s refresh
python battery_monitor.py -i 0.5   # custom interval in seconds
python battery_monitor.py --log     # also write to battery_log.csv
```

## How It Works

### Data Source
macOS `ioreg -rn AppleSmartBattery` — reads hardware battery registers directly.

### Key Fields Read from ioreg
| Field | Description |
|---|---|
| `InstantAmperage` | Real-time current in mA (charging speed). Negative = discharging. |
| `Voltage` | Battery voltage in mV |
| `CurrentCapacity` | Current charge in mAh |
| `MaxCapacity` | Current max capacity in mAh |
| `DesignCapacity` | Original design capacity (nested inside `BatteryData` block) |
| `Temperature` | Battery temp in units of 1/100 °C |
| `CycleCount` | Total charge cycles |
| `IsCharging` | Yes/No |
| `ExternalConnected` | Yes/No (plugged in) |
| `FullyCharged` | Yes/No |

### Key Implementation Details

**Unsigned 64-bit Amperage Fix**
`ioreg` encodes negative amperage as unsigned 64-bit integers (e.g., `-174` → `18446744073709551442`).
Fixed in `fix_amperage()`:
```python
if raw > 2**63:
    return raw - 2**64
```

**DesignCapacity Location**
Not at the top level — nested inside a `BatteryData` dict block. Requires separate regex:
```python
bd = re.search(r'"BatteryData"\s*=\s*\{([^}]+)\}', output)
m  = re.search(r'"DesignCapacity"=(\d+)', bd.group(1))
```

**Derived Metrics**
- `watts = abs(mA × mV) / 1_000_000`
- `pct = CurrentCapacity / MaxCapacity × 100`
- `celsius = Temperature / 100`
- `eta_min`: charging → `(MaxCapacity - CurrentCapacity) / mA × 60`; discharging → `CurrentCapacity / abs(mA) × 60`

### Display
- Full-screen ANSI terminal UI refreshed every interval (default 1s)
- Color-coded charge level bar, temperature, battery health
- Shows: mA rate, watts, voltage, temp, health %, cycle count, ETA

### CSV Logging (`--log`)
Appends to `battery_log.csv` with fields:
`timestamp, ma, mv, watts, pct, current_mah, max_mah, celsius, is_charging, is_plugged, cycle_count`

## Function Reference
| Function | Purpose |
|---|---|
| `get_battery_info()` | Runs ioreg, extracts all raw fields via regex |
| `fix_amperage(raw)` | Corrects unsigned 64-bit negative encoding |
| `compute_metrics(info)` | Derives watts, pct, celsius, ETA from raw data |
| `fmt_rate()` | Formats charge rate with color and direction label |
| `fmt_eta()` | Formats time-to-full or time-remaining |
| `bar(pct)` | Renders color-coded ASCII progress bar |
| `fmt_watts()` | Formats power draw string |
| `fmt_temp()` | Formats temperature with color thresholds |
| `fmt_health()` | Formats battery health % from max/design capacity |
| `render()` | Full-screen terminal render of all metrics |
| `init_log()` | Opens/creates CSV log file with header |
| `write_log()` | Appends one row to CSV log |
| `main()` | Arg parsing, main loop, Ctrl-C handler |
