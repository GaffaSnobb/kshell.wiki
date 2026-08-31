# A first KSHELL calculation

This example calculates the ten lowest non-J-projected states of each available parity for 20Ne with the USDA interaction, followed by electromagnetic transitions.

Prerequisites: KSHELL must be compiled and its Python dependencies available. See the installation pages.

## Create a result directory

Keep results outside the KSHELL source tree:

```bash
mkdir -p "$HOME/kshell_results/ne20"
cd "$HOME/kshell_results/ne20"
python "$HOME/kshell/bin/kshell_ui.py"
```

Use these answers:

1. Press Enter at the MPI prompt for a single-node, non-MPI run.
2. Enter `usda.snt` for the interaction.
3. Enter `ne20` for the nuclide.
4. Press Enter to accept the script name `Ne20_usda`.
5. Press Enter to request the default ten states of each parity without J projection.
6. Press Enter for no truncation. USDA has no negative-parity configurations for 20Ne, so the UI skips that partition.
7. Press Enter at the parameter prompt to retain the displayed defaults.
8. Press Enter to calculate E2/M1/E1 transitions.
9. Press Enter at the next-nuclide prompt.
10. Press Enter to keep one combined shell script.

The exact prompt wording may acquire new options, but these answers use the current defaults. The generated directory contains:

```text
Ne20_usda.sh
Ne20_usda_p.ptn
count_dim.py
kshell.exe
save_input_ui.txt
transit.exe
usda.snt
```

`collect_logs.py` is not copied by the current UI. Current kshell-utilities
loads the energy and transition logs directly; no summary step is needed.

## Run the calculation

```bash
cd "$HOME/kshell_results/ne20"
bash -e ./Ne20_usda.sh
```

A successful small run ends with output similar to:

```text
start running log_Ne20_usda_m0p.txt ...
start running log_Ne20_usda_tr_m0p_m0p.txt ...
Finished computing Ne20_usda
```

`bash -e` stops at the first failing command. This matters because a generated
script can otherwise continue far enough to print a completion message after
an earlier executable failed. A successful audited run produced a wavefunction,
one energy log, and one transition log.

Check the exit status immediately after the run, then inspect the log tails:

```bash
run_status=$?
printf 'exit status: %s\n' "$run_status"
tail -n 20 log_Ne20_usda_m0p.txt
tail -n 20 log_Ne20_usda_tr_m0p_m0p.txt
test "$run_status" -eq 0
```

Continue with [[How to use the output from KSHELL|How-to-use-the-output-from-KSHELL]].
