# Introduction

This set of benchmarks investigates the optimality gap between the convexified and exact model as 

**gap = (f_exact - f_convex)/f_exact**

where `f_` is the objective function value of the exact or convex formulation:

* f_exact --> ACP formulation
* f_convex --> DCP formulation

### Implementation:

**Description of the source files:**

The script that solves the convex model is implemented in file `run_powermodel.jl`. The script takes the following arguments, where their meaning is explained below:

`run_powermodel.jl <path> <solver> <formulation>`

* _path_: path to the specific benchmark case, e.g. `cases/matpower/case3.m`
* _solver_: optimizer used to solve the benchmark, possible values `ipopt` or `knitro`
* _formulation_: OPF formulation, see [formulation details](https://lanl-ansi.github.io/PowerModels.jl/stable/formulation-details/#SDP-Relaxation) for more info.

The python wrapper to run the benchmark for all cases is executed as follows:

`run_bench.py  <path> <solver> <formulation>` 
* _path_: path to the specific benchmark case set, e.g. `cases/matpower/`
* _solver_: optimizer used to solve the benchmark, possible values `ipopt` or `knitro`
* _formulation_: OPF formulation, see [formulation details](https://lanl-ansi.github.io/PowerModels.jl/stable/formulation-details/#SDP-Relaxation) for more info.

***

Processing the output logs and producing the comprehensive results related to the objective value:

`wrapperObjective_IPOT.py <path> `

* _path_: path to the specific output folder of the benchmark case, e.g. `logs_pglib-opf_ipopt_ACP/`

***

The script that create the table that compares the solution time and iterations between Convex model and Exact models is implemented in file `mergeInfoObj.py`. The script takes the following arguments, where their meaning is explained below:

`mergeInfoObj.py <case> <solver> <start-type>`

* _case_ : type of the benchmark case, possible values `matpower` or `pglib-opf`
* _solver_: optimizer used to solve the benchmark, possible values `ipopt` or `knitro`
* _start-type_ : normal start or the run with the warmstart, possible values `exact` or ``

***

The script that evaluate the objective function value gap of the convex modedel with the exact models is implemented in file `evalObj_Gap.py`. The script takes the following arguments, where their meaning is explained below:

`evalObj_Gap.py <case>`
* _case_ : type of the benchmark case, possible values `matpower` or `pglib-opf`


## Results

To run the benchmarks firstly use the python `run_bench.py` script to run the benchmark case set:

ex.  python run_bench.py cases/matpower/ ipopt ACP

Then to wrap the information related to the objective value into a csv file use the wrapperObjective_IPOT.py. The csv file will be placed into the `csv_results/objectives/` folder:

ex. python wrapperObjective_IPOT.py logs_pglib-opf_ipopt_ACP

Evaluate the objective function value gap of the convex modedel with the exact models using the python evalObj_Gap.py script. The csv file with the results will be placed into the `csv_results/objectives/GAPs/` folder:

ex. python evalObj_Gap.py pglib-opf

Procedure:

1) logs folder --> wrapperObjective_IPOT.py ->  
2) csv_results/objectives *.csv  --> evalObj_Gap.py --> csv_results/objectives/GAPs/ *.csv with Gap results

***

To create the table that compare iteration and solution time of convex modedel with the exact models use the python `mergeInfoObj.py`. The csv file with the results will be placed into the `csv_formulations/objectives/` folder:

Procedure:

1) logs folder --> wrapperIPOT.py --> 
2) csv_results/ .csv --> mergeInfoObj.py --> csv_formulations/objectives/ .csv iteration and time results



### Benchmarks with IPOPT optimizer

