## Design of the benchmarks


**How to run the script with benchmarks (location of the script and parameters, please show an example)**

The script `run_bench.py` runs a pool jobs is located in a specified folder. This script takes 3 input arguments:
* `mypath` --> the path of cases file 
* `optimizer` --> type of different solvers ("knitro","ipopt")
* `formulation` --> type of formulation to use for the benchmark : exact non-convex formulations for now (ACP,ACR,ACT,IVR)

Ex. `python run_bench.py cases/pglib-opf/ knitro ACP`

For the "ipopt" solver this script splits the cases into a pool of maximum 10 jobs which run on the "slim" partition of the ICS cluster.

For the "knitro" solver case this script create 1 job containing all the benchmark which run sequentially on node "icsnode11" of "gpu" partition (the KNITRO liencse is bound to a specific compute node).

The name of the folder containing the outputs is generated given the : type_case(matpower,pglib-opf), optimizer,formulation --> Ex. logs_matpower_ipopt_ACP/



**How to run script to extract the results (location of the script and parameters, please show an example)**

To extract the results we need to use the `wrapperIPOT.py`.
The `wrapperIPOT.py` script wraps the logs in a given log folder into a pandas dataframe and generate a csv with a neme generated given the : type_case(matpower,pglib-opf), optimizer,formulation --> Ex. results_matpower_knitro_SOCBF.csv
The csv file related to a given benchmark is placed into the csv_result/ folder

Ex. `python wrapperIPOT.py logs_matpower_knitro_QCRM/`


## Results
The `mergeInfo.py` script takes a type of the case (matpower,pglib-opf) as an argument and merges the results for each type of formulation  (["ACP","ACR","ACT","IVR"]) creating one table for time and one for iterations, with rows for cases and columns for different solvers (ipopt, knitro).

Ex. `python mergeInfo.py matpower`

To run the benchmarks I've used the examples from the pglib-opf repository https://github.com/power-grid-lib/pglib-opf

### Formulation ACP
| case                       | iterations_ipopt | iterations_knitro |
|:-:|:-:|:-:|
| pglib_opf_case500_tamu     | 32               | 45                |
| pglib_opf_case3375wp_k     | 35               | 63                |
| pglib_opf_case6515_rte     | 1639             | 134               |
| pglib_opf_case118_ieee     | 13               | 29                |
| pglib_opf_case30_as        | 6                | 11                |
| pglib_opf_case1888_rte     | 60               | 78                |
| pglib_opf_case4661_sdet    | 33               | 56                |
| pglib_opf_case10000_tamu   | 188              | 157               |
| pglib_opf_case2868_rte     | 68               | 86                |
| pglib_opf_case3012wp_k     | 36               | 62                |
| pglib_opf_case162_ieee_dtc | 23               | 27                |
| pglib_opf_case1951_rte     | 67               | 140               |
| pglib_opf_case73_ieee_rts  | 9                | 24                |
| pglib_opf_case5_pjm        | 9                | 21                |
| pglib_opf_case240_pserc    | 27               | 168               |
| pglib_opf_case89_pegase    | 18               | 31                |
| pglib_opf_case2316_sdet    | 29               | 48                |
| pglib_opf_case2737sop_k    | 20               | 34                |
| pglib_opf_case200_tamu     | 12               | 20                |
| pglib_opf_case588_sdet     | 22               | 35                |
| pglib_opf_case2848_rte     | 315              | 92                |
| pglib_opf_case2869_pegase  | 37               | 59                |
| pglib_opf_case2000_tamu    | 26               | 58                |
| pglib_opf_case9241_pegase  | 132              | 73                |
| pglib_opf_case1354_pegase  | 32               | 49                |
| pglib_opf_case30_ieee      | 11               | 18                |
| pglib_opf_case300_ieee     | 16               | 33                |
| pglib_opf_case3_lmbd       | 10               | 14                |
| pglib_opf_case39_epri      | 16               | 26                |
| pglib_opf_case179_goc      | 17               | 45                |
| pglib_opf_case2383wp_k     | 35               | 60                |
| pglib_opf_case3120sp_k     | 28               | 58                |
| pglib_opf_case2853_sdet    | 32               | 56                |
| pglib_opf_case6470_rte     | 116              | 91                |
| pglib_opf_case30_fsr       | 8                | 13                |
| pglib_opf_case2746wop_k    | 21               | 36                |
| pglib_opf_case24_ieee_rts  | 8                | 19                |
| pglib_opf_case2746wp_k     | 28               | 41                |
| pglib_opf_case13659_pegase | 89               | 66                |
| pglib_opf_case14_ieee      | 7                | 15                |
| pglib_opf_case2736sp_k     | 27               | 41                |
| pglib_opf_case6495_rte     | 154              | 180               |
| pglib_opf_case6468_rte     | 69               | 144               |
| pglib_opf_case57_ieee      | 8                | 15                |

