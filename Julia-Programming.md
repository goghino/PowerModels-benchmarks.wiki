This page summarizes some useful tricks and good programming practice in Julia (in order to improve code readability or performance)

# Julia package manager
The package manager is entered by `]` in REPL mode, show commands by `?`, exit by backspace. The list of available packages is available at http://pkg.julialang.org/. Other useful commands:
* status
* add <package_name>
* up
* see more at https://en.wikibooks.org/wiki/Introducing_Julia/Modules_and_packages

Alternatively, use commands from REPL:
* `using Pkg`
* `Pkg.update()`
* `Pkg.installed()`
* `Pkg.rm("PackageName”)`

# Profiling and Debugging
* `@time myFunc(args)`, be sure to run multiple times, or use @benchmark
* `@benchmark myFunc(args)` (from package BenchmarkTools)
* `Profile.@profile myfunct()` (best after the function has been already ran once for JIT-compilation)
* `varinfio()`

# Noteworthy syntax constructs
* `a = 1_000_000`
* LaTex variable names: e.g. `\pi = 22/7`

# Distributed computing in Julia
The flow is controlled from the master process, initiates one-sided communication and issues the remote calls (different from MPI’s SPMD model)
* @everywhere macro
* futures: spawn(), spawnat(), remotecall(), or blocking remotecall_fetch()
* collect the result of the future: fetch()
* distributed for loop and reduction operation
* distributedArrays
* SharedArrays 

# Resources
* Julia manual: https://docs.julialang.org/en/v1/manual/getting-started/
* Julia book: https://benlauwens.github.io/ThinkJulia.jl/latest/book.html
* Julia tutorial - examples @ ~/Code/Julia https://syl1.gitbook.io/julia-language-a-concise-tutorial/language-core/getting-started
* Differences from Matlab: https://docs.julialang.org/en/v1/manual/noteworthy-differences/