| case                       | objective_val_CONVEX | objective_val_EXACT | GAP %               | 
|----------------------------|----------------------|---------------------|---------------------| 
| pglib_opf_case500_tamu     | 70784.44315242801    | 72578.29627409183   | 2.4716109550013936  | 
| pglib_opf_case3375wp_k     | 7317011.709742535    | 7438169.412912087   | 1.6288645289421786  | 
| pglib_opf_case6515_rte     | 2559328.968569038    | 2825499.6411900725  | 9.420304598195811   | 
| pglib_opf_case118_ieee     | 93100.72959703779    | 97213.60693895932   | 4.230763029401857   | 
| pglib_opf_case30_as        | 767.602099459817     | 803.1273103852988   | 4.423359841721551   | 
| pglib_opf_case1888_rte     | 1352871.7386805306   | 1402530.8246576057  | 3.5406769750816873  | 
| pglib_opf_case4661_sdet    | 2216303.4158070455   | 2251344.0653348463  | 1.5564324470586453  | 
| pglib_opf_case10000_tamu   | 2436631.2214902663   | 2485898.7453267328  | 1.9818797498926704  | 
| pglib_opf_case2868_rte     | 1966683.7128984304   | 2009605.3046873952  | 2.1358219790150033  | 
| pglib_opf_case3012wp_k     | 2509001.4182562847   | 2600842.7211516183  | 3.53121325439731    | 
| pglib_opf_case162_ieee_dtc | 101462.24878138801   | 108075.64369843062  | 6.119227876630856   | 
| pglib_opf_case1951_rte     | 2031627.896539459    | 2085581.836066966   | 2.586996999803873   | 
| pglib_opf_case73_ieee_rts  | 183003.71651112652   | 189764.07716737347  | 3.56250811911269    | 
| pglib_opf_case5_pjm        | 17479.89676981383    | 17551.890838594758  | 0.4101784214759423  | 
| pglib_opf_case240_pserc    | 3271437.3825530107   | 3329670.0559725636  | 1.7489022167556378  | 
| pglib_opf_case89_pegase    | 105044.27339295222   | 107285.67306998387  | 2.0891882512304787  | 
| pglib_opf_case2316_sdet    | 1750128.8404658625   | 1775325.5489904704  | 1.419272568850023   | 
| pglib_opf_case2737sop_k    | 764008.5890241255    | 777727.6837668838   | 1.763997222821051   | 
| pglib_opf_case200_tamu     | 27479.642890833617   | 27557.570465648263  | 0.2827810053567193  | 
| pglib_opf_case588_sdet     | 310125.5186630734    | 313139.77996787464  | 0.9625929050312452  | 
| pglib_opf_case2848_rte     | 1267731.6499708488   | 1286608.1912726546  | 1.467155380313096   | 
| pglib_opf_case2869_pegase  | 2386379.348796744    | 2462790.4324824605  | 3.1026222401187113  | 
| pglib_opf_case2000_tamu    | 1201419.182515786    | 1228487.0556799385  | 2.2033502949016475  | 
| pglib_opf_case9241_pegase  | 6028744.837067529    | 6243090.38361942    | 3.4333244175719457  | 
| pglib_opf_case1354_pegase  | 1218182.0241339656   | 1258843.985100558   | 3.2301032890381802  | 
| pglib_opf_case30_ieee      | 7472.814614376574    | 8208.515427944496   | 8.962653722539805   | 
| pglib_opf_case300_ieee     | 517851.0715120689    | 565219.9718651028   | 8.380613338330349   | 
| pglib_opf_case3_lmbd       | 5695.895884301141    | 5812.64293503618    | 2.008502019474407   | 
| pglib_opf_case39_epri      | 136889.69146491855   | 138415.56252877228  | 1.1023840354198244  | 
| pglib_opf_case179_goc      | 751881.0115358183    | 754266.4141684101   | 0.31625465323439095 | 
| pglib_opf_case2383wp_k     | 1804090.333158248    | 1868191.583534949   | 3.4311925469340774  | 
| pglib_opf_case3120sp_k     | 2087974.8391792644   | 2147969.0748362467  | 2.7930679431013705  | 
| pglib_opf_case2853_sdet    | 2036957.8456208382   | 2052386.7185135654  | 0.7517527156822306  | 
| pglib_opf_case6470_rte     | 2136095.3467093115   | 2237570.5802159267  | 4.535062911705912   | 
| pglib_opf_case30_fsr       | 565.2059663999221    | 575.7688799851345   | 1.834575287480826   | 
| pglib_opf_case2746wop_k    | 1178163.979892794    | 1208258.5006475786  | 2.490735280459861   | 
| pglib_opf_case24_ieee_rts  | 61001.23883704176    | 63352.201086064124  | 3.710940123183052   | 
| pglib_opf_case2746wp_k     | 1581425.0445730563   | 1631707.930248201   | 3.0816106695942835  | 
| pglib_opf_case13659_pegase | 8769893.115550067    | 8948048.917265538   | 1.9910016514517896  | 
| pglib_opf_case14_ieee      | 2051.5262937097687   | 2178.0804108196426  | 5.8103510082187375  | 
| pglib_opf_case2736sp_k     | 1276033.6695093706   | 1308014.9931456265  | 2.445027297381699   | 
| pglib_opf_case6495_rte     | 2561787.123943806    | 3067825.3014820092  | 16.495012844888706  | 
| pglib_opf_case6468_rte     | 1982818.371161724    | 2069730.1452960009  | 4.199183856494842   | 
| pglib_opf_case57_ieee      | 34772.94785147004    | 37589.338204193205  | 7.492524442500001   | 

