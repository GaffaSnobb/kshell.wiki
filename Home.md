# KSHELL wiki

This wiki covers installation, a first KSHELL calculation, model-space truncation, dimension counting, and analysis with [kshell-utilities](https://git.joncloud.no/GaffaSnobb/kshell-utilities).

The pages were audited on 2026-08-31 against:

- KSHELL `41ea03a` (`master`)
- kshell-utilities `3.0.0.3`, development commit `da51615`
- Python 3.11 on Ubuntu 24.04

Start with [[Installation on Linux|Installation-on-Linux]] or [[Installation on macOS|Installation-on-macOS]], then follow [[General usage|General-usage]] and [[How to use the output from KSHELL|How-to-use-the-output-from-KSHELL]].

Reference pages cover [[kshell-utilities command-line tools|kshell-utilities-command-line-tools]], [[CSV exports|CSV-exports]], [[KSHELL result files|KSHELL-file-descriptions]], and [[KSHELL on NRIS clusters|KSHELL-on-NRIS-clusters]].

Important compatibility points:

- kshell-utilities requires Python 3.11 or newer.
- Use `load_kshell_output`; `loadtxt` is a deprecated compatibility alias.
- Load current energy, transition, and OBTD logs directly; `collect_logs` and summary creation are deprecated.
- Current analysis arguments are named `multipolarity` and `j_filter`.
- A GSF calculation returns four values: bins, strengths, transition counts, and the included transition rows.
