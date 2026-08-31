# Installation on macOS

KSHELL needs GNU Fortran, BLAS/LAPACK, Git, and Python. kshell-utilities
requires Python 3.11 or newer. The commands below avoid hard-coded Homebrew
prefixes and are intended to cover both Intel and Apple Silicon installations.

## Install prerequisites

Install the Xcode command-line tools and Homebrew if they are not already installed:

```bash
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow the Homebrew installer instruction that adds `brew` to your shell, then install the dependencies:

```bash
brew update
brew install git gcc lapack openblas python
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

These wiki pages use features on the public `develop` branch. The PyPI wheel
with version `3.0.0.3` has the analysis API, but the wheel inspected during
the audit did not install the newer console commands.

Activate the environment in each new shell before using kshell-utilities:

```bash
source "$HOME/.venvs/kshell/bin/activate"
```

## Optional LaTeX plot rendering

Normal plotting does not need LaTeX. Calling `ksutil.latex_plot()` enables
Matplotlib's external LaTeX renderer. One straightforward Homebrew option is:

```bash
brew install --cask mactex-no-gui
export PATH="/Library/TeX/texbin:$PATH"
latex --version
```

Add the `PATH` line to your shell startup file if Homebrew does not arrange it
automatically. Then verify rendering inside the activated environment:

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

MacTeX is a substantial installation. Skip this section if you do not use
`latex_plot()`.

## Clone and compile KSHELL

```bash
cd "$HOME"
git clone https://github.com/GaffaSnobb/kshell.git
cd "$HOME/kshell/src"
make clean
make FC=gfortran \
  FFLAGS="-O3 -fopenmp -fallow-argument-mismatch" \
  LIBS="-L$(brew --prefix lapack)/lib -L$(brew --prefix openblas)/lib -llapack -lopenblas -lm"
test -x "$HOME/kshell/bin/kshell.exe"
test -x "$HOME/kshell/bin/transit.exe"
```

The explicit library paths are needed because the Homebrew `lapack` and `openblas` formulae may be keg-only. If `gfortran` is not on `PATH`, list the installed compiler names with:

```bash
ls "$(brew --prefix)/bin"/gfortran*
```

Then rerun `make`, replacing `FC=gfortran` with the listed full path.

The remainder of the workflow is platform independent; continue with [[General usage|General-usage]].
