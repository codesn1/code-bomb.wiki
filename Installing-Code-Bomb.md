# Installing System-Wide

**Step 1:** Download the source code from the repo:

`git clone https://github.com/codesn1/code-bomb.git`

**Step 2:** Install the headers:

`sudo make install`

If you want to install to a different location (the default is /usr/include/codebomb), use the PREFIX variable:

`sudo make install PREFIX=/opt/local`

# Including it in a Project

If you want to package Code Bomb with your project for ease of access, just put the header files somewhere. For example, you could have a project like this:

    .
    ├── Makefile
    ├── src
    │   └── MyCode.c
    └── testing
        └── TheOnlyUnitTest.c

Just add the Code Bomb headers like this (for example):

    .
    ├── Makefile
    ├── src
    │   └── MyCode.c
    └── testing
        ├── codebomb/ # all the headers go in here.
        └── TheOnlyUnitTest.c

Then you can include them in `TheOnlyUnitTest.c` with `#include "codebomb/CodeBomb.h"`.