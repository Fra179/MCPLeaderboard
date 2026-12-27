---
title: "Exam Blackout"
date: 2026-12-27T12:03:39+01:00
draft: false
technology: "EXAM"
graded: true
# Optional deadline (include the UTC offset):
# deadline: "2026-11-15T23:59:00+01:00"
github_url: "https://github.com/mcp-25/exam-blackout"
leaderboard_metric: "Median Runtime"
leaderboard_order: "asc"
---
>[!WARNING]
>Before submitting update to the latest version of the repository 
>
>just go ahead and follow [this guide]({{< relref "/guides/how-to-update-exam.md" >}})

# Power Grid Blackout Simulation

{{< faqlink >}}

{{<githublink>}}

Students are provided with a sequential code that simulates the operation of an electrical power grid composed of generation stations distributed over a two-dimensional mesh. Each cell of the grid represents a generation station with a given production capacity. At every simulation step, each station must satisfy an electrical demand that follows a simplified daily consumption cycle. In addition, random demand spikes may occur at individual stations, increasing their load.

If the demand assigned to a station exceeds its production capacity, the station is disconnected for a recovery period to protect the equipment. The unsatisfied demand is then redistributed among neighbouring stations that remain active. This redistribution may overload additional stations, producing cascading failures that can propagate through the network. Stations whose recovery period has expired are automatically reconnected to the grid.

Figure 1 shows an example of the simulation for the single-city scenario. The colour scale represents the power produced by each station, while disconnected stations are highlighted in black.

![Figure 1: Example of the blackout simulation.](figure_blackout.png)

*Figure 1: Example of the blackout simulation.*

You must deliver **two parallel versions** of the simulation:

1. an **OpenMP+MPI** version, in `student_ompmpi.c`;
2. a **CUDA** version, in `student_cuda.cu`.

Both must produce exactly the same results as the serial reference `blackout.c`, which is the specification of the model.

> **Exam rules.** Refer to the rules file published on Google Classroom for the full description of the exam rules, how the grade is computed, and everything else not covered in this document.

## The simulation model

The reference `blackout.c` is the definitive description of the model. Informally, each simulation step does the following for every station of the grid (all quantities are fixed-point integers):

1. **Demand.** The base demand is the station capacity times a daily factor (a smooth cycle between 20% and 95% of the capacity, rising around 06:00 and falling around 19:30). With probability `spike_ratio` a demand spike is added. Its size is the product of a Gaussian weight of the distance in time to the spike centre, a normally distributed random magnitude (negative values are clipped to zero), and the station capacity relative to the largest capacity in the grid.
2. **Reactivation.** The cooldown counter of every disconnected station is decremented; when it reaches zero the station is reconnected.
3. **Redistribution.** The demand of a connected station above its capacity is its *surplus* (and its demand is capped to the capacity). A disconnected station diverts an eighth of its demand. Each surplus is split equally among the connected neighbours (up, down, left, right), using integer division.
4. **Overload detection.** The redistributed demand is added to each station. A connected station whose demand exceeds its capacity is disconnected for a random number of steps, uniformly drawn between 1 and 2·`k_cooldown` by the station's own random generator. Its demand becomes unsatisfied demand. Otherwise the station produces its demand as power.
5. **Statistics.** The largest demand, the largest unsatisfied demand, the total supplied power, the total unsatisfied demand and the standard deviation of the histogram of the station power outputs are accumulated.

Each station owns a random generator, so the results do not depend on the order in which stations are processed.

## Program arguments

All the programs take the same arguments:

```text
<rows> <columns> <scenario> <start_minute> <num_minutes> <simulation_step> <k_cooldown>
<spike_center_frac> <spike_time_width_frac> <spike_size_mean> <spike_size_sigma> <spike_ratio> <rng_seed>
```

- `<rows>`, `<columns>`: grid dimensions (number of stations).
- `<scenario>`: distribution of the installed generation capacity across the grid:
  - `C`: single-city scenario, with high generation capacity concentrated near the centre of the grid and decreasing towards the borders.
  - `R`: multi-city scenario, with several independent regions of high generation capacity. The capacity field is the sum of six Gaussian peaks of equal width, one per city.
- `<start_minute>`: minute at which the simulation starts.
- `<num_minutes>`: total number of simulated minutes.
- `<simulation_step>`: number of simulated minutes advanced in each iteration.
- `<k_cooldown>`: mean number of simulation steps that a station remains disconnected after an overload before it can reconnect. The actual duration of each disconnection is drawn by the station's own random generator, uniformly between 1 and 2·`k_cooldown` steps.
- `<spike_center_frac>`: fraction of the day at which demand spikes are most likely to occur.
- `<spike_time_width_frac>`: width of the time window around the spike centre where demand spikes are more likely.
- `<spike_size_mean>`, `<spike_size_sigma>`: mean and standard deviation of the relative spike size.
- `<spike_ratio>`: probability that a station generates a demand spike during a simulation step, in `[0.0, 1.0]`.
- `<rng_seed>`: random seed used to reproduce exactly the same simulation.

