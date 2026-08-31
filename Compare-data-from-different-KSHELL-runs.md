# Compare different KSHELL runs

This example uses two public summary files: a legacy O-19 summary and a current-syntax V-50 summary.

## Download the inputs

```bash
mkdir -p "$HOME/kshell_results/comparison"
cd "$HOME/kshell_results/comparison"
curl -fLO https://raw.githubusercontent.com/GaffaSnobb/kshell-utilities/main/tests/summary_O19_sdpf-mu.txt
curl -fLO https://raw.githubusercontent.com/GaffaSnobb/kshell/master/timing/SMT_timing/1_node/128/summary_V50_gxpf1a.txt
```

## Compare level schemes and level densities

Create `compare_runs.py`:

```python
import matplotlib.pyplot as plt
import kshell_utilities as ksutil


def main():
    o19 = ksutil.load_kshell_output(
        "summary_O19_sdpf-mu.txt",
        old_or_new="old",
        load_and_save_to_file=True,
    )
    v50 = ksutil.load_kshell_output(
        "summary_V50_gxpf1a.txt",
        old_or_new="new",
        load_and_save_to_file=True,
    )

    comparison = ksutil.Compare(
        kshell_outputs=[o19, v50],
        legend_labels=["O-19 / sdpf-mu", "V-50 / GXPF1A"],
    )

    comparison.plot_levels(
        include_n_levels=5,
        j_filter=[0, 0.5, 1, 1.5, 2, 2.5, 3, 3.5, 4],
        filter_parity="both",
        use_relative_energy=True,
    )
    comparison.plot_level_densities(
        bin_width=0.5,
        E_min=0,
        E_max=15,
    )
    plt.show()


if __name__ == "__main__":
    main()
```

Run it with:

```bash
python compare_runs.py
```

`use_relative_energy=True` is intentional when comparing excitation spectra from different nuclei. Leaving it false compares absolute calculated energies instead.

Current comparison methods use `j_filter`; the former `filter_spins` spelling is not accepted. `filter_parity` accepts `+`, `-`, `both`, or `None` (ground-state parity for level plots).

For `plot_level_densities`, `None` and `"both"` both include both parities.
The comparison methods create their legends from `legend_labels` (or the
loaded nucleus names), so no additional `plt.legend()` call is needed.
