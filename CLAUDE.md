# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

MATLAB simulation code reproducing the figures in Allen, Levy, Parr & Friston, *"In the Body's Eye: The Computational Neuroanatomy of Interoceptive Active Inference"* (PLOS Computational Biology, 2022; [preprint](https://www.biorxiv.org/content/10.1101/603928v1)). It models how cardiac (interoceptive) signals entrain exteroceptive perception, using a POMDP / active-inference formulation solved by SPM's variational-Bayes MDP routines. There is no build, test, or lint setup — this is research code run interactively in MATLAB.

## Dependencies & setup

Running anything requires, on the MATLAB path:
- **SPM12** — provides `spm_MDP_check` and `spm_MDP_VB_X`, the active-inference solver at the core of the model. Initialize once per session with `spm fmri -nogui; spm quit` to get the MDP functions on the path.
- **cbrewer2** — colormaps used in the Figure 4 plots.
- **Parallel Computing Toolbox** — the Figure 3/4 simulation scripts use `parfor`. Without it, change `parfor` to `for` (slower but works).

`paper_wrapper.m` is the top-level entry point and documents the full reproduction flow. **Before running it you must edit the hardcoded paths** at the top: the `addpath` lines for cbrewer2 and SPM12, and `datpath` (where large `.mat` simulation outputs are saved — kept *outside* the repo because they are too large for hosting). All paths in the wrappers are Windows-style (`C:\...`, `[pwd '\Figures\']`); on macOS/Linux these separators need fixing.

## Running simulations / reproducing figures

Run `paper_wrapper.m` section-by-section in MATLAB (it is a cell-divided script, not a function). Each figure has a simulate-then-plot pair:
- **Figure 3** (`figure_3_simulations` → `figure_3_plots`): startle/defense reflex, healthy vs. interoceptive-lesion.
- **Figure 4** (`figure_4_simulations` → `fig4_get_params` → `figure_4_plot_params` → `figure_4_cardiac_cycle_plots`): metacognitive entropy across the full precision grid. The simulation sweeps `zI`×`zE` over `0.5:0.1:1` — **can take a day**.
- **Figure 5** (`hrv_simulation` → `figure_5_hrv_plots`): synthetic HRV / computational phenotyping — **can take an hour or more**.

Simulation scripts are **guarded by `exist(...)` checks on the output `.mat`**: if the file is already in `datpath` they load instead of recomputing. Delete the relevant `.mat` to force a re-run.

To run a single quick simulation interactively, call `run_mdp_simulation(input)` directly (see "Core model" below) — no `datpath` needed.

**Note on cost vs. fidelity:** several scripts default to a reduced trial count for testing (e.g. `hrv_simulation.m` sets `input.T = 100`); reproducing the published figures uses larger `T` (the comment notes `T = 1000`). Figure-saving `print(...)` calls are commented out by default — uncomment to write PDFs to `Figures/`.

## Architecture

The code is layered; understanding the model means reading these together:

1. **`MDP_interoception_run.m`** — *the generative model itself*. Builds the SPM MDP struct from a params struct and calls `spm_MDP_check` then `spm_MDP_VB_X`. This is where the `A` (likelihood), `B` (transitions), `C` (preferences), `D` (priors), and `E` (policy prior) matrices are defined as functions of the precision parameters. Two hidden-state factors: factor 1 = **interoceptive/cardiac phase** (3 states; diastole/early-systole/late-systole), factor 2 = **exteroceptive/visual object** (2 states: arousing "spider" vs. non-arousing "flower").

2. **`run_mdp_simulation.m`** — thin `inputParser` wrapper over the above, supplying defaults and optional controlled outcomes/states. **This is the function to call** for a single simulation. Key params (all optional):
   - `wI`, `wE` — interoceptive / exteroceptive **(inverse) volatility** → transition (`B`) precision.
   - `zI`, `zE` — interoceptive / exteroceptive **sensory precision** → likelihood (`A`) precision. Lesions are modeled as `z* = 0.5`; "hyper-precision" as `1`.
   - `xi` — prior preference strength (`C`).
   - `E` — policy prior: `1` default, `2` parasympathetic-biased, `3` sympathetic-biased.
   - `T` — number of trials. `r` — RNG control (truthy ⇒ `rng default`, reproducible). `so`/`o` and `ss`/`s` — flags + vectors to clamp outcomes / true states (Figure 3 clamps the first 15 trials to script a baseline-then-spider sequence).

3. **Per-figure scripts** — `figure_*_simulations.m` set a hardcoded `input` struct, loop `run_mdp_simulation` over subjects/parameter grids, and save/load through `datpath`. `figure_*_plots.m` reload and visualize. **These are scripts, not functions**: they read `datpath` and `figdir` from the base workspace, so they only work when run after `paper_wrapper`/a wrapper has defined those variables. `sim_save.m` is the per-cell worker used inside the Figure 4 `parfor`.

4. **Analysis helpers** operate on a solved `MDP` struct. The relevant fields: `MDP.xn{m}(i,s,tau,t)` = posterior over factor-`m` states (m=1 intero, m=2 extero; `i`=VB iteration, `tau`=time the belief is about, `t`=time held), `MDP.X{f}` = Bayesian model average, `MDP.s` = true states (row 1 cardiac, row 2 visual), `MDP.rt` = reaction times.
   - **Entropy family** — `calc_h_intero`/`calc_h_extero` give per-trial Shannon entropy; `calc_hi`/`calc_he` give final-trial entropy; `calc_h_predict_spider` returns next-trial spider probability + its entropy; `split_h_cardiac_intero`/`split_h_cardiac_extero` partition summed entropy by cardiac phase.
   - **Physiology** — `calc_q` = accuracy (product of posterior mass on the true visual state), `calc_hr` = heart rate.
   - **HRV** — `generate_ecg_trace` synthesizes an ECG by convolving a QRS template with model-generated systole events; `HRV_Frequency` (assumes a 350 ms sampling interval) converts to RR-intervals and bands; `freqHRV` does the Welch-method PSD and VLF/LF/HF area computation (adapted from Gary Clifford's ECG toolbox). `plotPSD2`, `psd_plot_hrv`, `hrv_*_plot` render.

## Figure numbering

Code figure N = paper figure N (Figures 3, 4, 5). Paper Figures 2 and 6 are schematics with no code. See `README.md` for the per-figure captions and scientific interpretation.
