### Real space functions supported by Multiwfn
---
```
• Electron density
• Gradient norm of electron density
• Laplacian of electron density
• Value of orbital wavefunction
• Electron spin density
• Hamiltonian kinetic energy density K(r)
• Lagrangian kinetic energy density G(r)
• Electrostatic potential from nuclear / atomic charges
• Electron localization function (ELF) defined by Becke and the one defined by Tsirelson
• Localized orbital locator (LOL) defined by Becke and the one defined by Tsirelson
• Local information entropy
• Electrostatic potential (ESP)
• van der Waals potential
• Reduced density gradient (RDG) with/without promolecular approximation
• sign(22) (product of the sign of the second largest eigenvalue of electron density Hessian matrix and electron density) with/without promolecular approximation
• Exchange-correlation density, correlation hole and correlation factor
• Average local ionization energy (ALIE)
• Source function
• Interaction region indicator (IRI) and IRI-
• Electron delocalization range function EDR(r;d) and orbital overlap distance function D(r)
• The gg function defined in Independent Gradient Model (IGM) and IGM based on Hirshfeld partition (IGMH)

```

### Functions available for analyzing periodic wavefunction（P50）
---
* Viewing orbitals (main function 0)
* Calculate properties at a point (main function 1)

* Topology analysis (main function 2)

* Plotting curve map for real space functions (main function 3) 3), including promolecular and deformation properties

* Plotting plane map for real space functions (main function 4) 4), including promolecular and deformation properties

* Calculating grid data and plotting isosurface map for real space functions (main function 5), including promolecular and deformation properties. Note that in the case of nonorthogonal cell, isosurface map cannot be correctly plotted in Multiwfn, however you can export the grid data as cube file and then visualize it in VMD and VESTA

* Hirshfeld charge, CM5 charge, 1.2*CM5 charge, Mulliken population, Löwdin population, various modified Mulliken populations, PEOE charge, EEM charge (in main function 7), and AIM charge (via basin analysis module)

* Mulliken, Stout-Politzer and SCPA orbital composition analyses, including showing fragment contributions (subfunctions 1~6 in main function 8)

* Mayer bond order, multicenter bond order, Wiberg bond order, Mulliken bond order and its decomposition analysis, orbital occupancy-perturbed Mayer bond order (in main function 9)

* Plotting TDOS TDOS, PDOS, OPDOS, LDOS and MO-PDOS (main function 10)

* Orbital localization by Pipek Mezey method (main function 19)

* Visualization analyses of weak interactions (IGMH, IRI, RDG, DORI)

* Electronic excitation analyses: Electron hole analysis (hole and electron distributions, transition density and transition dipole moment density density, various indices that irrelevant to centroids), NTO analysis, generate natural orbitals of specific excited states, "Check, modify and export configuration coefficients of an excitation", print major MO transitions in all excited states

键级分析（9），


### Multiwfn 软件目录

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

### Mayer键级分析

***
```
9  （9 --> 1）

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


### 创建cp2k输入文件

***

```
100  （100 --> 2，快捷键输入 cp2k）

               ============ Other functions (Part 1) ============
 0 Return
 1 Draw scatter graph between two functions and generate their cube files
 2 Export various files (mwfn/pdb/xyz/wfn/wfx/molden/fch/47/mkl...) or generate input file of quantum chemistry programs
 3 Calculate molecular van der Waals Volume
 4 Integrate a function in whole space
 5 Show overlap integral between alpha and beta orbitals
 6 Monitor SCF convergence process of Gaussian
 8 Generate Gaussian input file with initial guess from fragment wavefunctions
 9 Evaluate interatomic connectivity and atomic coordination number
 11 Calculate overlap and centroid distance between two orbitals
 12 Biorthogonalization between alpha and beta orbitals
 13 Calculate HOMA and Bird aromaticity index
 14 Calculate LOLIPOP (LOL Integrated Pi Over Plane)
 15 Calculate intermolecular orbital overlap
 17 Generate Fock/KS matrix based on orbital energies and coefficients
 18 Yoshizawa's electron transport route analysis
 19 Generate new wavefunction by combining fragment wavefunctions
 20 Calculate Hellmann-Feynman forces
 21 Calculate properties based on geometry information for specific atoms
 22 Detect pi orbitals, set occupation numbers and calculate pi composition
 23 Fit function distribution to atomic value
 24 Obtain NICS_ZZ value for non-planar or tilted system
