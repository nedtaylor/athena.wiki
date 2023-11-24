This page details how to install the ATHENA library, how to include it in compilation of a Fortran program, and how to import it in a Fortran program.

## Setup

Installation of this library uses the CMake command. Please ensure this command is available on your setup. This has been tested using 3.17.5, so it may not work with earlier versions.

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

Following these steps should have resulted in the ATHENA library now being available.

## How to include the library

Once the software has been installed, it can be pointed to during compilation of a Fortran program, which allows its associated procedures and variables to be used within said program. To include it during compilation, the following flags must be used.

```plaintext
  <COMPILER> <OBJECTS> -I${ATHENA_PATH}/include -L${ATHENA_PATH}/lib -o a.out
```

Here, `<COMPILER>` refers to the fortran compiler command in use, `<OBJECTS>` refers to the Fortran program files, `${ATHENA_PATH}` refers to the ATHENA library directory, and `a.out` is a placeholder name for the output name of the executable. If the Setup steps above were followed, then

```plaintext
${ATHENA_PATH} = ${HOME}/.loca/athena
```

As an example, for a Fortran program that contains only a `main.f90`,  with the intended executable name of `a.out`, using the `gfortran` compiler, the command line would be:

```plaintext
gfortran main.f90 -I${HOME}/.local/athena/include -L${HOME}/.local/athena/lib -o a.out
```

## How to use the library

Once we are confident with how to include the library during compilation, we need to test whether we can actually use the library within a Fortran program. To do so, we need to include a `use` statement at the beginning of our program (or module). The line to include is:

```plaintext
use athena
```

Here is a simple example program that imports es ATHENA, but does not actually utilise it in any way:

```plaintext
program main
  use athena
  implicit none
 
  write(*,*) "Hello world"

end program main
```

This example (saved as `main.f90`) should compile (using the aforementioned compilation line) and execute without any errors. If this is not the case, please ensure the prior steps have been followed correctly and, if this still occurs, raise an issue or contact [support](mailto:n.t.taylor@exeter.ac.uk?subject=ATHENA%20-%20compilation%20issue).

Having followed these steps, you should now be ready to follow the guide on how to utilise the ATHENA library within a Fortran program.