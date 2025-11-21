# Operating Systems -- Assignment 2

Basic Forks, Linker & Loader, Makefile, and Process Management

## Overview

This project contains the solutions and code examples from **CSE233 Lab
5** and **Assignment 2**.\
It demonstrates process creation using `fork()`, background process
control, the role of the linker and loader, and multi-file C compilation
using a Makefile.\
While working on the exercises, I kept a simple note comparing processes
to something familiar---like how a banana is split into parts---just to
remind myself how a parent process divides into child processes.

## Contents

This repository includes: - file1.c -- First file used for linker
demonstration - file2.c -- Second file calling the function in file1.c -
process_creation.c -- Example using fork() - simple_program.c -- Used to
inspect dynamic loading with ldd - Makefile -- Builds all examples
automatically - answers.txt -- The written explanation for the
assignment - LICENSE -- Open‑source license - README.md -- This file

## How to Build the Project

### Requirements

-   GCC
-   Linux environment (Ubuntu recommended)

### Build All Programs

    make

### Clean Build Files

    make clean

## Running the Programs

### Process Creation Using fork()

    ./process_creation

### Linker Demonstration Program

    ./output_program

### Simple Program for Loader Test

    ./simple_program
    ldd simple_program

## Description of Files

### process_creation.c

Demonstrates how fork() creates a parent and child process, each
printing its PID.

### file1.c & file2.c

file1.c defines a function; file2.c calls the function.\
They are compiled and linked together to show the linker's role.

### simple_program.c

Used to test which shared libraries the loader loads during execution.

## Makefile

The Makefile automates compilation of all examples.

## License

This project uses an open-source license.

## Author

CSE233 -- Operating Systems Assignment 2 Alamein International
University
