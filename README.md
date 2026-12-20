# Operating Systems Lab 5 and Lab 6

**Module:** ST5039CMD – Programming and Operating Systems  
**Student:** Srijan Shrestha  
**Student ID:** 250528  
**Coventry ID:** 17108094  
**Submitted to:** Rupak Rajbanshi  
**Document date:** 11 December 2026

## Document Summary

This repository contains the practical work documented in the Operating Systems Lab Report for **Lab 5: Function Call** and **Lab 6: Process Creation using `fork()`**. It includes the C source files and the terminal output screenshots for each practical task.

### Lab 5 – Function Calls

**Objective:** Practise the four forms of C functions, based on whether they receive arguments and whether they return a value.

A function is a named, reusable block of code that performs a particular task. The report demonstrates these four forms:

| Program | Function form | What it demonstrates | Expected output |
|---|---|---|---|
| `function1.c` | No arguments, no return value | Calls a `void` function that prints a message. | `No_arguments_and_No_return!` |
| `function2.c` | No arguments, with return value | A function returns the integer `42`, which `main()` prints. | `Got:42` |
| `function3.c` | With arguments, no return value | A function receives two integers and prints their sum. | `Sum is:8` |
| `function4.c` | With arguments, with return value | A function receives two integers and returns their sum to `main()`. | `Result:8` |

**Main observations:** Arguments pass input data into a function. A return value sends a result back to the calling function. Arguments in these examples are passed by value, so the function receives copies. A function call uses a stack frame for its parameters and local variables; execution resumes after the call when the function finishes.

### Lab 6 – Process Creation using `fork()`

**Objective:** Create child processes with `fork()`, allow them to perform separate calculations, and use `wait()` so the parent waits for its children to finish.

The `function5.c` program creates three child processes. Each child performs one calculation:

- Child Process 1: `10 + 5 = 15`
- Child Process 2: `50 + 25 = 75`
- Child Process 3: `100 + 200 = 300`

The parent calls `wait(NULL)` three times to wait for all three child processes. It then prints the final message confirming that the children have finished.

**Main observations:** Each child process continues independently after `fork()` and works with its own process memory. The child branches return before reaching the later `fork()` calls, resulting in three child processes. The parent uses `wait()` to synchronize with the children, so its final message appears after they have completed. The order of the child messages may vary because the processes run independently.

## Repository Structure

```text
OS_Lab_5_6_GitHub/
├── README.md
├── Lab_5_Function_Calls/
│   ├── code/
│   │   ├── function1.c
│   │   ├── function2.c
│   │   ├── function3.c
│   │   └── function4.c
│   └── output/
│       ├── function1_output.png
│       ├── function2_output.png
│       ├── function3_output.png
│       └── function4_output.png
└── Lab_6_Fork_Process_Creation/
    ├── code/
    │   └── function5.c
    └── output/
        └── function5_output.png
```

## Requirements

- Kali Linux or another Linux distribution
- GCC compiler
- Terminal

## How to Compile and Run

### Lab 5

Move into the code folder:

```bash
cd Lab_5_Function_Calls/code
```

Compile and run each program:

```bash
gcc function1.c -o function1 && ./function1
gcc function2.c -o function2 && ./function2
gcc function3.c -o function3 && ./function3
gcc function4.c -o function4 && ./function4
```

### Lab 6

Move into the code folder from the repository's main directory:

```bash
cd Lab_6_Fork_Process_Creation/code
```

Compile and run:

```bash
gcc function5.c -o function5
./function5
```

## Output Screenshots

The `output` folders contain the terminal screenshots corresponding to the programs. These screenshots show the compilation and execution results recorded in the lab report.
