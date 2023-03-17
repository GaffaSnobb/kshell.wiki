# The problem

Per 2023-03-17 there are compilation issues on Betzy. Previously I have successfully compiled `KSHELL` with `module load intel/2020b` using `FC = mpiifort` as defined in the `makefile` and it was running without any major issues using `mpiexec`. However, I needed to re-compile `KSHELL` a few weeks ago and suddenly every `KSHELL` calculation crashes due to:

```
Abort(805362447) on node 0 (rank 0 in comm 0): Fatal error in PMPI_Init: Other MPI error, error stack:
PMPI_Init(110): Cannot call MPI_INIT or MPI_INIT_THREAD more than once
Abort(805362447) on node 1 (rank 1 in comm 0): Fatal error in PMPI_Init: Other MPI error, error stack:
PMPI_Init(110): Cannot call MPI_INIT or MPI_INIT_THREAD more than once
Abort(805362447) on node 2 (rank 2 in comm 0): Fatal error in PMPI_Init: Other MPI error, error stack:
PMPI_Init(110): Cannot call MPI_INIT or MPI_INIT_THREAD more than once
Abort(805362447) on node 3 (rank 3 in comm 0): Fatal error in PMPI_Init: Other MPI error, error stack:
PMPI_Init(110): Cannot call MPI_INIT or MPI_INIT_THREAD more than once
Abort(805362447) on node 4 (rank 4 in comm 0): Fatal error in PMPI_Init: Other MPI error, error stack:
PMPI_Init(110): Cannot call MPI_INIT or MPI_INIT_THREAD more than once
Abort(805362447) on node 5 (rank 5 in comm 0): Fatal error in PMPI_Init: Other MPI error, error stack:
PMPI_Init(110): Cannot call MPI_INIT or MPI_INIT_THREAD more than once
Abort(805362447) on node 6 (rank 6 in comm 0): Fatal error in PMPI_Init: Other MPI error, error stack:
PMPI_Init(110): Cannot call MPI_INIT or MPI_INIT_THREAD more than once
Abort(805362447) on node 7 (rank 7 in comm 0): Fatal error in PMPI_Init: Other MPI error, error stack:
PMPI_Init(110): Cannot call MPI_INIT or MPI_INIT_THREAD more than once
```

I have done no changes to `KSHELL` or the modules I'm using, so I have no clue as to why it suddenly stopped working. The problem is likely in the compilation process since the old binaries still work with `mpiexec` with no `MPI` errors.

# Possible solutions
`module load intel/2020b` and `mpiifort`:

* WORKS: `KSHELL` runs successfully on the login node when compiled without the `-DMPI` flag. Does not work if compiled with `-DMPI`.
* CRASH: Compiling with `-DMPI` OK, but running on one compute node with either `mpiexec`, `mpirun` or `srun` crashes and gives the mentioned `MPI` error.
* WORKS: Compiling without `-DMPI` and running on one compute node with `mpiexec`.
* CRASH: Compiling with `-DMPI` and running on two compute nodes with `mpiexec`, `mpirun` and `srun`.
* **WORKS**: `kshell.F90` had bad preprocessor lines at (160), (164), (166) due to indentations. I removed all indents on these lines and there were no more complaining from the compiler. The program also seems to run fine on two compute nodes.
