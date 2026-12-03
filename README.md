# Full-Duplex Self-Interference Cancellation — Soham Mapara (MS23BTECH11031)

Simulation study of a full-duplex radio with a digital linear canceller: which imperfections limit the cancellation and what each block requires. Latest versions as of 3 December 2026.

All results are in dB relative to the thermal noise at the LNA input (−108.98 dBm in 1 MHz); the criterion is 1 dB desense (interference at most −5.87 dB re noise).

## 1_main_report/ — the report
`merged_report` (37 pages): the block-wise design (every block, why it is needed, its parameters and checks), then six system-level experiments:

| Section | Content | Notebook |
|---|---|---|
| 2 | Block-wise design and checks | X0, X0a, X0b |
| 3 | Set-up, link budget, metrics | X0, X7 |
| 4 | Experiment 1: LS, LMS, NLMS, RLS | X1, X1b, X1c |
| 5 | Experiment 2: PA nonlinearity (cubic, 5th order, Rapp, AM/PM) | X2, X2b |
| 6 | Experiment 3: LNA nonlinearity, PA and LNA together | X3, X7 |
| 7 | Experiment 4: SI channel, fading | X4 |
| 8 | Experiment 5: DAC and ADC resolution | X5 |
| 9 | Experiment 6: OFDM against single carrier | X6 |

## notebooks/
All notebooks import `sicsim.py` (the simulator); keep it in the same folder.

| Notebook | Content |
|---|---|
| X0_block_checks_and_parameters | 95 block checks against theory, parameter sweeps |
| X0a_modulations_AWGN | seven modulations against theory in AWGN |
| X0b_report_block_figures | figures of the block-wise report |
| X1_modulation, X1b_linear_cancellers_16QAM, X1c_far_end_transmitter | Experiment 1 (canceller algorithms) |
| X2_PA, X2b_PA_metrics_figure | Experiment 2 (PA) |
| X3_LNA | Experiment 3 (LNA; c computed from the SI's statistics, 3.07 dB) |
| X4_channel | Experiment 4 (SI channel, fading) |
| X5_converters | Experiment 5 (DAC and ADC) |
| X6_OFDM | Experiment 6 (OFDM) |
| X7_power_budget | every received term in dBm, exact split of the residual |

## How to run

Requires Python 3.10 or later.

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook
```

- Open any notebook in `notebooks/` and run all cells. Every notebook imports `sicsim.py` from the same folder, so run it from there.
- The notebooks are saved with their outputs, so the results and figures can be read on GitHub without running anything.
- Some notebooks (X2–X6) take several minutes to an hour. They store finished runs in `notebooks/cache/`, so a rerun is fast; delete that folder after changing `sicsim.py`. Figures that the notebooks save go to `notebooks/fig/`.
- The report: `cd 1_main_report` and run `pdflatex merged_report.tex` twice (or upload the folder to Overleaf).
