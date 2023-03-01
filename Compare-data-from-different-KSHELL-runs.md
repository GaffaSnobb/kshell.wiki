It might be very useful to compare data from different KSHELL calculations. Maybe you want to compare the energy levels of $^{50}\text{V}$ and $^{51}\text{V}$? We've got your back! Note that the `ksutil.latex_plot()` call is optional since it works only to make the plot prettier. If you want to use the exact same data as the example code, you can find it here: [V50](https://github.com/GaffaSnobb/master-tasks/tree/main/V50/sdpf-mu/200_levels/1hw), [V51](https://github.com/GaffaSnobb/master-tasks/tree/main/V51/sdpf-mu/200_levels)

```python
import kshell_utilities as ksutil
ksutil.latex_plot()

def main():
    V50 = ksutil.loadtxt("summary_V50_sdpf-mu_000.txt")
    V51 = ksutil.loadtxt("summary_V51_sdpf-mu_000.txt")

    comp = ksutil.Compare(kshell_outputs=[V50, V51])
    comp.plot_levels()

if __name__ == "__main__":
    main()
```
    
<details>
<summary>Click to see the level comparison plot produced by the above code</summary>
<p>

![level_comparison_plot](https://github.com/GaffaSnobb/kshell-utilities/blob/main/doc/level_comparison_plot.png)

</p>
</details>
    
Note that $^{50,51}\text{V}$ are of integer and half integer angular momentum respectively, meaning that their levels will be in separate columns. If we however swap $^{51}\text{V}$ with $^{44}\text{Sc}$ ([data here](https://github.com/GaffaSnobb/master-tasks/tree/main/Sc44/sdpf-sdg/200_levels/3hw)) then the two nuclei both have integer angular momentum and the levels are plotted in the same column. And by the way, you can adjust the number of levels per $j^{\pi}$ with the `include_n_levels` argument:
    
```python
import kshell_utilities as ksutil
ksutil.latex_plot()

def main():
    Sc44 = ksutil.loadtxt("summary_Sc44_GCLSTsdpfsdgix5pn_000.txt")
    V50 = ksutil.loadtxt("summary_V50_sdpf-mu_000.txt")

    comp = ksutil.Compare(kshell_outputs=[V50, Sc44])
    comp.plot_levels(include_n_levels=50)

if __name__ == "__main__":
    main()
```
    
<details>
<summary>Click to see the level comparison plot produced by the above code</summary>
<p>

![level_comparison_plot_V50_Sc44](https://github.com/GaffaSnobb/kshell-utilities/blob/main/doc/level_comparison_plot_V50_Sc44.png)

</p>
</details>

`include_n_levels=50` means that only the 50 lowest energy levels per $j^{\pi}$ are included in the plot.

Up until now we have not considered parity. By default, `level_plot` and subsequently `comp.plot_levels` chooses the parity of the ground state of whatever nuclei you are comparing. In the previous $^{50,51}\text{V}$ plot we see positive levels of $^{50}\text{V}$ and negative levels of $^{51}\text{V}$. A quick look at [NuDat](https://www.nndc.bnl.gov/nudat3/) reveals that their ground states are $6^{+}$ and $7/2^{-}$ respectively so that seems to agree. We can however look at whatever parity we want to with the `filter_parity` argument. Note that if we look at both parities for a comparison of both integer and half integer angular momentum the plot quickly becomes a bit crowded. We might just as well put a filter on the angular momenta to include in the plot with the `filter_spins` argument:

```python
import kshell_utilities as ksutil
ksutil.latex_plot()

def main():
    V50 = ksutil.loadtxt("summary_V50_sdpf-mu_000.txt")
    V51 = ksutil.loadtxt("summary_V51_sdpf-mu_000.txt")

    comp = ksutil.Compare(kshell_outputs=[V50, V51])
    comp.plot_levels(include_n_levels=50, filter_parity="both", filter_spins=[0, 1, 2, 1/2, 3/2, 5/2])

if __name__ == "__main__":
    main()
```

<details>
<summary>Click to see the level comparison plot produced by the above code</summary>
<p>

![level_comparison_plot_V50_V51](https://github.com/GaffaSnobb/kshell-utilities/blob/main/doc/level_comparison_plot_V50_V51.png)

</p>
</details>

Note that the negative and positive parity of any given angular momentum are always placed in columns next to each other, with the negative on the left side.