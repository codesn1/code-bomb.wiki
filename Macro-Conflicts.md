Code Bomb macros are usually prefixed with `CB_`, except for the most commonly used ones:
- `INIT(argc, argv)`
- `TEST(name)`
- `RUN(name)`
- `STATUS()`

You can define the macro `CB_USE_LONG_MACROS` before including `<CodeBomb.h>` to use the long forms of these macros:
- `CB_INIT(argc, argv)`
- `CB_TEST(name)`
- `CB_RUN(name)`
- `CB_STATUS()`

For example:

    #include <stdio.h>
    
    #define CB_USE_LONG_MACROS // use long form macros
    #include <CodeBomb.h>

    ...