# Elements of Computing Systems - 1: Project Report

This repository contains the project report and implementation for the
"Elements of Computing Systems - 1" course (22AIE102). The project is
divided into two main parts, each located in its own directory.

## Group Members

-   **ABIRUTH.S**
-   **S.N.ANAND MAHADEV**
-   **SRIRANJANA.C**
-   **THRISHALA.S.N**

------------------------------------------------------------------------

## Part A: Design and Implementation of a 16-bit HACK CPU

This section covers the design and construction of a 16-bit Central
Processing Unit (CPU) for the Hack computer platform. The primary
objective is to understand how a CPU processes instructions, manages
data flow, and interacts with memory to form a complete computer system.

### Key Concepts

-   **CPU Architecture**: Design of the CPU, including the ALU, A and D
    registers, and the Program Counter (PC).
-   **Instruction Set**: Implementation of the Hack machine language,
    handling both A-Instructions (for memory addressing) and
    C-Instructions (for computation and control flow).
-   **Memory Integration**: Connecting the CPU with Instruction Memory
    (ROM) and Data Memory (RAM) to build a fully functional Hack
    computer.

All relevant design documents, HDL files, and test results for the
16-bit HACK CPU can be found in the `Hack_Computer/` directory.

------------------------------------------------------------------------

## Part B: Design and Implementation of an 8-bit Barrel Shifter

This section details the design of an 8-bit barrel shifter, a
combinational logic circuit capable of performing cyclic shifts on an
8-bit data word in a single clock cycle.

### Key Concepts

-   **Barrel Shifter Functionality**: Understanding how a barrel shifter
    performs high-speed, multi-bit shift and rotate operations.
-   **Efficient Design**: This implementation utilizes sixteen 8-to-1
    multiplexers (Mux8to1) for a more efficient and faster design
    compared to traditional methods using 2-to-1 multiplexers.
-   **Cyclic Shifts**: The shifter performs cyclic (or rotate) shifts,
    where bits shifted out from one end are re-inserted at the opposite
    end.
-   **Shift Control**: A 4-bit control signal `s` is used to determine
    the shift direction (left/right via `s[3]`) and amount (0-7 bits via
    `s[2:0]`).

All relevant design documents, HDL files, and simulation results for the
8-bit Barrel Shifter can be found in the `Barrel_Shifter/`
directory.