| case                       | time_ipopt         | time_knitro        |
|:-:|:-:|:-:|
| pglib_opf_case500_tamu     | 5.280928134918213  | 6.920166015625     |
| pglib_opf_case3375wp_k     | 13.941216468811035 | 31.305600881576535 |
| pglib_opf_case6515_rte     | 1529.502197265625  | 134.6997191905975  |
| pglib_opf_case118_ieee     | 4.147875785827637  | 4.731732130050659  |
| pglib_opf_case30_as        | 4.0985870361328125 | 4.260983943939209  |
| pglib_opf_case1888_rte     | 16.143552780151367 | 24.312695026397705 |
| pglib_opf_case4661_sdet    | 20.94843292236328  | 48.32644605636597  |
| pglib_opf_case10000_tamu   | 170.49990844726562 | 244.73792004585263 |
| pglib_opf_case2868_rte     | 24.08441925048828  | 39.02027583122253  |
| pglib_opf_case3012wp_k     | 14.251766204833984 | 27.559621095657352 |
| pglib_opf_case162_ieee_dtc | 4.374341011047363  | 5.176373958587647  |
| pglib_opf_case1951_rte     | 17.497005462646484 | 45.57519507408142  |
| pglib_opf_case73_ieee_rts  | 4.16278076171875   | 4.495985984802246  |
| pglib_opf_case5_pjm        | 3.9954850673675537 | 4.343821048736571  |
| pglib_opf_case240_pserc    | 4.6566500663757315 | 12.240247964859009 |
| pglib_opf_case89_pegase    | 4.234595775604248  | 4.8291850090026855 |
| pglib_opf_case2316_sdet    | 10.504838943481444 | 20.519445896148678 |
| pglib_opf_case2737sop_k    | 8.828943252563477  | 16.07580590248108  |
| pglib_opf_case200_tamu     | 4.228978157043457  | 4.605162858963013  |
| pglib_opf_case588_sdet     | 5.021195888519287  | 6.375342845916747  |
| pglib_opf_case2848_rte     | 107.28545379638672 | 43.53797388076782  |
| pglib_opf_case2869_pegase  | 15.882965087890625 | 36.07222008705139  |
| pglib_opf_case2000_tamu    | 9.613750457763672  | 30.04653000831604  |
| pglib_opf_case9241_pegase  | 200.43458557128903 | 130.55876302719116 |
| pglib_opf_case1354_pegase  | 9.476882934570312  | 14.70860195159912  |
| pglib_opf_case30_ieee      | 4.104273796081543  | 4.32062292098999   |
| pglib_opf_case300_ieee     | 4.406067848205566  | 5.391170024871826  |
| pglib_opf_case3_lmbd       | 4.072947025299071  | 4.249660015106201  |
| pglib_opf_case39_epri      | 4.1049227714538565 | 4.393357038497925  |
| pglib_opf_case179_goc      | 4.255837917327882  | 5.129215955734253  |
| pglib_opf_case2383wp_k     | 11.640142440795898 | 21.85636210441589  |
| pglib_opf_case3120sp_k     | 13.242086410522461 | 26.742310047149658 |
| pglib_opf_case2853_sdet    | 14.836981773376465 | 26.4430148601532   |
| pglib_opf_case6470_rte     | 85.44248962402344  | 96.65405106544495  |
| pglib_opf_case30_fsr       | 4.0472140312194815 | 4.326762199401856  |
| pglib_opf_case2746wop_k    | 9.240748405456543  | 17.830312013626102 |
| pglib_opf_case24_ieee_rts  | 4.1102027893066415 | 4.3476150035858145 |
| pglib_opf_case2746wp_k     | 12.318093299865724 | 18.752818822860718 |
| pglib_opf_case13659_pegase | 154.46902465820312 | 165.2964382171631  |
| pglib_opf_case14_ieee      | 3.988318920135498  | 4.22594690322876   |
| pglib_opf_case2736sp_k     | 10.382601737976074 | 17.888752937316895 |
| pglib_opf_case6495_rte     | 115.42186737060548 | 173.33519196510315 |
| pglib_opf_case6468_rte     | 52.953330993652344 | 151.5467350482941  |
| pglib_opf_case57_ieee      | 4.242854118347168  | 4.3148910999298105 |

