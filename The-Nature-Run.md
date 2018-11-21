# **THE NATURE RUN**
You don't need to make your own initial conditions for the foercast only workflow. There is a built-in tool. So, after we build the workflow, we can jump right in and start the simulation.

## 1. Add reflectivity to the diag table.
`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-20181022/parm/parm_fv3diag`  
`vi diag_table`  
` "gfs_dyn",     "hs",          "hgtsfc",       "fv3_history",    "all",  .false.,  "none",  2`  
`+"gfs_dyn",     "reflectivity","refl",         "fv3_history",    "all",  .false.,  "none",  2`

## 2. Set up the nature run. 
`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-setup-exp`  
`vi run_NATURE.ksh`
* CDATE=2018091100
* EDATE=2018091800
* PSLOT="NATURE-${CDATE}-${EDATE}"
* RES=768 #768=13km #384=26km
* GFS_CYC=1 # 0=none; 1=00z only [default]; 2=00z & 12z; 4=all cycles
* fv3gfs="fv3gfs-20181022"

`ksh run_NATURE.ksh`  
`cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NATURE-2018091100-2018091800`  
`vi config.base`
* `export FHMAX_GFS_00=180`   [from 120 to 168 for week long forecast]
* `export FHOUT_GFS=1`        [from   3 to   1 for hourly output]
* `HPSS_PROJECT=emc-meso`
* `ICSDIR=/gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/$PSLOT/`
`rm -rf config.base.default`

## 3. Run it. 
### 3.a If the initial conditions were previously created and save on tape:
`cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS`  
`htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/FV3ICS/NATURE-2018091100-2018091800.tar NATURE-2018091100-2018091800`  
`ksh run.ksh`  
* 00 - gfsfcst  [3.5TB @ 1hrly @ C768 and takes about 1:45 hr to run on Theia and 3:15 hr on WCOSS] 
### 3.b Start from scratch
`ksh run.ksh` [or set up the crontab job, if rocoto isn't updating the database, you're using the wrong version of rocoto]  
* 00 - gfsgetic  
The initial conditions come from:
[`/NCEPPROD/hpssprod/runhistory/rh2018/201809/20180911/gpfs_hps_nco_ops_com_gfs_prod_gfs.2018091100.anl.tar ./gfs.t00z.atmanl.nemsio`]

* 00 - gfsfv3ic [`/gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS`]  
* 00 - gfsfcst  [3.5TB @ 1hrly @ C768 and takes about 1:45 hr to run on Theia and 3:15 hr on WCOSS]    
 
### 3. To save the initial conditions to tape:
`cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS`  
`htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/FV3ICS/NATURE-2018091100-2018091800.tar NATURE-2018091100-2018091800`


