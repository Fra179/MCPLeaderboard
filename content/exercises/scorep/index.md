---
title: "Score-P Tutorial"
date: 2026-12-11T11:12:00+01:00
draft: false
technology: "LECTURE"
graded: false
# Optional deadline (include the UTC offset):
# deadline: "2026-11-15T23:59:00+01:00"
github_url: "frdb.me/scorep"
leaderboard_metric: "Median Runtime"
leaderboard_order: "asc"
---

# Score-P tutorial

{{< faqlink >}}
{{< linebreak >}}
{{< githublink >}}


This directory provides a five-stage workflow using the C Jacobi solver. The source code is taken from https://github.com/davidhenty/cfd/tree/master/C-MPI with minor modifications.

## Layout

| Stage | Goal |
| --- | --- |
| [1.ref](C/1.ref/) | Uninstrumented strong-scaling reference |
| [2.instrument](C/2.instrument/) | Compiler and MPI instrumentation; unfiltered profile |
| [3.focus](C/3.focus/) | Profile with user-defined regions |
| [4.trace](C/4.trace/) | Profile, OTF2 trace and Scalasca analysis |
| [5.serialization](C/5.serialization/) | The same analysis with nonblocking halo exchange |

Every stage contains its own complete C sources and headers: `arraymalloc`, `boundary`, `cfd`, `cfdio` and `jacobi`, together with a standalone Makefile and `submit.slurm`. 

## Environment and Build

All stages use the same archived Intel stack valid on the Leonardo cluster at CINECA:

```bash
cd 1.ref
module purge
module load profile/archive
module load scorep/8.3--intel-oneapi-mpi--2021.10.0--intel--2021.10.0
module load scalasca/2.6.1--intel-oneapi-mpi--2021.10.0--intel--2021.10.0
make
```

## Resources and Submission

The job scripts use `booster_usr_prod` partition, one exclusive node and 30 minutes.  Submit from inside the desired stage with:

```bash
sbatch --account=YOUR_PROJECT_ACCOUNT submit.slurm
```

The global grid is `32*SCALE` by `96*SCALE`; each MPI task divides `32*SCALE`. Every jobscript directly reloads the documented module stack, runs `make`, and executes its own stage. The exercise uses scale 4, 20000 iterations and a set of `1 2 4 8 16` MPI ranks with 2 cpu cores each.

The job output goes to the Slurm logfile; application outputs and Scalasca experiment directories are created in the current stage. 

## 1. Strong Scaling

Submit the jobscript; once the job is done, read the loop times from the `Time for ... iterations` lines in the Slurm logfile, and compute speedup
`T(1)/T(p)` and efficiency `T(1)/(p*T(p))`.

- Where does speedup stop being proportional to the number of ranks?
- Is the local domain large enough to amortize communication?

## 2. Instrumentation and Overhead

Stage 2 collects a profile with `scalasca -analyze`. Compare loop time with stage 1 at the same input and rank count.
Inspect the resulting profile manually with:

```bash
scorep-score -r -s totaltime /path/to/scorep/profile.cubex
```

- Which routines dominate time, visits and estimated trace-buffer size?
- How much time belongs to initialization, finalization and output rather than the solver loop?

Use the CUBE GUI to visualize the `profile.cubex`. 

- How much time are you spending in MPI? Which is the most time-consuming MPI call?
- Can you infer how much time is spent exclusively in the haloswap routine?
- Can you easily infer the performance of the interesting portion of the runtime?

## 3. User Regions

Inspect the source code and observe annotations. The annotated main includes `scorep/SCOREP_User.h` in the header and defines three regions:

- `jacobi_loop`: the iterative loop, excluding initialization and final I/O.
- `copy_back`: copying the new local fields to the old arrays.
- `halo_exchange`: halo communication and viscous-flow boundary updates.

Submit the jobscript to generate profiles. Inspect them and compare these regions with `jacobistep` and the MPI calls.
Use the POP advisor assessment to calculate the communication performance. 

- Which bottleneck dominates the loop?
- What misses to collect all the performance metrics?

## 4. Tracing

Stage 4 adds `-t` while retaining profiling. This option adds tracing to the application. Scalasca collects an OTF2 traces and provides an additional file, called  `scout.cubex`. Open the latter with CUBE and perform the POP assessment.

- What is now the dominant communication bottleneck?
- Which MPI calls are responsible for it?

Open the trace with VAMPIR and observe the timeline view. What pattern do you observe?

## 5. Halo Serialization

The baseline exchange uses `MPI_SSend`, `MPI_Recv` and `MPI_Sendrecv`. In stage 5, communications are not blocking.

- Do communication patterns change?
- Do performance change according to POP metrics?

