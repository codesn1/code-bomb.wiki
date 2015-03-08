Code Bomb comes with assertions for booleans, integers, floats, and strings.

# Boolean Assertions

You can use `ASSERT_TRUE` and `ASSERT_FALSE` to check boolean values:

    ASSERT_TRUE(1);
    ASSERT_TRUE(5 == 5);
    ASSERT_FALSE(0);
    ASSERT_FALSE(5 != 5);

# Integer Assertions

You can use the `ASSERT_EQ`, `ASSERT_NE`, `ASSERT_LT`, `ASSERT_LE`, `ASSERT_GT`, and `ASSERT_GE` assertions to compare integer values:

    ASSERT_EQ(5, 5);
    ASSERT_NE(5, 4);
    ASSERT_LT(1, 2);
    ASSERT_LE(1, 1);
    ASSERT_GT(2, 1);
    ASSERT_GE(1, 1);

# Float Assertions

Float assertions are just like integer assertions, except they are prefixed with `F`:

    ASSERT_FEQ(5.0, 5.0);
    ASSERT_FNE(5.0, 4.0);
    ASSERT_FLT(1.0, 2.0);
    ASSERT_FLE(1.0, 1.0);
    ASSERT_FGT(2.0, 1.0);
    ASSERT_FGE(1.0, 1.0);

# String Assertions

You can use the `ASSERT_SEQ` and `ASSERT_SNE` assertions to check strings:

    ASSERT_SEQ("hi", "hi");
    ASSERT_SNE("hi", "hi\n");