# General description of the package

# Installation and dependencies

## Julia Inatallation:
* Julia - downloaded binary v1.4.0 https://julialang.org/downloads/
* Juno (official Julia’s IDE)
  1. Install Atom
  2. Install uber-juno package http://docs.junolab.org/latest/man/basic_usage/

## PowerModels Dependencies:
* InfrastructureModels: https://github.com/lanl-ansi/InfrastructureModels.jl
* JuMP https://github.com/jump-dev/JuMP.jl or StructJuMP https://github.com/StructJuMP/StructJuMP.jl

### Installation of custom-built IPOPT binary for JuMP https://github.com/jump-dev/Ipopt.jl
The Ipopt code is located at `/Users/Juraj/Documents/Code/Julia/ipopt-git`. Using the following configure script.

<pre><code>
#intel MKL 32 bit sequential version
MKL_OPTIONS="-m64 -I${MKLROOT}/include"
MKL_LIBS="-L${MKLROOT}/lib/intel64 -Wl,--no-as-needed -lmkl_intel_lp64 -lmkl_sequential -lmkl_core -lpthread -lm -ldl"

# Dynamic pardiso library
ADD_CFLAGS="-fPIC -fno-common -fexceptions"       \
ADD_CXXFLAGS="-fPIC -fno-common -fexceptions"     \
ADD_FFLAGS="-fPIC -fexceptions -fbackslash"       \
../configure F77=gfortran CC=gcc  CXX=g++         \
 --disable-shared --with-pic --enable-static      \
 --prefix="/Users/Juraj/Documents/Code/Julia/ipopt-git/myinstall"   \
 --exec-prefix="/Users/Juraj/Documents/Code/Julia/ipopt-git/mybin" \
 --disable-java \
 --with-pardiso="-L/usr/local/Cellar/gcc/9.3.0_1/lib/gcc/9 /Users/Juraj/Libraries/pardiso/libpardiso700-MACOS-X86-64.dylib -lgfortran -lgomp -lquadmath"
</code></pre>

The installation of such custom-built IPOPT can be used for JuMP, see demo example at `/Users/Juraj/Documents/Code/Julia/customIpopt.jl`.
* `$JULIA_IPOPT_LIBRARY_PATH="/Users/Juraj/Documents/Code/Julia/ipopt-git/myinstall/lib" JULIA_IPOPT_EXECUTABLE_PATH="/Users/Juraj/Documents/Code/Julia/ipopt-git/myinstall/lib" julia /Users/Juraj/.julia/packages/Ipopt/ruIXY/deps/build.jl --verbose`
  * [ Info: Found a valid dl path libipopt.3.dylib while looking for libipopt
[ Info: /Users/Juraj/Documents/Code/Julia/ipopt-git/myinstall/lib/libipopt.3.dylib matches our search criteria of libipopt
[ Info: /Users/Juraj/Documents/Code/Julia/ipopt-git/myinstall/lib/ipopt does not exist, reporting unsatisfied
ERROR: LoadError: Could not install custom libraries from /Users/Juraj/Documents/Code/Julia/ipopt-git/myinstall/lib and /Users/Juraj/Documents/Code/Julia/ipopt-git/myinstall/lib.
  * see https://github.com/jump-dev/Ipopt.jl/issues/195

* ?????????????  ASL (AMPL Solver Library). The source code is available at http://www.netlib.org, and COIN-OR's ThirdParty-ASL project can be used to build a library that is recognized by Ipopt's build system. NOTE: This is only required if you want to use Ipopt from AMPL and want to compile the Ipopt AMPL solver executable.
  * ./get.ASL
  * ./configure --prefix=/Users/Juraj/Documents/Code/Julia/ThirdParty-ASL/myprefix
  * make && make install

## PowerModels:
* install PowerModels https://lanl-ansi.github.io/PowerModels.jl/stable/
* run opf or some demo https://lanl-ansi.github.io/PowerModels.jl/stable/quickguide/

# An example how to run a demo program

# Changing user parameters (OPF formulation, OPF solver, ...)