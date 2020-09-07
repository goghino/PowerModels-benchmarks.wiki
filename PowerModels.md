# Preparation of the environment and PowerModels prerequisites

## Julia Installation:
* Julia - download binary v1.4.2 https://julialang.org/downloads/
* Juno - official Julia’s IDE
  1. Install Atom
  2. Install uber-juno package http://docs.junolab.org/latest/man/basic_usage/

**Installation at `icsmaster`**
1. Build from source https://github.com/JuliaLang/julia/tree/v1.4.2
2. Or get a precompiled binary (see above)
3. Create a module to set the environment

```bash
proc ModulesHelp {   } {
  global version modroot
    puts stderr "julia/1.4.2 - sets the Environment for julia 1.4.2 in my home directory"
}

module-whatis  "Sets the environment for using julia/1.4.2"

###############################################
###	        ENVIRONMENT VARIABLES:
###############################################

setenv           JULIA_BINDIR  /home/kardos/privateapps/julia/julia-1.4.2/bin

###############################################
###	        	  SET PATHS:
###############################################

prepend-path	 LIBRARY_PATH	        /home/kardos/privateapps/julia/julia-1.4.2/lib
prepend-path	 LD_LIBRARY_PATH	/home/kardos/privateapps/julia/julia-1.4.2/lib
prepend-path	 CPATH	                /home/kardos/privateapps/julia/julia-1.4.2/include/julia
prepend-path	 PATH	                /home/kardos/privateapps/julia/julia-1.4.2/bin
prepend-path     MANPATH                /home/kardos/privateapps/julia/julia-1.4.2/share/man
```

# Installation of PowerModels

The PowerModels can be installed using Julia's package manager, see instructions at https://lanl-ansi.github.io/PowerModels.jl/stable/#Installation

## Installation of custom-built IPOPT binary for JuMP 
### Building of IPOPT with executable file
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

### Installation of custom build IPOPT
The installation of such custom-built IPOPT can be used for JuMP (https://github.com/jump-dev/Ipopt.jl), see demo example at `/Users/Juraj/Documents/Code/Julia/customIpopt.jl`:
`JULIA_IPOPT_LIBRARY_PATH="/Users/Juraj/Documents/Code/Julia/ipopt-git/myinstall/lib" JULIA_IPOPT_EXECUTABLE_PATH="/Users/Juraj/Documents/Code/Julia/ipopt-git/myinstall/bin" julia /Users/Juraj/.julia/packages/Ipopt/ruIXY/deps/build.jl --verbose`

Make sure the environment variables are set before you run `using Ipopt.` Also check that `pathof(Ipopt)` matches the one we specified before, similarly that it is in `$HOME/.julia/packages/Ipopt/YJcu4/deps/deps.jl`. If not add debugging `println` to `$HOME/.julia/packages/Ipopt/YJcu4/src/Ipopt.jl`

If it still does not work, remove the `~/.julia` folder and redo the custom installation steps. See the issue at https://github.com/jump-dev/Ipopt.jl/issues/209.

## KNITRO installation

* Create a KNITRO account : https://www.artelys.com/
* Download the binaries of KNITRO for linux 64 move it to the home folder 
* Obtain a trial license (1 month full, 6 months limited)
  * run at a compute node `srun -p gpu --nodelist=icsnode11 ./get_machine_ID`
  * paste the output into the request form the machine_ID to get the license
  * copy the license file to the home folder of the cluster
* Follow the quick-start guide instruction: https://jump.dev/KNITRO.jl/latest/
  * export LD_LIBRARY_PATH="$HOME/knitro-12.2.2-Linux-64/lib:$LD_LIBRARY_PATH"
  * at the Julia prompt, run Pkg.add("KNITRO")
  * test that KNITRO.jl works by runnning Pkg.test("KNITRO")
* Use KNITRO by specifying `with_optimizer(KNITRO.Optimizer)`



# Further reading
* InfrastructureModels: https://github.com/lanl-ansi/InfrastructureModels.jl
* JuMP https://github.com/jump-dev/JuMP.jl or StructJuMP https://github.com/StructJuMP/StructJuMP.jl
* PowerModels https://lanl-ansi.github.io/PowerModels.jl/stable/
* Running OPF example https://lanl-ansi.github.io/PowerModels.jl/stable/quickguide/