```

```
2
 0 Return
                 Export system to various formats of files:
 1 Output current structure to .pdb file
 2 Output current structure to .xyz file
 3 Output current structure and atomic charges to .chg file
 4 Output current wavefunction as .wfx file
 5 Output current wavefunction as .wfn file
 6 Output current wavefunction as Molden input file (.molden)
 7 Output current wavefunction as .fch file
 8 Output current wavefunction as .47 file
 9 Output current wavefunction as old Molekel input file (.mkl)
 31 Output current structure to .cml file
 32 Output current wavefunction as .mwfn file
 33 Output current structure and cell information as .cif file
              Generate input file of quantum chemistry codes:
 10 Gaussian
 11 GAMESS-US
 12 ORCA         13 NWChem       14 MOPAC
 15 PSI4         16 MRCC         17 CFOUR
 18 Molpro       19 Dalton       20 Molcas
 21 Q-Chem
 25 CP2K         26 Quantum ESPRESSO      27 VASP (POSCAR)
```

```
25
 Hint: You can also input "cp2k" in the main menu to enter this function


 Note: Please mention Multiwfn and cite original paper of Multiwfn if you benefits from this function in your study, thank you!

 Input path for generating CP2K input file, e.g. C:\ltwd.inp
 If press ENTER button directly, will export to modify_SiP460-MOS-1_0.inp

 Generating KIND information...

 -11 Enter the interface for geometry operations
 -10 Return
 -9 Other settings
 -7 Set direction(s) of applying periodic boundary condition, current: XYZ
 -4 Calculate atomic charges, current: None
 -3 Set exporting cube file, current: None
 -2 Toggle exporting .molden file for Multiwfn, current: No
 -1 Choose task, current: Energy
  0 Generate input file now!
  1 Choose theoretical method, current: PBE
  2 Choose basis set and pseudopotential, current: DZVP-MOLOPT-SR-GTH
  3 Set dispersion correction, current: None
  4 Switching between diagonalization and OT, current: Diagonalization
  5 Set density matrix mixing, current: Broyden mixing
  6 Toggle smearing electron occupation, current: No
  7 Toggle using self-consistent continuum solvation (SCCS), current: No
  8 Set k-points, current: GAMMA only
 15 Toggle calculating excited states via TDDFT, current: No
-4
 Printing which kind of atomic charge?
 0 None
 1 Mulliken
 2 Lowdin
 3 Hirshfeld
 4 Hirshfeld-I
 5 Voronoi
 6 RESP
 7 REPEAT
```

### Mulliken电荷布居分析

***
```
7

      ============== Population analysis and atomic charges ==============
 -2 Calculate interaction energy between fragments based on atomic charges
 -1 Define fragment
 0 Return
 1 Hirshfeld atomic charge
 2 Voronoi deformation density (VDD) atom population
 5 Mulliken atom & basis function population analysis
 6 Lowdin atom & basis function population analysis
 7 Modified Mulliken atom population defined by Ros & Schuit (SCPA)
 8 Modified Mulliken atom population defined by Stout & Politzer
 9 Modified Mulliken atom population defined by Bickelhaupt
 10 Becke atomic charge with atomic dipole moment correction
 11 Atomic dipole corrected Hirshfeld atomic charge (ADCH) (recommended)
 12 CHELPG ESP fitting atomic charge
 13 Merz-Kollmann (MK) ESP fitting atomic charge
 14 AIM atomic charge
 15 Hirshfeld-I atomic charge
 16 CM5 atomic charge    -16 Generate 1.2*CM5 atomic charge
 17 Electronegativity Equalization Method (EEM) atomic charge
 18 Restrained ElectroStatic Potential (RESP) atomic charge
 19 Gasteiger (PEOE) charge
5

               ---------- Mulliken population analysis ----------
 -1 Choose output destination, current: Screen
 0 Return
 1 Output Mulliken population and atomic charges
 2 Output gross atomic population matrix and decompose it
 3 Output gross basis function population matrix and decompose it
 4 Output orbital contributions to atomic populations to atmpopdcp.txt
```



