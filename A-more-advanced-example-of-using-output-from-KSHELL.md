# Advanced kshell-utilities examples

These examples use a public O-19 summary containing 200 levels and thousands of M1/E2 transitions. It is large enough to exercise filtering, caching, GSF, Brink-Axel, heatmap, and Porter-Thomas methods while remaining quick to download.

## Download and load the data

```bash
mkdir -p "$HOME/kshell_results/o19"
cd "$HOME/kshell_results/o19"
curl -fLO https://raw.githubusercontent.com/GaffaSnobb/kshell-utilities/main/tests/summary_O19_sdpf-mu.txt
```

Use `old_or_new="old"` because this particular file uses the pre-2021 transition-summary syntax:

```python
import kshell_utilities as ksutil

o19 = ksutil.load_kshell_output(
    "summary_O19_sdpf-mu.txt",
    old_or_new="old",
    load_and_save_to_file=True,
)
```

The first load parses text and creates cache entries below `tmp/`; later runs can reuse valid caches. Use `load_and_save_to_file="overwrite"` after intentionally replacing source data, although normal source fingerprinting also prevents stale cache reuse.

## M1 gamma-strength function

```python
import matplotlib.pyplot as plt

bins, gsf, transition_counts, included_transitions = o19.gsf(
    bin_width=0.2,
    Ex_min=5,
    Ex_max=15,
    multipolarity="M1",
    plot=False,
)
plt.step(bins, gsf, where="post")
plt.yscale("log")
plt.xlabel("$E_\\gamma$ [MeV]")
plt.ylabel("M1 GSF [MeV$^{-3}$]")
plt.show()

print("Included transitions:", len(included_transitions))
print("Total binned transitions:", transition_counts.sum())
```

The audited call included 356 transition rows. That number belongs to this exact file and selection; it is not a universal physics result.

## Effect of levels retained per J/parity pair

```python
import matplotlib.pyplot as plt

for n_levels in [5, 10, 20]:
    bins, gsf, _, _ = o19.gsf(
        bin_width=0.2,
        Ex_min=5,
        Ex_max=15,
        multipolarity="M1",
        include_n_levels=n_levels,
        plot=False,
    )
    plt.step(bins, gsf, where="post", label=f"{n_levels} levels per $J^\\pi$")

plt.yscale("log")
plt.xlabel("$E_\\gamma$ [MeV]")
plt.ylabel("M1 GSF [MeV$^{-3}$]")
plt.legend()
plt.show()
```

`include_n_levels` filters the state index within each J/parity pair. It does not mean the first N rows of the entire level table.

## Level density as a function of J

```python
o19.level_density_j_heatmap(
    bin_width=1.0,
    E_min=5,
    E_max=15,
    j_list=[0.5, 1.5, 2.5, 3.5],
    filter_parity="both",
    save_plot=False,
    show=True,
)
```

The current method is `level_density_j_heatmap`. `angular_momentum_distribution_plot` is not a current method.

## Brink-Axel comparison by initial J

```python
o19.plot_brink_axel_by_j(
    bin_width=0.5,
    Ex_min=5,
    Ex_max=15,
    multipolarity="M1",
    j_list=[0.5, 1.5, 2.5, 3.5],
    save_plot=False,
    show=True,
)
```

This plots the GSF averaged over all selected initial spins and the individual initial-J curves.

## Porter-Thomas plots

By initial excitation-energy window:

```python
o19.porter_thomas_Ei_plot(
    Ei_range_min=5,
    Ei_range_max=15,
    Ei_values=[6, 9, 12],
    Ei_bin_width=0.5,
    BXL_bin_width=0.2,
    multipolarity="M1",
    save_plot=False,
    show=True,
)
```

By groups of initial J:

```python
o19.porter_thomas_j_plot(
    Ex_min=5,
    Ex_max=15,
    j_lists=[[0.5, 1.5], [2.5, 3.5], [4.5, 5.5]],
    BXL_bin_width=0.2,
    multipolarity="M1",
    is_title=False,
)
```

The second method currently writes `O19_porter_thomas_j_M1.pdf` and does not provide `save_plot` or `show` arguments.

## Optional plot style and diagnostics

`ksutil.latex_plot()` enables Matplotlib's external LaTeX renderer with
`text.usetex=True`. It therefore requires a working LaTeX installation; see
the optional LaTeX section on the Linux or macOS installation page. Call it
before creating figures:

```python
ksutil.latex_plot()
```

For diagnostic logging:

```python
import logging
import kshell_utilities as ksutil

ksutil.logger.setLevel(logging.DEBUG)
```

Use current method signatures and docstrings as the API reference; deprecated aliases may warn and names removed before the compatibility layer will fail.
