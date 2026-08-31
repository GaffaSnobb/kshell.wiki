# Load and analyse KSHELL output

Install kshell-utilities in Python 3.11 or newer:

```bash
python -m pip install "git+https://git.joncloud.no/GaffaSnobb/kshell-utilities.git@develop"
```

The current public loader is `load_kshell_output`. `loadtxt` still exists only as a deprecated compatibility alias.

## Load current logs directly

Current KSHELL runs write energy logfiles, transition logfiles, and—when
requested—OBTD files. Load the run directory directly; no collection step is
needed:

```bash
cd "$HOME/kshell_results/ne20"
python -c 'import kshell_utilities as ksutil; print(ksutil.load_kshell_output(".").levels)'
```

The directory loader supports both J-projected and M-scheme energy and
transition logs. OBTDs are lazy by default: they are read when an OBTD method
or `obtd_dict` first needs them. Plain text and independently compressed `.zst`
inputs are supported.

`summary_*.txt` files remain loadable for old calculations and interchange.
`collect_logs()` remains available for legacy workflows that specifically
need a summary, but it is deprecated and is not part of the current loading
path.

## Inspect the data arrays

Create `inspect_ne20.py` in the result directory:

```python
import kshell_utilities as ksutil


def main():
    ne20 = ksutil.load_kshell_output(
        ".",
        load_and_save_to_file=True,
    )

    print(ne20.nucleus, ne20.interaction)
    print(ne20.levels[:3])
    print(ne20.transitions_BM1[:2])
    print(ne20.public_attributes)


if __name__ == "__main__":
    main()
```

Run it:

```bash
python inspect_ne20.py
```

Each row of `levels` is:

```text
[energy, 2*J, parity, index]
```

Some inputs also provide a fifth centre-of-mass column. Parity is `+1` or `-1`; `index` counts states within a J/parity pair.

Current directly loaded transition rows contain:

```text
[2*Ji, parity_i, index_i, Ex_i,
 2*Jf, parity_f, index_f, Ex_f,
 E_gamma, B(i->f), B(f<-i), reduced_matrix_element]
```

Historical summaries may omit the final reduced-matrix-element column. Use
the array shape and current class documentation when reading legacy data.

## Plot levels, level density, and an M1 GSF

The following is a complete `analyse_ne20.py`:

```python
import matplotlib.pyplot as plt
import kshell_utilities as ksutil


def main():
    ne20 = ksutil.load_kshell_output(
        ".",
        load_and_save_to_file=True,
    )

    fig, axes = plt.subplots(nrows=1, ncols=3, figsize=(15, 4))

    bins_nld, density = ne20.nld(
        bin_width=0.2,
        E_min=0,
        E_max=15,
        plot=False,
    )
    axes[0].step(bins_nld, density, where="post")
    axes[0].set(xlabel="Excitation energy [MeV]", ylabel="NLD [MeV$^{-1}$]")

    ne20.level_plot(
        include_n_levels=3,
        j_filter=[0, 1, 2, 3, 4],
        filter_parity="+",
        ax=axes[1],
        save_plot=False,
    )

    bins_gsf, gsf, transition_counts, included_transitions = ne20.gsf(
        bin_width=0.2,
        Ex_min=0,
        Ex_max=15,
        multipolarity="M1",
        plot=False,
    )
    axes[2].step(bins_gsf, gsf, where="post")
    axes[2].set(
        xlabel="$E_\\gamma$ [MeV]",
        ylabel="M1 GSF [MeV$^{-3}$]",
        yscale="log",
    )

    print("Transitions used:", len(included_transitions))
    print("Counts by gamma-energy bin:", transition_counts)
    fig.tight_layout()
    plt.show()


if __name__ == "__main__":
    main()
```

Important current names and return values:

- Use `j_filter`, not `filter_spins`.
- Use `multipolarity`, not `multipole_type`.
- `nld()` returns `(bins, density)` unless `return_counts=True`.
- `gsf()` returns `(bins, gsf, transition_counts, included_transitions)`.
- Plot display is explicit: use `show=True` in a plotting method or call `plt.show()` yourself.

## Runtime cache

`load_and_save_to_file` controls the NumPy cache:

- `False`: parse the sources and do not write calculation caches.
- `True`: use a valid cache or create one.
- `"overwrite"`: re-read sources and replace caches.

Caches are stored under `tmp/` by default. They are regenerable; deleting them does not delete the original KSHELL logs or summary. Set `KSHELL_UTILITIES_CACHE_DIR` before Python starts to select another cache directory.

To save the labelled numerical series used for NLD, GSF, and Porter-Thomas
plots, continue with [[CSV exports|CSV-exports]].
