# How Configuration Works

Configuring Code Bomb is done using two methods:
- Setting global variables in-program.
- Command-line options.

You need to put the in-program configuration in the main function before calling the first test:

    int main(int argc, char *argv[])
    {
        // read command-line options
        CB_INIT(argc, argv);

        // set in-program options
        cb_output_compiler_name = 1;

        // do other stuff
        ...

# Output Configuration

## Extra Output

### Compiler Name and/or Version

Print the name of the compiler used to build the test case with `cb_output_compiler_name = 1;` or `--cb-output-compiler-name`. Additionally, print the version of the compiler with `cb_output_compiler_version = 1;` or `--cb-output-compiler-version`. 

### OS Name and/or Version

Print the name of the OS currently being run with `cb_output_os_name = 1;` or `--cb-output-os-name`. Additionally, print the version of the OS with `cb_output_os_version = 1;` or `--cb-output-os-version`.

### Code Bomb Version

Print the version of Code Bomb being used with `cb_output_codebomb_version = 1;` or `--cb-output-codebomb-version`.

### 