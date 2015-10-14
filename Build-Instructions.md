To build you need Qt5, [Neovim](https://github.com/neovim/neovim/wiki/Installing-Neovim) and CMake. The following should work in most Unix systems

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