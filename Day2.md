# DAY 2 – INTRODUCTION TO ABI AND BASIC VERIFICATION FLOW

# 1. Introduction

Application Binary Interface (ABI) defines the rules that allow software programs and processor components to communicate with each other.

In this workshop, we learned about ABI, memory allocation, load, add and store operations, assembly functions, and the basic verification flow using the RISC-V processor.

# 2. Aim

To understand the fundamentals of Application Binary Interface (ABI), memory allocation, and RISC-V load, add and store operations. To study ABI functions, simulate C programs, and understand the basic verification flow using the PicoRV32 processor and its testbench.

# 3. Software and Tools Required

- Ubuntu Operating System
- RISC-V Toolchain
- PicoRV32 Processor
- Verilog Testbench
- Terminal
- Text Editor
- Simulation Environment

# 4. Day 2 – Introduction to ABI

ABI stands for Application Binary Interface. It defines how different software components interact with each other at the binary level.

Important concepts:

- Defines the use of processor registers.
- Specifies function calling conventions.
- Defines how arguments are passed to functions.
- Explains how return values are handled.
- Provides rules for memory and stack usage.

# 5. Memory Allocation

Memory allocation is the process of assigning memory space to store program data and instructions.

Important points:

- Memory is used to store variables and program data.
- Registers provide temporary storage for processor operations.
- Stack memory is used during function calls.
- Proper memory allocation helps in program execution.

# 6. Load, Add and Store Operations

Load, add and store are basic operations used by a processor to perform data processing.

1. Load (LW): Loads data from memory into a processor register.
2. Add (ADD): Performs addition using register values.
3. Store (SW): Stores data from a processor register into memory.

These operations help us understand how the RISC-V processor accesses memory and performs arithmetic operations.

# 7. Lab Work Using ABI Functions

In this section, we studied how ABI concepts are used during program execution.

Important activities:

- Studying a new algorithm.
- Reviewing assembly functions.
- Understanding function operations.
- Simulating a new C program.
- Observing the program execution.

# 8. Basic Verification Flow

Verification is the process of checking whether a processor or digital design works correctly according to its specifications.

The basic verification flow includes:

- Preparing the Verilog testbench.
- Providing clock and reset signals.
- Instantiating the PicoRV32 processor.
- Loading firmware into the simulation environment.
- Running the simulation.
- Observing the output.

# 9. Practical Experiment – PicoRV32 Processor Verification

## 1. PicoRV32 Processor Testbench
<img width="1920" height="923" alt="picorv file" src="https://github.com/user-attachments/assets/d9fcca30-e534-4f5f-ae07-961ab64521bf" />

**Description of Output:** This screenshot shows the Verilog testbench created for the PicoRV32 processor. It includes clock and reset signal declarations, clock generation, reset control, memory-interface signals, and the instantiation of the PicoRV32 module.

## 2. RISC-V Firmware Hexadecimal Data
<img width="1920" height="923" alt="firmware file" src="https://github.com/user-attachments/assets/c4241f24-57ea-440b-9e89-c455d159535a" />

**Description of Output:** This screenshot displays the contents of the firmware hexadecimal file. It contains hexadecimal data representing program instructions used during processor simulation.

## 3. RV32 Firmware Hexadecimal File
<img width="1920" height="923" alt="firmware32 file" src="https://github.com/user-attachments/assets/3efc07a2-890e-4816-88b7-6cc0b58d78ee" />

**Description of Output:** This screenshot shows the contents of the 32-bit RISC-V firmware file. It provides the firmware data required by the processor simulation environment.

## 4. RISC-V Processor Simulation Output
<img width="1920" height="923" alt="count output" src="https://github.com/user-attachments/assets/a8dacc74-b53d-4e61-9228-e1d4e1ceb8f3" />

**Description of Output:** This screenshot shows the execution of the RISC-V simulation using the testbench and firmware files. The program calculates the sum of numbers from 1 to 2 and displays the result as 3. The terminal also displays a TRAP message after execution.
# 5. C Program for Calculating the Sum of Numbers
<img width="1920" height="923" alt="sum1ton file" src="https://github.com/user-attachments/assets/97fa1229-6065-4426-8da6-93724917931a" />