### Formulation ACR
| case                       | iterations_ipopt | iterations_knitro |
|:-:|:-:|:-:|
| pglib_opf_case500_tamu     | 33               | 50                |
| pglib_opf_case3375wp_k     | 44               | 66                |
| pglib_opf_case6515_rte     | 101              | 147               |
| pglib_opf_case118_ieee     | 13               | 30                |
| pglib_opf_case30_as        | 6                | 12                |
| pglib_opf_case1888_rte     | 119              | 279               |
| pglib_opf_case4661_sdet    | 37               | 63                |
| pglib_opf_case10000_tamu   | 69               | 149               |
| pglib_opf_case2868_rte     | 171              | 99                |
| pglib_opf_case3012wp_k     | 38               | 67                |
| pglib_opf_case162_ieee_dtc | 24               | 28                |
| pglib_opf_case1951_rte     | 69               | 91                |
| pglib_opf_case73_ieee_rts  | 10               | 25                |
| pglib_opf_case5_pjm        | 12               | 22                |
| pglib_opf_case240_pserc    | 30               | 162               |
| pglib_opf_case89_pegase    | 19               | 30                |
| pglib_opf_case2316_sdet    | 31               | 51                |
| pglib_opf_case2737sop_k    | 23               | 35                |
| pglib_opf_case200_tamu     | 12               | 21                |
| pglib_opf_case588_sdet     | 22               | 36                |
| pglib_opf_case2848_rte     | 187              | 95                |
| pglib_opf_case2869_pegase  | 49               | 62                |
| pglib_opf_case2000_tamu    | 27               | 59                |
| pglib_opf_case9241_pegase  | 83               | 74                |
| pglib_opf_case1354_pegase  | 40               | 52                |
| pglib_opf_case30_ieee      | 10               | 17                |
| pglib_opf_case300_ieee     | 25               | 39                |
| pglib_opf_case3_lmbd       | 11               | 17                |
| pglib_opf_case39_epri      | 16               | 28                |
| pglib_opf_case179_goc      | 39               | 46                |
| pglib_opf_case2383wp_k     | 41               | 65                |
| pglib_opf_case3120sp_k     | 32               | 63                |
| pglib_opf_case2853_sdet    | 37               | 59                |
| pglib_opf_case6470_rte     | 87               | 100               |
| pglib_opf_case30_fsr       | 11               | 16                |
| pglib_opf_case2746wop_k    | 22               | 36                |
| pglib_opf_case24_ieee_rts  | 9                | 20                |
| pglib_opf_case2746wp_k     | 31               | 43                |
| pglib_opf_case13659_pegase | 351              | 98                |
| pglib_opf_case14_ieee      | 6                | 15                |
| pglib_opf_case2736sp_k     | 28               | 45                |
| pglib_opf_case6495_rte     | 194              | 202               |
| pglib_opf_case6468_rte     | 167              | 176               |
| pglib_opf_case57_ieee      | 9                | 17                |


