  TISC is written in C under Linux. Check the file ./tisc/README for details on compilation. Check the FAQ section below in this document. TISC requires GMT4 to generate graphic output. Also install either graphicsmagick or imagemagick for -Pc option. Other commands recommended are: bc, xv (xview), gv (ghostview).

To install TISC:

* Uncompress and untar the file containing TISC using the unix command

	'gunzip -c tisc.tar.gz | tar -xvf -'

 this will create directory 'tisc/' in your current directory.

* Modify compiling options by editing 'tisc/config.mk' and 'tisc/src/Makefile'.

* Compile typing 'make' in the main directory. This will create the executable tisc in the tisc/bin/ directory. You should then put tisc/bin/ and tisc/script/ in your shell path.

* Optionally install GMT free-ware software (used for graphic output) and put its bin/ directory in your path. This should work:
	sudo apt-get update
	sudo apt-get install gmt ksh csh tofrodos

* Try examples of running TISC going to directory 'tisc/demo/'. This will allow you to be sure that the code is working properly. Check that the graphic output is correctly produced in the postscript output files (*.ps)

* Read the 'doc/tisc.info.txt' file to know more about how to use TISC.