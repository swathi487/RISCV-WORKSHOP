# DAY 1 – INTRODUCTION TO RISC-V

# 1. Introduction
RISC-V is an open-standard Instruction Set Architecture (ISA) based on the Reduced Instruction Set Computer (RISC) concept.

It provides a simple and modular instruction set that can be used to design processors for different applications. In this workshop, we learned about RISC-V architecture, C program compilation, cross-compilation, Spike simulation, and integer number representation.

# 2. Aim
To understand the fundamentals of RISC-V architecture and learn the complete process of compiling, cross-compiling, and simulating C programs using GCC, RISC-V GCC, and Spike while exploring integer number representation.

# 3. Software and Tools Required
- Ubuntu Operating System
- GCC Compiler
- RISC-V GCC Cross Compiler
- Spike RISC-V Simulator
- Terminal
- Text Editor (Vim)

# 4. Day 1 – Introduction to RISC-V
RISC-V is an open-source processor architecture that allows developers to design and implement processors.

Important features:
- Open-standard instruction set architecture.
- Simple and modular instruction design.
- Supports different processor configurations.
- Suitable for embedded systems and computer architecture learning.

# 5. C Program Compilation Using GCC
Procedure
1. Open the Ubuntu terminal.
2. Create a C program using the Vim editor.
3. Write the required C program.
4. Save the program.
5. Compile the program using GCC.





# 6. RISC-V GCC Cross Compilation

# Procedure
1. Create or use the required C source file.
2. Open the Ubuntu terminal.
3. Compile the C program using the RISC-V GCC cross compiler.
4. Generate the RISC-V executable file.
5. Check the generated file.
# Commands
riscv64-unknown-elf-gcc -o program.elf program.c
To check the generated file:
file program.elf




# 7. Spike Simulation
Procedure
1. Compile the C program using RISC-V GCC.
2. Generate the RISC-V executable.
3. Open the terminal.
4. Run the executable using the Spike simulator.
5. Observe the output.
# Command
spike pk program.elf





# 8. Integer Number Representation
Integer number representation explains how computers store positive and negative numbers using binary digits.

# There are two important types:

1. Signed Integer
- Represents both positive and negative numbers.
- Uses the sign bit to indicate the sign.
- Commonly represented using two's complement.
2. Unsigned Integer
- Represents only non-negative numbers.
- All bits are used to represent the value.
Practical Experiment – Integer Representation Using C
The following programs demonstrate integer data types and their representation limits.

# 1. C Program Compilation Using GCC
<img width="1920" height="923" alt="output sum of 1 to 5" src="https://github.com/user-attachments/assets/1114a441-c753-43e2-9bd7-e9a847dc777a" />
Description of Output:
The screenshot shows the successful compilation and execution of a C program using the GCC compiler. The program calculates the sum of numbers from 1 to 5 and displays the result as 15 in the terminal.

# 2. RISC-V GCC Cross Compilation
<img width="1920" height="923" alt="output6" src="https://github.com/user-attachments/assets/8531d94b-cc75-4381-9409-a5d5cf3b9145" />
Description of Output:
The screenshot shows the RISC-V GCC cross-compilation process. The C program is compiled into a RISC-V object file using the RISC-V GCC toolchain. It also shows the successful execution of the generated program using Spike.

# 3. Spike Simulation
   <img width="1920" height="923" alt="output7" src="https://github.com/user-attachments/assets/c7893474-2ec6-4a7b-aa13-cb19b504b614" />
Description of Output:
The screenshot shows the execution of a RISC-V program using the Spike simulator. The simulator displays RISC-V instructions and register values, helping us observe program execution.

# 4. Integer Number Representation
<img width="1920" height="922" alt="image" src="https://github.com/user-attachments/assets/4185073b-d45e-4a16-bd9e-381e5d8c0576" />
Description of Output:
The screenshot shows a C program demonstrating unsigned long long int representation. It uses an expression involving the power function to calculate an integer value and displays it using printf.

# 5.UnSigned Integer Program
<img width="1920" height="923" alt="unsigned file1" src="https://github.com/user-attachments/assets/33cfb940-f730-4be6-b7f1-a84059404c61" />
Description of Output:
The screenshot shows a C program using the long long int data type. It demonstrates the representation of a signed integer and displays the value using the %lld format specifier.

# 6.Execution of C Program Using GCC – Sum of Numbers from 1 to 100
<img width="1920" height="923" alt="100 output" src="https://github.com/user-attachments/assets/64c95f42-740b-4480-aefa-ed38dd013ddf" />

Description: The C program was compiled using the GCC compiler and executed successfully in the Ubuntu terminal. The program calculates the sum of numbers from 1 to 100 and displays the result as 5050.

# 7. RISC-V Assembly Code Disassembly – Sum Program
<img width="1920" height="922" alt="image" src="https://github.com/user-attachments/assets/12b86729-806e-4f6c-85ec-49b7e6a294a9" />

Description: This screenshot shows the disassembled RISC-V machine code, including instruction addresses, hexadecimal machine-code values, and corresponding assembly instructions. It helps understand how compiled C code is represented as RISC-V instructions.
# 8. RISC-V Disassembly of Arithmetic and Library Instructions
<img width="1920" height="923" alt="output3" src="https://github.com/user-attachments/assets/40eab187-0a30-4de1-a6cf-863ce2e0f3df" />

Description: This screenshot displays RISC-V assembly instructions generated during disassembly, including arithmetic, branching, and library-related instructions. It provides an example of how program operations are represented at the instruction level.
# 9. RISC-V Disassembly of Main Function and Program Exit
<img width="1920" height="923" alt="output4" src="https://github.com/user-attachments/assets/f2b6a85b-d216-48fa-b534-9a552a49ba8c" />

Description: This screenshot shows the disassembled instructions associated with the main function and program termination. It includes operations such as register updates, loading values, branching, and function calls.
# 10. RISC-V Assembly Instructions – Main Function and Startup Code
<img width="1920" height="923" alt="output5" src="https://github.com/user-attachments/assets/17c2c21c-7b8f-489f-81df-6be21d6f889c" />

Description: This screenshot displays the RISC-V assembly instructions for the main function and startup code. It shows register initialization, memory-related operations, function calls, and program execution flow.


# 9. Results and Observations
- Understood the basic concepts of RISC-V architecture.
- Learned how to compile C programs using GCC.
- Understood RISC-V cross-compilation.
- Learned how to execute RISC-V programs using Spike.
- Studied signed and unsigned integer representation.

# 10. Conclusion
Day 1 provided an introduction to RISC-V architecture and its development environment. We learned C program compilation using GCC, RISC-V cross-compilation, and Spike simulation. We also understood the basics of signed and unsigned integer representation.
