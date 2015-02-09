## Interferometry Scripting (Pyxis)
In this section we will write a pipeline that performs the steps described in the last section of [Calibration 101](Calibration). This section also serves as an introduction to Pyxis.  

Pyxis is a set of Python-based scripting services that is meant to simplify the process of making data reduction and simulation scripts, using MeqTrees and other diverse bits of software. Pyxis scripts are essentially Python scripts, with extra convenience features provided by the Pyxis framework\footnote{Pyxis borrows interface ideas from, among others, the Perl language, casapy, pybdsm, etc.}. Pyxis scripts can be run from the command line, or interactively via ipython. Skeem through the ["documentation"](https://github.com/ska-sa/pyxis/blob/master/Pyxis/doc/pyxis-intro.tex) before you continue. 

### Lock and Load
First thing to do is import Pyxis and the modules we will need for our pipeline  
```
import Pyxis
# once Pyxis is loaded, ms,mqt, im, lsm, std,stefcal become available
import ms # ms module
import imager # LWIMAGER wrap
import mqt # meqtree-pipeliner wrap
import stefcal # self calibration module 
from Pyxis.ModSupport import * # I'll make a note whenever I use something from here
```

Lets set up how we want our output to be structured
```
DESTDIR_Template = 'plots-${OUTDIR>/}${MS:BASE}' # images will be sent to this directory
OUTFILE_Template = '${DESTDIR>/}${MS:BASE}${_s<STEP}${_<LABEL}' # prefix for output from pipeline
LOG_Template = lambda : II('log-${DESTDIR>/}${MS:BASE}_pyxis.txt') if OUTDIR!='.' else II('log-${MS:BASE}_pyxis.txt') 
```
define some globals
```
LSM = 'bright2deg.lsm.html'
MS = 'kat7_8h30s.MS'
```
I want to add documentation for the globals I'll define bellow, so I use the `define` funtion from `Pyxis.ModSupport`  
```
define("MS_REDO",True,"Remake MS if it already exists")
define("OBSERVATORY","kat-7","Observatory")
define("ANTENNAS","KAT7_ANTENNAS","Antenna table") 

# Lets also define some MeqTrees related variables

define("CATTERY",os.environ['MEQTREES_CATTERY_PATH'],"Cattery path")
TURBO_SIM = II('$CATTERY/Siamese/turbo-sim.py')
STEFCAL = II('$CATTERY/Calico/calico-stefcal.py')
define("TDLCONF","tdlconf.profiles","TDL configuration file")
define("SIMSEC","sim","Simulation section in TDL profile")
define("CALSEC","stefcal","Calibration section in TDL profile") 
```

Finally, lets set up the the imaging parameters
```
imager.npix = 1024
imager.cellsize = '30arcsec'
imager.stokes = 'I'
imager.niter = 1000
imager.weight = 'uniform' 
```

Now, we are ready to define functions that will simulate, calibrate and image data. I'll only discuss the function that simulates visibilities into a measurement set, given a sky model. The rest of the pipeline can be found [here](https://gist.github.com/SpheMakh/90ae62873fde116ca3b7).