| case                       | iterations_CONVEX | iterations_EXACT | 
|----------------------------|-------------------|------------------| 
| pglib_opf_case500_tamu     | 32                | 45               | 
| pglib_opf_case3375wp_k     | 47                | 63               | 
| pglib_opf_case6515_rte     | 44                | 134              | 
| pglib_opf_case118_ieee     | 19                | 29               | 
| pglib_opf_case30_as        | 10                | 11               | 
| pglib_opf_case1888_rte     | 29                | 78               | 
| pglib_opf_case4661_sdet    | 38                | 56               | 
| pglib_opf_case10000_tamu   | 26                | 157              | 
| pglib_opf_case2868_rte     | 32                | 86               | 
| pglib_opf_case3012wp_k     | 48                | 62               | 
| pglib_opf_case162_ieee_dtc | 30                | 27               | 
| pglib_opf_case1951_rte     | 32                | 140              | 
| pglib_opf_case73_ieee_rts  | 17                | 24               | 
| pglib_opf_case5_pjm        | 16                | 21               | 
| pglib_opf_case240_pserc    | 58                | 168              | 
| pglib_opf_case89_pegase    | 21                | 31               | 
| pglib_opf_case2316_sdet    | 36                | 48               | 
| pglib_opf_case2737sop_k    | 14                | 34               | 
| pglib_opf_case200_tamu     | 9                 | 20               | 
| pglib_opf_case588_sdet     | 24                | 35               | 
| pglib_opf_case2848_rte     | 30                | 92               | 
| pglib_opf_case2869_pegase  | 35                | 59               | 
| pglib_opf_case2000_tamu    | 23                | 58               | 
| pglib_opf_case9241_pegase  | 38                | 73               | 
| pglib_opf_case1354_pegase  | 35                | 49               | 
| pglib_opf_case30_ieee      | 8                 | 18               | 
| pglib_opf_case300_ieee     | 35                | 33               | 
| pglib_opf_case3_lmbd       | 8                 | 14               | 
| pglib_opf_case39_epri      | 18                | 26               | 
| pglib_opf_case179_goc      | 19                | 45               | 
| pglib_opf_case2383wp_k     | 56                | 60               | 
| pglib_opf_case3120sp_k     | 38                | 58               | 
| pglib_opf_case2853_sdet    | 34                | 56               | 
| pglib_opf_case6470_rte     | 43                | 91               | 
| pglib_opf_case30_fsr       | 6                 | 13               | 
| pglib_opf_case2746wop_k    | 11                | 36               | 
| pglib_opf_case24_ieee_rts  | 16                | 19               | 
| pglib_opf_case2746wp_k     | 18                | 41               | 
| pglib_opf_case13659_pegase | 38                | 66               | 
| pglib_opf_case14_ieee      | 8                 | 15               | 
| pglib_opf_case2736sp_k     | 18                | 41               | 
| pglib_opf_case6495_rte     | 56                | 180              | 
| pglib_opf_case6468_rte     | 34                | 144              | 
| pglib_opf_case57_ieee      | 11                | 15               | 

