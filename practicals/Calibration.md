## Corrupting and Calibrating Visibilities
For simulations to be useful, they must include the propagation and instrumental effects that corrupt radio signals. 
These corruptions mainly fall into two classes. First, we have direction independent effects (DIEs), 
which include receiver gains and phase errors induced by the troposphere. 
Then, we have direction dependent effects (DDEs). These effects vary across the sky; 
the primary beam gain is an example of such an effect. Calibration is covered in this [lecture](https://github.com/ratt-ru/ratt-interferometry-course/tree/master/lectures/calibration)

### Radio interferometry measurement equation
For a sky containing sources *s*={*s<sub>1</sub>, s<sub>2</sub>, ...*}, the visibilities observed by baseline *pq* are given by:  

 V<sub>pq</sub> = **G**<sub>p</sub> (Σ<sub>s</sub> **E**<sub>sp</sub> X<sub>spq</sub> **E**<sub>sq</sub><sup>H</sup>) **G**<sub>q</sub><sup>H</sup>   

where **G** represents all direction independent effects, **E** represents all the direction dependent effects and *X* is the sky coherency.

### Complex receiver gains
This section demonstrates the calibration principle in a very simple way. We will simulate an observation of a central point source, 
then fake some gain variations on the observation and examine the difference. Finally we will solve for these gain drifts and remove them.

In this case, the RIME reduces to:  

V<sub>pq</sub> = **G**<sub>p</sub> X<sub>pq</sub> **G**<sub>q</sub><sup>H</sup>  

We will again use `turbo-sim.py` to simulate a point source at the phase centre, but this time we add gain errors.
![sim_gain](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac02/images/cal101.png)
The figure bellows shows the gains for each antenna. 
![sim_vis_insp](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac02/images/g_jones.png)

Now lets see how good our G-Jones calibration was.  

|No **G** Err | With **G** Err |After **G** Cal |  
|--------|------------|-----------|  
 ![sim_vis](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac02/images/sim_vis.png) | ![sim_gain_insp](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac02/images/g_vis.png) | ![sim_gain_insp](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac02/images/cal_vis.png) |  
That is pretty good!


## Direction Dependent Effects
The single component model we have been using thus far is not adequate to illustrate DDE effects, 
so lets use something a bit more interesting. Find the sky model [here](practicals/prac02/images/bright2deg.lsm.html.lsm.html))  

This is a 2 square degree field containing 102 sources.

This is the plan for this section:

1. Create an empty MS  
2. Simulate the sky model into MS (into DATA column)  
2.1. Add noise  
2.2. Add pointing errors (analytic WSRT cos3 beam)  
3. Calibrate  
3.1. Do a **G** calibration  with the primary beam.  
3.2. Do a **G** calibration  without the primary beam.  
3.3. Do a **G+dE** Calibration without the primary beam (dEs will only be applied to sources with I>0.05)  

Screenshots of the simulation TDL options are below.

| Sim TDL P1  | Sim TDL P2 |  
|-----|-----|  
|![simp1](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac03/images/dde_sim1.png) | ![simp2](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac03/images/dde_sim2.png)|  

Screenshots of the calibration TDL options are below.

| Cal TDL P1 | Cal TDL P2 | Cal TDL (dE)|
|-----|-----|----|
|![cal_gcal_wb1](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac03/images/dde_gcal_wb1.png) | ![dde_gcal_wb2](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac03/images/dde_gcal_wb2.png)| ![dde_dE](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac03/images/dde_cal_dE.png) |

Lets look at the visibilities. The last two results are with E-Jones turned off.

|Simulated visibilities |**G** With beam | **G** without beam |**G+dE** without beam|  
|----|----|-----|---|
| ![sim_vis](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac03/images/dde_in_gwb.png) | ![gcal_vis](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac03/images/dde_out_gwb.png) | ![gcal_nb](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac03/images/dde_out_gnb.png) | ![dEcal_nb](https://github.com/ratt-ru/ratt-interferometry-course/raw/master/practicals/prac03/images/dde_out_dEnb.png) |

