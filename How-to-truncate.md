# Model-space truncation

A truncation changes the proton/neutron occupations written to the `.ptn` file. It changes the problem being solved, so record the choice and compare dimensions before starting an expensive run.

The current UI offers:

```text
0 : No truncation (default)
1 : particle-hole truncation for orbit(s)
2 : hw truncation
3 : Both (1) and (2)
4 : Monopole-based partition truncation
```

## Establish the untruncated dimension

For 50V with GXPF1A:

```bash
kshell-count-dim "$HOME/kshell/snt/gxpf1a.snt" 50V --parity + --color never
```

The audited untruncated result has M=0 dimension `7,019,100` and J=0 dimension `132,693`.

## Particle-hole truncation

Choose option `1` at the partition prompt. The UI prints interaction orbitals and their one-based indices. For GXPF1A they are:

```text
1  p_0f7/2
2  p_1p3/2
3  p_0f5/2
4  p_1p1/2
5  n_0f7/2
6  n_1p3/2
7  n_0f5/2
8  n_1p1/2
```

This interaction has three valence protons and seven valence neutrons for 50V. To allow at most two particles in the combined proton/neutron `0f7/2` orbitals, enter:

```text
# of orbit(s) for restriction?  (<CR> to quit): 1,5
min., max. restricted occupation numbers for the orbit(s) (or max only): 2
# of orbit(s) for restriction?  (<CR> to quit):
```

A single occupation number means minimum zero and the supplied maximum. The orbital indices refer to the table printed in that run; do not reuse them with another interaction without checking.

After setup, verify the generated partition:

```bash
kshell-count-dim gxpf1a.snt V50_gxpf1a_p.ptn --color never
```

For the audited restriction, the M=0 dimension is `1,004,814` and the J=0 dimension is `23,628`.

## Harmonic-oscillator truncation

For a multi-major-shell interaction, option `2` asks for the allowed oscillator excitation range. Entering `3` is interpreted as `0 3`. The same count can be performed without generating a partition:

```bash
kshell-count-dim "$HOME/kshell/snt/sdpf-mu.snt" 44Sc --hw 3 --parity + --color never
```

For positive-parity 44Sc in `sdpf-mu`, the audited `0..3` result has M=0 dimension `20,527,802` and J=0 dimension `455,518`.

Option `3` combines oscillator and particle-hole restrictions. Option `4` uses an interaction-dependent monopole-energy threshold; choose that threshold only when its physical meaning is defined for the calculation.

Keep `save_input_ui.txt`, the `.snt` file, and the generated `.ptn` file with the results so the truncation can be reconstructed.
