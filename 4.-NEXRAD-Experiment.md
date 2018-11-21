# **THE NEXRAD EXPERIMENT**
Unlike the NODA experiment, you will need to run the cycled DA workflow.  
You will also need to use the initial conditions generated for the NODA exeriment and create initial conditions for the C384 ensemble.  

## 1. Get initial conditions and link perturbed deterministic initial conditions from NODA.
### 1.a. If initial conditions have already been generated and stored online
`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-setup-exp/get_ics`  
`vi get_ics.ksh`  
`bsub < get_ics.ksh`  
### 1.b. If creating new initial conditions
`cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs-20180905/ush`  
`vi fv3gfs_chgres.sh`
change the following:
* machine=THEIA
* HOMEgfs=/gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-20181022
* PTMP="/gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS"
* PSLOT=NEXRAD-2018091100-2018091800
* CDUMP=gdas
* CASE_HIGH=C768
* CASE_ENKF=C384
* CDATE=2018091100
`qsub fv3gfs_chgres.sh` [output is located in PTMP and takes about 4hr 10 min]  

Replace the gdas initial conditions with that from NODA  
`cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NEXRAD-2018091100-2018091800/gdas.20180911/00/INPUT`  
`mkdir replaced`  
`cp * replaced/.`  
`cp /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NODA-2018091100-2018091800/2018091100/gfs/C768/INPUT/* .`  

##  2. Put the initial conditions in the right location so the forecast step does not fail.  
`cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NEXRAD-2018091100-2018091800`  
`mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NEXRAD-2018091100-2018091800/enkf.gdas.20180911 .`  
`mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/NEXRAD-2018091100-2018091800/gdas.20180911 .`  

##  3. Set up the experimental run.  
`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-setup-exp/`  
`vi run_NEXRAD.ksh `  
`ksh run_NEXRAD.ksh`  
`cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NEXRAD-2018091100-2018091800`  
`rm -f config.base.default`  
`vi config.base` modify the following  
* export ICSDIR="/gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/$PSLOT/2018091100"
* export NMEM_ENKF=80
* export FHOUT_GFS=1
* export l4densvar=".true."
* export lwrite4danl=".true."
* export FHMAX_GFS_00=120
* export FHMAX_GFS_06=120
* export FHMAX_GFS_12=120
* export FHMAX_GFS_18=120

`rm -rf config.base.default`  

##  4. Add reflectivity to the diag table.
`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-20181022/parm/parm_fv3diag`  
`vi diag_table`  
` "gfs_dyn",     "hs",          "hgtsfc",       "fv3_history",    "all",  .false.,  "none",  2`  
`+"gfs_dyn",     "reflectivity","refl",         "fv3_history",    "all",  .false.,  "none",  2`

## 5. Also, need a version of GSI that can assimilate radial winds in global configuration.
`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-20181022/sorc/gsi.fd`  
`vi /ush/build_all.sh`  
```
-BUILD_UTILS=${BUILD_UTILS:-"YES"}
-BUILD_RADMON=${BUILD_RADMON:-"YES"}
-BUILD_OZNMON=${BUILD_OZNMON:-"YES"}
+BUILD_UTILS=${BUILD_UTILS:-"NO"}
+BUILD_RADMON=${BUILD_RADMON:-"NO"}
+BUILD_OZNMON=${BUILD_OZNMON:-"NO"}
-    clean=YES
+    clean=NO
-    conf_target=nco
+    conf_target=cray

vi /ush/build_gsi.sh
+clean="NO"
-    conf_target=nco
+    conf_target=cray
-./configure clean
+#./configure clean
 ./configure $conf_target
-make -f Makefile clean
+#make -f Makefile clean
```

`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-20181022/sorc`
`vi build_gsi.sh`
```
-./build_all_cmake.sh "PRODUCTION" "$cwd/gsi.fd"
+#./build_all_cmake.sh "PRODUCTION" "$cwd/gsi.fd"
+./build_all.sh "$gsitarget"
```

After making all the beforehand modifications, we should be able to compile using the following.  
`sh build_gsi.sh`  
This should also leave our src directory unclean so later mods will compile faster!

##  6. Run the experiment.
### 6.a. 00z cycle
`ksh run.ksh`
* 00 - gdasfcst, gdasefcs01-08  
* 00 - gdaspost, gdasepmn


### 6.b. 06z cycle
### 6.b.1 Create simulated radial wind observations. (Do this step on Theia)

Must have NATURE run atmospheric forecast files located here:  
`/scratch4/NCEPDEV/stmp3/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NATURE-2018091100-2018091800`  
`cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs-setup-exp/arch_NATURE`  
`ksh run_arch.ksh`

`cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run`  
modify `namelist`  
`ksh run.ksh`  
save to HPSS to move to WCOSS  
`ksh save_simdrw_2HPSS4FV3GFS.ksh`

### 6.b.2 pull down obs from tape and put in the required locations.  
`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-setup-exp/get_obs`  
`ksh getSimObs.ksh`  
`ksh selectDRW.ksh`  

### 6.b.3 Modify `prep.sh` and  to grab our simulated radial winds. 
`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-20181022/jobs/rocoto`  
`vi prep.sh`  
``` sh
set -x
PROCESS_L2RW="YES"
REAL_OR_SIM="SIM" #SIM, REAL
if [ $PROCESS_L2RW = "YES" ]; then
   EXP="NEXRAD-2018091100-2018091800"

   #SIMULATED OBSERVATIONS
   if [ $REAL_OR_SIM = "SIM" ]; then
      L2RW_BASE="/gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-setup-exp/get_obs/"
      cp ${L2RW_BASE}/${CDATE}_fv3.t${cyc}z_drw.bufr $COMOUT/${OPREFIX}drw.bufr
   fi

   #REAL OBSERVATIONS
   if [ $REAL_OR_SIM = "REAL" ]; then
      L2RW_BASE="/gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-setup-exp/get_obs/2018091106/"
      cp ${L2RW_BASE}/rap.t06z.nexrad.tm00.bufr_d $COMOUT/${OPREFIX}drw.bufr
   fi
fi
set +x
```  

### 6.b.4 Modify `exglobal_analysis_fv3gfs.sh.ecf` to only use our simulated radial winds.  
`cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs-20180905/scripts`  
`vi exglobal_analysis_fv3gfs.sh.ecf`  
`L2RWBUFR=${L2RWBUFR:-/scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run/simbufr/NEXRAD/2018091106_fv3.t06z_drw.bufr}`   

Modify the `OBS_INPUT` to only assimilate `l2rwbufr`  

### 6.b.5 Run the 06z cycle
`ksh run.ksh`  
* 06 - gfsprep, gdasprep   [modify prep.sh to pull simulated obs from HPSS that were created on Theia; 00:30 hr]
* 06 - gfsanal, gdasanal   [modify GSI code to assimilate radial winds for global configuration; 01:39 hr]
* 06 - gfsfcst, gdasfcst   [make sure that reflectivity is7in the diagnostic file]

### 6.b.6 Save forecast to tape.
`cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/fv3gfs-setup-exp/arch_NEXR8D`  
`ksh run_arch.ksh`

### 6.b.7 Pull down forecast to Theia and create plots.
`cd /scratch4/NCEPDEV/stmp3/Donald.E.Lippi/fv3gfs_dl2rw`  
`ksh makeplots.ksh`