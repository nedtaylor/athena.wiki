An installation guide for the ATHENA library can be found in the README. For convenience, it is provided here also.

Installation of this library uses the CMake command. Please ensure this command is available on your setup. This has been tested using 3.17.5, so it may not work with earlier versions.

## Setup

Run the following commands in the directory containing _CMakeLists.txt_:

```plaintext
  mkdir build  
  cd build  
  cmake [-DCMAKE_BUILD_TYPE="optim;mp"] ..  
  make install  
```

This will build the library in the build/ directory. All library files will then be found in:

```plaintext
  ${HOME}/.local/athena
```

Inside this directory, the following files will be generated:

```plaintext
  include/athena.mod
  lib/libathena.a
```