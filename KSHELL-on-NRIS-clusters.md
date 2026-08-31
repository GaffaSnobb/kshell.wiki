# KSHELL on NRIS clusters

This page consolidates the former Betzy/Fram and compilation pages. It
intentionally avoids pinned module versions because HPC software stacks and
Slurm policies change independently of KSHELL.

The current NRIS machine overview lists Betzy, Olivia, Saga, and LUMI; Fram is no longer listed. The built-in `fram` and `betzy` templates in the audited KSHELL source still load `intel/2020b` and `Python/3.8.6-GCCcore-10.2.0`. Those pinned templates are legacy: Python 3.8 also cannot run current kshell-utilities, which requires Python 3.11 or newer.

Use the current [Sigma2/NRIS documentation](https://documentation.sigma2.no/) and your allocation's support guidance for modules, queues, limits, launchers, and migration.

## Compile an MPI build

On the cluster, first discover a mutually compatible MPI Fortran and BLAS/LAPACK toolchain:

```bash
module --quiet purge
module spider GCC
module spider OpenMPI
module spider OpenBLAS
```

Load versions supported by the current machine. After `mpif90 --version` works and the selected BLAS/LAPACK libraries are visible, compile a separate MPI checkout or worktree:

```bash
cd "$HOME/kshell/src"
make clean
make FC="mpif90 -DMPI" \
  FFLAGS="-O3 -fopenmp -fallow-argument-mismatch" \
  LIBS="-llapack -lblas -lm"
```

Do not overwrite a known-good serial build unless that is intentional. A successful compile is not sufficient validation: run a small calculation through the same Slurm launcher and module environment intended for production.

## Generate and audit a job script

`kshell_ui.py` can generate the computational body, but do not submit the legacy Fram/Betzy header unchanged. Check or replace:

- account, wall time, nodes, ranks, CPUs per rank, memory, and QoS;
- module loads;
- `OMP_NUM_THREADS` and CPU binding;
- the MPI launcher used by the generated executable lines;
- mail settings and output paths.

The correct rank/thread layout depends on the current nodes and the calculation's M-scheme dimensions; old fixed claims about an optimal layout are not portable.

## Submit and monitor

These Slurm commands are stable examples once `job.sh` contains a valid site-specific header:

```bash
sbatch job.sh
squeue -u "$USER"
tail -F slurm-*.out
```

Cancel only the intended job ID:

```bash
scancel JOB_ID
```

Do not compile large source trees or run KSHELL calculations on shared login nodes. Use a compute allocation or the cluster's documented interactive-job workflow.

## Historical Betzy `PMPI_Init` issue

An older wiki page described a March 2023 `PMPI_Init` failure caused by
indented Fortran preprocessor directives in `kshell.F90`. The audited current
source no longer has that indentation problem. Do not edit preprocessor lines
solely to reproduce the old workaround.

For a current `PMPI_Init` failure, verify that the compile-time MPI module
matches the run-time module, KSHELL was compiled once with `-DMPI`, the
generated script does not nest MPI launchers, and the launcher follows current
NRIS guidance. Keep the compiler command, loaded-module list, job header, and
complete error output when requesting support.
