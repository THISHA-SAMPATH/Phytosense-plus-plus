# PhytoSense++

**A low-cost ESP32-S3 device that reads a plant's bioelectric signal, rejects bad readings, learns that plant's normal range in 7.2 KB of memory, and flags sustained changes.**

Embedded Systems project by a three-person, faculty-supported team at VIT Chennai.

> **Research prototype.** It detects unusual changes in the signal. It has **not** been shown to detect real plant stress. The detection results below use artificial changes added to real recordings.

![How the detectors were tested](paper/data/graphical_abstract.png)

## Why

Plants produce small electrical signals, and these differ from plant to plant and drift over time. A fixed threshold does not suit every plant, and a loose electrode can look like an event. PhytoSense++ tests a simple approach: check each reading first, then compare it only with that plant's own recent history.

## How it works

```mermaid
flowchart LR
  A[AD8232 and electrodes] --> B[ESP32-S3<br/>20 readings averaged each second]
  B --> C{Signal-quality gate}
  C -- bad --> D[low_confidence<br/>not learned, no alert]
  C -- good --> E[Last 1800 good samples<br/>7.2 KB]
  E --> F{More than 3 SD away<br/>for 10 samples?}
  F -- no --> G[ok]
  F -- yes --> H[deviation]
```

1. **Check.** The gate rejects poor contact, readings stuck at the top or bottom of the range, flat lines and sudden jumps.
2. **Learn.** Only good samples enter the baseline, which covers about 30 minutes and never grows.
3. **Flag.** An alert needs 10 good samples in a row more than 3 standard deviations from the baseline.
4. **Reset.** After 10 minutes of bad signal, the baseline is cleared and learned again.

## Results

### Comparing six detection methods

Each method was replayed on 64.4 hours of recordings that passed the quality gate, with 656 artificial events of eight types. Settings were chosen on four groups of recordings and tested on the fifth.

| Method | Artificial events detected (mean of 8 types) | False alarms per hour |
| --- | ---: | ---: |
| **Rolling baseline (used in the firmware)** | 33% | **0.08** |
| Winsorised baseline | 34% | 0.14 |
| Stability-based re-learning | 40% | 0.09 |
| Freeze on deviation | 50% | 2.11 |
| Page-Hinkley | 51% | 1.18 |
| CUSUM | **62%** | 1.04 |

**No method wins on both measures.** CUSUM finds the most events but raises about 13 times as many false alarms as the firmware method. Stability-based re-learning finds somewhat more than the firmware method at a similar false-alarm rate.

**How to read the averages:** one of the eight event types is a stuck sensor. The quality gate rejects it on purpose, so every method scores 0% on it and the averages look lower. The firmware method catches 65% of short, sudden steps but only 2% of slow drifts, because its baseline drifts along with the signal. CUSUM catches 83% of slow drifts.

![Detection against false alarms for the six methods](paper/data/fig_tradeoff.png)

There are only six recording sessions, so treat the ranking as preliminary. Method and checks: [correction report](reports/benchmark_correction_report.md) · [full report](reports/final_research_report.md).

### Other measurements

| Measurement | Result | Source |
| --- | --- | --- |
| Baseline memory | 7.2 KB, constant | 1800 × 4-byte values |
| Whole firmware | 27.5 KB RAM (8.4%), 363 KB flash (5.5%) | PlatformIO build |
| Longest recording without a restart | 34.5 h | `data/phytosense_trial_log.csv` |
| Effect of requiring 10 samples in a row | False alarms fall from 40 to 1.1 per hour | `analysis/alarm_tuning.py` |
| Bad-signal period, 13 to 14 October | 83% of samples were stuck at the maximum and rejected | replay dashboard |
| Correcting for temperature, humidity and pressure | Did not help: unstable between days, more false alarms | `analysis/env_compensated*.py` |

The false-alarm rates in the two tables come from different recordings and scoring rules, so they should not be compared with each other.

## What works and what doesn't