| case                       | time_ipopt           | time_knitro        |
|:-:|:-:|:-:|
| pglib_opf_case500_tamu     | 0.5695189833641052   | 3.6704421043396    |
| pglib_opf_case3375wp_k     | 7.073231220245361    | 25.6869158744812   |
| pglib_opf_case6515_rte     | 39.5446662902832     | 127.24141407012941 |
| pglib_opf_case118_ieee     | 0.08029100298881531  | 1.5568561553955078 |
| pglib_opf_case30_as        | 0.013856999576091766 | 1.2128300666809082 |
| pglib_opf_case1888_rte     | 14.69856071472168    | 85.59784197807313  |
| pglib_opf_case4661_sdet    | 9.210307121276855    | 39.861191034317024 |
| pglib_opf_case10000_tamu   | 46.93405532836914    | 200.43348288536072 |
| pglib_opf_case2868_rte     | 30.070545196533203   | 36.51406812667847  |
| pglib_opf_case3012wp_k     | 4.416112899780273    | 22.21162509918213  |
| pglib_opf_case162_ieee_dtc | 0.21786099672317505  | 1.7776100635528564 |
| pglib_opf_case1951_rte     | 7.2397780418396      | 22.74125909805298  |
| pglib_opf_case73_ieee_rts  | 0.04499199986457825  | 1.4091250896453855 |
| pglib_opf_case5_pjm        | 0.007122999988496304 | 1.164781093597412  |
| pglib_opf_case240_pserc    | 0.4138250052928925   | 7.320434093475343  |
| pglib_opf_case89_pegase    | 0.1185460016131401   | 1.5990171432495115 |
| pglib_opf_case2316_sdet    | 3.035521984100342    | 16.66837501525879  |
| pglib_opf_case2737sop_k    | 2.5375730991363525   | 12.613976001739502 |
| pglib_opf_case200_tamu     | 0.09840399771928787  | 1.5481879711151123 |
| pglib_opf_case588_sdet     | 0.4591110050678253   | 3.153269052505493  |
| pglib_opf_case2848_rte     | 34.795249938964844   | 33.51958608627319  |
| pglib_opf_case2869_pegase  | 8.297304153442383    | 29.274553060531613 |
| pglib_opf_case2000_tamu    | 3.123609066009521    | 21.24015283584595  |
| pglib_opf_case9241_pegase  | 58.71631622314453    | 122.01377892494202 |
| pglib_opf_case1354_pegase  | 2.7433478832244877   | 10.278252124786377 |
| pglib_opf_case30_ieee      | 0.01810899935662746  | 1.1975030899047852 |
| pglib_opf_case300_ieee     | 0.3414750099182129   | 2.427525043487549  |
| pglib_opf_case3_lmbd       | 0.005934000015258789 | 1.1245670318603516 |
| pglib_opf_case39_epri      | 0.025520000606775284 | 1.2701618671417236 |
| pglib_opf_case179_goc      | 0.3541019856929779   | 2.049367904663086  |
| pglib_opf_case2383wp_k     | 3.857079029083252    | 17.240609884262085 |
| pglib_opf_case3120sp_k     | 3.8784410953521733   | 22.10167121887207  |
| pglib_opf_case2853_sdet    | 4.459971904754639    | 19.69429612159729  |
| pglib_opf_case6470_rte     | 33.97173309326172    | 83.34666895866394  |
| pglib_opf_case30_fsr       | 0.01961000077426434  | 1.226789951324463  |
| pglib_opf_case2746wop_k    | 2.506643056869507    | 12.852519989013672 |
| pglib_opf_case24_ieee_rts  | 0.01667100004851818  | 1.1848959922790527 |
| pglib_opf_case2746wp_k     | 3.348762989044189    | 14.683101892471313 |
| pglib_opf_case13659_pegase | 478.3509521484375    | 243.71583795547485 |
| pglib_opf_case14_ieee      | 0.008569000288844109 | 1.1520090103149414 |
| pglib_opf_case2736sp_k     | 3.0110421180725098   | 14.55859088897705  |
| pglib_opf_case6495_rte     | 81.49943542480469    | 166.98978495597842 |
| pglib_opf_case6468_rte     | 67.15768432617189    | 153.6342840194702  |
| pglib_opf_case57_ieee      | 0.028340000659227368 | 1.2548720836639404 |

