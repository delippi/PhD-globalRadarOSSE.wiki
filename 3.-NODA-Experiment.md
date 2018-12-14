# **THE NODA EXPERIMENT**
You do not need to run the cycled DA workflow for this, but you will need to create your own ICs for this run since the NR only created the C768 control. You will need to make the Perturbed C768 control for the experiments.

##  1. Ensure that reflectivity is in the diag table.
[See "add reflectivity to the diag table" in the setup FV3GFS wiki](https://github.com/delippi/PhD-globalRadarOSSE/wiki/1.-Set-up-FV3GFS#4-add-reflectivity-to-the-diag-table)

## 2. Set up the NODA run. 

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>

`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE`  
`vi run_NODA.ksh`
* CDATE=2018091100
* EDATE=2018091800
* PSLOT="NODA-${CDATE}-${EDATE}"
* RES=768 #768=13km #384=26km
* GFS_CYC=1 # 0=none; 1=00z only [default]; 2=00z & 12z; 4=all cycles
* fv3gfs="fv3gfs-20181022"

`ksh run_NODA.ksh`  
`cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800`  
`vi config.base`
* `export FHMAX_GFS_00=168`   [from 120 to 168 for week long forecast]
* `export FHOUT_GFS=1`        [from   3 to   1 for hourly output]
* `HPSS_PROJECT=emc-meso`
* `ICSDIR=/gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/$PSLOT/`  

`rm -rf config.base.default`

</p></details>

## 3. Get initial conditions 

We want to create all new initial conditions by replacing the atmospheric state from the GDAS EnKF ensemble member 80.

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>


### 3.a. If the initial conditions were previously created and saved on tape:

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>


```
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS
htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/FV3ICS/NODA-2018091100-2018091800.tar
mkdir -p /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800/gfs.20180911/00/
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800/gfs.20180911/00/
ln -sf /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NODA-2018091100-2018091800/2018091100/gfs/C768/INPUT .
```
```
cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800
ksh run.ksh
```  
* 00 - gfsfcst  [3.5TB @ 1hrly @ C768 and takes about 1:45 hr to run on Theia and 3:15 hr on WCOSS] 

</p></details>

### 3.b. If creating new initial conditions

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>

`cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800`  
`ksh run.ksh` [or set up the crontab job, if rocoto isn't updating the database, you're using the wrong version of rocoto]  
* 00 - gfsgetic  

### 3.b.1. Get perturbed atmosphere.
The initial conditions come from:
[```/NCEPPROD/hpssprod/runhistory/rh2018/201809/20180911/gpfs_hps_nco_ops_com_gfs_prod_enkf.20180911_00.anl.tar ./gdas.t00z.ratmanl.mem080.nemsio```]  

<details><summary>SHA1SUM INTEGRITY CHECK</summary><p>

```
b3d9169bdf92bddc352ba2f1c0c816c74c49c37f  siganl.gfs.2018091100 (gdas.t00z.ratmanl.mem080.nemsio)
db8d027647478cd61599ace1b37d745c4c8f7f20  replaced/siganl.gfs.2018091100 (original file)

82294406e2689ab770b28c26a4bed6582aeaa3e8  gfs_ctrl.nc
701a9f153acd42dd816d192e723f0d92bf3b8595  gfs_data.tile1.nc
9590b9eafaa506604ab8776139913131800278c8  gfs_data.tile2.nc
10575e5626189ac7adf708fe5b7825443f6bb4f8  gfs_data.tile3.nc
7998723a4e775691d06dff5b97aae70fa75090d7  gfs_data.tile4.nc
7f529b7bdd89bbf9aee133b0793ac7b055f32fb5  gfs_data.tile5.nc
5b53ff91c7bd40e1b65d5993ccbcf4a594ec2d43  gfs_data.tile6.nc
2a6402264fb75b4a5b69586e62118ad526602f51  sfc_data.tile1.nc
636394b9eaa41f240970cef04875e30116d8149e  sfc_data.tile2.nc
172b3bc06a7794437d5ac77ddbeca0aea76b4b13  sfc_data.tile3.nc
b34368c0c882e7dd0ea38a717aa153de341639e3  sfc_data.tile4.nc
09ef4342e404b612b44100abe0ac4bfeb463f6dc  sfc_data.tile5.nc
e409aecd8704def7bd25ff19c589e2f91e737437  sfc_data.tile6.nc

```

</p></details>

```
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NODA-2018091100-2018091800/2018091100/gfs
htar -xvf /NCEPPROD/hpssprod/runhistory/rh2018/201809/20180911/gpfs_hps_nco_ops_com_gfs_prod_enkf.20180911_00.anl.tar ./gdas.t00z.ratmanl.mem080.nemsio
mkdir replaced
mv siganl.gfs.2018091100 replaced/.
mv ./gdas.t00z.ratmanl.mem080.nemsio ./siganl.gfs.2018091100-NODA
```

```
cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800
ksh run.ksh
```  

* 00 - gfsfv3ic [`/gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS`]  
   
Save initial conditions to tape:
`cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS`  
`htar -cvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/FV3ICS/NODA-2018091100-2018091800.tar NODA-2018091100-2018091800`
 
</p></details>
</p></details>

## 4. Run the experiment
```
cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800  
ksh run.ksh
```
* 00 - gfsfcst  [3.5TB @ 1hrly @ C768 and takes about 1:45 hr to run on Theia and 3:15 hr on WCOSS] 



## 5. Archive the forecast.
`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/arch_NODA`  
`ksh run_arch.ksh` [4:08 hrs]
This submits a job for every 24 hour period to archive the forecast. This is done to help minimize the size of the archived file.

## 6. Download the forecast from tape and create plots.
It is easier to work with 24 hrs worth of data at a time. 
```
cd /scratch4/NCEPDEV/stmp3/Donald.E.Lippi/fv3gfs_dl2rw
ksh makeplots.ksh
```

