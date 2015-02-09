#Practicals 
#*UNDER CONSTRUCTION*

## Contents   
1. **Simulations 101**    
1.1. Create empty MS  
1.1.1. **makems**  
1.1.2. **simms**  
1.2. Create Sky Model  
1.3. MeqTrees  
2. Imaging
3. **Corrupting and Calibrating Visibilities**  
4. **Beam me up**  
5. **Inteferometry Scripting**  
5.1. Pyxis  

## Simulations 101
When doing simulations the fisrt step is to create an empty measurement set (MS). The simulated data will be stored in the this MS.  
In this section we introduce the **makems** and **simms** (CASA based) tools. Both these tools require a list of antenna positions for the observatory for which you want to simulate data. **makems** requires these positions to be in [*CASA Table*](http://casa.nrao.edu/docs/CasaRef/table-Module.html) format, while **simms** also allows *ASCII* files. Lets start with **makems**

### makems
The observation settings for the MS are given to **makems** via a configuration file such as the one bellow; find the same file [here](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac01/makems_config.cfg).  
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
`MSName=makems_meerkat_m30_4h60s.MS`  
`MSDesPath=. # Where to save MS`  
`NParts=1`  
`WriteImagerColumns=True # include imaging columns; {MODEL,CORRECTED}_DATA`  
`WriteAutoCorr=True # Include autocorrelations`  

Then simply run `$ makems makems_config.cfg` and you are **almost** good to go 
(ensure that you have the file [MeerKAT64_ANTENNAS](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/MeerKAT64_ANTENNAS.zip) 
in your working directory). If the run was successful, you should see a file *makems_meerkat_m30_4h60s.MS_p0* 
(Oleg Smirnov knows the reason for the p0 suffix), now rename this file *makems_meerkat_m30_4h60s.MS*; 
running **makems** may also produce other files with suffixes .gds and .vds, you can delete these files. 
If you have **pyxis** installed on your machine you can easily plot the uvcoverage by running  
`$ pyxis makems_meerkat_m30_4h60s.MS ms.plot_uvcov`.

### simms
**simms** requires CASA (version >= 4.22). Find **simms** [here](http://github.com/SpheMakh/simms.git).  
To make the same MS as above, run (see `$ simms --help` for more info):
`$ simms -T meerkat -l simms_meerkat_m30 -st 4 -dt 60 -ih -2 -f0 1.4GHz -df 10MHz -nc 1 -dir J2000,0deg,-30deg MeerKAT64_ANTENNAS`  
Then run `$ pyxis makems_meerkat_m30_4h60s.MS ms.plot_uvcov` to see the uvcoverage.  

See this [notebook](http://nbviewer.ipython.org/github/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac01/sims_declination.ipynb) for an illustration of how the uv-coverage is affected by the declination.

### Create sky model  
Now that we have an empty MS, we need a sky model from which to predict the visibilities to fill this MS. Lets make a singlesource model; copy and paste the lines below into a file (name it mysky.txt).  
>`#format:name rad_d dec_d i emaj_s emin_s pa_d`  
>`S1 0 -30 1 0 0 0`  

The model has a 1Jy point source at ra,dec=0,-30 degrees. 

## Predicting Visibilities
We are finally ready to fill the empty MS with visibilities. We will use **MeqTrees** to achieve this.  
Open the *MeqBrowser* (`$ meqbrowser`), start a *MeqServer* (press start) and load a simulation *TDL script* ; `TDL -> Load TDL Script -> Cattery/Siamese/turbo-sim.py`.  
Lets set the compile time options:
![Compile time options](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac01/images/sim101_cto.png)

Sometimes useful to look at bookmarks; Select `Bookmarks -> Output visibilities:inspector plot`. 
To run the simulation press `Run simulation` button in the *TDL Jobs and Runtime Options* window. 
A panel with the visibilities for all the baselines should appear on the right (see screenhot below).

![vis_insp](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac01/images/sim101_vis.png)

Lets go back to the previous window. Select `TDL Exec`, expand `Imaging options` 
in the window and set options as in the screenshot below, then press `Make a dirty image`. 
![Imaging](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac01/images/sim101_image.png)

After a few seconds, a tigger window should pop-up with the image. Then to make a clean image, expand `Make a clean image` then press the `Make a clean image` button. Below are the dirty and clean images from the simulation.
 

| Dirty Map | Clean Map |  
|----|----|    
![dirty_image](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac01/images/sim101_dirty.png) | ![clean_image](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac01/images/sim101_clean.png) |

## Imaging
## Corrupting and Calibrating Visibilities
For simulations to be useful, they must include the propergation and instrumental effects that corrupt radio signals. 
These corruptions mainly fall into two classes. First, we have direction independent effects (DIEs), 
which include reciever gains and phase errors induced by the troposphere. 
Then, we have direction dependent effects (DDEs). These effects vary across the sky; 
the primary beam gain is an example of such an effect.

The general measurement equation of a radio interferometer can be written as:  
` V_{pq} = \mathbf{G}_p(\sum _s \mathbf{E}_{sp} X_{spq} \mathbf{E}_{sq}^H)\mathbf{G_q^H} `   
where **G** represents all direction independent effects, **E** represents all the direction dependent effects and *X* is the sky coherency. This is the equation we will be solving when we are calibrating.

### Thermal Noise
As you may have seen in the [fundamentals lecture](link_to_fundamentals_lecture) the noise per visibility (real and imaginary) is given by $\sigma_{\text{vis}}=\sqrt{SEFD/(2\Delta\mu\Delta t)}$, from this equation it is evident that the thermal noise can be driven arbitrarily low by observing for longer. Below we show a series of images as the visibility noise is increased. 
![noisy1](link1) ![noisy2](link2) ![noisey3](link3) ![noisy4](link4)

### Complex receiver gains
This section demonstrates the calibration principle in a very simple way. We will simulate an observation of a central point source, 
then fake some gain variations on the observation and examine the difference. Finally we will solve for these gain drifts and remove them.

In this case, the RIME reduces to:  
` V_{pq} = \mathbf{G}_p X_{pq} \mathbf{G_q^H} `



We will again use `turbo-sim.py` to simulate a point source at the phase centre, but this time we add gain errors.
![sim_gain](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac02/images/cal101.png)
The figure bellows shows the gains for each antenna. 
![sim_vis_insp](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac02/images/g_jones.png)

Now lets see how good our G-Jones calibration was.  

|No G-Err | With G-Err | After G-Cal |  
|--------|------------|-----------|  
 ![sim_vis](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac02/images/sim_vis.png) | ![sim_gain_insp](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac02/images/g_vis.png) | ![sim_gain_insp](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac02/images/cal_vis.png) |  
That is pretty good!


## Direction Dependent Effects
The single component model we have been using thus far is not edeqaute to illustrate DDE effects, 
so lets use something a bit more interesting. Find the sky model [here](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac02/images/bright2deg.lsm.html.lsm.html))  

This is a 2 square degree field containing 102 sources. Lets start by tagging sources we will be using for the calibration (tagging sources in Tigger model is covered [here](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/ipython-notebooks/tigger-cheatsheet.ipynb)). Tag all sources with brightness greater than 20mJy *G* --these sources will be used for gain calibration.  Then add *dE* tag to sources with brightness greater than 0.5Jy -- these will be corrected for DDEs.  

This is the plan for this section:  
1. Create an empty MS
2. Simulate the sky model into MS (into DATA column)
2.1. Add noise
2.2. Add Gain errors
2.3. Add pointing errors (analytic WSRT cos3 beam)
3. Image (DATA) 
4. Do a DIE calibration and Image
5. Do a DDE calibration, while also applying DIE solutions and Image
6. Image

| Sim TDL P1  | Sim TDL P2 |  
|-----|-----|  
|![simp1](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac03/images/dde_sim1.png) | ![simp2](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac03/images/dde_sim2.png)|  


| After **G** Cal with beam P1 | After **G** Cal with beam P2 | After **G+dE** Cal without beam |               
|-----|-----|----|
|![cal_gcal_wb1](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac03/images/dde_gcal_wb1.png) | ![dde_gcal_wb2](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac03/images/dde_gcal_wb2.png)| ![dde_dE](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac03/images/dde_cal_dE.png) |


|Simulated visibilities | After **G** Cal. With beam | After **G** Cal without beam | After **G+dE** Cal without beam|  
|----|----|-----|---|
| ![sim_vis](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac03/images/dde_in_gwb.png) | ![gcal_vis](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac03/images/dde_out_gwb.png) | ![gcal_nb](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac03/dde_out_gnb.png) | ![dEcal_nb](https://github.com/ratt-ru/ratt-interferometry-course/blob/master/practicals/prac03/dde_out_dEnb.png) |


## Interferometry Scripting (Pyxis)
In this section we will write a pipeline that performs the steps described in the previous section. This section also serves as an introduction to Pyxis. Find the pipeline [here](https://gist.github.com/SpheMakh/90ae62873fde116ca3b7)

### Siyabonga
