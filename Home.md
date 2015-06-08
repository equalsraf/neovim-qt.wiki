## Build Instructions

To build you need Qt5, [Neovim](https://github.com/neovim/neovim/wiki/Installing-Neovim) and CMake.

| System | Dependencies |
|--------|------------------------------------------|
| Ubuntu | *sudo apt-get install qtbase5-dev cmake* |

This should work in most Unix systems

```
mkdir build
cd build
cmake ..
gmake
```

In Windows you need to call the proper build tool instead of make (e.g. mingw32-make, nmake or vcbuild) you can also use the following

```
mkdir build
cd build
cmake ..
cmake --build .
```


## Binary Builds

Binary builds for Windows are available for the [staging tag](https://github.com/equalsraf/neovim-qt/releases), these are built automatically by Appveyor.

## Continuous Integration

Semaphore CI builds for Linux and MinGW [![Build Status](https://semaphoreci.com/api/v1/projects/1ca75720-56a2-4573-883b-f90fd6241327/414035/badge.svg)](https://semaphoreci.com/equalsraf/neovim-qt)

Appveyor builds for Windows/MSVC [![Build status](https://ci.appveyor.com/api/projects/status/c252f54mfjcuud8x/branch/master?svg=true)](https://ci.appveyor.com/project/equalsraf/neovim-qt/branch/master)

Coveralls [![Coverage Status](https://coveralls.io/repos/equalsraf/neovim-qt/badge.svg?branch=tb-refactor)](https://coveralls.io/r/equalsraf/neovim-qt) generates coverage reports for the unit tests, for now these are only working for Linux (Semaphore).