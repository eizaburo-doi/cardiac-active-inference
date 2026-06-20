# State Transition Matrices (B) — parameters and structure

Source paper: Allen et al. (2022), *In the Body's Eye*, PLOS Comput Biol.
All code references are to this repo. Line numbers from `MDP_interoception_run.m`
unless stated otherwise.

## Where the model is built

`MDP_interoception_run.m` constructs the full generative model from a `params`
struct, then solves it:

- Precisions read in: lines 18-22
- `D` priors over initial states: lines 26-27
- `A` likelihood matrices: lines 31-39
- `B` transition matrices: lines 44-51
- `C` preferences: line 55
- `E` policy prior: lines 74-87
- Solve: `spm_MDP_check` (line 90), `spm_MDP_VB_X` (line 91)

## Symbol mapping: paper vs code

The code variable names do NOT match the paper symbols. In particular the
letter `z` means different things in each.

| Quantity                                  | Paper symbol | Code var | Defined / used                          |
|-------------------------------------------|--------------|----------|-----------------------------------------|
| Transition (inverse) volatility, intero   | `zeta_I`     | `wI`     | line 18, used in B lines 44-49          |
| Transition (inverse) volatility, extero   | `zeta_E`     | `wE`     | line 19, used in B line 51              |
| Sensory (likelihood) precision, cardiac   | `beta`       | `zI`     | line 21, used in A lines 31-39          |
| Sensory (likelihood) precision, visual    | `alpha`      | `zE`     | line 22, used in A lines 31-39          |
| Prior preference strength                 | `xi`         | `xi`     | line 20, used in C line 55              |

Note: code `zI`/`zE` are the SENSORY precisions (paper `alpha`/`beta`),
NOT the transition volatility (paper `zeta`, which is code `wI`/`wE`).

## Transition matrices: how the probabilities are set

There are three transition slices, not two:

- Interoceptive factor: two `B` matrices, one per autonomic policy
  (`B{1}(:,:,1)` = parasympathetic / "relaxed"; `B{1}(:,:,2)` =
  sympathetic / "aroused"). Cardiac transitions are policy-dependent.
- Exteroceptive factor: one `B` matrix (`B{2}`), no policy dependence.

Canonical volatility is `zeta = 0.9`. The remaining mass per column is split
so each column is a valid distribution:

- Interoceptive (3 states): one entry per column = `zeta`, the other two
  = `(1 - zeta)/2`. At 0.9 that is 0.05 each.
- Exteroceptive (2 states): diagonal = `zeta`, off-diagonal = `1 - zeta`.
  At 0.9 that is 0.1.

Interoceptive states are (diastole_1, diastole_2, systole); see `D{1}` comment
on line 26.

### Interoceptive B, relaxed / parasympathetic  (code lines 44-46, w = wI)

Columns are "from" states, rows are "to" states.

```
              from D1     from D2     from S
  to D1   [  (1-w)/2     (1-w)/2       w     ]
  to D2   [    w         (1-w)/2     (1-w)/2  ]
  to S    [  (1-w)/2       w         (1-w)/2  ]

  at zeta = 0.9:
              from D1   from D2   from S
  to D1   [   0.05      0.05      0.90  ]
  to D2   [   0.90      0.05      0.05  ]
  to S    [   0.05      0.90      0.05  ]
```

Cycle: D1 -> D2 -> S -> D1 (two diastole phases, then systole).

### Interoceptive B, aroused / sympathetic  (code lines 47-49, w = wI)

```
              from D1     from D2     from S
  to D1   [  (1-w)/2     (1-w)/2       w     ]
  to D2   [  (1-w)/2     (1-w)/2     (1-w)/2  ]
  to S    [    w           w         (1-w)/2  ]

  at zeta = 0.9:
              from D1   from D2   from S
  to D1   [   0.05      0.05      0.90  ]
  to D2   [   0.05      0.05      0.05  ]
  to S    [   0.90      0.90      0.05  ]
```

Cycle: D1 -> S directly (D2 bypassed). More time in systole = cardiac
acceleration / arousal.

### Exteroceptive B  (code line 51, w = wE)

```
  B{2} = eye(2)*wE + (ones(2)-eye(2))*(1-wE)

              from F   from S
  to F    [   w       1-w  ]      diagonal = stay in state
  to S    [   1-w     w    ]      off-diagonal = switch state

  at zeta = 0.9:
              from F   from S
  to F    [   0.9     0.1  ]
  to S    [   0.1     0.9  ]
```

F = flower (non-arousing), S = spider (arousing).

## Caution: default volatility is not the canonical value

`run_mdp_simulation.m` sets the `inputParser` defaults to `wI = 0.1` and
`wE = 0.1` (lines 25-26), i.e. a HIGH-volatility agent. The canonical
`zeta = 0.9` is set explicitly inside each figure script, e.g.:

- `figure_3_simulations.m` lines 11-12
- `sim_save.m` lines 6-7 (Figure 4 grid)
- `figure_4_cardiac_cycle_plots.m` lines 9-10
- `hrv_simulation.m` lines 11-12

So a bare `run_mdp_simulation(...)` without `wI`/`wE` does NOT reproduce the
paper's canonical setting.

## Related: policy prior E (arousal bias)

`E` (lines 74-87) biases policy selection independently of the transition
matrices: case 2 = parasympathetic-biased `[13/20 7/20]`, case 3 =
sympathetic-biased `[5/20 15/20]`. The Figure 5 "hyper arousal prior" agent
uses `E = 3` (`hrv_simulation.m` line 42).
