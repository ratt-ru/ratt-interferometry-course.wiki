#Practicals 
#*UNDER CONSTRUCTION*

## Content   
1. **Simulations 101**    
1.1. Create empty MS  
1.1.1. MAKEMS  
1.1.2. SIMMS   
1.2. Create Sky Model  
1.3. MeqTrees  
1.4. Imaging
2. **Corrupting and Calibrating Visibilities**  
3. **Beam me up**  
4. **Inteferometry Scripting**  
4.1. The MeqTree pipeliener  
4.2. Pyxis  

## Simulations 101
When doing simulations, the fisrt is to create an empty measurement set (MS). The simulated data will be stored in the this MS. In this practical you will be introduced to the **MAKEMS** and **SIMMS** (CASA based) tools. Both these tools require a list of antenna positions for the observatory for which you want to simulate data. **MAKEMS** requires these positions to be in [*CASA Table*](http://casa.nrao.edu/docs/CasaRef/table-Module.html) format, while **SIMMS** also allows *ASCII* files. Lets start with **MAKEMS**

### MAKEMS
The observation settings for the MS are parsed to **MAKEMS** are via a configuration file such as the one bellow.  
`AntennaTableName=MeerKAT64_ANTENNAS # list of antenna positions (CASA table)`  
`NTimes=240 # number of integrations`  
`StepTime=60 # integration time in seconds`  
`StartFreq=1.4e9`   
`StepFreq=10e6`  
`NFrequencies=1`  
`NBands=1`  
`Declination=-30.0.0`  
`RightAscension=0:0:0`  
`StartTime=2011/11/16/15:00 # Must be carefully chosen in order to get a sensible uv-coverage`  
`MSName=meerkat_m30_4h60s.MS`  
`MSDesPath=. # Where to save MS`  
`NParts=1`  
`WriteImagerColumns=True # include imaging columns; {MODEL,CORRECTED}_DATA`  
`WriteAutoCorr=True # Include autocorrelations`  

Then simply run `$ makems makems_config.cfg` and you are **almost** good to go (ensure that you have the file [MeerKAT64_ANTENNAS](https://github.com/ratt-ru/ratt-interferometry-course/Practicals/MeerKAT64_ANTENNAS.zip) in your working directory). 

## Corrupting and Calibrating Visibilities
## Beam me up
## Interferometry Scripting