### Formulation ACT
| case                       | iterations_ipopt | iterations_knitro |
|:-:|:-:|:-:|
| pglib_opf_case500_tamu     | 32               | 55                |
| pglib_opf_case3375wp_k     | 51               | 308               |
| pglib_opf_case6515_rte     | 138              | 731               |
| pglib_opf_case118_ieee     | 15               | 30                |
| pglib_opf_case30_as        | 7                | 17                |
| pglib_opf_case1888_rte     | 125              | 649               |
| pglib_opf_case4661_sdet    | 46               | 163               |
| pglib_opf_case10000_tamu   | 41               | 847               |
| pglib_opf_case2868_rte     | 51               | 119               |
| pglib_opf_case3012wp_k     | 56               | 151               |
| pglib_opf_case162_ieee_dtc | 24               | 40                |
| pglib_opf_case1951_rte     | 79               | 663               |
| pglib_opf_case73_ieee_rts  | 12               | 28                |
| pglib_opf_case5_pjm        | 14               | 22                |
| pglib_opf_case240_pserc    | 31               | 165               |
| pglib_opf_case89_pegase    | 19               | 34                |
| pglib_opf_case2316_sdet    | 38               | 56                |
| pglib_opf_case2737sop_k    | 35               | 342               |
| pglib_opf_case200_tamu     | 13               | 25                |
| pglib_opf_case588_sdet     | 24               | 42                |
| pglib_opf_case2848_rte     | 53               | 148               |
| pglib_opf_case2869_pegase  | 43               | 74                |
| pglib_opf_case2000_tamu    | 28               | 48                |
| pglib_opf_case9241_pegase  | 10000            | 1288              |
| pglib_opf_case1354_pegase  | 40               | 59                |
| pglib_opf_case30_ieee      | 12               | 20                |
| pglib_opf_case300_ieee     | 20               | 44                |
| pglib_opf_case3_lmbd       | 9                | 16                |
| pglib_opf_case39_epri      | 18               | 36                |
| pglib_opf_case179_goc      | 23               | 31                |
| pglib_opf_case2383wp_k     | 131              | 669               |
| pglib_opf_case3120sp_k     | 58               | 211               |
| pglib_opf_case2853_sdet    | 40               | 204               |
| pglib_opf_case6470_rte     | 83               | 471               |
| pglib_opf_case30_fsr       | 9                | 18                |
| pglib_opf_case2746wop_k    | 33               | 256               |
| pglib_opf_case24_ieee_rts  | 10               | 23                |
| pglib_opf_case2746wp_k     | 34               | 196               |
| pglib_opf_case13659_pegase | 2088             | 1085              |
| pglib_opf_case14_ieee      | 9                | 18                |
| pglib_opf_case2736sp_k     | 37               | 314               |
| pglib_opf_case6495_rte     | 241              | 732               |
| pglib_opf_case6468_rte     | 91               | 509               |
| pglib_opf_case57_ieee      | 7                | 16                |


