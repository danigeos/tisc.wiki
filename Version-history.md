  v1.0 (1994) Proto-model or numerical algorithm to calculate thin plate
    elastic and viscoelastic flexure in 3D.

  v2.0 (1995) Moving tectonic loads implemented.

  v3.0 (1995) Thrust loading, surface processes and sediment deformation
    implemented.

  v3.1 (1996,97) Improvement on surface transport accounting for lakes and
    river power law. Arbitrary cross sections of model are now possible.
    Comments allowed in  files interpolated with modes other than 4.

  v3.2 (Sept.1999) Completely trustful river transport including lake
    deposition. '*.RIV' input file is now read to  determine the rivers that
    are required to exit at initial time  (initial topo is changed to fit to
    this rivers). Change in param. file keeping compatibility with 3.1.
    Parameters are now read in any order and non of them is required in the
    '.PRM'  file. This will allow to keep compatibility easily in future
    versions. Moreover, now is possible to resume a model that was stopped,
    which  will allow more freedom to change parameters during execution
    avoiding new input files (option -F);

  v3.3 (Feb.2000) Inclusion of evaporation in lakes and occurrence of
    underburden (non overflown) lakes. New output files for lake '*.lak'
    and river basin information '*.bas'.

  v4.0 (Jul.2000) Time dependence of sea level (*.SLV) and  definition of the
    horizons to be marked (*.REC). Change in load input files
    (*.CRG-->*.LOAD-->*.UNIT): Faults  cut sediments; Each unit can  have
    different erodibility. Drainage  including lake evaporation WORKS!!! Thin
    sheet units with dynamic  deformation.  Different BCs available for
    erosion. (Jan.2002) A constant porosity P is assumed for  the sediments, so
    that denssedim is the total mean density: densedim =
    P*1020+(1-P)*bulkdensity (water contributes as load, but not as detritic
    mass). Tracking of new users.

  v4.1 (Sept. 2002) Node edition through file  '*.NDEF'. Isostatic effect of
    the weight of lake water. Landsliding. Willgoose's fluvial incision model.
    Files *.H0 and *.W0 are now called *.ZINI and *.WINI, respectively.
    Orographic precipitation following Roe et al. 2003. (Feb. 2004) Glaciar ice
    flow and glaciar erosion and transport (Knap et al., ; Braun et al., 2001).

  v4.2 (Nov.2004) Change of name to TISC (the command is 'tisc').

  TISC_2007-07-24 Change in version nomenclature. Debug of drainage network
    calculation, now very robust even with evaporation. Parameters
    switch_debug and switch_verbose now joint into verbose_level.

  TISC_2012-08-29
    Corrected bug in file tisc.c, line 108, it now reads
  	dy=(ymax-ymin)/(Ny-1).
    New river erosion models added. Channel width explicitly accounted.
    Change in output extensions that differ only in case from inputs,
    auch as '*.eet' -> '*.eeth' and '*.PFL' -> '*.PRFL'. This is to avoid
    conflict in Mac computers.
    Successfully compiled for Mac IOS 10.7.5
    (2013) Orographic precipitation implemented following a conservative
    scheme  (runoff=precipitation-evaporation).

  TISC_2014-03-25
    Erosion boundary conditions 0 and 1 are swapped.
    Erosion model #6 now smoothly transits through eq_transport_capacity=0.

  TISC_2014-05-24
    Corrected bug in calculation of lake-water weight. 
    Corrected bug in lake splitting during evaporation.
    Corrected bug in smoothing orographic precipitation.
    Graphic scripts now distiguish old sediment in cross section.
    Constant-rate scheme for erosion/sedimentation (see Ksedim & Keroseol 
    in '*PRM').
    Improved sediment deformation. 'deform_sed' parameter added.

  TISC_2014-06-13
    cuthrz accepts now hrz files with up to 120 horizons.

  TISC_
    Average erodibility is now calculated for the shallowest meters of bedrock.
    Chi is written in column 8 of *.bas. 
