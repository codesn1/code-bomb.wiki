Death tests succeed if a segfault occurs within the test body and fails otherwise. You can write them just like other test cases:

    DEATH_TEST(NullAccess)
    {
        int *i_exist_to_crash_things = NULL;
        *i_exist_to_crash_things = 1;
    }

And call them just like other test cases:

    RUN(NullAccess);