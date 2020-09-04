# Introduction
This set of benchmarks investigates if initializing the exact model with the solution of the convex model helps to reduce the number of iterations (and thus overall time).

The PowerModels takes the initial point for the solution algorithm from the input case, so the new Julia script `warmstart.jl` saves the solution of the convex model and needs to insert it into the benchmark case file before solving the exact model: 



` convex_result = run_opf(data, DCPPowerModel, with_optimizer(KNITRO.Optimizer))`

 `PowerModels.update_data!(data, convex_result["solution"])`

 `result = run_opf(data, type_formulation, with_optimizer(KNITRO.Optimizer))`

### Implementation:

**Description of the source files:**

The script that solves the convex model and uses the solution to initialize the exact model is implemented in file `warmstart.jl`. The script takes the following arguments, where their meaning is explained below:

`warmstart.jl <path> <solver> <formulation>`

* _path_: path to the specific benchmark case, e.g. `cases/matpower/case3.m`
* _solver_: optimizer used to solve the benchmark, possible values `ipopt` or `knitro`
* _formulation_: OPF formulation, see [formulation details](https://lanl-ansi.github.io/PowerModels.jl/stable/formulation-details/#SDP-Relaxation) for more info.


The python wrapper to run the benchmark for all cases is executed as follows:

`python run_bench_warmStart.py  <path> <solver> <formulation>` 
* _path_: path to the specific benchmark case, e.g. `cases/matpower/case3.m`
* _solver_: optimizer used to solve the benchmark, possible values `ipopt` or `knitro`
* _formulation_: OPF formulation, see [formulation details](https://lanl-ansi.github.io/PowerModels.jl/stable/formulation-details/#SDP-Relaxation) for more info.


***

**Processing the output logs and producing the comprehensive results:**

**TODO: comment on arguments of the script and where is the output, what is the format of the output, also use more meaningful name**

`python wrapperIPOT.py <path> `

* _path_: path to the specific output folder of the benchmark case, e.g. `logs2_matpower_ipopt_ACP/`

***

**Create the table that compares iteration and solution time of the warmstarted exact algorithm (initialized with the solution of the convex model)  with the iteration and solution time  of exact algorithm executed without being initialized**

**TODO: comment on arguments of the script and where is the output, what is the format of the output, also use more meaningful name**

`python mergeInfoObj.py <case> <solver> <start-type>`

* _case_ : type of the benchmark case, possible values `matpower` or `pglib-opf`
* _solver_: optimizer used to solve the benchmark, possible values `ipopt` or `knitro`
* _start-type_ : type of start normal run and the run with the warmstart possible values `exact` or ``

# Results

First, we use the trivial case for simplicity, e.g. the 3 bus case. 

**TODO: Here is a good place to show how to run the scripts introduced above, e.g. which scripts need to be executed and what are the arguments**

***

### IPOPT output (progress of the iterations for both normal run and the run with the warmstart) 
** _Flatstart_**
iter    |  objective    | inf_pr |  inf_du |lg(mu)   |  norm(d)    |  lg(rg)| alpha_du |alpha_pr | ls
|:---:  |:---:          |:---:   |  :---:  |  :---:  |:---:      |:---:  |:---:  |   :---:  | :---:  | 
   0 | 6.3949934e+00 |1.20e+00  |2.46e+01  | -1.0  |    0.00e+00 |   - |  0.00e+00  |0.00e+00   |  0
   1 | 1.9678875e+03 | 5.36e-01 | 1.04e+02 | -1.0  |  1.80e+00   |  -  | 5.78e-03   |5.54e-01h  | 1
   2 | 3.9189542e+03 | 2.21e-01 |4.33e+01  | -1.0  |  8.67e-01   |  -  | 7.86e-01   |5.87e-01h  | 1
   3 | 4.0838932e+03 | 1.99e-01 |3.91e+01  | -1.0  |  3.28e-01   |  -  | 9.90e-01   |1.01e-01h  | 1
   4 | 4.6246921e+03 | 1.30e-01 |3.00e+01  | -1.0  |  3.88e-01   |  -  | 3.99e-01   |3.44e-01h  | 1
   5 | 5.3156503e+03 | 5.15e-02 |6.92e+01  | -1.0  |  3.39e-01   |  -  | 1.00e+00   | 6.05e-01h | 1
   6 | 5.3292409e+03 | 5.01e-02 | 3.46e+02 | -1.0  |  1.37e-01   |  -  | 6.54e-01   |2.77e-02h  | 1
   7 | 5.5205184e+03 | 3.21e-02 |1.94e+02  | -1.0  |  1.96e-01   |  -  | 2.39e-01   |3.60e-01h  | 1
   8 | 5.8348400e+03 | 5.52e-03 | 5.79e+01 | -1.0  |  1.41e-01   |  -  | 4.69e-01   | 8.28e-01h | 1
   9 | 5.9095426e+03 | 6.11e-05 |1.03e+00  | -1.0   |  2.72e-02   |  - | 1.00e+00   |1.00e+00h  | 1

iter    |  objective    | inf_pr |  inf_du |lg(mu)   |  norm(d)    |  lg(rg)| alpha_du |alpha_pr | ls
|:---:  |:---:          |:---:   |  :---:  |  :---:  |:---:      |:---:  |:---:  |   :---:  | :---:  | 
  10 | 5.9074933e+03| 1.06e-06| 9.33e-03|  -1.7| 1.93e-03|    - | 1.00e+00 |1.00e+00f | 1
  11 | 5.9068856e+03| 1.67e-07| 3.76e-04 | -3.8| 7.76e-04|    - | 1.00e+00 |1.00e+00f | 1
  12 | 5.9068795e+03| 3.04e-11| 5.44e-08 | -5.7| 1.12e-05 |   - | 1.00e+00 |1.00e+00h | 1
  13 | 5.9068794e+03| 1.07e-15| 2.99e-12 | -8.6| 6.80e-08 |   - | 1.00e+00| 1.00e+00h | 1

Number of Iterations....: 13

**_Warmstart_ output**


iter    |  objective    | inf_pr |  inf_du |lg(mu)   |  norm(d)    |  lg(rg)| alpha_du |alpha_pr | ls
|:---:  |:---:          |:---:   |  :---:  |  :---:  |:---:      |:---:  |:---:  |   :---:  | :---:  | 
   0  | 6.3949934e+00  |1.20e+00 |2.58e+01   |-1.0  |0.00e+00    | -  | 0.00e+00 | 0.00e+00   | 0
   1  | 3.7316806e+03  |2.45e-01  |1.40e+02  | -1.0 | 1.80e+00   |  -  | 5.79e-03  |7.96e-01h |  1
   2  | 4.1037615e+03  |1.93e-01 | 1.11e+02  | -1.0  |4.18e-01   |  -  | 9.69e-01  |2.13e-01h  | 1
   3  | 4.2609589e+03  |1.72e-01 | 2.09e+02  | -1.0 | 2.84e-01  |   -  | 1.00e+00 | 1.08e-01h  | 1
   4  | 5.3917782e+03 | 4.06e-02 |1.19e+02   |-1.0  |4.03e-01   |  -  | 1.00e+00  |7.64e-01h  | 1
   5 |  5.7835283e+03 | 5.55e-17 | 1.00e-06  | -1.0 | 9.50e-02  |   - |  1.00e+00 | 1.00e+00h  | 1
   6  | 5.7820816e+03 | 2.22e-16 | 2.83e-08  | -2.5 | 1.37e-03  |   - |  1.00e+00 | 1.00e+00f  | 1
   7  | 5.7820343e+03 | 4.16e-17 | 1.50e-09  | -3.8 | 4.48e-05  |   - |  1.00e+00 | 1.00e+00f  | 1
   8  | 5.7820321e+03 | 1.11e-16 | 1.84e-11  | -5.7 | 2.12e-06  |   - |  1.00e+00 | 1.00e+00f  | 1
   9  | 5.7820320e+03 | 2.22e-16 | 8.78e-14  | -8.6 | 2.62e-08   |  - |  1.00e+00 | 1.00e+00f  | 1

Number of Iterations....: 9


### Benchmarks with matpower cases and ipopt optimizer

| case            | time_WARMSTART [s] | time_FLATSTART [s] | 
|-----------------|--------------------|--------------------| 
| case7_tplgy     | 1.1220619678497314 | 4.2637150287628165 | 
| case9           | 3.1414279937744136 | 4.236613035202026  | 
| case3_oltc_pst  | 1.1175780296325684 | 4.229224920272826  | 
| case5_db        | 1.1008141040802002 | 4.315043926239014  | 
| case5_dc        | 1.111943006515503  | 4.251439094543457  | 
| case5_ext       | 3.2408218383789062 | 4.654412984848023  | 
| case14          | 3.2782268524169917 | 4.2403650283813485 | 
| case5_sw_nb     |                    |                    | 
| frankenstein_00 | 3.2194509506225586 | 4.240001916885377  | 
| case5_asym      | 3.19336199760437   | 4.260793924331665  | 
| case5_pwlc      | 1.0699670314788818 | 4.304050922393799  | 
| case5_gap       | 3.2736129760742188 | 4.2408931255340585 | 
| case5_npg       | 3.2374761104583736 | 4.475260019302368  | 
| case5_tnep      | 1.1062350273132324 | 4.3689610958099365 | 
| case5_uc        | 3.17434310913086   | 4.403998136520387  | 
| case30          | 3.279762983322144  | 4.348726034164429  | 
| case24          | 3.2478020191192627 | 4.371157884597778  | 
| case5_clm       | 3.0954840183258057 | 4.202984094619752  | 
| case2           |                    |                    | 
| case3           | 1.1067039966583252 | 4.233736038208009  | 
| case5_uc_strg   |                    |                    | 
| case5_strg      |                    |                    | 
| case3_tnep      | 3.1866228580474854 | 4.264682054519653  | 
| case5           | 3.2234139442443848 | 4.205185890197754  | 
| case5_sw        |                    |                    | 
| case6           | 3.1681571006774902 | 4.336822032928467  | 

| case            | iterations_WARMSTART | iterations_FLATSTART | 
|-----------------|----------------------|----------------------| 
| case7_tplgy     | 0.0                  | 11.0                 | 
| case9           | 14.0                 | 14.0                 | 
| case3_oltc_pst  | 0.0                  | 15.0                 | 
| case5_db        | 0.0                  | 20.0                 | 
| case5_dc        | 0.0                  | 26.0                 | 
| case5_ext       | 23.0                 | 23.0                 | 
| case14          | 11.0                 | 11.0                 | 
| case5_sw_nb     |                      |                      | 
| frankenstein_00 | 12.0                 | 12.0                 | 
| case5_asym      | 21.0                 | 21.0                 | 
| case5_pwlc      | 0.0                  | 24.0                 | 
| case5_gap       | 27.0                 | 27.0                 | 
| case5_npg       | 27.0                 | 27.0                 | 
| case5_tnep      | 0.0                  | 59.0                 | 
| case5_uc        | 22.0                 | 22.0                 | 
| case30          | 18.0                 | 18.0                 | 
| case24          | 31.0                 | 31.0                 | 
| case5_clm       | 17.0                 | 17.0                 | 
| case2           |                      |                      | 
| case3           | 0.0                  | 13.0                 | 
| case5_uc_strg   |                      |                      | 
| case5_strg      |                      |                      | 
| case3_tnep      | 21.0                 | 21.0                 | 
| case5           | 23.0                 | 23.0                 | 
| case5_sw        |                      |                      | 
| case6           | 14.0                 | 14.0                 | 


### Benchmarks with pglib-opf cases and ipopt optimizer
**TODO: this table is missing time_EXACT_only results and side by side comparison** 
| case                       | time_WARMSTART [s] | time_FLATSTART [s] | 
|----------------------------|--------------------|--------------------| 
| pglib_opf_case500_tamu     | 5.683692932128906  | 6.711249828338622  | 
| pglib_opf_case3375wp_k     | 26.992433071136475 | 28.6614191532135   | 
| pglib_opf_case6515_rte     | 124.48899602890016 | 123.15439105033876 | 
| pglib_opf_case118_ieee     | 3.6355102062225337 | 4.728399991989137  | 
| pglib_opf_case30_as        | 3.2788009643554688 | 4.302472114562988  | 
| pglib_opf_case1888_rte     | 21.70467686653137  | 22.969132900238037 | 
| pglib_opf_case4661_sdet    | 43.80156898498535  | 46.513720989227295 | 
| pglib_opf_case10000_tamu   | 226.7578129768372  | 233.54279088974    | 
| pglib_opf_case2868_rte     | 36.02887511253357  | 36.88900399208069  | 
| pglib_opf_case3012wp_k     | 23.050026178359985 | 24.81505298614502  | 
| pglib_opf_case162_ieee_dtc | 3.794309139251709  | 4.875218152999878  | 
| pglib_opf_case1951_rte     | 41.016271114349365 | 43.242559909820564 | 
| pglib_opf_case73_ieee_rts  | 3.47873592376709   | 4.538516044616699  | 
| pglib_opf_case5_pjm        | 3.215090036392212  | 4.220927000045776  | 
| pglib_opf_case240_pserc    | 11.136423110961914 | 12.255239009857178 | 
| pglib_opf_case89_pegase    | 3.746757984161377  | 4.726109027862549  | 
| pglib_opf_case2316_sdet    | 17.526345014572144 | 18.61202883720398  | 
| pglib_opf_case2737sop_k    | 14.010956048965454 | 14.906554937362671 | 
| pglib_opf_case200_tamu     | 3.65767502784729   | 4.625885009765625  | 
| pglib_opf_case588_sdet     | 5.285154104232788  | 6.373172998428345  | 
| pglib_opf_case2848_rte     | 38.134333848953254 | 40.30531811714173  | 
| pglib_opf_case2869_pegase  | 32.33432006835937  | 34.17336106300354  | 
| pglib_opf_case2000_tamu    | 26.10515594482422  | 27.64988112449646  | 
| pglib_opf_case9241_pegase  | 123.73095488548279 | 123.17909789085388 | 
| pglib_opf_case1354_pegase  | 12.326133012771606 | 13.768916845321655 | 
| pglib_opf_case30_ieee      | 3.2569370269775386 | 4.26868200302124   | 
| pglib_opf_case300_ieee     | 4.379462957382201  | 5.366795063018799  | 
| pglib_opf_case3_lmbd       | 3.1196749210357666 | 4.259135961532594  | 
| pglib_opf_case39_epri      | 3.3348631858825684 | 4.4225897789001465 | 
| pglib_opf_case179_goc      | 4.07748293876648   | 5.968013048171997  | 
| pglib_opf_case2383wp_k     | 19.47902202606201  | 20.192039012908932 | 
| pglib_opf_case3120sp_k     | 23.05364799499512  | 24.327259063720703 | 
| pglib_opf_case2853_sdet    | 23.113529205322266 | 24.45933198928833  | 
| pglib_opf_case6470_rte     | 84.9037401676178   | 84.04880404472352  | 
| pglib_opf_case30_fsr       | 3.2325959205627437 | 4.341356039047241  | 
| pglib_opf_case2746wop_k    | 14.957167863845825 | 16.115280151367188 | 
| pglib_opf_case24_ieee_rts  | 3.2714850902557373 | 4.253852844238281  | 
| pglib_opf_case2746wp_k     | 16.20692801475525  | 17.374081134796146 | 
| pglib_opf_case13659_pegase | 150.98937392234802 | 151.85125017166138 | 
| pglib_opf_case14_ieee      | 3.248744010925293  | 4.264389991760254  | 
| pglib_opf_case2736sp_k     | 15.882081985473633 | 17.14039921760559  | 
| pglib_opf_case6495_rte     | 164.70490598678592 | 164.19011998176575 | 
| pglib_opf_case6468_rte     | 142.20568084716797 | 142.40923786163333 | 
| pglib_opf_case57_ieee      | 3.33411192893982   | 4.325567960739137  | 


| case                       | iterations_WARMSTART | iterations_FLATSTART | 
|----------------------------|----------------------|----------------------| 
| pglib_opf_case500_tamu     | 45                   | 45                   | 
| pglib_opf_case3375wp_k     | 63                   | 63                   | 
| pglib_opf_case6515_rte     | 134                  | 134                  | 
| pglib_opf_case118_ieee     | 29                   | 29                   | 
| pglib_opf_case30_as        | 11                   | 11                   | 
| pglib_opf_case1888_rte     | 78                   | 78                   | 
| pglib_opf_case4661_sdet    | 56                   | 56                   | 
| pglib_opf_case10000_tamu   | 157                  | 157                  | 
| pglib_opf_case2868_rte     | 86                   | 86                   | 
| pglib_opf_case3012wp_k     | 62                   | 62                   | 
| pglib_opf_case162_ieee_dtc | 27                   | 27                   | 
| pglib_opf_case1951_rte     | 140                  | 140                  | 
| pglib_opf_case73_ieee_rts  | 24                   | 24                   | 
| pglib_opf_case5_pjm        | 21                   | 21                   | 
| pglib_opf_case240_pserc    | 168                  | 168                  | 
| pglib_opf_case89_pegase    | 31                   | 31                   | 
| pglib_opf_case2316_sdet    | 48                   | 48                   | 
| pglib_opf_case2737sop_k    | 34                   | 34                   | 
| pglib_opf_case200_tamu     | 20                   | 20                   | 
| pglib_opf_case588_sdet     | 35                   | 35                   | 
| pglib_opf_case2848_rte     | 92                   | 92                   | 
| pglib_opf_case2869_pegase  | 59                   | 59                   | 
| pglib_opf_case2000_tamu    | 58                   | 58                   | 
| pglib_opf_case9241_pegase  | 73                   | 73                   | 
| pglib_opf_case1354_pegase  | 49                   | 49                   | 
| pglib_opf_case30_ieee      | 18                   | 18                   | 
| pglib_opf_case300_ieee     | 33                   | 33                   | 
| pglib_opf_case3_lmbd       | 14                   | 14                   | 
| pglib_opf_case39_epri      | 26                   | 26                   | 
| pglib_opf_case179_goc      | 45                   | 45                   | 
| pglib_opf_case2383wp_k     | 60                   | 60                   | 
| pglib_opf_case3120sp_k     | 58                   | 58                   | 
| pglib_opf_case2853_sdet    | 56                   | 56                   | 
| pglib_opf_case6470_rte     | 91                   | 91                   | 
| pglib_opf_case30_fsr       | 13                   | 13                   | 
| pglib_opf_case2746wop_k    | 36                   | 36                   | 
| pglib_opf_case24_ieee_rts  | 19                   | 19                   | 
| pglib_opf_case2746wp_k     | 41                   | 41                   | 
| pglib_opf_case13659_pegase | 66                   | 66                   | 
| pglib_opf_case14_ieee      | 15                   | 15                   | 
| pglib_opf_case2736sp_k     | 41                   | 41                   | 
| pglib_opf_case6495_rte     | 180                  | 180                  | 
| pglib_opf_case6468_rte     | 144                  | 144                  | 
| pglib_opf_case57_ieee      | 15                   | 15                   | 
