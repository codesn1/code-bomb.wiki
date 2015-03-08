# How Configuration Works

Configuring Code Bomb is done using two methods:
- Setting global variables in-program.
- Command-line options.

You need to put the in-program configuration in the main function before calling the first test:

    int main(int argc, char *argv[])
    {
        // read command-line options
        INIT(argc, argv);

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

### Options

Print the values of all the options with `cb_output_options = 1;` or `--cb-output-options`.

## Output Coloring

Output coloring is enabled by default, but you can disable it with `cb_output_no_color = 1;` or `--cb-output-no-color`.

# Test Behavior

### Fail on First Assertion

You can cause Code Bomb tests to fail after the first failed assertion with `cb_test_fail_on_first_assertion = 1;` or `--cb-test-fail-on-first-assertion`.

### Fail on First Test Case

You can cause Code Bomb tests to fail after the first failed test case with `cb_test_fail_on_first_test_case = 1;` or `--cb-test-fail-on-first-test-case`.
