# LBYARCH Machine Project: Dot Product Using C and x86-64 Assembly

## Partners
- Guo, Anie
- Tan, Andrea Jadyn

## 1. Comparative Execution Time and Performance Analysis

This project implements the dot product operation using two different programming approaches: C and x86-64 Assembly. Both kernels calculate the dot product of two vectors containing double-precision floating-point values.

The execution time of each kernel was measured over 20 runs, and the average execution time was recorded.

### Benchmark Results

| Vector Size (n) | C Average Time (ms) | x86-64 Average Time (ms) |
|---:|---:|---:|
| 1,048,576 (2²⁰) | 2.253 | 0.824 |
| 16,777,216 (2²⁴) | 34.542 | 14.476 |
| [Third vector size] | [Result] | [Result] |

### Performance Analysis

Based on the initial benchmark results, the x86-64 Assembly implementation performed faster than the C implementation for both tested vector sizes.

For a vector size of 2²⁰, the Assembly implementation was approximately 2.73 times faster than C. For a vector size of 2²⁴, it was approximately 2.39 times faster.

These results show that the Assembly implementation achieved lower average execution times in the initial tests. However, performance may vary depending on compiler optimization settings, processor architecture, and build configuration.

## 2. C Program Output and Correctness Check

The screenshot below shows the execution of the C implementation, including its computed dot product result and correctness check.

![C Program Output](Screenshots/C_Output.png)

## 3. x86-64 Assembly Program Output and Correctness Check

The screenshot below shows the execution of the x86-64 Assembly implementation, including its computed dot product result and correctness check.

![x86-64 Assembly Program Output](Screenshots/Assembly_Output.png)

## 4. Video Demonstrations

The following videos demonstrate the source code, compilation, and execution of both implementations. Each video is approximately 5–10 minutes long.

### C Implementation
- **Video:** [Insert C Demonstration Video Link]
- Demonstrates the C source code, compilation process, program execution, and correctness check.

### x86-64 Assembly Implementation
- **Video:** [Insert x86-64 Assembly Demonstration Video Link]
- Demonstrates the Assembly source code, explanation of the SIMD instructions, compilation process, program execution, and correctness check.
