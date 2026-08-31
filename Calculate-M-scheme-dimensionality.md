# Calculate M-scheme and J-scheme dimensions

The current installed command is `kshell-count-dim` (with a hyphen before
`dim`). It can count an existing partition or calculate dimensions directly
from an interaction and one or more nuclides.

`kshell_ui.py` copies the Python script `count_dim.py` into each generated run
directory. That local copy is what the generated workflow uses for partition
dimension reporting. `count_dim.exe` is not part of the normal UI or analysis
workflow.

## Count an existing partition

From a KSHELL result directory:

```bash
kshell-count-dim usda.snt Ne20_usda_p.ptn --color never
```

The bundled `count_dim.py` remains usable:

```bash
python count_dim.py usda.snt Ne20_usda_p.ptn
```

Both forms calculate from an existing partition. The installed command also
supports direct nucleus, multi-nucleus, element, isotope-range, and `all` modes.

## Count directly from an interaction

No `.ptn` file is needed:

```bash
kshell-count-dim "$HOME/kshell/snt/usda.snt" 20Ne --parity + --color never
```

The dimension-table portion of the audited output includes rows of the form:

```text
dim.     4                  497                  143   4.97x10^ 2  1.43x10^ 2
dim.     2                  594                   97   5.94x10^ 2  9.70x10^ 1
dim.     0                  640                   46   6.40x10^ 2  4.60x10^ 1
```

`2*M` is twice the angular-momentum projection. The M-scheme column is the number of basis states at that projection. The J-scheme value on a row is the number of states with total J equal to that row's M; it is obtained from the difference between adjacent M-scheme dimensions.

For example, 20Ne has 640 M=0 basis states and 46 J=0 states in this untruncated USDA space.

For one explicitly named nucleus, the command then prints a side-by-side ASCII
proton/neutron occupation map. That map is a nominal independent-particle
ground-state filling used as a visual reference, not a correlated KSHELL
eigenvector. It does not change with `--parity` or `--hw`. Existing `.ptn`,
multi-nucleus, range, element, and `all` modes do not print the map.

## Larger and truncated cases

The current command accepts several nuclides:

```bash
kshell-count-dim "$HOME/kshell/snt/usda.snt" 20Ne 22Ne 24Mg --color never
```

It can apply an oscillator truncation while generating occupations:

```bash
kshell-count-dim "$HOME/kshell/snt/sdpf-mu.snt" 44Sc --hw 3 --parity + --color never
```

`--hw 3` means the interval `0..3`; use `--hw MIN MAX` for an explicit interval. Use `--parallel` only when multiprocessing is useful, and run `kshell-count-dim --help` for nucleus ranges, element-wide counts, `all`, quiet mode, and colour control.

Dimensions describe matrix size, but they do not by themselves provide a reliable wall-time or memory estimate. Requested eigenstates, Lanczos settings, transitions, storage, threading, and hardware also matter.

See [[kshell-utilities command-line tools|kshell-utilities-command-line-tools]]
for the complete CLI overview and the standalone shell map.
