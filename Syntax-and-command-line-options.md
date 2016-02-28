  tisc  project  -B<bound_type> -D[xmin/xmax/ymin/ymax] -d<dx>[/<dy>]
	-e<Kriv>[/<Kdif>] -F[<file>] -h[i|u|p|c] -l -M<lith_type>
	-N<Nx>[/<Ny>] -o -P[c[geom]] -p<rain>[/<Krain>] -Q<file>
	-q<param>=<value> -R<random_topo>[/<seed>] -r<e|c|i|m|a><dens>
	-s<solver> -T<eet> -t<i|f|d|e|v|r><time> -V[<level>]

  Options:
	'project' is the root name of model files (i.e., if modelname='test'
		then the parameters file will be 'test.PRM' and the first
		load 'test1.UNIT'. See their formats below. Make this always
		as the first parameter.
	'-B' Sets boundary conditions (see doc/template.PRM file).
	'-D' Set the model region (domain) [m].
	'-d' To set dx and dy grid cell dimensions.
	'-e' To set the constants of fluvial transport capacity [kg/m3] and
		diffusive transport [m2/a]. -e0 suppresses surface transport
		calculations.
	'-F' To continue (resume) a previous run by reading <file>. Default
		file_name is 'project.all'. If specified, <file> must be a
		binary file originally written by TISC in 'project.all' after
		completing a run. Put this option always *after* the project
		name in the command.
	'-f' Reformats the parameters file 'project.PRM' according to the
		present version (based on 'template.PRM').
	'-h' To show this information file. Append 'p' to print the default
		parameters file in stdout; 'c' to print a clean version of it.
		'u' to print an example of load file; 'i' (default) to print
		this help file.
	'-l' To artificially fill with sediment all lakes except sea.
	'-M' Sets the plate model: 0 means no isostasy; 1 elastic plate (with
		-T0 produces local isostasy); 2 for viscoelastic plate.
	'-N' To set Nx and Ny of gridding. Ny<Nx optimises computation time.
	'-o' Redirects standard output to file projectname.out.
	'-P' To produce a postscript graphic display using GMT. Append c to
		make it every time step and convert the PS files into GIF (uses
		the ImageMagick 'convert utility'). Append PS geometry (default
		is: -Pc"-trim -density 120", which crops the rectangle used and
		then saves it into GIF format with 120dpi.
	'-p' Sets the amount of runoff [l/m2/a]=[mm/a] and its pro-
		portionality with height [mm/a/km]. -p0 suppresses the
		hydrological calculations.
	'-Q' With this option TISC will just calculate the elastic deflection
		of <file> (3 columns: x[m],y[m],pressure[Pa]). Will write
		deflection to the standard output and exit the program.
	'-q' Sets any othe parameters value listed in ./tisc/doc/template.PRM
		file. <value> must be given in internal program units (usually
		IS).
	'-R' Add random noise to the initial topography between -random_topo/2
		and +random_topo/2. seed is an integer.
	'-r' Sets density of environment (e), crust (c), infill (i), mantle (m)
		or asthenosphere (a).
	'-s' Add 'm' to use 'mathlib' to solve the flexural equations.
	'-T' Sets elastic thickness to <eet_value>. 0 means local isostasy
		(faster calculation).
	'-t' Sets initial (i), final (f), increment (d), surface 	
		processes (e), viscous relaxation (v) or sediment-unit-record
		(r) times.
	'-V' Means verbose mode with additional run-time prints. Add '<level>'
		for additional i/o information. See doc/template.PRM file for
		level specification.

	See also the default parameter file: tisc/doc/template.PRM

	Examples:
		See examples in tisc/demo/README file and subdirectories 
		therein.
	
