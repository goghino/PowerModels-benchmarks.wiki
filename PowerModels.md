# General description of the package

# Installation and dependencies

## Julia Installation:
* Julia - download binary v1.4.2 https://julialang.org/downloads/
* Juno (official Julia’s IDE)
  1. Install Atom
  2. Install uber-juno package http://docs.junolab.org/latest/man/basic_usage/

### Installation at `icsmaster`
1. Build from source https://github.com/JuliaLang/julia/tree/v1.4.2
2. Or get a precompiled binary (see above)
3. Create a module to set the environment

## Installation of custom-built IPOPT binary for JuMP 
Note that in order to obtain the Ipopt AMPL solver executable we need to first obtain ASL (AMPL Solver Library) i.e., ThirdParty-ASL, and then use configure with --with-asl flags). The ASL source code is available at COIN-OR's ThirdParty-ASL project, which can be used to build a library that is recognized by Ipopt's build system. 
  * https://github.com/coin-or-tools/ThirdParty-ASL
  * ./get.ASL
  * ./configure --prefix=/Users/Juraj/Documents/Code/Julia/ThirdParty-ASL/myprefix
  * make && make install

The Ipopt code is located at `/Users/Juraj/Documents/Code/Julia/ipopt-git`. Using the following configure script:
<pre><code>
#intel MKL 32 bit sequential version
MKL_OPTIONS="-m64 -I${MKLROOT}/include"
MKL_LIBS="-L${MKLROOT}/lib/intel64 -Wl,--no-as-needed -lmkl_intel_lp64 -lmkl_sequential -lmkl_core -lpthread -lm -ldl"

# Dynamic pardiso library
ADD_CFLAGS="-fPIC -fno-common -fexceptions"       \
ADD_CXXFLAGS="-fPIC -fno-common -fexceptions"     \
ADD_FFLAGS="-fPIC -fexceptions -fbackslash"       \
../configure F77=gfortran CC=gcc  CXX=g++         \
 --enable-shared --with-pic --disable-static      \
 --prefix="/Users/Juraj/Documents/Code/Julia/ipopt-git/myinstall"   \
 --disable-java \
 --with-asl="yes" \
 --with-asl-lflags="-L/Users/Juraj/Documents/Code/Julia/ThirdParty-ASL/myprefix/lib -lcoinasl" \
 --with-asl-cflags="-I/Users/Juraj/Documents/Code/Julia/ThirdParty-ASL/myprefix/include/coin-or/asl" \
 --with-pardiso="-L/usr/local/Cellar/gcc/9.3.0_1/lib/gcc/9 /Users/Juraj/Libraries/pardiso/libpardiso700-MACOS-X86-64.dylib -lgfortran -lgomp -lquadmath"
</code></pre>

The installation of such custom-built IPOPT can be used for JuMP (https://github.com/jump-dev/Ipopt.jl), see demo example at `/Users/Juraj/Documents/Code/Julia/customIpopt.jl`:
`JULIA_IPOPT_LIBRARY_PATH="/Users/Juraj/Documents/Code/Julia/ipopt-git/myinstall/lib" JULIA_IPOPT_EXECUTABLE_PATH="/Users/Juraj/Documents/Code/Julia/ipopt-git/myinstall/bin" julia /Users/Juraj/.julia/packages/Ipopt/ruIXY/deps/build.jl --verbose`

Make sure the environment variables are set before you run `using Ipopt.` Also check that `pathof(Ipopt)` matches the one we specified before, similarly that it is in `$HOME/.julia/packages/Ipopt/YJcu4/deps/deps.jl`. If not add debugging `println` to `$HOME/.julia/packages/Ipopt/YJcu4/src/Ipopt.jl`

If it still does not work, remove the `~/.julia` folder and redo the custom installation steps. See the issue at https://github.com/jump-dev/Ipopt.jl/issues/209.



## PowerModels Installation:

### PowerModels Dependencies:
* InfrastructureModels: https://github.com/lanl-ansi/InfrastructureModels.jl
* JuMP https://github.com/jump-dev/JuMP.jl or StructJuMP https://github.com/StructJuMP/StructJuMP.jl

### PowerModels
* install PowerModels https://lanl-ansi.github.io/PowerModels.jl/stable/
* run opf or some demo https://lanl-ansi.github.io/PowerModels.jl/stable/quickguide/

# An example how to run a demo program

# Changing user parameters (OPF formulation, OPF solver, ...)