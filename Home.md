[Requirements](wiki/Requirements)

# Overview
SSIfy is a parameterized tool for constructing program representations. Given an input program, it can be converted to forms such as Static Single Assignment, extended-SSA, Static Single Use, and Static Single Information.

The main motivation is to offer an all-in-one solution, which is capable of producing program representations that combine properties of different forms. That is, one can transform a program to a representation which is, lazily speaking, e-SSA and SSU at the same time.

# Implementation
This is done as a compiler pass that works on LLVM 3.3, written in C++.