| case                       | time_ipopt         | time_knitro        |
|:-:|:-:|:-:|
| pglib_opf_case500_tamu     | 4.704520225524902  | 6.938570976257324  |
| pglib_opf_case3375wp_k     | 11.643946647644045 | 176.8401370048523  |
| pglib_opf_case6515_rte     | 66.49756622314453  | 694.5689101219177  |
| pglib_opf_case118_ieee     | 4.179259777069092  | 4.7439048290252686 |
| pglib_opf_case30_as        | 4.0918850898742685 | 4.2866249084472665 |
| pglib_opf_case1888_rte     | 20.56297874450684  | 163.97888088226318 |
| pglib_opf_case4661_sdet    | 14.570635795593262 | 176.79715776443481 |
| pglib_opf_case10000_tamu   | 23.71286964416504  | 1555.3835818767548 |
| pglib_opf_case2868_rte     | 11.797567367553713 | 47.21711492538452  |
| pglib_opf_case3012wp_k     | 12.32786464691162  | 62.508999824523926 |
| pglib_opf_case162_ieee_dtc | 4.18389892578125   | 5.194092035293579  |
| pglib_opf_case1951_rte     | 12.796717643737793 | 176.23049998283386 |
| pglib_opf_case73_ieee_rts  | 4.036795139312743  | 4.581331014633179  |
| pglib_opf_case5_pjm        | 3.995075941085816  | 4.3500940799713135 |
| pglib_opf_case240_pserc    | 4.417795181274414  | 10.50227189064026  |
| pglib_opf_case89_pegase    | 4.141058921813965  | 4.85699200630188   |
| pglib_opf_case2316_sdet    | 8.368260383605957  | 21.539340019226074 |
| pglib_opf_case2737sop_k    | 8.185212135314941  | 122.45363998413086 |
| pglib_opf_case200_tamu     | 4.214913845062257  | 5.233784914016724  |
| pglib_opf_case588_sdet     | 4.797659873962402  | 6.642213821411133  |
| pglib_opf_case2848_rte     | 11.971386909484865 | 53.93445110321045  |
| pglib_opf_case2869_pegase  | 11.682092666625975 | 43.43354511260986  |
| pglib_opf_case2000_tamu    | 7.479452133178711  | 20.767833232879642 |
| pglib_opf_case9241_pegase  | 16340.4482421875   | 2113.852939128876  |
| pglib_opf_case1354_pegase  | 6.8986449241638175 | 14.403519868850708 |
| pglib_opf_case30_ieee      | 4.0319180488586435 | 4.321089029312134  |
| pglib_opf_case300_ieee     | 4.256552219390868  | 5.810309886932372  |
| pglib_opf_case3_lmbd       | 3.9516661167144775 | 4.287867069244385  |
| pglib_opf_case39_epri      | 3.983776092529297  | 4.471004009246826  |
| pglib_opf_case179_goc      | 4.279084205627441  | 4.871701955795288  |
| pglib_opf_case2383wp_k     | 17.138212203979492 | 202.00758481025696 |
| pglib_opf_case3120sp_k     | 12.382928848266602 | 90.20187187194824  |
| pglib_opf_case2853_sdet    | 10.139508247375488 | 102.7772331237793  |
| pglib_opf_case6470_rte     | 34.58620834350586  | 479.6269118785858  |
| pglib_opf_case30_fsr       | 3.9891879558563232 | 4.3003289699554434 |
| pglib_opf_case2746wop_k    | 8.604701042175293  | 91.50552201271057  |
| pglib_opf_case24_ieee_rts  | 3.980470895767212  | 4.3287200927734375 |
| pglib_opf_case2746wp_k     | 8.12355899810791   | 89.29423594474792  |
| pglib_opf_case13659_pegase | 2174.912841796875  | 2836.653230905533  |
| pglib_opf_case14_ieee      | 4.052708148956299  | 4.250596046447754  |
| pglib_opf_case2736sp_k     | 9.350072860717773  | 103.0289261341095  |
| pglib_opf_case6495_rte     | 108.6689453125     | 713.5566189289093  |
| pglib_opf_case6468_rte     | 46.58733367919922  | 458.2925860881805  |
| pglib_opf_case57_ieee      | 3.999496936798096  | 4.389096021652222  |


