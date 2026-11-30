# Assignment-Operating
# Process Management in Linux

## Introduction

This project is for the Operating Systems course (CSE233).

It includes examples of process management in Linux, using C programs and Linux commands.

## Process Creation

I used the `fork()` system call to create a child process.

The program displays the PID of the parent process and the child process.

## Background Processes

I used the `sleep 300 &` command to run a process in the background.

I used the `jobs` command to display background processes.

## Stopping Processes

I used `ps aux | grep sleep` to find the process ID (PID).

Then, I used the `kill` command to stop the process.

## Pausing and Resuming Processes

I used:
- `kill -STOP PID` to pause a process.
- `kill -CONT PID` to resume a process.

## Linker

I created two C files:

- `file1.c` contains the `hello()` function.
- `file2.c` contains the `main()` function and calls `hello()`.

I compiled both files together using GCC and ran the program.

I also changed the message in `file1.c` and compiled it again.

## Loader

I created a simple C program called `simple_program.c`.

I compiled it using GCC and used the `ldd` command to display its shared libraries.

## How to Compile and Run

### Process Creation

```bash
gcc process_creation.c -o process_creation
./process_creation
```

### Linker

```bash
gcc file1.c file2.c -o output_program
./output_program
```

### Loader

```bash
gcc simple_program.c -o simple_program
ldd simple_program
```

## Tools Used

- Linux Terminal
- GCC
- ldd

## Course Information

Operating Systems – CSE233
