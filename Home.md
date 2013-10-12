## Overview
SSIfy is a parameterized tool for constructing program representations. Given an input program, it can be converted to forms such as Static Single Assignment, extended-SSA, Static Single Use, and Static Single Information.

The main motivation is to offer an all-in-one solution, which is capable of producing program representations that combine properties of different forms. That is, one can transform a program to a representation which is, lazily speaking, e-SSA and SSU at the same time.

**Disclaimer:** SSIfy is not yet ready by any stretch of imagination. It is part of my honor's project and is scheduled to be finished by the end of November.

## Implementation
This is done as a compiler pass that works on LLVM 3.3, written in C++.

## Requirements
In order to use SSIfy on LLVM bitcode programs, one _has_ to run it through the following passes first:
1. mem2reg;
2. break-crit-edges;

Also, for cosmetic reasons, it is recommended to run _instnamer_ pass after all passes that create new variables.:\

## How to run
After building LLVM and SSIfy, you can try it with the command:

$ opt -mem2reg -break-crit-edges [... -instnamer] -load /path/to/SSIfy.so -ssify Input.bc -o Output.bc