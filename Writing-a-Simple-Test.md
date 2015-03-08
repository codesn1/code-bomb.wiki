# Simple Example

Let's say we want to test this simple function, located in `SomeCode.c`:

    #include <stdio.h>

    int add(int a, int b)
    {
        return a+b;
    }

We can test it with a test located in `TestSomeCode.c`:

    #include <stdio.h>
    #include <CodeBomb.h>
    #include "SomeCode.c"

    TEST(add)
    {
        // test goes here...
    }

    int main(int argc, char *argv[])
    {
        INIT(argc, argv);

        RUN(add);

        return STATUS();
    }

The `TEST` macro creates a new test case for us. The name is used so that we can call the test case with `RUN`. `STATUS()` returns `0` if all the tests were successful and `1` otherwise. You'll notice that `TestSomeCode.c` directly includes `SomeCode.c` instead of linking to it. This is just a generally good practice for unit testing to ensure that the code you're testing is isolated from the rest of the codebase.

We can compile this with:

    gcc TestSomeCode.c -o TestSomeCode.bin \
        -I/usr/include/codebomb # path to the Code Bomb headers

And then call the test with:

    ./TestSomeCode.bin

Yay! You've run your first test! Don't get your hopes up, though. It's all downhill from here.

# Adding in an Assertion

Assertions are used to tell the test what the expected behavior of your code is. The expected behavior of our `add` function is we want it to add integers correctly. Let's make an assertion for that:

    ASSERT_EQ(5, add(2, 3));

This tells Code Bomb that if you add 2 and 3, you should get 5. `ASSERT_EQ` only passes the test if the left and right sides are equal. Our test case will then look like:

    #include <stdio.h>
    #include <CodeBomb.h>
    #include "SomeCode.c"

    TEST(add)
    {
        ASSERT_EQ(5, add(2, 3));
    }

    int main(int argc, char *argv[])
    {
        INIT(argc, argv);

        RUN(add);

        return STATUS();
    }

The output of this test will look like:

    = ./TestSomeCode.bin
    ====================
    = Test 'add' passed!
    = All tests passed!