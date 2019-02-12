# **THE NODA EXPERIMENT**
You will need to run the forecast only workflow to aid in initial condition creation (for the deterministic portion). Then you will switch to the cycled workflow so that all experiments are cycled even though you will not assimilate observations. You will also need to create initial conditions for the C384 ensemble.

##  1. Ensure that reflectivity is in the diag table.
[See "add reflectivity to the diag table" in the setup FV3GFS wiki](https://github.com/delippi/PhD-globalRadarOSSE/wiki/1.-Set-up-FV3GFS#4-add-reflectivity-to-the-diag-table)

## 2. Ensure that your version of GSI can assimilate radial wind in global configuration. 
[See "Modify the GSI code to assimilate radial wind in a global configuration for FV3GFS. And recompile." section in setup FV3GFS wiki](https://github.com/delippi/PhD-globalRadarOSSE/wiki/1.-Set-up-FV3GFS#2-modify-the-gsi-code-to-assimilate-radial-wind-in-a-global-configuration-for-fv3gfs-and-recompile)

## 3. Create simulated radial wind observations. (Do this step on Theia)
You do not need to do this for the no data assimilation experiment

## 4. Get initial conditions
We want to create all new initial conditions by replacing the atmospheric state from the GDAS EnKF ensemble member 80.

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>


### 4.a. If the initial conditions were previously created and saved on tape:

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>

```
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS
htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/FV3ICS/NODA-2018091100-2018091800.tar
mkdir -p /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800/gfs.20180911/00/
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800/gfs.20180911/00/
ln -sf /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NODA-2018091100-2018091800/2018091100/gfs/C768/INPUT .
```

</p></details>

### 4.b. If creating new initial conditions

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>

`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE`  
`vi run_NODA.ksh.detIC`
* CDATE=2018091100
* EDATE=2018091800
* PSLOT="NODA-${CDATE}-${EDATE}"
* RES=768 #768=13km #384=26km
* GFS_CYC=1 # 0=none; 1=00z only [default]; 2=00z & 12z; 4=all cycles
* fv3gfs="fv3gfs-20181022"

`ksh run_NODA.ksh.detIC`  
`cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800`  
`vi config.base`
* `HPSS_PROJECT=emc-meso`
* `ICSDIR=/gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/$PSLOT/`  

`rm -rf config.base.default`  
`cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800`  
`ksh run.ksh` [or set up the crontab job, if rocoto isn't updating the database, you're using the wrong version of rocoto]  
* 00 - gfsgetic  

### 4.b.1. Get perturbed atmosphere.
The initial conditions come from:
[```/NCEPPROD/hpssprod/runhistory/rh2018/201809/20180911/gpfs_hps_nco_ops_com_gfs_prod_enkf.20180911_00.anl.tar ./gdas.t00z.ratmanl.mem080.nemsio```]  

```
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NODA-2018091100-2018091800/2018091100/gfs
htar -xvf /NCEPPROD/hpssprod/runhistory/rh2018/201809/20180911/gpfs_hps_nco_ops_com_gfs_prod_enkf.20180911_00.anl.tar ./gdas.t00z.ratmanl.mem080.nemsio
mkdir replaced
mv siganl.gfs.2018091100 replaced/.
mv ./gdas.t00z.ratmanl.mem080.nemsio ./siganl.gfs.2018091100
```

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
cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800
ksh run.ksh
```  

* 00 - gfsfv3ic [`/gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS`]  

### 4.b.2. Run chgres to get deterministic + ensemble initial conditions

`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-20181022/ush`  
`vi fv3gfs_chgres.sh`
change the following:
* machine=WCOSS_C
* HOMEgfs=/gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-20181022
* PTMP="/gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS"
* PSLOT=NODA-2018091100-2018091800
* CDUMP=gdas
* CASE_HIGH=C768
* CASE_ENKF=C384
* CDATE=2018091100

`bsub < fv3gfs_chgres.sh` [Run time 04:10]  


Replace the gdas initial conditions with that from NODA  
```
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NODA-2018091100-2018091800
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/DA-2018091100-2018091800/enkf.gdas.20180911 .
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS.chgres/NODA-2018091100-2018091800/gdas.20180911
mv 00 00-orig
mkdir 00 && cd 00
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NODA-2018091100-2018091800/2018091100/gfs/C768/INPUT/ .
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NODA-2018091100-2018091800
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS.chgres/NODA-2018091100-2018091800/gdas.20180911 .
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/arch_NODA/fv3ics
```
Save the initial conditions.
`bsub < htar.ksh` [Run time 01:13]  

Move initial conditions to the correct location for running experiment.
```
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NEXRAD-2018091100-2018091800
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NEXRAD-2018091100-2018091800/enkf.gdas.20180911 .
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NEXRAD-2018091100-2018091800/gdas.20180911 .
```

</p></details>

</p></details>

<details><summary>SHA1SUM INTEGRITY CHECK</summary><p>

```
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



Save initial conditions to tape:
`cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS`  
`htar -cvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/FV3ICS/NODA-2018091100-2018091800.tar NODA-2018091100-2018091800`
 
</p></details>
</p></details>

##  5. Set up the experimental run.  
<details><summary>CLICK HERE TO SEE DETAILS</summary><p>

```
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/
vi run_NODA.ksh.run  
ksh run_NODA.ksh.run
cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800
rm -f config.base.default
vi config.base
```
modify the following  
* `export ICSDIR="/gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/$PSLOT"`
* `export FHOUT_GFS=1`
* `export FHMAX_GFS_00=120`
* `export FHMAX_GFS_06=120`
* `export FHMAX_GFS_12=120`
* `export FHMAX_GFS_18=120`
* `export DOHYBVAR="YES"`
* `export NMEM_ENKF=80`
* `export SMOOTH_ENKF="YES"`
* `export l4densvar=".true."`
* `export lwrite4danl=".false."`

* `export DONST="NO"`

`rm -rf config.base.default`  

```
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-20181022/sorc/gsi.fd/scripts
ln -sf exglobal_analysis_fv3gfs.sh.ecf.NODA exglobal_analysis_fv3gfs.sh.ecf
```

</p></details>

