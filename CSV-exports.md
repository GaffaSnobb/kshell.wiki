# Export analysis data to CSV

Use the `*_data` methods when numerical results need to be archived, plotted
elsewhere, or shared. They return labelled `DataTable` objects representing the
same numerical series used by the plotting methods.

## NLD and GSF data

```python
import kshell_utilities as ksutil

run = ksutil.load_kshell_output(
    ".",
    load_and_save_to_file=True,
)

nld_data = run.nld_data(
    bin_width=0.2,
    E_min=0,
    E_max=10,
)
nld_paths = nld_data.to_csv("Ne20_nld.csv")

gsf_data = run.gsf_data(
    bin_width=0.2,
    Ex_min=0,
    Ex_max=10,
    multipolarity="M1",
)
gsf_paths = gsf_data.to_csv("Ne20_M1_gsf.csv")

print(nld_paths.data_path, nld_paths.metadata_path)
print(gsf_paths.data_path, gsf_paths.metadata_path)
```

CSV files have named columns and enough precision to round-trip `float64`
values. The GSF table includes the plotted strength and transition counts, but
does not duplicate the potentially large supporting transition-row array.

Columns are also available in Python by name:

```python
energy = gsf_data["E_gamma_MeV"]
strength = gsf_data["gamma_strength"]
print(gsf_data.column_names)
```

## Porter-Thomas data

Porter-Thomas selections use long-form tables because different excitation
energy or spin selections may contain different numbers of bins:

Download the dense O19 example used on the advanced-examples page:

```bash
curl -fLO https://raw.githubusercontent.com/GaffaSnobb/kshell-utilities/main/tests/summary_O19_sdpf-mu.txt
```

```python
import kshell_utilities as ksutil

o19 = ksutil.load_kshell_output(
    "summary_O19_sdpf-mu.txt",
    old_or_new="old",
    load_and_save_to_file=True,
)

ei_data = o19.porter_thomas_ei_data(
    Ei_range_min=5,
    Ei_range_max=15,
    Ei_values=[6, 9, 12],
    Ei_bin_width=0.5,
    BXL_bin_width=0.2,
    multipolarity="M1",
)
ei_data.to_csv("O19_M1_porter_thomas_Ei.csv")

j_data = o19.porter_thomas_j_data(
    Ex_min=5,
    Ex_max=9,
    j_lists=[[0.5], [1.5], [2.5]],
    multipolarity="M1",
)
j_data.to_csv("O19_M1_porter_thomas_j.csv")
```

For another calculation, choose energy windows and spins that contain enough
transitions for a meaningful distribution.

## Metadata sidecars

By default, `to_csv("name.csv")` also writes `name.metadata.json`. The sidecar
records the nucleus, interaction, source roles and basenames, calculation
parameters, units, column definitions, energy/bin conventions, input and
selected row statistics, export time, and relevant software versions. Editable
installations also record Git provenance and whether tracked files are dirty.
Absolute source paths are not included.

The source manifest uses the loader's aggregate source identifier rather than
rereading large logs or OBTDs solely to calculate new content hashes. Preserve
the CSV and JSON together when reproducibility matters.

For a standalone CSV:

```python
gsf_data.to_csv("Ne20_M1_gsf.csv", save_metadata=False)
```

If the supplied filename has no suffix, `.csv` is added. A different explicit
suffix is rejected. Existing target files are replaced atomically.

CSV export is independent of `load_and_save_to_file`: that loader option
controls regenerable runtime caches, not exported analysis data.
