---
title: "Heat Equation 2d"
date: 2026-12-08T16:53:53+01:00
draft: false
technology: "CUDA"
graded: true
# Optional deadline (include the UTC offset):
deadline: "2026-12-31T23:59:00+01:00"
github_url: "https://github.com/mcp-25/heat-equation-2d/"
leaderboard_metric: "Median Runtime"
leaderboard_order: "asc"
---

# 2D Heat Equation — CUDA Homework
__Deadline 31/12/2026 (23:59)__

{{< faqlink >}}

## Overview
{{< githublink >}}

This exercise models heat diffusion on a two-dimensional grid using an explicit five-point finite-difference stencil:

$$u^{m+1}(i, j) = u^m(i, j) + \alpha \Delta t \left( \frac{u^m(i+1, j) - 2u^m(i, j) + u^m(i-1, j)}{(\Delta x)^2} + \frac{u^m(i, j+1) - 2u^m(i, j) + u^m(i, j-1)}{(\Delta y)^2} \right)$$

Your goal is to implement a GPU-accelerated CUDA solver inside `student.cu` without modifying any protected files.

## File Constraints
- Do **not** modify any file under `scenarios/**/input` or `scenarios/**/output`.
- Do **not** edit `Makefile`, `src/main.cu`, `src/heat.h`, or `test_smoke.py`.
- You may edit `student.cu`, `student.mk`, and `grader.json`.

Any modification to protected files will invalidate your submission during grading.

## Implementation Notes
- `src/main.cu` loads the `(nx + 2) x (ny + 2)` temperature grid (including a 1-cell fixed boundary layer on all four sides) in row-major order and calls `heat_eqn_solver_2d` from `student.cu`.
- Keep the explicit five-point finite-difference scheme and the public signature declared in `src/heat.h`:
  ```c
  int heat_eqn_solver_2d(field *temperature, double a, double dt, int nsteps);
  ```
- Boundary cells (`i == 0`, `i == nx + 1`, `j == 0`, `j == ny + 1`) must remain unchanged.
- On return, `temperature->data` must contain the final temperature field after `nsteps` iterations. Return `0` on success, non-zero on failure.
- You may add any includes, CUDA kernels, and helper functions inside `student.cu`.
- The starter `student.cu` provides a working sequential CPU baseline.

## Scenarios
Pre-generated test scenarios live under `scenarios/<id>/`:
- `scenarios/0`: `1024 x 1024`, `2000` steps — high-frequency checkerboard + cross channels + sinusoidal boundaries.
- `scenarios/1`: `1024 x 1024`, `4000` steps — high-frequency checkerboard + cross channels + sinusoidal boundaries.
- `scenarios/2`: `2000 x 2000`, `2000` steps — large multi-harmonic interference + scattered discs.
- `scenarios/3`: `2000 x 2000`, `4000` steps — large multi-harmonic interference + scattered discs.
- `scenarios/4`: `3001 x 3499`, `2000` steps — large non-square prime dimensions, spiral thermal wave + discontinuous baffles + nonlinear boundaries.
- `scenarios/5`: `3001 x 3499`, `4000` steps — large non-square prime dimensions, spiral thermal wave + discontinuous baffles + nonlinear boundaries.

Each scenario contains `input/field.bin` and the reference `output/field.bin`.

## Build, Clean, and Test
From the repository root:

```sh
make          # build heat_cuda.out from student.cu
make test     # run local correctness smoke test (scenario 0)
make profile  # profile heat_cuda.out with Nsight Systems (nsys)
make clean    # remove build artifacts and profile reports
```

To run all bundled scenarios (`0` through `5`):

```sh
make test FULL=1
```

You can also run the executable directly:

```sh
./heat_cuda.out scenarios/0/input/field.bin out.bin   # run a scenario file
./heat_cuda.out                                       # default 2000x2000, 500 steps
./heat_cuda.out <nx> <ny> <nsteps> [output_file]      # generated disc pattern
```

## Custom Build & Profiling Settings
Edit `student.mk` to customize compiler or profiling settings without touching the protected `Makefile`:

```make
NVCCFLAGS += -O3 -arch=sm_80
CPPFLAGS += -DMY_OPTION=1
NSYS_FLAGS += --cuda-memory-usage=true
PROFILE_SCENARIO = scenarios/2/input/field.bin
```

Available settings are `NVCC`, `CPPFLAGS`, `NVCCFLAGS`, `LDFLAGS`, `LDLIBS`, `NSYS_FLAGS`, and `PROFILE_SCENARIO`. Command-line assignments take precedence, for example:

```sh
make NVCCFLAGS="-O3"
make profile PROFILE_SCENARIO=scenarios/4/input/field.bin NSYS_FLAGS="--trace=cuda,nvtx --stats=true --force-overwrite=true"
```

Nsight Systems reports are always written to `artifacts/profile_report.{nsys-rep,sqlite}`.

## Selecting Grader Tasks (`grader.json`)
You can choose which grader tasks run on your pushed commits by editing `grader.json` at the repository root:

```json
{
  "version": 1,
  "tasks": {
    "test-gpu": true,
    "profile-gpu": false
  }
}
```

- Set a task to `true` to request execution on your next commit, or `false` to skip it (useful for opting into profiling only when needed).
- Values must be JSON booleans (`true` or `false`), and only configured task names are accepted; malformed JSON or unknown task names will prevent the commit from being scheduled.
- Any task omitted from `grader.json` inherits the assignment's default setting.

## Scenario previews

### Scenario 0 (`1024 x 1024`, 2000 steps)
![Scenario 0](previews/scenario_0.png)

### Scenario 1 (`1024 x 1024`, 4000 steps)
![Scenario 1](previews/scenario_1.png)

### Scenario 2 (`2000 x 2000`, 2000 steps)
![Scenario 2](previews/scenario_2.png)

### Scenario 3 (`2000 x 2000`, 4000 steps)
![Scenario 3](previews/scenario_3.png)

### Scenario 4 (`3001 x 3499`, 2000 steps)
![Scenario 4](previews/scenario_4.png)

### Scenario 5 (`3001 x 3499`, 4000 steps)
![Scenario 5](previews/scenario_5.png)