| case                       | time_CONVEX        | time_EXACT         | 
|----------------------------|--------------------|--------------------| 
| pglib_opf_case500_tamu     | 1.6552081108093262 | 6.711249828338622  | 
| pglib_opf_case3375wp_k     | 5.79606819152832   | 28.6614191532135   | 
| pglib_opf_case6515_rte     | 10.216408014297484 | 123.15439105033876 | 
| pglib_opf_case118_ieee     | 1.1817231178283691 | 4.728399991989137  | 
| pglib_opf_case30_as        | 1.1806511878967283 | 4.302472114562988  | 
| pglib_opf_case1888_rte     | 2.8456850051879883 | 22.969132900238037 | 
| pglib_opf_case4661_sdet    | 6.708088874816895  | 46.513720989227295 | 
| pglib_opf_case10000_tamu   | 9.74587106704712   | 233.54279088974    | 
| pglib_opf_case2868_rte     | 3.8791019916534415 | 36.88900399208069  | 
| pglib_opf_case3012wp_k     | 5.300086975097656  | 24.81505298614502  | 
| pglib_opf_case162_ieee_dtc | 1.392168045043945  | 4.875218152999878  | 
| pglib_opf_case1951_rte     | 3.0034089088439937 | 43.242559909820564 | 
| pglib_opf_case73_ieee_rts  | 1.2190959453582764 | 4.538516044616699  | 
| pglib_opf_case5_pjm        | 1.1142289638519287 | 4.220927000045776  | 
| pglib_opf_case240_pserc    | 1.6449649333953855 | 12.255239009857178 | 
| pglib_opf_case89_pegase    | 1.2473301887512207 | 4.726109027862549  | 
| pglib_opf_case2316_sdet    | 3.73550796508789   | 18.61202883720398  | 
| pglib_opf_case2737sop_k    | 2.345850944519043  | 14.906554937362671 | 
| pglib_opf_case200_tamu     | 1.195781946182251  | 4.625885009765625  | 
| pglib_opf_case588_sdet     | 1.5326240062713623 | 6.373172998428345  | 
| pglib_opf_case2848_rte     | 3.79112696647644   | 40.30531811714173  | 
| pglib_opf_case2869_pegase  | 4.655586004257202  | 34.17336106300354  | 
| pglib_opf_case2000_tamu    | 2.8141748905181885 | 27.64988112449646  | 
| pglib_opf_case9241_pegase  | 15.787913084030151 | 123.17909789085388 | 
| pglib_opf_case1354_pegase  | 2.6921029090881348 | 13.768916845321655 | 
| pglib_opf_case30_ieee      | 1.14851713180542   | 4.26868200302124   | 
| pglib_opf_case300_ieee     | 1.465372085571289  | 5.366795063018799  | 
| pglib_opf_case3_lmbd       | 1.13240385055542   | 4.259135961532594  | 
| pglib_opf_case39_epri      | 1.1538519859313965 | 4.4225897789001465 | 
| pglib_opf_case179_goc      | 1.2250988483428955 | 5.968013048171997  | 
| pglib_opf_case2383wp_k     | 5.146892070770264  | 20.192039012908932 | 
| pglib_opf_case3120sp_k     | 4.815802097320557  | 24.327259063720703 | 
| pglib_opf_case2853_sdet    | 4.2600369453430185 | 24.45933198928833  | 
| pglib_opf_case6470_rte     | 10.342089891433718 | 84.04880404472352  | 
| pglib_opf_case30_fsr       | 1.1052720546722412 | 4.341356039047241  | 
| pglib_opf_case2746wop_k    | 2.0753729343414307 | 16.115280151367188 | 
| pglib_opf_case24_ieee_rts  | 1.19303297996521   | 4.253852844238281  | 
| pglib_opf_case2746wp_k     | 2.653859853744507  | 17.374081134796146 | 
| pglib_opf_case13659_pegase | 20.885789155960087 | 151.85125017166138 | 
| pglib_opf_case14_ieee      | 1.1856400966644287 | 4.264389991760254  | 
| pglib_opf_case2736sp_k     | 2.694809913635254  | 17.14039921760559  | 
| pglib_opf_case6495_rte     | 12.550666093826294 | 164.19011998176575 | 
| pglib_opf_case6468_rte     | 8.519285917282103  | 142.40923786163333 | 
| pglib_opf_case57_ieee      | 1.1181361675262451 | 4.325567960739137  | 

