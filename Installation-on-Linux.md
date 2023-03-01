KSHELL probably works fine on any Linux distro as long as you install the correct versions of Fortran and Python. Following is a recipe for installing and compiling on Ubuntu 20.04.2 LTS.

#### Fortran compiler
We start by installing a compatible version of `gfortran`. To get a version newer than 9, we must first add the Ubuntu Toolchain repository:
```
sudo add-apt-repository -y ppa:ubuntu-toolchain-r/test
```
Then, install `gfortran` version 10 with:
```
sudo apt install gfortran-10
```
And check that the newly installed Fortran compiler is of version 10.2.0 or above:
```
gfortran-10 --version
```
If the version is incorrect, try installing `gfortran` version 11 instead. Now, install the correct `blas` and `lapack` versions with
```
sudo apt install libopenblas-dev
```
If this specific version does not work or exist for your system, run
```
apt search openblas
```
and try a few different versions to see which one works. You check that the version is correct by compiling `KSHELL` and seeing whether the compile completes or not. Compilation instructions are following.

#### Python
For installing the correct version of Python, it is highly recommended to install an environment management system like `miniconda` as to not mess up any other Python dependencies your system has, and to easily download the exact version needed. Start by downloading the latest release of `miniconda` ([alternative downloads here](https://docs.conda.io/en/latest/miniconda.html)):
```
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
```
Run the installer:
```
bash Miniconda3-latest-Linux-x86_64.sh
```
Accept the terms of service. Choose all default settings except when the installer asks if it should initialize by running conda init. Choose yes. If you have trouble with initializing conda, for example
```
> conda
conda: command not found
```
cd to `<install_location>/anaconda3/bin` and initialize conda from there (replace `<install_location>` with the path to where you downloaded the file `Miniconda3-latest-Linux-x86_64.sh`). If you for example use `fish` instead of `bash` (you should!), then initialize with
```
./conda init fish
```
At this point, please close your terminal and open a new one. When the initialization is complete, create an environment named `kshell` with `Python 3.10` with:
```
conda create --name kshell python=3.10
```
Activate the environment with:
```
conda activate kshell
```
Note that any additional Python packages may be installed normally with `pip`. You do not have to type `pip3` or `python3` because conda maps `pip` and `python` to the requested version of Python. The `kshell` environment is only active within your terminal session and does not interfere with any other Python dependencies on your system. This is one of the main reasons why I recommend using an environment manager. Should you at any time in the future need a different version of Python (newer or older), simply create a conda environment with the appropriate Python version. You can see the currently active conda environment in the bottom right or left corner of your terminal. The default environment is called `(base)` and if you have followed these instructions you will see that the active environment is `(kshell)`.

As an alternative to using the forementioned conda approach, you can download `Python 3.10` with your distro's appropriate packet manager. Use `apt search python` to find the correct name of Python version 3.10 or newer.

#### Compile KSHELL
We are now ready to actually install `KSHELL`. Navigate to the directory where you want to install `KSHELL` and clone this repository:
```
git clone https://github.com/GaffaSnobb/kshell.git
```
When the clone is successful use `ls` to see that you have a new directory called `kshell`. Navigate to the `kshell/src/` directory and edit the `Makefile` with your favorite editor. Change `FC = gfortran` to `FC = gfortran-10` (or `-11` if you installed version 11) and make sure that line is un-commented. All other `FC` declarations should be commented or deleted. Save the changes. Still in the `src/` directory, run
```
make
```
to compile. The output should be something like this (mismatch warnings are normal):

<details>
<summary>Click to see normal terminal output</summary>
<p>

```
> make
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c constant.f90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c model_space.f90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c lib_matrix.F90
lib_matrix.F90:304:29:

  304 |     call dlarnv(1, iseed, 1, r )
      |                             1
......
  312 |     call dlarnv(1, iseed, n, r)
      |                             2
Warning: Rank mismatch between actual argument at (1) and actual argument at (2) (rank-1 and scalar)
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c class_stopwatch.F90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c partition.F90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c wavefunction.F90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c rotation_group.f90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c harmonic_oscillator.f90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c operator_jscheme.f90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c operator_mscheme.f90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c bridge_partitions.F90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c sp_matrix_element.f90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c interaction.f90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c bp_io.F90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c lanczos.f90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c bp_expc_val.F90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c bp_block.F90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c block_lanczos.F90
block_lanczos.F90:548:12:

  548 |             vr(i*nb+1,1), size(vr,1), &
      |            1
......
  577 |             -1.d0, vin(i*nb+1, 1), size(vin,1), an, size(an,1), &
      |                                                2
Warning: Element of assumed-shape or pointer array as actual argument at (1) cannot correspond to actual argument at (2)
block_lanczos.F90:250:20:

  250 |               1.d0, vi, nc, &
      |                    1
......
  577 |             -1.d0, vin(i*nb+1, 1), size(vin,1), an, size(an,1), &
      |                   2
Warning: Rank mismatch between actual argument at (1) and actual argument at (2) (scalar and rank-2)
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c kshell.F90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch -o kshell.exe kshell.o model_space.o interaction.o harmonic_oscillator.o constant.o rotation_group.o sp_matrix_element.o operator_jscheme.o operator_mscheme.o lib_matrix.o lanczos.o partition.o  wavefunction.o  bridge_partitions.o bp_io.o bp_expc_val.o class_stopwatch.o bp_block.o block_lanczos.o -llapack -lblas -lm
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch  -c transit.F90
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch -o transit.exe transit.o model_space.o interaction.o harmonic_oscillator.o constant.o rotation_group.o sp_matrix_element.o operator_jscheme.o operator_mscheme.o lib_matrix.o lanczos.o partition.o  wavefunction.o  bridge_partitions.o bp_io.o bp_expc_val.o class_stopwatch.o bp_block.o block_lanczos.o -llapack -lblas -lm
gfortran-10 -O3 -fopenmp -fallow-argument-mismatch -o count_dim.exe count_dim.f90 model_space.o interaction.o harmonic_oscillator.o constant.o rotation_group.o sp_matrix_element.o operator_jscheme.o operator_mscheme.o lib_matrix.o lanczos.o partition.o  wavefunction.o  bridge_partitions.o bp_io.o bp_expc_val.o class_stopwatch.o bp_block.o block_lanczos.o -llapack -lblas -lm
cp kshell.exe transit.exe count_dim.exe ../bin/
```

</p>
</details>
  
If the output of your terminal is like the expected terminal output listed above then `KSHELL` is compiled correctly and ready to use. See a section in this wiki for instructions on how to run `KSHELL`. If your terminal reports that the command `gfortran` cannot be found then you need to correctly edit your `Makefile` with `FC = <correct gfortran command>`. It might be `gfortran`, `gfortran-10`, `gfortran-11` or something similar.

</p>
</details>