Description: This screenshot shows the C source code used to calculate the sum of natural numbers from 1 to 5. It uses a for loop to add the numbers and displays the final sum using the printf() function.
# 6. GCC and RISC-V GCC Compilation and Execution
<img width="1920" height="923" alt="output6" src="https://github.com/user-attachments/assets/4b28fc9b-1b85-4194-9969-8a7bb373228e" />

Description: This screenshot shows the compilation and execution of the C program using GCC and the RISC-V GCC compiler. It demonstrates the calculation of the sum of numbers from 1 to 100, producing the result 5050. It also shows the successful execution of the RISC-V program using Spike.

# 7. RISC-V Program Debugging Using Spike
<img width="1920" height="923" alt="output7" src="https://github.com/user-attachments/assets/4663b132-9064-481d-94f4-0310f3624ea9" />

Description: This screenshot demonstrates the debugging of the RISC-V program using Spike's interactive debugging mode. It shows the execution of processor instructions and the values stored in registers, helping to understand how instructions are executed by the RISC-V processor.
# 8. RISC-V Integer Representation and Program Execution
<img width="1920" height="923" alt="output8" src="https://github.com/user-attachments/assets/b0256a49-afd2-467d-ab1d-a7a5e31eb894" />

Description: This screenshot shows the execution of a RISC-V program to examine integer representation using the unsigned long long int data type. It demonstrates how numerical values are represented and displayed during program execution.
# 9. Signed and Unsigned Integer Range Verification
<img width="1920" height="923" alt="output9" src="https://github.com/user-attachments/assets/2d56cb31-cde8-46ac-8a81-622916581023" />

Description: This screenshot shows the compilation and execution of programs to identify the highest and lowest values represented by integer data types. It demonstrates the numerical limits of signed and unsigned integer representations using the RISC-V GCC compiler and Spike simulator.
# 10. RISC-V Assembly Function – Load, Add and Store Operations
<img width="1920" height="923" alt="output10" src="https://github.com/user-attachments/assets/1c61cf4e-64c3-4bb0-808e-4879976d219f" />

Description: This screenshot shows the C program and RISC-V assembly function used to calculate the sum of numbers. The assembly code uses arithmetic and branch instructions to perform addition repeatedly and stores the final result in a register for the C program.
# 11.RV32IM Compilation and PicoRV32 Simulation Procedure
<img width="1920" height="923" alt="rv32 file" src="https://github.com/user-attachments/assets/1e08ed43-a7b8-4dd8-bcd2-72fbe650a182" />

Description: This screenshot shows the compilation and build procedure for the RV32IM RISC-V program. It includes compiling C and assembly source files, generating firmware files, converting hexadecimal data into 32-bit format, and preparing the PicoRV32 testbench for simulation using Icarus Verilog and VVP.
# 12 .PicoRV32 Processor Testbench – Verilog Source Code
<img width="1920" height="923" alt="testbench file" src="https://github.com/user-attachments/assets/06fa5d3d-e8b6-4125-9875-d1e179057819" />

Description: This screenshot shows the Verilog testbench created for the PicoRV32 processor. It includes clock and reset signal declarations, clock generation, reset control, memory-interface signals, and the instantiation of the PicoRV32 module. The testbench is used to prepare the processor for simulation and verification.

# 10. Results and Observations

- Understood the concept of Application Binary Interface (ABI).
- Studied memory allocation and processor registers.
- Learned the basic load, add and store operations.
- Understood ABI functions and assembly operations.
- Studied the PicoRV32 processor testbench.
- Observed firmware hexadecimal data.
- Successfully observed the simulation output.

# 11. Conclusion

Day 2 provided an understanding of Application Binary Interface (ABI), memory allocation, and basic RISC-V instructions. We also studied ABI functions, assembly operations, and the basic verification flow. Through the PicoRV32 testbench and firmware simulation, we observed the processor execution and verified the output of the program.