| Part | Status |
| --- | --- |
| Signal reading, quality gate, baseline, microSD logging | Working on the device |
| Temperature, humidity and pressure | Working; early logs contain faulty values |
| 10-sample alert rule | Builds and passes offline replay; **not yet run on the device** |
| Replay dashboard with fault injection | Working |
| Buzzer | Code present, off by default |
| Soil moisture | **Not reliable**, so not used in any result |
| Automatic watering | Relay driver only, not connected to the main program |
| Detecting real stress such as drought or leaf damage | **Not yet validated** |

## Try it without hardware

Needs Python 3 (tests last run on 3.14).

```bash
git clone https://github.com/THISHA-SAMPATH/Phytosense-plus-plus.git
cd Phytosense-plus-plus
python -m pip install -r dashboard/requirements.txt
python -m streamlit run dashboard/app.py
```

- Choose the **Oct 13-14 railed front-end** dataset to see the gate reject bad signal.
- Choose the **v7 trial**, then add a **step +6 SD** event to see an alert after about 10 samples.

## Run the tests and analyses

```bash
python -m pip install pandas numpy matplotlib scipy pytest
python -m pytest -q                      # 21 tests
python analysis/reliability_report.py    # gaps, restarts and usable signal
python analysis/alarm_tuning.py          # false alarms against detection
python analysis/window_sweep.py          # baseline length against memory
python analysis/benchmark_revised.py     # six-method comparison, 9 minutes or more
```

Results are written to `out/`, which is not stored in Git. `analysis/benchmark.py` is the older version of the comparison; use `benchmark_revised.py`.

## Build the device

**Board:** ESP32-S3 N16R8 (16 MB flash, 8 MB PSRAM).

| Pin | Connected to |
| --- | --- |
| GPIO2 | AD8232 output |
| GPIO4 / GPIO5 | AD8232 LO+ / LO- |
| GPIO8 / GPIO9 | BMP280 SDA / SCL |
| GPIO15 | DHT11 |
| GPIO10 | microSD chip select |
| GPIO1 | Soil sensor (not validated) |
| GPIO6 / GPIO7 | Relay (unused) / buzzer (off) |

```bash
cd firmware
pio run                 # build
pio run -t upload       # flash the board
pio device monitor      # serial output at 115200
```

Wiring: [connection diagrams](docs/PhytoSense_Connection_Diagrams.docx). The [Wokwi sketch](sim/README.md) is an early pin check, not the final firmware.

## Data

| File | Contents |
| --- | --- |
| `phytosense_trial_log.csv` | Main log, 12 September to 19 October 2026, with long gaps |
| `trial_v7.csv` | 2.7 h trial of firmware v7, with about 1 h of gaps |
| `preflight_90min.csv` | 2.6 h check before the trial |
| `preflight_test.csv` | Short test recording |

In the main log, 28% of rows are stuck at the sensor's maximum. About 21 h of data were recorded after the signal circuit was fixed. The 64.4 h used in the comparison also includes earlier recordings that passed the gate.

## Limitations

- **No confirmed stress events.** A leaf was cut on 18 October, but logging resumed only afterwards, so there is nothing to compare it with.
- **Artificial events are not plant biology.** The ranking may change with real stress.
- **Little data.** Six sessions are too few for general claims, and no confidence intervals are reported.
- **Replay is not the device.** Older logs lack some fields, so the replay only approximates the firmware.
- **Speed and power use have not been measured** on the board.

## Next steps

1. Record a labelled leaf-damage or drought experiment, with at least 1 h before and 1 h after the event.
2. Run the 10-sample alert rule on the device.
3. Measure power use and processing time.
4. Replace the soil sensor and validate it before trying automatic watering.

## Repository

```text
firmware/    ESP32-S3 program (PlatformIO)
analysis/    Replay, benchmark and data checks
dashboard/   Streamlit replay dashboard
data/        Recordings (CSV)
paper/data/  Figures and result tables
reports/     Audits and detailed results
tests/       Automated tests
sim/         Early Wokwi sketch
docs/        Connection diagrams and project documents
```

## Team

Built by three students at VIT Chennai. See the [contributors](https://github.com/THISHA-SAMPATH/Phytosense-plus-plus/graphs/contributors). A paper is in preparation.

## Licence

No licence has been chosen yet. Please contact the team before reusing the code or data.
