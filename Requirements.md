Before running SSIfy on the program's LLVM bitcode, you have to run it through at least the following passes:
1. mem2reg
2. instnamer
3. break-crit-edges