###  Benchmarks with KNITRO optimizer
| case                       | objective_val_CONVEX | objective_val_EXACT | GAP %                | 
|----------------------------|----------------------|---------------------|----------------------| 
| pglib_opf_case500_tamu     | 72578.2979800385     | 70784.466235826     | -2.5342166715450754  | 
| pglib_opf_case3375wp_k     | 7438169.48087319     | 7317011.77449645    | -1.6558358809676474  | 
| pglib_opf_case6515_rte     | 2825499.77366879     | 2559329.01728831    | -10.400021043894391  | 
| pglib_opf_case118_ieee     | 97213.6055414926     | 93100.75418769631   | -4.417634840534749   | 
| pglib_opf_case30_as        | 803.1274305994419    | 767.602099531077    | -4.628091961977063   | 
| pglib_opf_case1888_rte     | 1402530.92058565     | 1352871.80560395    | -3.670644533798316   | 
| pglib_opf_case4661_sdet    | 2251344.08651834     | 2216303.43540161    | -1.5810403285496013  | 
| pglib_opf_case10000_tamu   | 2485898.75132523     | 2436631.22614695    | -2.021952466569471   | 
| pglib_opf_case2868_rte     | 2009605.32868134     | 1966683.73609784    | -2.1824349180139246  | 
| pglib_opf_case3012wp_k     | 2600842.75458938     | 2509002.49640048    | -3.6604291275380536  | 
| pglib_opf_case162_ieee_dtc | 108075.64575894401   | 101462.253750231    | -6.51808112304814    | 
| pglib_opf_case1951_rte     | 2085581.85750515     | 2031627.91642042    | -2.655699926578725   | 
| pglib_opf_case73_ieee_rts  | 189764.07677964802   | 183003.721713637    | -3.694107968246448   | 
| pglib_opf_case5_pjm        | 17551.8905283353     | 17479.8970538329    | -0.4118644079005823  | 
| pglib_opf_case240_pserc    | 3329670.09195147     | 3271437.4082067003  | -1.7800335595199688  | 
| pglib_opf_case89_pegase    | 107285.674334225     | 105044.274236105    | -2.1337670372038198  | 
| pglib_opf_case2316_sdet    | 1775325.55994661     | 1750130.3090551998  | -1.4396214248190236  | 
| pglib_opf_case2737sop_k    | 777727.683956522     | 764008.6037605171   | -1.795670903243554   | 
| pglib_opf_case200_tamu     | 27557.5708559929     | 27479.6433226646    | -0.28358276857264536 | 
| pglib_opf_case588_sdet     | 313139.782522261     | 310125.523059418    | -0.9719482076505829  | 
| pglib_opf_case2848_rte     | 1286608.20954387     | 1267732.31531124    | -1.4889495207034953  | 
| pglib_opf_case2869_pegase  | 2462790.45315096     | 2386380.1981221     | -3.201931322133382   | 
| pglib_opf_case2000_tamu    | 1228487.05738421     | 1201419.18400187    | -2.2529916071573086  | 
| pglib_opf_case9241_pegase  | 6243111.08355727     | 6028788.72798751    | -3.5549820244124404  | 
| pglib_opf_case1354_pegase  | 1258843.9967602      | 1218182.16720227    | -3.3379104252786633  | 
| pglib_opf_case30_ieee      | 8208.51535459416     | 7472.814677764059   | -9.845027724549832   | 
| pglib_opf_case300_ieee     | 565219.99088046      | 517851.08468309604  | -9.147206136751038   | 
| pglib_opf_case3_lmbd       | 5812.642973084399    | 5695.89778352724    | -2.0496363171191567  | 
| pglib_opf_case39_epri      | 138415.563130907     | 136889.692494025    | -1.1146716813237054  | 
| pglib_opf_case179_goc      | 754266.419187534     | 751881.0201964009   | -0.3172575084432893  | 
| pglib_opf_case2383wp_k     | 1868191.63173103     | 1804091.67063612    | -3.553032372923073   | 
| pglib_opf_case3120sp_k     | 2147969.90773116     | 2087974.86983059    | -2.873360152339278   | 
| pglib_opf_case2853_sdet    | 2052386.73515783     | 2036957.92121564    | -0.7574439207355956  | 
| pglib_opf_case6470_rte     | 2237570.6142078997   | 2136096.53205211    | -4.750444590549725   | 
| pglib_opf_case30_fsr       | 575.768879763075     | 565.205966403646    | -1.8688609086418253  | 
| pglib_opf_case2746wop_k    | 1208258.5025257      | 1178163.9963047     | -2.554356296355281   | 
| pglib_opf_case24_ieee_rts  | 63352.1943100059     | 61001.240312157     | -3.853944585091286   | 
| pglib_opf_case2746wp_k     | 1631707.93455492     | 1581425.08407495    | -3.179591052799241   | 
| pglib_opf_case13659_pegase | 8948050.697245501    | 8769895.34820883    | -2.0314421320096803  | 
| pglib_opf_case14_ieee      | 2178.08038975669     | 2051.5263088527     | -6.168776893471293   | 
| pglib_opf_case2736sp_k     | 1308014.9984843      | 1276033.6726678999  | -2.5063073570413192  | 
| pglib_opf_case6495_rte     | 3067825.7978577004   | 2561787.62900087    | -19.753322372557154  | 
| pglib_opf_case6468_rte     | 2069730.1689746997   | 1982820.05534341    | -4.383156877855842   | 
| pglib_opf_case57_ieee      | 37589.3382878116     | 34772.9478967022    | -8.09937195855777    | 

