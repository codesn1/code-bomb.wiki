# C++ Utilities

Code Bomb has a few utilities specifically for C++ applications.

## Exception-Catch Assertions

You can assert that a given expression will throw a certain exception using `ASSERT_CATCH`:

    ASSERT_CATCH(f(), SomeException);

This works just like any other exception.