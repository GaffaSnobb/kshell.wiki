After answering all the questions from `kshell_ui.py` it might be reasonable to check the dimensionality of the configuration to see if your computer will actually manage to solve the calculations. At this point, the results directory will look something like this:
```
Ne20_usda.sh
Ne20_usda_p.ptn
collect_logs.py
count_dim.py
kshell.exe
save_input_ui.txt
transit.exe
usda.snt
```
The `.snt` file contains the two-body matrix elements (TBME) in the current model space (here `usda`). The `.ptn` contains the possible different proton and neutron combinations. Count the dimensionality by:
```
python count_dim.py
```
`count_dim.py` will read the `.snt` and the `.ptn` which reside in the same directory as `count_dim.py`. If your calculations have both positive and negative parity levels you will be prompted for which `.ptn` to calculate the dimensionality for. You may also give the file names as command line agruments:
```
python count_dim.py usda.snt Ne20_usda_p.ptn
```
`count_dim.py` generates the following output:
```
    2*M        M-scheme dim.          J-scheme dim.
dim.    16                    4                    4   4.00x10^ 0  4.00x10^ 0
dim.    14                   16                   12   1.60x10^ 1  1.20x10^ 1
dim.    12                   52                   36   5.20x10^ 1  3.60x10^ 1
dim.    10                  116                   64   1.16x10^ 2  6.40x10^ 1
dim.     8                  225                  109   2.25x10^ 2  1.09x10^ 2
dim.     6                  354                  129   3.54x10^ 2  1.29x10^ 2
dim.     4                  497                  143   4.97x10^ 2  1.43x10^ 2
dim.     2                  594                   97   5.94x10^ 2  9.70x10^ 1
dim.     0                  640                   46   6.40x10^ 2  4.60x10^ 1
```
The M- and J-scheme dimensionalities are both very small in this configuration and the calculations will take only a few seconds to run on a normal PC. The J-scheme dimensionality tells us how many levels of the different angular momenta are available. From the above table we read that this configuration has 46 possible angular momentum 0 levels, 97 angular momentum 1 levels, 143 angular momentum 2 levels, and so on. We can also read from the table that this configuration has 640 possible M = 0 levels (projection of J on the z-axis), 594 M = 1 levels, and so on. The two last columns displays the M- and J-scheme dimensionalities in scientific notation.

We now look at a much larger configuration, namely $^{50}\text{V}$ with the `GXPF` interaction:
```
python count_dim.py gxpf1a.snt V50_gxpf1a_p.ptn
```
gives:
```
    2*M        M-scheme dim.          J-scheme dim.
dim.    44                    4                    4   4.00x10^ 0  4.00x10^ 0
dim.    42                   46                   42   4.60x10^ 1  4.20x10^ 1
dim.    40                  263                  217   2.63x10^ 2  2.17x10^ 2
dim.    38                 1069                  806   1.07x10^ 3  8.06x10^ 2
dim.    36                 3489                 2420   3.49x10^ 3  2.42x10^ 3
dim.    34                 9737                 6248   9.74x10^ 3  6.25x10^ 3
dim.    32                23975                14238   2.40x10^ 4  1.42x10^ 4
dim.    30                53304                29329   5.33x10^ 4  2.93x10^ 4
dim.    28               108622                55318   1.09x10^ 5  5.53x10^ 4
dim.    26               205136                96514   2.05x10^ 5  9.65x10^ 4
dim.    24               362005               156869   3.62x10^ 5  1.57x10^ 5
dim.    22               600850               238845   6.01x10^ 5  2.39x10^ 5
dim.    20               942669               341819   9.43x10^ 5  3.42x10^ 5
dim.    18              1403670               461001   1.40x10^ 6  4.61x10^ 5
dim.    16              1990227               586557   1.99x10^ 6  5.87x10^ 5
dim.    14              2694122               703895   2.69x10^ 6  7.04x10^ 5
dim.    12              3489341               795219   3.49x10^ 6  7.95x10^ 5
dim.    10              4331494               842153   4.33x10^ 6  8.42x10^ 5
dim.     8              5160580               829086   5.16x10^ 6  8.29x10^ 5
dim.     6              5907365               746785   5.91x10^ 6  7.47x10^ 5
dim.     4              6502475               595110   6.50x10^ 6  5.95x10^ 5
dim.     2              6886407               383932   6.89x10^ 6  3.84x10^ 5
dim.     0              7019100               132693   7.02x10^ 6  1.33x10^ 5
```
The `GXPF` model space uses the $0f7/2$, $1p3/2$, $0f5/2$ and $1p1/2$ orbitals for the valence nucleons. $^{50}\text{V}$ has 3 valence protons and 7 valence neutrons free to move about in the model space. Compared to $^{20}\text{Ne}$ in the `SD` model space, $^{50}\text{V}$ has both more valence nucleons and more levels for them to be in, thus the larger M- and J-scheme dimensionalities. The $^{50}\text{V}$ `GXPF` configuration might be possible to run on a multicore laptop for a small number of requested levels. Running the configuration for the 100 lowest lying levels for angular momenta 0 to 14 takes approximately 1-2 hours on the Fram supercomputer using 32 nodes.
