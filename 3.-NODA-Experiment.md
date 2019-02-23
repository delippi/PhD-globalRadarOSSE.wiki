# **THE NODA EXPERIMENT**
You will need to run the forecast only workflow to aid in initial condition creation (for the deterministic portion). Then you will switch to the cycled workflow so that all experiments are cycled even though you will not assimilate observations. You will also need to create initial conditions for the C384 ensemble.

##  1. Ensure that reflectivity is in the diag table.
[See "add reflectivity to the diag table" in the setup FV3GFS wiki](https://github.com/delippi/PhD-globalRadarOSSE/wiki/1.-Set-up-FV3GFS#4-add-reflectivity-to-the-diag-table)

## 2. Ensure that your version of GSI can assimilate radial wind in global configuration. 
[See "Modify the GSI code to assimilate radial wind in a global configuration for FV3GFS. And recompile." section in setup FV3GFS wiki](https://github.com/delippi/PhD-globalRadarOSSE/wiki/1.-Set-up-FV3GFS#2-modify-the-gsi-code-to-assimilate-radial-wind-in-a-global-configuration-for-fv3gfs-and-recompile)

## 3. Create simulated radial wind observations. (Do this step on Theia)
You do not need to do this for the no data assimilation experiment.

## 4. Get initial conditions
We want to create all new initial conditions by replacing the atmospheric state from the GDAS EnKF ensemble member 80.

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>


### 4.a. If initial conditions were previously created and saved on tape:

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>

`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/get_ics`   
`vi get_ics.ksh.improved` This improved method has 8+1 job to pull down ensemble ICs and control ICs  
`ksh get_ics.ksh.improved` Run this command and it submits all the jobs for you     

~~`vi get_ics.ksh` This is the old method and is very slow.~~  
~~`bsub < get_ics.ksh` [Run time 01:40; time to pull down, but may take longer to reach it]~~  

```
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100
mkdir -p /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS
mv ./FV3ICS.getics/NODA-2018091100-2018091800/ ./FV3ICS/.
mkdir -p /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NODA-2018091100-2018091800/gdas.20180911 .
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NODA-2018091100-2018091800/enkf.gdas.20180911 .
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


Replace the gdas deterministic initial conditions generated from chgres with the perturbed initial conditions created earlier.  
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
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NODA-2018091100-2018091800/enkf.gdas.20180911 .
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NODA-2018091100-2018091800/gdas.20180911 .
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

##  6. Run the experiment.

<details><summary>sha1sum of 06hr forecast integrity check</summary><p>

Enkf mem001
```
da215bf97c50a96a416a47098c5a857dc0eb0d8e  NODA-2018091100-2018091800/enkf.gdas.20180911/00/mem001/gdas.t00z.atmf006.nemsio
d2b4b24a991cd15e5a02ea310e79604bac4be452  NODA-2018091100-2018091800/enkf.gdas.20180911/06/mem001/gdas.t06z.atmf006.nemsio
```
GDAS
```
7c7125e8ecc054610da4592c2067ca368ef8fa1f  NODA-2018091100-2018091800/gdas.20180911/00/gdas.t00z.atmf006.nemsio
520d09d06a67765f9323f7e453c7325dc1fcb846  NODA-2018091100-2018091800/gdas.20180911/06/gdas.t06z.atmf006.nemsio
```
Deterministic
```
8a6aad8b714d9ee58d62da4d12c1871999488c94  NODA-2018091100-2018091800/gfs.20180911/06/gfs.t06z.atmf006.nemsio
```

</p></details>

<details><summary>00z cycle</summary><p>

### 00z cycle
`cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800`  
`ksh run.ksh`
* 00 - gdasfcst, gdasefcs01-08 [Run time 00:40 hr]  
* 00 - gdaspost, gdasepmn [Run time 00:12 - 00:20 hr]
* 00 - gdasvrfy, gdaseamn

</p></details>


<details><summary>06z cycle</summary><p>

### 06z cycle

### 06 cycle - Modify `/src/enkf/mpi_readobs.f90` and related scripts to run without observations

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>

``` diff
diff --git a/src/enkf/mpi_readobs.f90 b/src/enkf/mpi_readobs.f90
index 89b047e..393f18f 100644
--- a/src/enkf/mpi_readobs.f90
+++ b/src/enkf/mpi_readobs.f90
@@ -77,7 +77,7 @@ subroutine mpi_getobs(obspath, datestring, nobs_conv, nobs_oz, nobs_sat, nobs_to
     if(nproc == 0)print *,'nobs_conv, nobs_oz, nobs_sat = ',nobs_conv,nobs_oz,nobs_sat
     nobs_tot = nobs_conv + nobs_oz + nobs_sat
 ! if nobs_tot != 0 (there were some obs to read)
-    if (nobs_tot > 0) then
+    if (nobs_tot > -1) then !lippi
        if (nproc == 0) then
           ! this array only needed on root.
           allocate(anal_ob(nanals,nobs_tot))


diff --git a/src/enkf/Makefile.conf.nco b/src/enkf/Makefile.conf.nco
index 8c6cb87..9b6b948 100644
--- a/src/enkf/Makefile.conf.nco
+++ b/src/enkf/Makefile.conf.nco
@@ -43,7 +43,7 @@ LIBhdf    = #-L$(BASEDIR)/$(ARCH)/lib  -lmfhdf -ldf -lhdfjpeg -lhdfz -lsz
   OMP = $(OMPFLAG)

   FFLAGS_F90    = -DGFS
-  EXE_FILE = global_enkf
+  EXE_FILE = global_enkf.x
   #FFLAGS_F90    = -DWRF
   #EXE_FILE = wrf_enkf
   #FFLAGS_F90    = -DNMMB


diff --git a/ush/build_enkf.sh b/ush/build_enkf.sh
index a85a066..435d48a 100755
--- a/ush/build_enkf.sh
+++ b/ush/build_enkf.sh
@@ -8,6 +8,7 @@ pwd=$(pwd)
 target=${1:-cray}
 dir_root=${2:-$pwd}
 clean=${3:-"YES"}
+clean="NO"

 if [ $target = wcoss ]; then
     . /usrx/local/Modules/3.2.10/init/sh
@@ -45,11 +46,11 @@ fi
 module list

 cd $dir_root/src/enkf
-./configure clean
+#./configure clean
 ./configure $conf_target
-make -f Makefile clean
+#make -f Makefile clean
 make -f Makefile -j 8
-cp -p global_enkf $dir_root/exec
+cp -p global_enkf.x $dir_root/exec

 if [ $clean = YES ]; then
     make -f Makefile clean
```
</p></details>

### 06z cycle - Modify `exglobal_analysis_fv3gfs.sh.ecf.NODA` to not assimilate any observation types.  
```
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-20181022/sorc/gsi.fd/scripts
cp exglobal_analysis_fv3gfs.sh.ecf exglobal_analysis_fv3gfs.sh.ecf.NODA
vi exglobal_analysis_fv3gfs.sh.ecf
ln -sf exglobal_analysis_fv3gfs.sh.ecf.NODA exglobal_analysis_fv3gfs.sh.ecf
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-20181022/scripts
```

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>

``` diff

diff --git a/scripts/exglobal_analysis_fv3gfs.sh.ecf b/scripts/exglobal_analysis_fv3gfs.sh.ecf
index f0548be..9ab273e 100755
--- a/scripts/exglobal_analysis_fv3gfs.sh.ecf
+++ b/scripts/exglobal_analysis_fv3gfs.sh.ecf

 &OBS_INPUT
@@ -720,100 +734,12 @@ cat > gsiparm.anl << EOF
   $OBSINPUT
 /
 OBS_INPUT::
-!  dfile          dtype       dplat       dsis                dval    dthin dsfcalc
-   prepbufr       ps          null        ps                  0.0     0     0
-   prepbufr       t           null        t                   0.0     0     0
-   prepbufr_profl t           null        t                   0.0     0     0
-   prepbufr       q           null        q                   0.0     0     0
-   prepbufr_profl q           null        q                   0.0     0     0
-   prepbufr       pw          null        pw                  0.0     0     0
-   prepbufr       uv          null        uv                  0.0     0     0
-   prepbufr_profl uv          null        uv                  0.0     0     0
-   satwndbufr     uv          null        uv                  0.0     0     0
-   prepbufr       spd         null        spd                 0.0     0     0
-   prepbufr       dw          null        dw                  0.0     0     0
-   radarbufr      rw          null        rw                  0.0     0     0
-   nsstbufr       sst         nsst        sst                 0.0     0     0
-   gpsrobufr      gps_bnd     null        gps                 0.0     0     0
-   ssmirrbufr     pcp_ssmi    dmsp        pcp_ssmi            0.0    -1     0
-   tmirrbufr      pcp_tmi     trmm        pcp_tmi             0.0    -1     0
-   sbuvbufr       sbuv2       n16         sbuv8_n16           0.0     0     0
-   sbuvbufr       sbuv2       n17         sbuv8_n17           0.0     0     0
-   sbuvbufr       sbuv2       n18         sbuv8_n18           0.0     0     0
-   hirs3bufr      hirs3       n17         hirs3_n17           0.0     1     0
-   hirs4bufr      hirs4       metop-a     hirs4_metop-a       0.0     1     1
-   gimgrbufr      goes_img    g11         imgr_g11            0.0     1     0
-   gimgrbufr      goes_img    g12         imgr_g12            0.0     1     0
-   airsbufr       airs        aqua        airs_aqua           0.0     1     1
-   amsuabufr      amsua       n15         amsua_n15           0.0     1     1
-   amsuabufr      amsua       n18         amsua_n18           0.0     1     1
-   amsuabufr      amsua       metop-a     amsua_metop-a       0.0     1     1
-   airsbufr       amsua       aqua        amsua_aqua          0.0     1     1
-   amsubbufr      amsub       n17         amsub_n17           0.0     1     1
-   mhsbufr        mhs         n18         mhs_n18             0.0     1     1
-   mhsbufr        mhs         metop-a     mhs_metop-a         0.0     1     1
-   ssmitbufr      ssmi        f15         ssmi_f15            0.0     1     0
-   amsrebufr      amsre_low   aqua        amsre_aqua          0.0     1     0
-   amsrebufr      amsre_mid   aqua        amsre_aqua          0.0     1     0
-   amsrebufr      amsre_hig   aqua        amsre_aqua          0.0     1     0
-   ssmisbufr      ssmis       f16         ssmis_f16           0.0     1     0
-   ssmisbufr      ssmis       f17         ssmis_f17           0.0     1     0
-   ssmisbufr      ssmis       f18         ssmis_f18           0.0     1     0
-   gsnd1bufr      sndrd1      g12         sndrD1_g12          0.0     1     0
-   gsnd1bufr      sndrd2      g12         sndrD2_g12          0.0     1     0
-   gsnd1bufr      sndrd3      g12         sndrD3_g12          0.0     1     0
-   gsnd1bufr      sndrd4      g12         sndrD4_g12          0.0     1     0
-   gsnd1bufr      sndrd1      g11         sndrD1_g11          0.0     1     0
-   gsnd1bufr      sndrd2      g11         sndrD2_g11          0.0     1     0
-   gsnd1bufr      sndrd3      g11         sndrD3_g11          0.0     1     0
-   gsnd1bufr      sndrd4      g11         sndrD4_g11          0.0     1     0
-   gsnd1bufr      sndrd1      g13         sndrD1_g13          0.0     1     0
-   gsnd1bufr      sndrd2      g13         sndrD2_g13          0.0     1     0
-   gsnd1bufr      sndrd3      g13         sndrD3_g13          0.0     1     0
-   gsnd1bufr      sndrd4      g13         sndrD4_g13          0.0     1     0
-   iasibufr       iasi        metop-a     iasi_metop-a        0.0     1     1
-   gomebufr       gome        metop-a     gome_metop-a        0.0     2     0
-   omibufr        omi         aura        omi_aura            0.0     2     0
-   sbuvbufr       sbuv2       n19         sbuv8_n19           0.0     0     0
-   hirs4bufr      hirs4       n19         hirs4_n19           0.0     1     1
-   amsuabufr      amsua       n19         amsua_n19           0.0     1     1
-   mhsbufr        mhs         n19         mhs_n19             0.0     1     1
-   tcvitl         tcp         null        tcp                 0.0     0     0
-   seviribufr     seviri      m08         seviri_m08          0.0     1     0
-   seviribufr     seviri      m09         seviri_m09          0.0     1     0
-   seviribufr     seviri      m10         seviri_m10          0.0     1     0
-   seviribufr     seviri      m11         seviri_m11          0.0     1     0
-   hirs4bufr      hirs4       metop-b     hirs4_metop-b       0.0     1     1
-   amsuabufr      amsua       metop-b     amsua_metop-b       0.0     1     1
-   mhsbufr        mhs         metop-b     mhs_metop-b         0.0     1     1
-   iasibufr       iasi        metop-b     iasi_metop-b        0.0     1     1
-   gomebufr       gome        metop-b     gome_metop-b        0.0     2     0
-   atmsbufr       atms        npp         atms_npp            0.0     1     1
-   atmsbufr       atms        n20         atms_n20            0.0     1     1
-   crisbufr       cris        npp         cris_npp            0.0     1     0
-   crisfsbufr     cris-fsr    npp         cris-fsr_npp        0.0     1     0
-   crisfsbufr     cris-fsr    n20         cris-fsr_n20        0.0     1     0
-   gsnd1bufr      sndrd1      g14         sndrD1_g14          0.0     1     0
-   gsnd1bufr      sndrd2      g14         sndrD2_g14          0.0     1     0
-   gsnd1bufr      sndrd3      g14         sndrD3_g14          0.0     1     0
-   gsnd1bufr      sndrd4      g14         sndrD4_g14          0.0     1     0
-   gsnd1bufr      sndrd1      g15         sndrD1_g15          0.0     1     0
-   gsnd1bufr      sndrd2      g15         sndrD2_g15          0.0     1     0
-   gsnd1bufr      sndrd3      g15         sndrD3_g15          0.0     1     0
-   gsnd1bufr      sndrd4      g15         sndrD4_g15          0.0     1     0
-   oscatbufr      uv          null        uv                  0.0     0     0
-   mlsbufr        mls30       aura        mls30_aura          0.0     0     0
-   avhambufr      avhrr       metop-a     avhrr3_metop-a      0.0     1     0
-   avhpmbufr      avhrr       n18         avhrr3_n18          0.0     1     0
-   amsr2bufr      amsr2       gcom-w1     amsr2_gcom-w1       0.0     3     0
-   gmibufr        gmi         gpm         gmi_gpm             0.0     3     0
-   saphirbufr     saphir      meghat      saphir_meghat       0.0     3     0
-   ahibufr        ahi         himawari8   ahi_himawari8       0.0     3     0
-   rapidscatbufr  uv          null        uv                  0.0     0     0
-   ompsnpbufr     ompsnp      npp       ompsnp_npp            0.0     0     0
-   ompstcbufr     ompstc8     npp       ompstc8_npp           0.0     2     0
 ::
 &SUPEROB_RADAR
   $SUPERRAD
 /
 &LAG_DATA

```  
</p></details>

### 06z cycle - Run
`cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800`  
`ksh run.ksh`  
* 06 - gfsprep, gdasprep   [Run time 00:19; modify prep.sh to pull simulated obs from HPSS that were created on Theia]
* 06 - gfsanal, gdasanal   [Run time 01:40; modify GSI code to assimilate radial winds for global configuration]

Save diag and fort files  
```
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/arch_diag_fort
ksh arch_diag_fort.ksh
``` 

* 06 - gfsfcst, gdasfcst   [Run time 03:33; make sure that reflectivity is in the diagnostic file]
* 06 - gfsvrfy, gdaseomn
* 06 - gdaseupd [00:30 hr]

<details><summary>changes to gdaseupd</summary><p>

``` diff
diff --git a/scripts/exglobal_enkf_update_fv3gfs.sh.ecf b/scripts/exglobal_enkf_update_fv3gfs.sh.ecf
index c9177f9..224ddd1 100755
--- a/scripts/exglobal_enkf_update_fv3gfs.sh.ecf
+++ b/scripts/exglobal_enkf_update_fv3gfs.sh.ecf
@@ -128,7 +128,7 @@ if [ $USE_CFP = "YES" ]; then
    cat > $DATA/untar.sh << EOFuntar
 #!/bin/sh
 memchar=\$1
-flist="$CNVSTAT $OZNSTAT $RADSTAT"
+flist="$CNVSTAT"
 for ftype in \$flist; do
    if [ \$memchar = "ensmean" ]; then
       fname=$COMOUT_ANL_ENS/\${ftype}.ensmean
```

</p></details>

* 06 - gdasecen, gfsarch, gdasefmn, gdasepmn, gdaseamn

### 06z cycle - Save forecast to tape.
`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/arch_NODA`  
`ksh run_arch.ksh` [Run time 02:20 to copy; 02:20 to htar atms; 00:20 to htar sfc; 05:00 total]

### 06z cycle - Pull down forecast to Theia and create plots.
`cd /scratch4/NCEPDEV/stmp3/Donald.E.Lippi/fv3gfs_dl2rw`  
`ksh makeplots.ksh`

</p></details>

<details><summary>12z cycle</summary><p>

### 12z cycle - We do not need any observations with this experiment  

### 12z cycle - Run
`cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800`  
`ksh run.ksh`  
* 12 - gfsprep, gdasprep   [Run time 00:19; modify prep.sh to pull simulated obs from HPSS that were created on Theia]
* 12 - gfsanal, gdasanal   [Run time 01:40; modify GSI code to assimilate radial winds for global configuration]

Save diag and fort files  
```
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/arch_diag_fort
ksh arch_diag_fort.ksh
``` 

* 12 - gfsfcst, gdasfcst   [Run time 03:33; make sure that reflectivity is in the diagnostic file]
* 12 - gfsvrfy, gdaseomn
* 12 - gdaseupd [00:30 hr]

<details><summary>changes to gdaseupd</summary><p>

``` diff
diff --git a/scripts/exglobal_enkf_update_fv3gfs.sh.ecf b/scripts/exglobal_enkf_update_fv3gfs.sh.ecf
index c9177f9..224ddd1 100755
--- a/scripts/exglobal_enkf_update_fv3gfs.sh.ecf
+++ b/scripts/exglobal_enkf_update_fv3gfs.sh.ecf
@@ -128,7 +128,7 @@ if [ $USE_CFP = "YES" ]; then
    cat > $DATA/untar.sh << EOFuntar
 #!/bin/sh
 memchar=\$1
-flist="$CNVSTAT $OZNSTAT $RADSTAT"
+flist="$CNVSTAT"
 for ftype in \$flist; do
    if [ \$memchar = "ensmean" ]; then
       fname=$COMOUT_ANL_ENS/\${ftype}.ensmean
```

</p></details>

* 12 - gdasecen, gfsarch, gdasefmn, gdasepmn, gdaseamn

### 12z cycle - Save forecast to tape.
`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/arch_NODA`  
`ksh run_arch.ksh` [Run time 02:20 to copy; 02:20 to htar atms; 00:20 to htar sfc; 05:00 total]

### 12z cycle - Pull down forecast to Theia and create plots.
`cd /scratch4/NCEPDEV/stmp3/Donald.E.Lippi/fv3gfs_dl2rw`  
`ksh makeplots.ksh`

</p></details>

## 7. Make Plots - Do this on Theia

<details><summary>Plot GSI diag and fit info</summary><p>

Modify /ush/build_all_cmake.sh b/ush/build_all_cmake.sh and compile read_diag_conv.f90

<details><summary>CLICK HERE FOR DETAILS</summary><p>

`cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/gsi/ProdGSI/ush`  

``` diff
diff --git a/ush/build_all_cmake.sh b/ush/build_all_cmake.sh
index 34a0dad..f518e81 100755
--- a/ush/build_all_cmake.sh
+++ b/ush/build_all_cmake.sh
@@ -57,7 +57,7 @@ else
     source $dir_modules/modulefile.ProdGSI.$target
 fi
 
-cmake -DBUILD_UTIL=ON -DCMAKE_BUILD_TYPE=$build_type -DBUILD_CORELIBS=OFF ..
+cmake -DBUILD_UTIL=ON -DBUILD_UTIL_COM=ON -DCMAKE_BUILD_TYPE=$build_type -DBUILD_CORELIBS=OFF ..
```

`sh build_all_cmake.sh`

</p></details>

The executable is located: `/scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/gsi/ProdGSI/exec/read_diag_conv.x`

The following script pulls the diag and fort files from HPSS, saves them in a forecast cycle specific directory, modifies the namelist.conv, runs the read_diag_conv.x executable, and scatter plots the lat lon of all obs used during that assimilation cycle. The script also plots the bias, rms, and count from the fort.209 file.
```
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/make_plots
ksh pull_diag_fort.ksh
```

move into the directory printed by the script `pull_diag_fort.ksh`  

Edit namelist.conv

`./read_diag_conv.x`  

<details><summary>Sample output</summary><p>

```
 var  stationID  itype    rdhr   rlat    rlon    rprs    iuse    robs     ddiff
 rw @ KGRK     : 999     -3.00   29.93  262.67  862.46    1     -3.83     -1.32
```

</p></details>

`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/py-fv3graphics`  
Edit scatterObs.py

``` python
try:
   filename="results_conv_ges.2018091106"
   datadir="/scratch4/NCEPDEV/stmp3/Donald.E.Lippi/fv3gfs_dl2rw/anl/rh2018/201809/20180911/06/"
   pdy="20180911"
   cyc="06"
```

python scatterObs.py

Plot fort.209 radial wind fit information (bias, RMS, and count)

```
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/rwfits
ksh run_plot_rwfits.ksh
```


</p></details>


<details><summary>Plot netcdf4 variables</summary><p>

Plotting is done on Theia since there is no data retention policy. All forecasts are saved on HPSS. We need to pull them down to theia and then run our plot script. Our plot script doubles as a script to pull files from HPSS.

Scripts:
```
/gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/make_plots/run.ksh
/gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/make_plots/make_plots.ksh
/gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/py-fv3graphics/threaded_fv3_2d_template_fcstonly.py
```

```
cd /scratch4/NCEPDEV/stmp3/Donald.E.Lippi/fv3gfs_dl2rw

```

</p></details>
