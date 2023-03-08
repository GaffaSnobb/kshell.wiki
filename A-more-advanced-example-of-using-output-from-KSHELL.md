# Acquire some beefy 44Sc results

For these more advanced examples, we need beefier files than the previous 20Ne example. Lets use a scandium-44 calculation I performed for my master's thesis. Start by creating a new directory for the 44Sc results in your results directory:
``` bash
cd ~/kshell_results
mkdir sc44
cd sc44
```
Then, copy the three files `000_Sc44_GCLSTsdpfsdgix5pn_tr_j0p_j2p.sh`, `save_input_ui.txt`, and `summary_Sc44_GCLSTsdpfsdgix5pn_000.tgz` from [here](https://github.com/GaffaSnobb/master-tasks/tree/main/Sc44/sdpf-sdg/200_levels/3hw) to the `sc44` directory you just created. The `.tgz` file has a download button, but the `.sh` and `.txt` files you have to copy-paste. While in the directory `~/kshell_results/sc44`, create these files with your favourite editor, for example VSCode, by:
``` bash
code save_input_ui.txt
code 000_Sc44_GCLSTsdpfsdgix5pn_tr_j0p_j2p.sh
```
and copy-paste [the contents for the .sh file](https://github.com/GaffaSnobb/master-tasks/blob/main/Sc44/sdpf-sdg/200_levels/3hw/000_Sc44_GCLSTsdpfsdgix5pn_tr_j0p_j2p.sh) and [the contents for the .txt file](https://github.com/GaffaSnobb/master-tasks/blob/main/Sc44/sdpf-sdg/200_levels/3hw/save_input_ui.txt) to their respective files which you just created, and be sure to save the files.


The `.tgz` file contains the 44Sc results from `KSHELL`, but the file must be un-compressed before it can be used by `kshell-utilities`. Still in the `~/kshell_results/sc44` directory, run the command
``` bash
tar -xzvf summary_Sc44_GCLSTsdpfsdgix5pn_000.tgz
```
to un-compress the file. You now have another file, `summary_Sc44_GCLSTsdpfsdgix5pn_000.txt`, in the same directory! Great! We need to download one more file which you can find [here](https://github.com/GaffaSnobb/master-tasks/blob/main/Sc44/Sc44_gsf.txt) (it has a download button). This file contains the experimental gamma strength function of 44Sc. Please place it in the same directory, namely `~/kshell_results/sc44`.

# Load the 44Sc data into kshell-utilities

While in the directory `~/kshell_results/sc44`, create a Python script named `sc44.py` and read the newly un-compressed summary file by:

```python
import kshell_utilities as ksutil

def main():
    sc44 = ksutil.loadtxt(
        path = "."
    )

if __name__ == "__main__":
    main()
```
`"."` means that the Python script `sc44.py` and the summary file is located in the same directory. Should this not be the case, please specify `path` to be the directory where the summary file is located. You may also specify the filename of the summary file if you wish: `path = "summary_Sc44_GCLSTsdpfsdgix5pn_000.txt"`. This is useful if you have several summaries in the same directory. This summary file is quite large and will take 10-30 seconds to load. Your terminal should look like this when the process is done:

```bash
> python sc44.py
Thread 0 loading Energy values...
Thread 1 loading B(E1) values...
Thread 2 loading B(M1) values...
Thread 3 loading B(E2) values...
Thread 0 finished loading Energy values in 0.03 s
Thread 2 finished loading B(M1) values in 6.43 s
Thread 1 finished loading B(E1) values in 6.61 s
Thread 3 finished loading B(E2) values in 10.51 s
```

Note that your `~/kshell_results/sc44` directory now has a new directory called `tmp`. This new directory contains the `KSHELL` data from the summary file stored as binary `numpy` arrays. If you run `sc44.py` again, you will se that the output is different and that the program uses 1-2 seconds instead of 10-30 seconds to run:

```bash
> python sc44.py
Summary data loaded from .npy! Use loadtxt parameter load_and_save_to_file = 'overwrite' to re-read data from the summary file.
```

Instead of re-reading the data from the summary text file, `kshell-utilities` now loads the binary `numpy` arrays which is much faster. You may at any time delete the `tmp` directory without losing any data. The only downside is that the next time you run the program it will use some time reading the summary text file again. The reason to include the `save_input_ui.txt` and `000_Sc44_GCLSTsdpfsdgix5pn_tr_j0p_j2p.sh` files is because they contain specific information about the calculation parameters of the 44Sc calculations, like the number of levels per angular momentum-parity pair, the truncation, the interaction used, etc. `kshell-utilities` uses this information to generate unique identifiers for the contents of the `tmp` directory in case the `tmp` directory should contain data from several different 44Sc `KSHELL` calculations. Not strictly necessary for this example, but this is the intended way to use `kshell-utilities`.


# Take a look at the gamma strength function of 44Sc
Lets take a look at a properly calculated gamma strength function. For reference, this 44Sc calculation took a few days of calculation time on [Betzy, Norway's most powerful supercomputer](https://documentation.sigma2.no/hpc_machines/betzy.html). Extend your Python script to include the following:

```python
import kshell_utilities as ksutil
import numpy as np
import matplotlib.pyplot as plt
ksutil.latex_plot()
ksutil.flags["debug"] = True

BIN_WIDTH = 0.2
EX_MIN = 5
EX_MAX = 9.699    # S(n).

def main():
    fig, ax = plt.subplots()
    N, Ex, gsf_experimental, gsf_std = np.loadtxt("Sc44_gsf.txt", skiprows=2, unpack=True)
    ax.errorbar(Ex, gsf_experimental, yerr=gsf_std, fmt=".", capsize=1, elinewidth=0.5, label="Exp", color="black")

    sc44 = ksutil.loadtxt(
        path = "summary_Sc44_GCLSTsdpfsdgix5pn_000.txt",
    )
    bins, gsf_M1 = sc44.gsf(
        bin_width = BIN_WIDTH,
        Ex_min = EX_MIN,
        Ex_max = EX_MAX,
        multipole_type = "M1",
        plot = False
    )
    bins, gsf_E1 = sc44.gsf(
        bin_width = BIN_WIDTH,
        Ex_min = EX_MIN,
        Ex_max = EX_MAX,
        multipole_type = "E1",
        plot = False
    )
    ax.step(bins, (gsf_M1 + gsf_E1), label=r"SM $E1 + M1$", color="grey")
    ax.step(bins, gsf_M1, label=r"SM $M1$", color="red")
    ax.step(bins, gsf_E1, label=r"SM $E1$", color="blue")

    ax.set_yscale('log')
    ax.set_xlabel(r"E$_{\gamma}$ [MeV]")
    ax.set_ylabel(r"GSF [MeV$^{-3}$]")
    ax.legend()
    plt.show()
```
The function call `ksutil.latex_plot()` makes your plots look nicer by making it "Latex style", whatever that means. Well, it actually means changing a few fonts and sizes, and you can see [the exact code here](https://github.com/GaffaSnobb/kshell-utilities/blob/ab0d7f9b261692a412d50508c6c66349f7208862/kshell_utilities/parameters.py#L11). It looks much prettier than default `matplotlib` and it fits right into your thesis. The line `ksutil.flags["debug"] = True` makes `kshell-utilities` be more verbose and can help you resolve issues. If you ever get tired of the terminal output you can set it to `False`.



Run `sc44.py` again now and let it think for a few seconds. You should see a bunch of debug information like so:

<details>
<summary>Click here to see a bunch of debug information</summary>
<p>

```bash
> python sc44.py
Summary data loaded from .npy! Use loadtxt parameter load_and_save_to_file = 'overwrite' to re-read data from the summary file.
loadtxt_time = 0.1195173840096686 s
--------------------------------
transit_gsf_time = 0.770901508978568 s
level_density_gsf_time = 0.0019428109808359295 s
gsf_time = 0.0072257140127476305 s
avg_gsf_time = 8.191799861378968e-05 s
total_gsf_time = 0.7898409570043441 s
multipole_type = 'M1'
Skips: Transit: Energy range: 698614
Skips: Transit: Number of levels: 0
Skips: Transit: Parity: 0
Skips: Level density: Energy range: 2320
Skips: Level density: Number of levels: 0
Skips: Level density: Parity: 0
transit_total_skips = 698614
n_transitions = 898504
n_transitions_included = 199890
level_density_total_skips = 2320
n_levels = 3600
n_levels_included = 1280
--------------------------------
--------------------------------
transit_gsf_time = 0.44835006099310704 s
level_density_gsf_time = 0.0018729210132732987 s
gsf_time = 0.007104302989318967 s
avg_gsf_time = 7.715600077062845e-05 s
total_gsf_time = 0.4653512270015199 s
multipole_type = 'E1'
Skips: Transit: Energy range: 879173
Skips: Transit: Number of levels: 0
Skips: Transit: Parity: 0
Skips: Level density: Energy range: 2320
Skips: Level density: Number of levels: 0
Skips: Level density: Parity: 0
transit_total_skips = 879173
n_transitions = 958400
n_transitions_included = 79227
level_density_total_skips = 2320
n_levels = 3600
n_levels_included = 1280
--------------------------------
```
</p>
</details>

and you'll se a nice GSF plot with both experimental values and `KSHELL` calculations. But, hold on... There is something strange about this plot...


BREAKING NEWS: Ola Nordmann (43) was SHOCKED when he discovered why there is such a big difference between the experimental data and the calculated GSF of 44Sc. [Read the full story here!](https://github.com/GaffaSnobb/master-tasks/blob/main/doc/masters_thesis_final.pdf)


Note that when you run `sc44.py` again it is much faster than the first run. If you peek inside the `tmp` directory you'll see that there are now additional files there. The GSF has been stored as binary `numpy` arrays and it does not have to be re-calculated during subsequent runs of the program. This means that you can make all your millions of tiny plot adjustments without waiting for a long time to show the changes. Neat, eh? Note also that if you change any of the parameters of the GSF, like `bin_width`, `Ex_min` and `Ex_max`, then `kshell-utilities` will understand that this is a different calculation from your previous one and it will perform new calculations and save these as binary `numpy` arrays too. These saved `.npy` GSF files only take up a few hundred bytes so don't worry about storing many different calculations (the saved `.npy` files of the transition calculations from `KSHELL` however can take several hundred megabytes but these are only generated once per `KSHELL` calculation).

```
> python sc44.py
Summary data loaded from .npy! Use loadtxt parameter load_and_save_to_file = 'overwrite' to re-read data from the summary file.
loadtxt_time = 0.1136299180216156 s
Sc44 M1 GSF data loaded from .npy!
Sc44 E1 GSF data loaded from .npy!
```

# Level density as a function of energy, angular momentum, and parity

Let's look at some other fancy stuff, shall we? When I made the following functionality my intentions were to study how the total angular momentum distribution looked like with regards to energy. The result however turned out to be a level density heatmap where the level density is plotted as a function of total angular momentum, energy, and parity. Still a nice result, but the name of the function is a bit off. Add this to your code and run it:

```python
sc44.angular_momentum_distribution_plot(
    bin_width = 1,
    E_min = EX_MIN,
    E_max = 15,
    filter_parity = "+",
    save_plot = False,
    # j_list = [0, 2, 4, 7]
)
```

You can specify a selection of total angular momenta with the `j_list` parameter. Note that `E_min` and `E_max` do not mean the exact same thing as `Ex_min` and `Ex_max`. 

# What effect does the number of levels have?
Have you ever lay awake at night, wondering about what the hell would happen if you changed the number of levels per angular momentum and per parity in your `KSHELL` calculations? Me too! Lets stop wondering:

```python
n_levels = [60, 100, 200]
colors = ["cyan", "dodgerblue", "blue"]
fig_0, ax_0 = plt.subplots()
fig_1, ax_1 = plt.subplots()

for levels, color in zip(n_levels, colors):
    bins_gsf_E1, gsf_E1 = sc44.gsf(
        bin_width = BIN_WIDTH,
        Ex_min = EX_MIN,
        Ex_max = EX_MAX,
        multipole_type = "E1",
        include_n_levels = levels,
        plot = False
    )
    ax_0.step(bins_gsf_E1, gsf_E1, label=f"{levels} levels per " + r"$j^{\pi}$", color=color)

    bins_nld, nld = sc44.nld(
        bin_width = BIN_WIDTH,
        include_n_levels = levels,
        plot = False
    )
    ax_1.step(bins_nld, nld, label=f"{levels} levels per " + r"$j^{\pi}$", color=color)

ax_0.set_yscale('log')
ax_0.set_xlabel(r"$E_{\gamma}$ [MeV]")
ax_0.set_ylabel(r"GSF [MeV$^{-3}$]")
ax_0.legend()

ax_1.set_xlabel(r"$E$ [MeV]")
ax_1.set_ylabel(r"NLD [MeV$^{-1}$]")
ax_1.legend()
plt.show()
```

# A small generalised Brink-Axel test
This one is a real treat! Do you wonder if the gBA holds for your `KSHELL` calculations? This might shed some light on the matter:

```python
fig, ax = plt.subplots(nrows=2, ncols=1, figsize=(6.4, 4.8*2))
j_list = [0, 1, 2, 3, 4, 5, 6, 7, 8]
n_j = len(j_list)

bins_M1_all_j, gsf_M1_all_j = sc44.gsf(
    bin_width = BIN_WIDTH,
    Ex_min = EX_MIN,
    Ex_max = EX_MAX,
    multipole_type = "M1",
    plot = False,
)
bins_E1_all_j, gsf_E1_all_j = sc44.gsf(
    bin_width = BIN_WIDTH,
    Ex_min = EX_MIN,
    Ex_max = EX_MAX,
    multipole_type = "E1",
    plot = False,
)
ax[0].plot(bins_M1_all_j, gsf_M1_all_j, color="black", label=r"All $j_i$")
ax[1].plot(bins_E1_all_j, gsf_E1_all_j, color="black", label=r"All $j_i$")

for i in range(n_j):
    bins_M1_one_j, gsf_M1_one_j = sc44.gsf(
        bin_width = BIN_WIDTH,
        Ex_min = EX_MIN,
        Ex_max = EX_MAX,
        multipole_type = "M1",
        partial_or_total = "partial",
        filter_spins = [j_list[i]],
        plot = False,
    )
    bins_E1_one_j, gsf_E1_one_j = sc44.gsf(
        bin_width = BIN_WIDTH,
        Ex_min = EX_MIN,
        Ex_max = EX_MAX,
        multipole_type = "E1",
        partial_or_total = "partial",
        filter_spins = [j_list[i]],
        plot = False,
    )
    ax[0].plot(bins_M1_one_j, gsf_M1_one_j, color="black", alpha=0.2)
    ax[1].plot(bins_E1_one_j, gsf_E1_one_j, color="black", alpha=0.2)

ax[0].set_title(r"$^{44}$Sc, $M1$")
ax[0].set_yscale("log")
ax[0].set_ylabel(r"GSF [MeV$^{-3}$]")
ax[0].plot([0], [0], color="black", alpha=0.2, label=r"Single $j_i$")  # Dummy for legend.
ax[0].legend(loc="lower left")

ax[1].set_title(r"$^{44}$Sc, $E1$")
ax[1].set_yscale("log")
ax[1].set_xlabel(r"$E_{\gamma}$ [MeV]")
ax[1].set_ylabel(r"GSF [MeV$^{-3}$]")
ax[1].plot([0], [0], color="black", alpha=0.2, label=r"Single $j$")  # Dummy for legend.
ax[1].legend(loc="lower left")
plt.show()
```
For this one it is really nice that `kshell-utilities` saves the GSFs as `.npy` because you need like 18 of them to generate the plots. Run it once more and BAM! The plots show up instantly.

# The Porter-Thomas distribution

We can't mention gBA without mentioning the Porter-Thomas distribution. The following code will plot a histogram of B values (reduced transition probabilities) from selections of Ei values (thanks to Jørgen Midtbø for creating the figure from which the following is heavily inspired):

```python
sc44.porter_thomas_Ei_plot(
    Ei_range_min = EX_MIN,
    Ei_range_max = EX_MAX,
    Ei_values = np.linspace(EX_MIN, EX_MAX, 3),
    Ei_bin_width = 0.2,
    BXL_bin_width = 0.1,
    multipole_type = "M1",
)
```

[The docstring of this function](https://github.com/GaffaSnobb/kshell-utilities/blob/ab0d7f9b261692a412d50508c6c66349f7208862/kshell_utilities/kshell_utilities.py#L743) explains in detail what all the parameters are. A similar plot but analysed for total angular momentum instead of excitation energy can be created by:

```python
sc44.porter_thomas_j_plot(
    Ex_max = EX_MAX,
    Ex_min = EX_MIN,
    j_lists = [[0, 1, 2], [3, 4, 5], [6, 7, 8]],
)
```

and the parameters are described in [the docstring](https://github.com/GaffaSnobb/kshell-utilities/blob/ab0d7f9b261692a412d50508c6c66349f7208862/kshell_utilities/kshell_utilities.py#L1008).



If you wonder what all of this stuff might mean, check out [my masters thesis](https://github.com/GaffaSnobb/master-tasks/blob/main/doc/masters_thesis_final.pdf).
</p>
</details>

<!-- #### KSHELL file descriptions -->

<details>
<summary>KSHELL file descriptions</summary>
<p>

#### .sh
The `.sh` file(s) is (are) generated by `kshell_ui` and contain the run commands for `KSHELL`. This is the file you run to start `KSHELL`.
#### .wav
The `.wav` files are generated after running the `KSHELL` executable. They contain the eigenvectors of the Hamiltonian matrix and are used to compute the transition probabilities.
#### .snt
The `.snt` files contain the parameters for each of the interactions. For example `usda.snt`, `gxpf1a.snt` etc. They are located in `<install_directory>/snt` and after completing the `kshell_ui` setup, the chosen interaction file is copied to the run directory.
#### .ptn
The `.ptn` files are generated by `kshell_ui` and contain the possible proton and neutron configurations of the chosen model space and nucleus with the chosen truncation.
#### .exe
The `.exe` files are the compiled executable program files. These are generated by the compilation process and are located in `<install_directory>/src`. They are copied to the run directory after the `kshell_ui` setup.
#### .input
The `.input` files contain run parameters for the `.exe` files. They are deleted after a successful calculation. If you see such a file in your run directory after the program has terminated, then something went wrong during the calculation.
#### log\_\*.txt
There are log files for level information and separate log files for transition information. The log files contain all level and transition information from `KSHELL` in addition to debug parameters like RAM usage, time usage, and much more. If specific angular momenta were chosen during the `kshell_ui` setup, then there will be one level log file for each of the angular momentum choices; if you also chose to calculate transition probabilities then there will be one transition log file for each unique initial angular momentum and initial parity to final angular momentum and final parity pair. If you chose just a number of levels without specifying any angular momenta, then there will be only one level log file and one transition log file.
#### summary\_\*.txt
Older versions of `KSHELL` will generate a summary file after all calculations have been executed. The summary file contains all the nuclear data from the log files without any of the `KSHELL` debug information. Newer versions of `KSHELL` will however not generate such a summary file. `kshell_utilities` will generate a summary file if you point `kshell_utilities.loadtxt` to the directory of the log files. The summary file is not strictly needed for `kshell_utilities` to work since `kshell_utilities` can read the data from the log files. The summary is generated for legacy reasons.