### Formulation IVR
| case                       | iterations_ipopt | iterations_knitro |
|:-:|:-:|:-:|
| pglib_opf_case500_tamu     |                  |                   |
| pglib_opf_case3375wp_k     |                  |                   |
| pglib_opf_case6515_rte     |                  |                   |
| pglib_opf_case118_ieee     |                  |                   |
| pglib_opf_case30_as        |                  |                   |
| pglib_opf_case1888_rte     |                  |                   |
| pglib_opf_case4661_sdet    |                  |                   |
| pglib_opf_case10000_tamu   |                  |                   |
| pglib_opf_case2868_rte     |                  |                   |
| pglib_opf_case3012wp_k     |                  |                   |
| pglib_opf_case162_ieee_dtc |                  |                   |
| pglib_opf_case1951_rte     |                  |                   |
| pglib_opf_case73_ieee_rts  |                  |                   |
| pglib_opf_case5_pjm        |                  |                   |
| pglib_opf_case240_pserc    |                  |                   |
| pglib_opf_case89_pegase    |                  |                   |
| pglib_opf_case2316_sdet    |                  |                   |
| pglib_opf_case2737sop_k    |                  |                   |
| pglib_opf_case200_tamu     |                  |                   |
| pglib_opf_case588_sdet     |                  |                   |
| pglib_opf_case2848_rte     |                  |                   |
| pglib_opf_case2869_pegase  |                  |                   |
| pglib_opf_case2000_tamu    |                  |                   |
| pglib_opf_case9241_pegase  |                  |                   |
| pglib_opf_case1354_pegase  |                  |                   |
| pglib_opf_case30_ieee      |                  |                   |
| pglib_opf_case300_ieee     |                  |                   |
| pglib_opf_case3_lmbd       |                  |                   |
| pglib_opf_case39_epri      |                  |                   |
| pglib_opf_case179_goc      |                  |                   |
| pglib_opf_case2383wp_k     |                  |                   |
| pglib_opf_case3120sp_k     |                  |                   |
| pglib_opf_case2853_sdet    |                  |                   |
| pglib_opf_case6470_rte     |                  |                   |
| pglib_opf_case30_fsr       |                  |                   |
| pglib_opf_case2746wop_k    |                  |                   |
| pglib_opf_case24_ieee_rts  |                  |                   |
| pglib_opf_case2746wp_k     |                  |                   |
| pglib_opf_case13659_pegase |                  |                   |
| pglib_opf_case14_ieee      |                  |                   |
| pglib_opf_case2736sp_k     |                  |                   |
| pglib_opf_case6495_rte     |                  |                   |
| pglib_opf_case6468_rte     |                  |                   |
| pglib_opf_case57_ieee      |                  |                   |

| case                       | iterations_ipopt | iterations_knitro |
|:-:|:-:|:-:|
| pglib_opf_case500_tamu     |                  |                   |
| pglib_opf_case3375wp_k     |                  |                   |
| pglib_opf_case6515_rte     |                  |                   |
| pglib_opf_case118_ieee     |                  |                   |
| pglib_opf_case30_as        |                  |                   |
| pglib_opf_case1888_rte     |                  |                   |
| pglib_opf_case4661_sdet    |                  |                   |
| pglib_opf_case10000_tamu   |                  |                   |
| pglib_opf_case2868_rte     |                  |                   |
| pglib_opf_case3012wp_k     |                  |                   |
| pglib_opf_case162_ieee_dtc |                  |                   |
| pglib_opf_case1951_rte     |                  |                   |
| pglib_opf_case73_ieee_rts  |                  |                   |
| pglib_opf_case5_pjm        |                  |                   |
| pglib_opf_case240_pserc    |                  |                   |
| pglib_opf_case89_pegase    |                  |                   |
| pglib_opf_case2316_sdet    |                  |                   |
| pglib_opf_case2737sop_k    |                  |                   |
| pglib_opf_case200_tamu     |                  |                   |
| pglib_opf_case588_sdet     |                  |                   |
| pglib_opf_case2848_rte     |                  |                   |
| pglib_opf_case2869_pegase  |                  |                   |
| pglib_opf_case2000_tamu    |                  |                   |
| pglib_opf_case9241_pegase  |                  |                   |
| pglib_opf_case1354_pegase  |                  |                   |
| pglib_opf_case30_ieee      |                  |                   |
| pglib_opf_case300_ieee     |                  |                   |
| pglib_opf_case3_lmbd       |                  |                   |
| pglib_opf_case39_epri      |                  |                   |
| pglib_opf_case179_goc      |                  |                   |
| pglib_opf_case2383wp_k     |                  |                   |
| pglib_opf_case3120sp_k     |                  |                   |
| pglib_opf_case2853_sdet    |                  |                   |
| pglib_opf_case6470_rte     |                  |                   |
| pglib_opf_case30_fsr       |                  |                   |
| pglib_opf_case2746wop_k    |                  |                   |
| pglib_opf_case24_ieee_rts  |                  |                   |
| pglib_opf_case2746wp_k     |                  |                   |
| pglib_opf_case13659_pegase |                  |                   |
| pglib_opf_case14_ieee      |                  |                   |
| pglib_opf_case2736sp_k     |                  |                   |
| pglib_opf_case6495_rte     |                  |                   |
| pglib_opf_case6468_rte     |                  |                   |
| pglib_opf_case57_ieee      |                  |                   |

