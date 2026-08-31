# kshell-utilities command-line tools

Installing kshell-utilities adds three maintained commands to the active
Python environment:

```bash
kshell-count-dim --help
kshell-shell-map --help
kshell-archive-run --help
```

If a command is not found, activate the environment in which the package was
installed.

## `kshell-count-dim`

Count M-scheme and J-scheme dimensions for an existing partition:

```bash
cd "$HOME/kshell_results/ne20"
kshell-count-dim usda.snt Ne20_usda_p.ptn --color never
```

`kshell_ui.py` copies `count_dim.py` into a generated run directory, so this
equivalent local form is also available there:

```bash
python count_dim.py usda.snt Ne20_usda_p.ptn
```

The installed command can calculate directly from an interaction, without a
`.ptn` file or a prior UI run:

```bash
kshell-count-dim "$HOME/kshell/snt/usda.snt" 20Ne --parity + --color never
kshell-count-dim "$HOME/kshell/snt/usda.snt" 20Ne 22Ne 24Mg --color never
kshell-count-dim "$HOME/kshell/snt/sdpf-mu.snt" 44Sc --hw 3 --parity +
```

Nuclides accept mass-first or symbol-first labels. The command also accepts an
element symbol, an isotope range such as `V:45-55`, or `all`, restricted to the
interaction's model-space bounds. `--hw MAX` means `0..MAX`; use
`--hw MIN MAX` for an explicit interval. `--parallel` is opt-in.

A single explicit nuclide prints the dimension tables followed by a
proton/neutron ASCII occupation map. The map is a nominal independent-particle
ground-state filling, not a correlated KSHELL wavefunction, and it does not
change with `--parity` or `--hw`. Use `--quiet` to suppress tables and the map.

See [[Calculate M-scheme dimensionality|Calculate-M-scheme-dimensionality]]
for an explanation of the table columns.

## `kshell-shell-map`

Draw the nominal spherical proton/neutron occupation of a nuclide without
running KSHELL:

```bash
kshell-shell-map 70Zn
kshell-shell-map Zn70 --color never
```

Optionally scope the map to an interaction's inert core and model space:

```bash
kshell-shell-map 70Zn gxpf1a
kshell-shell-map 70Zn --interaction "$HOME/kshell/snt/gxpf1a.snt"
```

Bare interaction names are searched for in the current directory, nearby
`snt/` directories, common KSHELL installations, and directories in
`KSHELL_UTILITIES_SNT_PATH` or `KSHELL_SNT_PATH`.

The map uses conventional spherical filling, or diagonal single-particle
energies within an interaction shell when complete data is available. `x`
marks an occupied magnetic substate, `o` an empty one, and `*` the highest
occupied orbital. This is a visual independent-particle reference; it does not
represent deformation, configuration mixing, or a calculated eigenvector.

## `kshell-archive-run`

Slim one or more completed energy logs while leaving the originals intact:

```bash
kshell-archive-run log_Ne20_usda_m0p.txt
kshell-archive-run . --glob 'log_*_j*.txt'
```

Only the repetitive Lanczos diagnostic block is removed. Logs without a
convergence marker are left untouched unless `--allow-incomplete` is supplied.

For a completed run directory, preview the hybrid archive layout first:

```bash
kshell-archive-run --pack-directory . --dry-run
```

Then create it while retaining all sources:

```bash
kshell-archive-run --pack-directory .
```

The packed layout is deliberately selective:

- completed energy logs are slimmed and stored as independent
  `.slim.txt.zst` files;
- transition logs, summaries, and OBTDs are independent `.zst` files;
- shell scripts, `slurm*.out`, and `save_input_ui*` are grouped in
  `run_metadata.tar.zst`;
- `.snt`, `.ptn`, `.pnt`, and `.wav` files remain loose.

Independent compressed physics files remain directly readable by
`load_kshell_output`, including lazy OBTD access. The main loader does not scan
`run_metadata.tar.zst`; it is contextual metadata rather than a physics-data
container.

Content verification is the default. After checking the dry-run layout,
created files, and an independent backup, source deletion can be requested
explicitly:

```bash
kshell-archive-run --pack-directory . --delete-after-verify
```

`--delete-after-verify` cannot be combined with `--verify none`. Use
`--overwrite-compressed` only when replacing existing compressed outputs is
intentional. Compression level and worker count are controlled with
`--compression-level` and `--compression-threads`.