| case                       | iterations_CONVEX | iterations_EXACT | 
|----------------------------|-------------------|------------------| 
| pglib_opf_case500_tamu     | 32                | 8                | 
| pglib_opf_case3375wp_k     | 35                | 11               | 
| pglib_opf_case6515_rte     | 1639              | 13               | 
| pglib_opf_case118_ieee     | 13                | 8                | 
| pglib_opf_case30_as        | 6                 | 7                | 
| pglib_opf_case1888_rte     | 60                | 10               | 
| pglib_opf_case4661_sdet    | 33                | 13               | 
| pglib_opf_case10000_tamu   | 188               | 11               | 
| pglib_opf_case2868_rte     | 68                | 12               | 
| pglib_opf_case3012wp_k     | 36                | 11               | 
| pglib_opf_case162_ieee_dtc | 23                | 8                | 
| pglib_opf_case1951_rte     | 67                | 11               | 
| pglib_opf_case73_ieee_rts  | 9                 | 7                | 
| pglib_opf_case5_pjm        | 9                 | 6                | 
| pglib_opf_case240_pserc    | 27                | 11               | 
| pglib_opf_case89_pegase    | 18                | 6                | 
| pglib_opf_case2316_sdet    | 29                | 11               | 
| pglib_opf_case2737sop_k    | 20                | 6                | 
| pglib_opf_case200_tamu     | 12                | 6                | 
| pglib_opf_case588_sdet     | 22                | 8                | 
| pglib_opf_case2848_rte     | 315               | 9                | 
| pglib_opf_case2869_pegase  | 37                | 11               | 
| pglib_opf_case2000_tamu    | 26                | 10               | 
| pglib_opf_case9241_pegase  | 132               | 13               | 
| pglib_opf_case1354_pegase  | 32                | 12               | 
| pglib_opf_case30_ieee      | 11                | 5                | 
| pglib_opf_case300_ieee     | 16                | 10               | 
| pglib_opf_case3_lmbd       | 10                | 5                | 
| pglib_opf_case39_epri      | 16                | 7                | 
| pglib_opf_case179_goc      | 17                | 9                | 
| pglib_opf_case2383wp_k     | 35                | 11               | 
| pglib_opf_case3120sp_k     | 28                | 11               | 
| pglib_opf_case2853_sdet    | 32                | 15               | 
| pglib_opf_case6470_rte     | 116               | 10               | 
| pglib_opf_case30_fsr       | 8                 | 6                | 
| pglib_opf_case2746wop_k    | 21                | 6                | 
| pglib_opf_case24_ieee_rts  | 8                 | 7                | 
| pglib_opf_case2746wp_k     | 28                | 9                | 
| pglib_opf_case13659_pegase | 89                | 17               | 
| pglib_opf_case14_ieee      | 7                 | 5                | 
| pglib_opf_case2736sp_k     | 27                | 8                | 
| pglib_opf_case6495_rte     | 154               | 13               | 
| pglib_opf_case6468_rte     | 69                | 10               | 
| pglib_opf_case57_ieee      | 8                 | 8                | 