For example, these are the arguments used to generate Figure 1:

```sh
./blackout.out 60 60 C 0 1440 1 5 0.77 0.05 0.1 0.3 0.1 6928461
```

The programs reject invalid values (non-positive sizes, step or `k_cooldown`, a negative start minute, a non-positive spike width, or a spike ratio outside `[0, 1]`).

## Program output

Every program prints two lines to the standard output:

```text
BLACKOUT_TIME_SECONDS 0.177054
BLACKOUT_RESULT minute_max_demand=978 max_demand=119722800 minute_max_demand_unsatisfied=1078 max_demand_unsatisfied=193648440 total_out=171821631349047 total_unsatisfied=20841249045793 histogram_sigma=2547822.8385773697
```

- `BLACKOUT_TIME_SECONDS`: execution time of the call to `student_blackout()` (see below).
- `BLACKOUT_RESULT` (a single line): the simulation minute at which the highest station demand was observed; the value of that maximum demand; the simulation minute at which the largest unsatisfied demand occurred due to station disconnections; the value of that maximum unsatisfied demand; the total power supplied by all stations throughout the simulation; the total unsatisfied demand accumulated during the simulation; and the accumulated standard deviation of the station power output histogram over all simulation steps.

Demand and power values are printed as the raw fixed-point integers (units of 10^-6). They are used to verify the correctness of your implementation: **all the integer fields must match the reference exactly**, and `histogram_sigma` must match with a relative tolerance of 1e-9.

## Student interface

Both versions implement the function declared in `student.h`:

```c
void student_blackout( const blackout_params_t *params, blackout_result_t *result );
```

- `params` contains the arguments of the simulation, identical on every MPI rank.
- `result` must be filled with the results of the simulation (see `student.h`).

The drivers (`blackout_ompmpi.c`, `blackout_cuda.cu`) read the arguments, call your function, measure the elapsed time and print the output. **Everything** (memory allocation, initialisation, the time loop, communication, deallocation) happens inside `student_blackout()`, and the whole call is timed.

The starting implementation in both files is the sequential code. You may add includes, helper functions and file-local declarations (and CUDA kernels), but keep the function signature unchanged.

The protected header `model.h` provides the constants and the model functions `get_max_capacity()`, `daily_demand_factor()`, `histogram_bin()` and `station_overloaded()`, which can be used from host and device code. Everything that depends on how you organise the data (the histogram, the grid indexing, the shutdown of stations) is yours to write or change.

### OpenMP+MPI version

- The driver calls `MPI_Init_thread` with `MPI_THREAD_FUNNELED`. **Every rank** calls `student_blackout()` with the same parameters; only the `result` of rank 0 is used.
- With `MPI_THREAD_FUNNELED`, only the main thread may call MPI: make the MPI calls outside OpenMP parallel regions, or inside `omp master` (not `omp single`).
- The driver places a barrier before and after the call, and reports the time of the whole call.
- The number of MPI processes and OpenMP threads is set in `student.mk` (`MPI_RANKS` and `OMP_THREADS`).

### CUDA version

- The driver selects and initialises device 0 before the timer starts. The version runs on a single GPU.
- All device work must be finished when `student_blackout()` returns.
- `rng.h` and `expf.h` can be used from device code.

## Parallelization considerations

Different stations can update the same neighbour when they redistribute their demand, so simply adding a parallel loop to the sequential implementation introduces data races. The statistics combine maxima (together with the minute at which they occur), sums and a histogram, and the standard deviation is accumulated step after step. Think about how your approach affects synchronization, load balance, communication and memory use as the number of threads, processes or grid size grows, and check your implementation with several configurations before comparing performance against the serial reference.

## Editable files

Edit only:

- `student_ompmpi.c` (OpenMP+MPI version)
- `student_cuda.cu` (CUDA version)
- `student.mk` (build settings, MPI ranks, OpenMP threads and profiling settings)
- `grader.json` (which grader tasks run on your commits)

Keep everything else unchanged: the serial reference `blackout.c`, `student.h`, `model.h`, `driver.h`, `rng.h`, `expf.h`, the drivers `blackout_ompmpi.c` and `blackout_cuda.cu`, the `Makefile`, `test_smoke.py` and `fixtures.json`. You must not modify the simulation model or alter the numerical results.

## Rules and prohibited practices

