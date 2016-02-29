  The screen output while TISC runs shows a number of statistics
  including the balance  of water, sediment and vertical force over the entire
  model domain. Total rain in the  model must equal total evaporation plus water
  exiting the model through the boundaries. Except for the effect of the
  boundary condiditions, the flexural restitutive force must equal the total
  load. This can be checked in the screen output at each time step, for example:
<<--
`T= 9.5000 My`
  `2D prof. :  max =     799.8 m     min =    -531.8 m`
  `topogr.  :  max= 2179.1 m	min= 0.0 m	vol=1.18e+12 m3`
  `load: -2.28e+17 N   restit_force: -9.68e+15 N`
  `deflect. :  max= 114.8 m	min= -18800.3 m	vol=-7.25e+12 m3`
  `precipit :  max= 0.3 m/yr	min= 0.1 m/yr	integr=5.40e+10 m/yr*m2`
  `evaporat.:  max= 0.0 m/yr	min= 0.0 m/yr	integr=0.00e+00 m/yr*m2`
  `rain_now : +2.75e+02 m3/s  evap_wat: +0.00e+00 m3/s outp_water: +2.75e+02 m3/s`
  `lake 1/3 : 1.68e-04 km3 3.24e+00 km2   10 m  -22,20  1 out @ -23,20 40.5 m3/s`
  `river max:    54.72 m3/s     9.46 kg/s @  -26.0,-20.8 km, 0.1 m`
  `topo_diff_eros_max=    -1.10 mm/yr    sedim_max:     0.53 mm/yr`
  `eros_nosd: +9.44e+15 N     sedim_inc: -2.91e+13 N   outp_seds:   +9.47e+15 N  `
  `eros-sed.:  max= 1.62 mm/yr	min= -0.53 mm/yr	difference=1.67e+06 m3/yr`
  `sediment vol: 4.09e+03 km3`
-->>

  At the final time step, a list of the generated units is shown including 
  their properties:  
<<--
2 units:
No. Density Age Volume Surf.  Vel_x Vel_y Shft_x Shft_y erosL
     kg/m3  My  1e3km3 1e3km2 km/My km/My   km     km    [m] 
 1:  2200   5.0    0.0   0.6   0.0   0.0    0.0    0.0 6.0e+04  S
 0:  2200   0.0    0.0   0.8   0.0   0.0    0.0    0.0 6.0e+04  S  1st unit
 -:  2850   0.0    -     -     0     0      0      0   1.2e+05  -  basement
-->>

  Output files contain the information required for graphic output, and have a
  lowercase extension:
  'project.hrz'	Final geometry of all units (elevat./depth of all the horizons).
  'project.xyzt' Isostatic (flexural) subsidence (deflection w) along  time.
  'project.all'	Binary file with all the information to resume the model (see
		  -F option). Valid for checkpointing purposes.
  'project.xyw'	Drainage network. Mass transport rate. Type of node ('R'=river;
		  'L' for lake; 'E' for lake outlet; 'S'
		  for sea).
		Column #1 x(km) 
		Column #2 y(km) 
		Column #3 water(m3/s) 
		Column #4 sed[kg/s] 
		Column #5 type 
		Column #6 topo[m] 
		Column #7 x-to 
		Column #8 y-to 
		Column #9 topo-to 
		Column #10 precipt[mm/y] 
		Column #11 ice_thick[m] 
		Column #12 ice_sed_load[m]
  'project.bas'	Similar to the previous, but sorting the nodes hierarchically 
		  according to hydrographic (sub)basins. Within each basin,
		  nodes are sorted downstream (every entry drains to another
		  entry listed later in the file. 
		Column #1 x[km] 
		Column #2 y[km]
		Column #3 dischg[m3/s]
		Column #4 masstr[kg/s] 
		Column #5 type
		Column #6 topo[m]
		Column #7 length[km] Length along channel from river mouth.
		Column #8 x-to
		Column #9 y-to
		Column #10 topo-to[m]
		Column #11 length-to[km]
		Column #12 eros[m/My]
		Column #13 level
		Column #14 nodes_above
  'project.lak'	Lake information.
  'project.st'	Total erosion/sedimentation and present rate (in equivalent
		  meters of denscrust).
  'project.eeth' interpolated values for elastic thickness entered via '*.EET'
  'project.vel' Velocity and viscosity distribution from the thin-sheet unit.
  'project.pfl'	Cross section along path defined in *.PRFL
  'project.ps'	Postscript file produced using GMT software. TISC runs the
		  shell  script tisc.gmt.job at the end of the run in order to
		  produce  this postscript. This postscript produced with GMT 4.0 software (Wessel & Smith, 1995,
  http://www.soest.hawaii.edu/soest/gmt.html) (using unix scripts:
  './tisc/script/tisc.*.gmt.job'), with graphics of results of TISC:
  	  .Topography
  	  .Lithospheric deflection
  	  .River drainage network
  	  .Sediment thickness
  	  .Uplift rate
  	  .Cross section
  The GMT and shell commands generating this image are always searched by TISC
  in a file named tisc.gmt.job in the user's path. The original is located at
  tisc/script, so put that directory in your path. If you want to change the
  graphic output then make a copy of it in your current project directory and
  TISC will find it first there (if '.' is placed before tisc/script in your
  path. You can also use a symbolic link to any of the other scripts in the
  tisc/script directory. Experiment.