| case                       | time_CONVEX        | time_EXACT            | 
|----------------------------|--------------------|-----------------------| 
| pglib_opf_case500_tamu     | 5.280928134918213  | 0.04068199917674065   | 
| pglib_opf_case3375wp_k     | 13.941216468811035 | 0.4947899878025055    | 
| pglib_opf_case6515_rte     | 1529.502197265625  | 0.9899629950523376    | 
| pglib_opf_case118_ieee     | 4.147875785827637  | 0.01871900074183941   | 
| pglib_opf_case30_as        | 4.0985870361328125 | 0.007067000027745962  | 
| pglib_opf_case1888_rte     | 16.143552780151367 | 0.2069139927625656    | 
| pglib_opf_case4661_sdet    | 20.94843292236328  | 0.7499189972877502    | 
| pglib_opf_case10000_tamu   | 170.49990844726562 | 1.2738430500030518    | 
| pglib_opf_case2868_rte     | 24.08441925048828  | 0.3685750067234039    | 
| pglib_opf_case3012wp_k     | 14.251766204833984 | 0.4251070022583008    | 
| pglib_opf_case162_ieee_dtc | 4.374341011047363  | 0.0220550000667572    | 
| pglib_opf_case1951_rte     | 17.497005462646484 | 0.2317380011081696    | 
| pglib_opf_case73_ieee_rts  | 4.16278076171875   | 0.013152999803423882  | 
| pglib_opf_case5_pjm        | 3.9954850673675537 | 0.004852000158280134  | 
| pglib_opf_case240_pserc    | 4.6566500663757315 | 0.0439319983124733    | 
| pglib_opf_case89_pegase    | 4.234595775604248  | 0.014724999666213991  | 
| pglib_opf_case2316_sdet    | 10.504838943481444 | 0.30434298515319824   | 
| pglib_opf_case2737sop_k    | 8.828943252563477  | 0.213018998503685     | 
| pglib_opf_case200_tamu     | 4.228978157043457  | 0.01614299975335598   | 
| pglib_opf_case588_sdet     | 5.021195888519287  | 0.053403999656438834  | 
| pglib_opf_case2848_rte     | 107.28545379638672 | 0.30278199911117554   | 
| pglib_opf_case2869_pegase  | 15.882965087890625 | 0.44548499584198      | 
| pglib_opf_case2000_tamu    | 9.613750457763672  | 0.28197601437568665   | 
| pglib_opf_case9241_pegase  | 200.43458557128903 | 2.2472970485687256    | 
| pglib_opf_case1354_pegase  | 9.476882934570312  | 0.2257480025291443    | 
| pglib_opf_case30_ieee      | 4.104273796081543  | 0.006401000078767538  | 
| pglib_opf_case300_ieee     | 4.406067848205566  | 0.037376999855041504  | 
| pglib_opf_case3_lmbd       | 4.072947025299071  | 0.0049990001134574405 | 
| pglib_opf_case39_epri      | 4.1049227714538565 | 0.007302999962121248  | 
| pglib_opf_case179_goc      | 4.255837917327882  | 0.02265699952840805   | 
| pglib_opf_case2383wp_k     | 11.640142440795898 | 0.29427799582481384   | 
| pglib_opf_case3120sp_k     | 13.242086410522461 | 0.4347949922084808    | 
| pglib_opf_case2853_sdet    | 14.836981773376465 | 0.5786100029945374    | 
| pglib_opf_case6470_rte     | 85.44248962402344  | 0.8214730024337769    | 
| pglib_opf_case30_fsr       | 4.0472140312194815 | 0.006864999886602163  | 
| pglib_opf_case2746wop_k    | 9.240748405456543  | 0.21988800168037412   | 
| pglib_opf_case24_ieee_rts  | 4.1102027893066415 | 0.007548999972641469  | 
| pglib_opf_case2746wp_k     | 12.318093299865724 | 0.28234198689460754   | 
| pglib_opf_case13659_pegase | 154.46902465820312 | 3.33992600440979      | 
| pglib_opf_case14_ieee      | 3.988318920135498  | 0.005415000021457672  | 
| pglib_opf_case2736sp_k     | 10.382601737976074 | 0.2568899989128113    | 
| pglib_opf_case6495_rte     | 115.42186737060548 | 1.0022599697113037    | 
| pglib_opf_case6468_rte     | 52.953330993652344 | 0.7843139767646791    | 
| pglib_opf_case57_ieee      | 4.242854118347168  | 0.01014500018209219   | 

