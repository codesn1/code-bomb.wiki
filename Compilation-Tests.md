# Compilation Tests

Compilation tests ensure that a certain piece of code compiles. For example,

    COMPILATION_TEST_C(Example, "clang --std=c99", "#include <stdio.h>\nint main(){sizeof(long double);}\n");

This piece of code ensures that `clang`, with the flags `--std=c99`, has support for `long double` types. There are two macros for compilation tests: `COMPILATION_TEST_C` and `COMPILATION_TEST_CXX`. The first is for C, the second is for C++.

Both macros have the same parameters. The first is the name of the test. The second is the command to compile the code. This command is appended with `-c <NAME OF SOURCE CODE> -o <NAME OF OBJECT FILE>` to complete the compilation. It's best to use `COMPILATION_TEST_C` only for C code and `COMPILATION_TEST_CXX` only for C++ code. The last parameter is a string containing some code to be compiled.

You can run a compilation test just like any other test:

    RUN(Example);