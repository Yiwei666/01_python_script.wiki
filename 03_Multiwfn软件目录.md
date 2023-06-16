### multiwfn 软件目录



* Viewing orbitals (main function 0)
* Calculate properties at a point (main function 1)

* Topology analysis (main function 2)

* Plotting curve map for real space functions (main function 3) 3), including promolecular and deformation properties

* Plotting plane map for real space functions (main function 4) 4), including promolecular and deformation properties

* CalculatCalculating grid data and plotting isosurface map for real space functions (main function 5), including promolecular and deformation properties. Note that in the case of nonorthogonal cell, isosurface map cannot be correctly plotted in Multiwfn, however you can export the grid data as cube file and then visualize it in VMD and VESTA

* Hirshfeld charge, CM5 charge, 1.2*CM5 charge, Mulliken population, Löwdin population, various modified Mulliken populations, PEOE charge, EEM charge (in main function 7), and AIM charge (via basin analysis module)

* Mulliken, Stout-Politzer and SCPA orbital composition analyses, including showing fragment contributions (subfunctions 1~6 in main function 8)

* Mayer bond order, multicenter bond order, Wiberg bond order, Mulliken bond order and its decomposition analysis, orbital occupancy-perturbed Mayer bond order (in main function 9)

* Plotting TDOS TDOS, PDOS, OPDOS, LDOS and MO-PDOS (main function 10)

* Orbital localization by Pipek Mezey method (main function 19)

* Visualization analyses of weak interactions (IGMH, IRI, RDG, DORI)

* Electronic excitation analyses: Electron hole analysis (hole and electron distributions, transition density and transition dipole moment density density, various indices that irrelevant to centroids), NTO analysis, generate natural orbitals of specific excited states, "Check, modify and export configuration coefficients of an excitation", print major MO transitions in all excited states

键级分析（9），



***


```
主页：  

 0 Show molecular structure and view orbitals  
 1 Output all properties at a point       2 Topology analysis   
 3 Output and plot specific property in a line  
 4 Output and plot specific property in a plane   
 5 Output and plot specific property within a spatial region (calc. grid data)   
 6 Check & modify wavefunction   
 7 Population analysis and calculation of atomic charges   
 8 Orbital composition analysis           9 Bond order analysis   
 10 Plot total DOS, partial DOS, OPDOS, local DOS and photoelectron spectrum   
 11 Plot IR/Raman/UV-Vis/ECD/VCD/ROA/NMR spectrum   
 12 Quantitative analysis of molecular surface   
 13 Process grid data (No grid data is presented currently)   
 14 Adaptive natural density partitioning (AdNDP) analysis   
 15 Fuzzy atomic space analysis   
 16 Charge decomposition analysis (CDA) and plot orbital interaction diagram   
 17 Basin analysis                       18 Electron excitation analysis   
 19 Orbital localization analysis        20 Visual study of weak interaction   
 21 Energy decomposition analysis        22 Conceptual DFT (CDFT) analysis   
 23 ETS-NOCV analysis                    24 (Hyper)polarizability analysis   
 25 Electron delocalization and aromaticity analyses   
 100 Other functions (Part 1)            200 Other functions (Part 2)   
 300 Other functions (Part 3)      
```

***
```
9

            ================ Bond order analysis ===============
 -1 Define fragment 1 and 2 for options 1,3,4,7,8,10 (to be defined)
 0 Return
 1 Mayer bond order analysis
 2 Multicenter bond order analysis
 -2 Multicenter bond order analysis in NAO basis
 3 Wiberg bond order analysis in Lowdin orthogonalized basis
 4 Mulliken bond order (Mulliken overlap population) analysis
 5 Decompose Mulliken bond order between two atoms to orbital contributions
 6 Orbital occupancy-perturbed Mayer bond order
 7 Fuzzy bond order analysis (FBO)
 8 Laplacian bond order (LBO)
 9 Decompose Wiberg bond order in NAO basis as atomic orbital pair contribution
 10 Intrinsic bond strength index (IBSI)
 11 AV1245 index (approximate multicenter bond order for large rings) and AVmin

```









