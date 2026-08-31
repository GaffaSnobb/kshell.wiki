# Installation on Linux

These commands were tested from a clean KSHELL checkout on Ubuntu 24.04. Other distributions need equivalent compiler, BLAS/LAPACK, Git, and Python packages.

## Install prerequisites

```bash
sudo apt update
sudo apt install -y curl git make gfortran libblas-dev liblapack-dev python3 python3-venv
```

KSHELL itself uses Python for its user interface. kshell-utilities requires Python 3.11 or newer:

```bash
python3 --version
gfortran --version
```

## Create a Python environment

```bash
python3 -m venv "$HOME/.venvs/kshell"
source "$HOME/.venvs/kshell/bin/activate"
python -m pip install --upgrade pip
python -m pip install "git+https://git.joncloud.no/GaffaSnobb/kshell-utilities.git@develop"
python -c "import kshell_utilities as ksutil; print(ksutil.__version__)"
kshell-count-dim --help
```

Version `3.0.0.3` was current when this page was audited. These wiki pages use
features on the public `develop` branch. The PyPI wheel with the same version
number has the analysis API, but the wheel inspected during the audit did not
install the newer console commands.

Activate this environment in each new shell before using kshell-utilities:

```bash
source "$HOME/.venvs/kshell/bin/activate"
```

## Optional LaTeX plot rendering

Normal plotting does not need LaTeX. Calling `ksutil.latex_plot()` enables
Matplotlib's external LaTeX renderer, so install a TeX distribution and the
support programs first:

```bash
sudo apt install -y \
  texlive-latex-base texlive-latex-recommended texlive-fonts-recommended \
  cm-super dvipng ghostscript
latex --version
```

Verify the complete rendering path inside the activated environment:

```bash
python - <<'PY'
import matplotlib.pyplot as plt
import kshell_utilities as ksutil
ksutil.latex_plot()
fig, ax = plt.subplots()
ax.set_title(r"$E_\gamma$")
fig.savefig("latex_plot_test.pdf")
PY
```

## Clone and compile KSHELL

```bash
cd "$HOME"
git clone https://github.com/GaffaSnobb/kshell.git
make -C "$HOME/kshell/src"
test -x "$HOME/kshell/bin/kshell.exe"
test -x "$HOME/kshell/bin/transit.exe"
```

The current Makefile defaults to GNU Fortran with OpenMP and links `lapack`,
`blas`, and `m`. Compilation can emit argument-rank warnings; the audited
Ubuntu 24.04 build produced the two executables used by normal calculations.

To rebuild after changing compiler options:

```bash
make -C "$HOME/kshell/src" clean
make -C "$HOME/kshell/src"
```

Do not run `make clean` in a result directory: use it only in `kshell/src`.

## Updating

Check that your working trees are clean before pulling:

```bash
git -C "$HOME/kshell" status --short
git -C "$HOME/kshell" pull --ff-only
source "$HOME/.venvs/kshell/bin/activate"
python -m pip install --upgrade "git+https://git.joncloud.no/GaffaSnobb/kshell-utilities.git@develop"
```

For a single workstation, use the default non-MPI build. An MPI build needs a site-compatible MPI Fortran wrapper and different Makefile variables; see [[KSHELL on NRIS clusters|KSHELL-on-NRIS-clusters]].
