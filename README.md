# LBYARCH Machine Project: Dot Product Using C and x86-64 Assembly

## Partners
- Guo, Anie
- Tan, Andrea Jadyn

## 1. Comparative Execution Time and Performance Analysis

The execution time of each kernel was measured over 20 runs, and the average execution time was recorded.

### Average Time of Debug Mode

| Vector Size (n) | C Average Time (ms) | x86-64 Average Time (ms) |
|---:|---:|---:|
| 1,048,576 (2²⁰) | 2.173 | 0.868 |
| 16,777,216 (2²⁴) | 33.732 | 13.450 |
| 268435456 (2²⁸)| 652.927 | 271.386 |

### Average Time of Release Mode

| Vector Size (n) | C Average Time (ms) | x86-64 Average Time (ms) |
|---:|---:|---:|
| 1,048,576 (2²⁰) | 1.126 | 1.114 |
| 16,777,216 (2²⁴) | 14.345 | 14.544 |
| 268435456 (2²⁸)| 306.018 | 259.145 |



### Performance Analysis

The results show that the x86-64 Assembly implementation performed considerably faster than the C implementation in Debug mode across all tested vector sizes.

However, in Release mode, the performance gap became significantly smaller. For vector sizes of 2²⁰ and 2²⁴, the execution times of both implementations were nearly identical, with C being slightly faster for 2²⁴. For the largest vector size, 2²⁸, Assembly performed faster than C.

## 2. C Program Output and x86-64 Assembly Program Output and Correctness Check (Debug Mode)

The screenshot below shows the execution of the C implementation and the x86-64, including its computed dot product result and correctness check.

Debug:

![Output](output.png)

Release:

![Output](output_release.png)

## 3. Video Demonstrations

The following videos demonstrate the source code, compilation, and execution of both implementations. Each video is approximately 5–10 minutes long.

### C Implementation
- **Video:** [Insert C Demonstration Video Link]
- Demonstrates the C source code, compilation process, program execution, and correctness check.

### x86-64 Assembly Implementation
- **Video:** [Insert x86-64 Assembly Demonstration Video Link]
- Demonstrates the Assembly source code, explanation of the SIMD instructions, compilation process, program execution, and correctness check.
