## Overview
SSIfy is a parameterized tool for constructing program representations. Given an input program, it can be converted to forms such as Static Single Assignment, extended-SSA, Static Single Use, and Static Single Information.

The main motivation is to offer an all-in-one solution, which is capable of producing program representations that combine properties of different forms. That is, one can transform a program to a representation which is, loosely speaking, e-SSA and SSU at the same time.

Current version: 1.0.

## Versions

I originally developed SSIfy for LLVM 3.3. Thus, the released bundle is for this version of LLVM. However, since then, SSIfy has been updated to work in LLVM 3.5.

Therefore, if you use LLVM 3.3, download the release bundle. If you use the latest LLVM version, however, just use the code present in the trunk.

## Modes of operation

SSIfy has two modes of operation: upwards and downwards. These should be selected according to the purpose of the analysis that will follow the transformation. That is, if the analysis flows information down (e.g. tainted flow analysis, range analysis), you should set the downwards mode on. Likewise, if the analysis flows information up (e.g. class inference), you should set the upwards mode on.

In junction with the flow direction option, you can also specify where the live range splitting should occur. The two options are (i) in the exit of conditional branches and (ii) after uses of values.

## Implementation
This is done as a compiler pass that works on LLVM 3.5, written in C++.

## Requirements
In order to use SSIfy on LLVM bitcode programs, one _has_ to run it through the following passes first:

1. mem2reg;

2. break-crit-edges;

Also, for cosmetic reasons, it is recommended to run _instnamer_ pass after all passes that create new variables.

## How to run
After building LLVM and SSIfy, you can try it with the command:

$ opt -mem2reg -break-crit-edges [... -instnamer] -load /path/to/SSIfy.so -ssify [-v] -set xxxx Input.bc -o Output.bc

-v: verbose mode

-set xxxx: determines what will be the initial points of split. To activate, one flag ought to be 1, and 0 otherwise.

    1st: exit of conditionals, downwards. (e.g. range analysis, array bounds check elimination)

    2nd: exit of conditionals, upwards.

    3rd: uses, downwards. (e.g. integer overflow check elimination)

    4th: uses, upwards. (e.g. class inference)

    Examples: -set 1010, -set 1100, -set 1111, -set 0000

## Known issues

SSIfy for LLVM 3.5.1 (which is the version in the repo) is breaking when converting programs to backward analyses. Please stick with forward analyses for now (e.g. flags 1000 or 1010)

SSIfy takes a long time to run when splitting live ranges in 'upwards' mode (i.e. when the 2nd or the 3rd flag is set). This is an algorithmic problem, and I plan to solve this soon.