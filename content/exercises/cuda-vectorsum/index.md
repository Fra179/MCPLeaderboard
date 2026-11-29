---
title: "Cuda Vectorsum"
date: 2026-11-28T17:52:02+01:00
draft: false
technology: "CUDA"
graded: false
# Optional deadline (include the UTC offset):
# deadline: "2026-11-15T23:59:00+01:00"
github_url: "https://github.com/mcp-25/cuda-vectorsum/"
leaderboard_metric: "Median Runtime"
leaderboard_order: "asc"
---

# Vector Sum - CUDA Programming Exercise
{{< faqlink >}}


## Overview
{{< githublink >}}

This program computes the element-wise sum of two vectors: `C[i] = A[i] + B[i]` for all elements.

The serial implementation is provided in `vectorsum.cu` as a reference. Your task is to implement a parallelized CUDA version in `student.cu`.

## What You Can Modify

**✅ You CAN edit:**
- `student.cu` - This is where you write your CUDA implementation

**❌ You CANNOT edit:**
- `Makefile` - Build configuration is fixed, you can add FLAGS or LIBS by adding them as arguments to the make command. But the program will be tested with the original makefile.
- `test_vectorsum.sh` - Test script is fixed
- `vectorsum.cu` - Serial reference implementation
- `vectorsum-cuda.cu` - This is just boilerplate code used to run your function

## Important Constraints

- **Do NOT modify the function signature** in `student.cu`
- The function interface must remain exactly as provided
- Only implement the function body with your CUDA code
- Creating other functions inside `student.cu` __IS__ permitted

## Building and Testing

### Build the project
```bash
make
```

### Clean build artifacts
```bash
make clean
```

### Run tests
```bash
make test
```

### Build with debug information
```bash
make debug
```

The test script runs multiple test cases with different vector sizes and outputs a summary with passed tests, total tests, and execution times.

