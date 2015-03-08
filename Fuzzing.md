Fuzzing is generating many potential values and testing a given assertion for all of them. You need to start by creating a fuzzer function, which generates these values:

    int fuzzer(int n)
    {
        ...
    }

`n` is the number of times the fuzzer has been run already (starting from 0). Let's make a really simple fuzzer that simply returns the run count:

    int fuzzer(int n)
    {
        return n;
    }

Now we can use this to fuzz an assertion using the FUZZ macro `FUZZ(type, fuzzer, repetitions, assertion)`. `type` is the return type of our fuzzer function. `fuzzer` is the name of the fuzzer function. `repetitions` is the number of times to run the fuzzer. `assertion` is the assertion to be tested for all given fuzz values. You can represent the current fuzz value in the assertion using the `FUZZVAR` symbol. For example:

    FUZZ(int, fuzzer, 1000, ASSERT_LE(0, FUZZVAR));

This will check to see if `0 <= FUZZVAR` for all numbers from 0 to 1000. Obviously, this will be fine.

This is a very simple example of fuzzing, but it can be used for any cases in which you want to break some code with random values.