Your solution must compute the simulation itself, inside `student_blackout()`, using only the code you submit. In particular, the following is **not allowed** (the list is illustrative, not exhaustive):

- Replacing or bypassing the program at runtime, or running any other program, from your code: calling `execve` or any other function of the `exec` family (`execv`, `execl`, `execvp`, `fexecve`, ...), `system`, `popen`, `posix_spawn`, `fork` followed by an exec, `MPI_Comm_spawn`, or similar, including launching the serial reference, a previously compiled binary, or a script.
- Using any library other than the standard ones: the C (and C++ for CUDA) standard library, MPI, the OpenMP runtime, and the CUDA runtime API with its built-in device functions. Third-party or vendor libraries (for example cuBLAS, cuSPARSE, cuRAND, cuFFT, Thrust, CUB, NCCL, BLAS or LAPACK libraries) must not be used, and `student.mk` must not link them.
- Loading external code at runtime to do the work (for example, `dlopen` of a library that is not part of the build).
- Hard-coding or caching results, reading the expected values from `fixtures.json` or any other file, or detecting the test inputs to return stored answers.
- Modifying, replacing or shadowing the protected files or functions (the drivers, the timer, the output code, the headers, the Makefile or its required flags), for example from `student.mk`, with `#define`s or by redefining library functions.
- Interfering with the time measurement, or reading and writing files other than the ones the program already uses.

Submissions that do not follow these rules are not valid, whatever their results or performance.

## Build, run, and test

Run these commands from this directory. You need a C compiler with OpenMP support, an MPI installation (`mpicc`, `mpirun`), `nvcc` for the CUDA version, Make, and Python 3 for the tests.

```sh
make all                     # build the serial reference, OpenMP+MPI and (if nvcc is found) CUDA
make ompmpi                  # build only blackout_ompmpi.out
make cuda                    # build only blackout_cuda.out
./blackout.out 60 60 C 0 1440 1 5 0.77 0.05 0.1 0.3 0.1 6928461
OMP_NUM_THREADS=4 mpirun -np 4 ./blackout_ompmpi.out 60 60 C 0 1440 1 5 0.77 0.05 0.1 0.3 0.1 6928461
./blackout_cuda.out 60 60 C 0 1440 1 5 0.77 0.05 0.1 0.3 0.1 6928461
make test                    # check the OpenMP+MPI version on the small fixtures
make test FULL=1             # also run the larger fixtures
make test-cuda               # check the CUDA version
make test-cuda FULL=1
make print-run-config        # show MPI_RANKS and OMP_THREADS from student.mk
make clean                   # remove compiled programs
```

`make test` uses `MPI_RANKS` and `OMP_THREADS` from `student.mk`. Set `MPIEXEC` to change the MPI launcher (for example `MPIEXEC="mpirun --oversubscribe -np 8" make test`) and `TEST_TIMEOUT` to change the per-run timeout (default 300 seconds). The fixtures in `fixtures.json` were generated with the serial reference. They are only a smoke test: your solution must be correct for any valid arguments, including very small grids, grids with fewer rows than MPI processes, and any `simulation_step`.

## Profiling

Two local targets produce profiler reports in `artifacts/` (or `PROFILE_OUT_DIR`):

```sh
make profile-cpu     # Score-P/Scalasca profile of the OpenMP+MPI version
make profile-gpu     # Nsight Systems profile of the CUDA version
```

On Leonardo, load the required modules first. `profile-cpu` builds the program with the NVIDIA compiler `nvc` and needs `module load nvhpc/24.5 scalasca/2.6.1--hpcx-mpi--2.19--nvhpc--24.5`; `profile-gpu` needs `module load cuda/12.2`. Run them inside a job. `make profile-cpu` writes a Scalasca experiment (`scorep-experiment/profile.cubex`); `make profile-gpu` writes `blackout_profile.nsys-rep` and, with the default flags, `blackout_profile.sqlite`.

Profiling parameters and flags are set in `student.mk` (or on the command line, which takes precedence) and use the defaults from the protected `Makefile`:

- `MPI_RANKS` and `OMP_THREADS` for the OpenMP+MPI profile. The grader allocates 2 nodes with 8 CPUs each, so `OMP_THREADS <= 8` and `ceil(MPI_RANKS / 2) * OMP_THREADS <= 8`.
- `PROFILE_CPU_ARGS`, `PROFILE_CPU_SCOREP_FLAGS`, `PROFILE_CPU_SCALASCA_FLAGS`, `PROFILE_CPU_SCOREP_ENV`, `PROFILE_CPU_RUNS` (1–10), `PROFILE_CPU_TIMEOUT` (1–600 seconds), `PROFILE_CPU_MPICC`, `PROFILE_CPU_CFLAGS`, `PROFILE_CPU_LAUNCHER`.
- `PROFILE_GPU_ARGS`, `PROFILE_GPU_NSYS_FLAGS`, `PROFILE_GPU_RUNS` (1–10), `PROFILE_GPU_TIMEOUT` (1–600 seconds). The GPU profile has one GPU.
- `PROFILE_OUT_DIR` to change the output directory; `make print-profile-config` shows the run counts and timeouts from `student.mk`.

For example:

```make
PROFILE_CPU_ARGS = 60 60 C 0 1440 1 5 0.77 0.05 0.1 0.3 0.1 6928461
PROFILE_CPU_RUNS = 2
PROFILE_GPU_ARGS = 120 120 C 0 1440 1 5 0.77 0.05 0.1 0.3 0.1 6928461
PROFILE_GPU_NSYS_FLAGS += --cuda-memory-usage=true
```

The grader runs the same `profile-cpu` and `profile-gpu` targets in its own jobs and uploads the profiling reports as artifacts (keeping the last three archives per task). Invalid run counts, timeouts, or rank/thread configurations fail the task with an error.

## Selecting grader tasks (`grader.json`)

Which tasks run on your pushed commits is controlled by `grader.json` at the repository root. The available tasks are `test-ompmpi`, `test-cuda`, `profile-cpu` and `profile-gpu`. By default only `test-ompmpi` and `test-cuda` run; profiling is opt-in and must be requested in `grader.json`:

```json
{
  "version": 1,
  "tasks": {
    "test-ompmpi": false,
    "test-cuda": false,
    "profile-cpu": true,
    "profile-gpu": false
  }
}
```

- Set a task to `true` to request it on your next commit, or `false` to skip it.
- Values must be JSON booleans (`true` or `false`) and only configured task names are accepted. Malformed JSON, unknown task names, or non-boolean values cause the commit to be rejected with an error and nothing is scheduled.
- Tasks omitted from `grader.json` inherit the assignment defaults (`test-ompmpi` and `test-cuda` enabled, `profile-cpu` and `profile-gpu` disabled).
- To profile both versions without running the tests, enable both `profile-cpu` and `profile-gpu` (and set the two test tasks to `false` if you do not want them re-run). The profiling settings and arguments come from `student.mk`, so commit that file together with `grader.json`.

## Custom build settings

Edit `student.mk` to customize compilation without changing the protected `Makefile`. For example:

```make
CFLAGS += -march=native
CPPFLAGS += -DMY_OPTION=1
NVCCFLAGS += -arch=sm_80
```

Available settings are `CC`, `MPICC`, `NVCC`, `CPPFLAGS`, `CFLAGS`, `LDFLAGS`, `LDLIBS` and `NVCCFLAGS`. Use `+=` to extend defaults or `=` to replace them. The defaults are `CFLAGS = -O3 -Wall -pedantic` and `NVCCFLAGS = -O3`. The Makefile adds `-fopenmp` for the OpenMP+MPI version, and always appends the flags that keep the results bit-reproducible (`-ffp-contract=off -fno-fast-math` for C, `--fmad=false` for CUDA); they cannot be overridden from `student.mk`. Command-line assignments take precedence, for example `make CFLAGS="-O2 -Wall"`. Changes to `student.mk` automatically rebuild the programs. Only the standard libraries are allowed (see "Rules and prohibited practices"), so `LDFLAGS` and `LDLIBS` should not be used to link other libraries. The grader uses your submitted `student.mk` settings too. Use the same optimization settings when comparing serial and parallel runtimes.

## Debug and animation modes

`make debug` builds `blackout_debug.out`, the serial reference compiled with `-DDEBUG`, which prints the generated station capacities for small grids.

`make animation` builds `blackout_animation.out`, the serial reference compiled with `-DANIMATION`. When run, it writes `blackout_animation.txt`, with the initial station capacities together with the power produced and the operational status of every station at each simulation step. The provided Python script reads it and generates an MP4 animation of the evolution of the grid:

```sh
python3 animation.py blackout_animation.txt
```

## Compilation

To obtain meaningful performance measurements the programs are compiled with the highest optimization level (`-O3` by default). Implement optimizations that do not interfere with, and ideally complement, the compiler's own optimization mechanisms.

---

*This exercise is taken from the EduHPC 2026 Peachy Assignment "Power Grid Blackout Simulation", created for the Parallel Computing course (Degree in Computer Engineering, 2025/2026) by Arturo Gonzalez-Escribano and Diego García-Álvarez, Group GAMUVa / Group Trasgo, Universidad de Valladolid (Spain). It has been adapted here (separate OpenMP+MPI and CUDA exercises, a student interface, new output format and tests). The original work is licensed under a [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/), and this adapted version is distributed under the same license.*
