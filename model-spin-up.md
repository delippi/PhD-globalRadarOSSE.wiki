# **Model Spin Up**

## 1. Find the spin up time

### Free Run 1 (default ICs)

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>

```
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE
ksh run_FreeRunLow1.ksh
export FHMAX_GFS_00=936
export FHOUT_GFS=24
ksh run.ksh
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/FreeRunLow1-2018091100-2018091800/2018091100/gfs/
ff101df13d5761dd0944660295b1d2015200d0b1  nstanl.gfs.2018091100
fd9b4557e014c8508de909a0e221842bc8a62184  pgbanl.gfs.2018091100
b33796ba4fd9ca3b8f06e466b6ba75790404a6e1  sfcanl.gfs.2018091100
db8d027647478cd61599ace1b37d745c4c8f7f20  siganl.gfs.2018091100
cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow2-2018091100-2018091800
ksh run.ksh
82294406e2689ab770b28c26a4bed6582aeaa3e8  gfs_ctrl.nc
c371a619a46ccda1101df7673cc337bceae101b4  gfs_data.tile1.nc
641afcaf158b210f43a9a108e2fea848473fde40  gfs_data.tile2.nc
f45eacaecb23a8f650e96af9bebba7bc09bb0685  gfs_data.tile3.nc
ced278f04fee7a3691d7686c466448b5d674029a  gfs_data.tile4.nc
c162d1d1a4d37c9fae1a133e239d42323443e2dc  gfs_data.tile5.nc
7dfa97003f4b2ebf98a00eaead58bf61cd22c6a5  gfs_data.tile6.nc
675bb7b9c72ae904e33fbfe84921f015ac4d8926  sfc_data.tile1.nc
a2cafdc95032989690bbbf47f212ce3c961e338c  sfc_data.tile2.nc
cda5cd6cd756aeb9005abcb0b4b340f71a8a594d  sfc_data.tile3.nc
13daf822684541774c50ecb8fb5414df4729aa3e  sfc_data.tile4.nc
5bd807a5704111127d94b108b9119fb5afba8542  sfc_data.tile5.nc
727953f7d129bb536e9c5bb14068cd3130db8d16  sfc_data.tile6.nc
cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow1-2018091100-2018091800
ksh run.ksh
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/model_spinup/archive
ksh run_arch.ksh

htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/FreeRunLow1-2018091100-2018091800.tar
```

</p></details>

### Free Run 2 (perturbed ICs w/ mem080)

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>

```
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE
ksh run_FreeRunLow2.ksh
export FHMAX_GFS_00=936
export FHOUT_GFS=24
ksh run.ksh
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/FreeRunLow2-2018091100-2018091800/2018091100/gfs
htar -xvf /NCEPPROD/hpssprod/runhistory/rh2018/201809/20180911/gpfs_hps_nco_ops_com_gfs_prod_enkf.20180911_00.anl.tar ./gdas.t00z.ratmanl.mem080.nemsio
mv gdas.t00z.ratmanl.mem080.nemsio siganl.gfs.2018091100
ff101df13d5761dd0944660295b1d2015200d0b1  nstanl.gfs.2018091100
fd9b4557e014c8508de909a0e221842bc8a62184  pgbanl.gfs.2018091100
b33796ba4fd9ca3b8f06e466b6ba75790404a6e1  sfcanl.gfs.2018091100
b3d9169bdf92bddc352ba2f1c0c816c74c49c37f  siganl.gfs.2018091100
cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow1-2018091100-2018091800
ksh run.ksh
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/FreeRunLow2-2018091100-2018091800/2018091100/gfs/C384/INPUT
82294406e2689ab770b28c26a4bed6582aeaa3e8  gfs_ctrl.nc
2de44fb85bd98cc337762e8ded9a7647a4e53d00  gfs_data.tile1.nc
712f621a2a42340cdc3c895472657d4d475b3112  gfs_data.tile2.nc
0314652fc91f7ac43412a878e3d7dbb3aaa3025e  gfs_data.tile3.nc
baf39b97205b8c3845fbe14d2592504e0db62ce1  gfs_data.tile4.nc
654a91cc27e7414f6bd848276f0ea1a4483e26e6  gfs_data.tile5.nc
23a04c5bb527069ded2feaef091dc00d434d469d  gfs_data.tile6.nc
675bb7b9c72ae904e33fbfe84921f015ac4d8926  sfc_data.tile1.nc
a2cafdc95032989690bbbf47f212ce3c961e338c  sfc_data.tile2.nc
cda5cd6cd756aeb9005abcb0b4b340f71a8a594d  sfc_data.tile3.nc
13daf822684541774c50ecb8fb5414df4729aa3e  sfc_data.tile4.nc
5bd807a5704111127d94b108b9119fb5afba8542  sfc_data.tile5.nc
727953f7d129bb536e9c5bb14068cd3130db8d16  sfc_data.tile6.nc
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/FreeRunLow2-2018091100-2018091800/2018091100/gfs/C384
htar -cvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/FreeRunLow2-2018091100-2018091800.ics.tar INPUT
cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow2-2018091100-2018091800
ksh run.ksh
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/model_spinup/archive
ksh run_arch.ksh

htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/FreeRunLow2-2018091100-2018091800.tar
```

</p></details>



## 2. Run 4th experiment with assim freq = 288hr and subsequent forecast.

This should run an 288 hour forecast exactly as done for Run 2 with perturbed obs.

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>

```
mkdir -p /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/FreeRunLow4-2018091100-2018091800
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE
ksh run_FreeRunLow4.ksh

mkdir -p /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow4-2018091100-2018091800/gdas.20180911/00
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow4-2018091100-2018091800/gdas.20180911/00
htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/FreeRunLow2-2018091100-2018091800.ics.tar
82294406e2689ab770b28c26a4bed6582aeaa3e8  gfs_ctrl.nc
2de44fb85bd98cc337762e8ded9a7647a4e53d00  gfs_data.tile1.nc
712f621a2a42340cdc3c895472657d4d475b3112  gfs_data.tile2.nc
0314652fc91f7ac43412a878e3d7dbb3aaa3025e  gfs_data.tile3.nc
baf39b97205b8c3845fbe14d2592504e0db62ce1  gfs_data.tile4.nc
654a91cc27e7414f6bd848276f0ea1a4483e26e6  gfs_data.tile5.nc
23a04c5bb527069ded2feaef091dc00d434d469d  gfs_data.tile6.nc
675bb7b9c72ae904e33fbfe84921f015ac4d8926  sfc_data.tile1.nc
a2cafdc95032989690bbbf47f212ce3c961e338c  sfc_data.tile2.nc
cda5cd6cd756aeb9005abcb0b4b340f71a8a594d  sfc_data.tile3.nc
13daf822684541774c50ecb8fb5414df4729aa3e  sfc_data.tile4.nc
5bd807a5704111127d94b108b9119fb5afba8542  sfc_data.tile5.nc
727953f7d129bb536e9c5bb14068cd3130db8d16  sfc_data.tile6.nc

cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow4-2018091100-2018091800/gdas.20180911/00
htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/FV3ICS/NODA-2018091100-2018091800.tar NODA-2018091100-2018091800/gdas.20180911/00/gdas*save
mv NODA-2018091100-2018091800/gdas.20180911/00/gdas.t00z.* .
rm -rf NODA-2018091100-2018091800
```

Modify the following files as follows:

<details><summary>setup_workflow.py</summary><p>

``` diff
diff --git a/ush/rocoto/setup_workflow.py b/ush/rocoto/setup_workflow.py
index d605fc3..09267d4 100755
--- a/ush/rocoto/setup_workflow.py
+++ b/ush/rocoto/setup_workflow.py
@@ -85,7 +85,7 @@ def get_gfs_cyc_dates(base):
     # Set GFS cycling dates
     hrdet = 0
     if gfs_cyc == 1:
-        hrinc = 24 - sdate.hour
+        hrinc = 288 - sdate.hour
         hrdet = edate.hour
     elif gfs_cyc == 2:
         if sdate.hour in [0, 12]:
@@ -638,9 +638,9 @@ def get_workflow_header(base):
     strings.append('\t<log verbosity="10"><cyclestr>&EXPDIR;/logs/@Y@m@d@H.log</cyclestr></log>\n')
     strings.append('\n')
     strings.append('\t<!-- Define the cycles -->\n')
-    strings.append('\t<cycledef group="first">&SDATE;     &SDATE;     06:00:00</cycledef>\n')
-    strings.append('\t<cycledef group="enkf" >&SDATE;     &EDATE;     06:00:00</cycledef>\n')
-    strings.append('\t<cycledef group="gdas" >&SDATE;     &EDATE;     06:00:00</cycledef>\n')
+    strings.append('\t<cycledef group="first">&SDATE;     &SDATE;    288:00:00</cycledef>\n')
+    strings.append('\t<cycledef group="enkf" >&SDATE;     &EDATE;    288:00:00</cycledef>\n')
+    strings.append('\t<cycledef group="gdas" >&SDATE;     &EDATE;    288:00:00</cycledef>\n')
     if base['gfs_cyc'] != 0:
         strings.append('\t<cycledef group="gfs"  >&SDATE_GFS; &EDATE_GFS; &INTERVAL_GFS;</cycledef>\n')
```
</p></details>

<details><summary>workflow_utils.py</summary><p>

``` diff
diff --git a/ush/rocoto/workflow_utils.py b/ush/rocoto/workflow_utils.py
index 6bbaaf9..e6afc9a 100755
--- a/ush/rocoto/workflow_utils.py
+++ b/ush/rocoto/workflow_utils.py
@@ -209,7 +209,7 @@ def create_firstcyc_task(cdump='gdas'):

     deps = []
     data = '&EXPDIR;/logs/@Y@m@d@H.log'
-    dep_dict = {'type':'data', 'data':data, 'offset':'24:00:00'}
+    dep_dict = {'type':'data', 'data':data, 'offset':'288:00:00'}
     deps.append(rocoto.add_dependency(dep_dict))
     dep_dict = {'type':'cycleexist', 'condition':'not', 'offset':'-06:00:00'}
     deps.append(rocoto.add_dependency(dep_dict))
```
</p></details>




<details><summary>exglobal_analysis_fv3gfs.sh.ecf.spinup</summary><p>

``` diff
113,114c113
< PATH1="/gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/NODA-2018091100-2018091800/"
< nexrad_L2RWBUFR="${PATH1}/${gdas_gfs}.$PDY/$cyc/${OPREFIX}drw.nexrad.bufr${OSUFFIX}"
---
> nexrad_L2RWBUFR="/gpfs/hps3/emc/meso/save/Donald.E.Lippi/model_spinup/run_gsi/nexrad_2018092300_fv3.t00z_drw.bufr"
174,187c173,186
< SFCG03=${SFCG03:-${COMIN_GES}/${GPREFIX}sfcf003${GSUFFIX}}
< SFCG04=${SFCG04:-${COMIN_GES}/${GPREFIX}sfcf004${GSUFFIX}}
< SFCG05=${SFCG05:-${COMIN_GES}/${GPREFIX}sfcf005${GSUFFIX}}
< SFCGES=${SFCGES:-${COMIN_GES}/${GPREFIX}sfcf006${GSUFFIX}}
< SFCG07=${SFCG07:-${COMIN_GES}/${GPREFIX}sfcf007${GSUFFIX}}
< SFCG08=${SFCG08:-${COMIN_GES}/${GPREFIX}sfcf008${GSUFFIX}}
< SFCG09=${SFCG09:-${COMIN_GES}/${GPREFIX}sfcf009${GSUFFIX}}
< ATMG03=${ATMG03:-${COMIN_GES}/${GPREFIX}atmf003${GSUFFIX}}
< ATMG04=${ATMG04:-${COMIN_GES}/${GPREFIX}atmf004${GSUFFIX}}
< ATMG05=${ATMG05:-${COMIN_GES}/${GPREFIX}atmf005${GSUFFIX}}
< ATMGES=${ATMGES:-${COMIN_GES}/${GPREFIX}atmf006${GSUFFIX}}
< ATMG07=${ATMG07:-${COMIN_GES}/${GPREFIX}atmf007${GSUFFIX}}
< ATMG08=${ATMG08:-${COMIN_GES}/${GPREFIX}atmf008${GSUFFIX}}
< ATMG09=${ATMG09:-${COMIN_GES}/${GPREFIX}atmf009${GSUFFIX}}
---
> SFCG03=${SFCG03:-${COMIN_GES}/${GPREFIX}sfcf285${GSUFFIX}}
> SFCG04=${SFCG04:-${COMIN_GES}/${GPREFIX}sfcf286${GSUFFIX}}
> SFCG05=${SFCG05:-${COMIN_GES}/${GPREFIX}sfcf287${GSUFFIX}}
> SFCGES=${SFCGES:-${COMIN_GES}/${GPREFIX}sfcf288${GSUFFIX}}
> SFCG07=${SFCG07:-${COMIN_GES}/${GPREFIX}sfcf289${GSUFFIX}}
> SFCG08=${SFCG08:-${COMIN_GES}/${GPREFIX}sfcf290${GSUFFIX}}
> SFCG09=${SFCG09:-${COMIN_GES}/${GPREFIX}sfcf291${GSUFFIX}}
> ATMG03=${ATMG03:-${COMIN_GES}/${GPREFIX}atmf285${GSUFFIX}}
> ATMG04=${ATMG04:-${COMIN_GES}/${GPREFIX}atmf286${GSUFFIX}}
> ATMG05=${ATMG05:-${COMIN_GES}/${GPREFIX}atmf287${GSUFFIX}}
> ATMGES=${ATMGES:-${COMIN_GES}/${GPREFIX}atmf288${GSUFFIX}}
> ATMG07=${ATMG07:-${COMIN_GES}/${GPREFIX}atmf289${GSUFFIX}}
> ATMG08=${ATMG08:-${COMIN_GES}/${GPREFIX}atmf290${GSUFFIX}}
> ATMG09=${ATMG09:-${COMIN_GES}/${GPREFIX}atmf291${GSUFFIX}}
258,259c257,258
<    SFCGES_ENSMEAN=${SFCGES_ENSMEAN:-${COMIN_GES_ENS}/${GPREFIX}sfcf006.ensmean${GSUFFIX}}
<    ATMGES_ENSMEAN=${ATMGES_ENSMEAN:-${COMIN_GES_ENS}/${GPREFIX}atmf006.ensmean${GSUFFIX}}
---
>    SFCGES_ENSMEAN=${SFCGES_ENSMEAN:-${COMIN_GES_ENS}/${GPREFIX}sfcf288.ensmean${GSUFFIX}}
>    ATMGES_ENSMEAN=${ATMGES_ENSMEAN:-${COMIN_GES_ENS}/${GPREFIX}atmf288.ensmean${GSUFFIX}}
503c502
< DOL2RW="YES" && DONST="NO"
---
> DOL2RW="YES" #&& DONST="NO"
568c567
<          $NLN $SFCGES_ENSMEAN sfcf06_anlgrid
---
>          $NLN $SFCGES_ENSMEAN sfcf288_anlgrid
698c697
<   regional=.false.,global_l2rw=.false.,nlayers(63)=3,nlayers(64)=6,
---
>   regional=.false.,global_l2rw=.true.,nlayers(63)=3,nlayers(64)=6,
736c735
< !   l2rwbufr_1    rw          null        l2rw                0.0     0     0
---
>    l2rwbufr_1    rw          null        l2rw                0.0     0     0
```
</p></details>


<details><summary>exglobal_fcst_nemsfv3gfs.sh</summary><p>

``` diff
diff --git a/scripts/exglobal_fcst_nemsfv3gfs.sh b/scripts/exglobal_fcst_nemsfv3gfs.sh
index c2037c0..79c5f75 100755
--- a/scripts/exglobal_fcst_nemsfv3gfs.sh
+++ b/scripts/exglobal_fcst_nemsfv3gfs.sh
@@ -132,8 +132,8 @@ if [ $MEMBER -lt 0 ]; then
   rprefix=$rCDUMP
   memchar=""
 else
-  prefix=enkf$CDUMP
-  rprefix=enkf$rCDUMP
+  prefix=enkf.$CDUMP
+  rprefix=enkf.$rCDUMP
   memchar=mem$(printf %03i $MEMBER)
 fi
 PDY=$(echo $CDATE | cut -c1-8)
@@ -151,7 +151,6 @@ gmemdir=$ROTDIR/${rprefix}.$gPDY/$gcyc/$memchar
 warm_start=${warm_start:-".false."}
 read_increment=${read_increment:-".false."}
 restart_interval=${restart_interval:-0}
-
 # Determine if this is a warm start or cold start
 if [ -f $gmemdir/RESTART/${PDY}.${cyc}0000.coupler.res ]; then
   export warm_start=".true."
```
</p></details>




<details><summary>drive_makeprepbufr.sh</summary><p>

``` diff
diff --git a/ush/drive_makeprepbufr.sh b/ush/drive_makeprepbufr.sh
index 7b09821..21f4f52 100755
--- a/ush/drive_makeprepbufr.sh
+++ b/ush/drive_makeprepbufr.sh
@@ -75,9 +75,9 @@ for bufrname in $BUFRLIST; do
 done

 # Link first guess files
-$NLN $COMIN_GES/${GPREFIX}atmf003${GSUFFIX} ./atmgm3$GSUFFIX
-$NLN $COMIN_GES/${GPREFIX}atmf006${GSUFFIX} ./atmges$GSUFFIX
-$NLN $COMIN_GES/${GPREFIX}atmf009${GSUFFIX} ./atmgp3$GSUFFIX
+$NLN $COMIN_GES/${GPREFIX}atmf285${GSUFFIX} ./atmgm3$GSUFFIX
+$NLN $COMIN_GES/${GPREFIX}atmf288${GSUFFIX} ./atmges$GSUFFIX
+$NLN $COMIN_GES/${GPREFIX}atmf291${GSUFFIX} ./atmgp3$GSUFFIX

 [[ -f $COMIN_GES/${GPREFIX}atmf004${GSUFFIX} ]] && $NLN $COMIN_GES/${GPREFIX}atmf004${GSUFFIX} ./atmgm2$GSUFFIX
 [[ -f $COMIN_GES/${GPREFIX}atmf005${GSUFFIX} ]] && $NLN $COMIN_GES/${GPREFIX}atmf005${GSUFFIX} ./atmgm1$GSUFFIX
```
</p></details>

<details><summary>config.fcst</summary><p>

``` diff
diff ../FreeRunLow3-2018091100-2018091800/config.fcst config.fcst
110c110
<     export restart_interval=6
---
>     export restart_interval=288
```
</p></details>




<details><summary>config.base</summary><p>

``` diff
diff ../FreeRunLow3-2018091100-2018091800/config.base config.base
171,173c171,173
< export EDATE=2018092218
< export assim_freq=6
< export PSLOT="FreeRunLow3-2018091100-2018091800"
---
> export EDATE=2018092200
> export assim_freq=288
> export PSLOT="FreeRunLow4-2018091100-2018091800"
207c207
<    export FHCYC=24
---
>    export FHCYC=288
214c214
< export FHMAX=9
---
> export FHMAX=291
```
</p></details>


```
913c22ac2408e333ce26e5df9f2385e2510a63a2  gdas.t00z.atmf000.nemsio
007e7b97a2ece2b708aead001ec925a97d8274cf  gdas.t00z.atmf003.nemsio
7cc51fa5330be461592a273eebef69cf1afd0b40  gdas.t00z.atmf006.nemsio
5afb69d530b3ce9873e9b0f1ea7ee1170f5d8c7d  gdas.t00z.atmf009.nemsio
c731945666ed8c05c6195d5efb79b32d06d8f4ab  gdas.t00z.atmf012.nemsio
f0f5c6ba0083e3160cc1182ff588f6abd6ebcd01  gdas.t00z.atmf015.nemsio
89984cbafd0832b32d8cb0d954c14616e428d0c5  gdas.t00z.atmf018.nemsio
bf1c6915c0ba09488b22e2c81f5aeb38d14e0d24  gdas.t00z.atmf021.nemsio
454439fbf14b8ddacbdb497b9c652d19dc1c5fe0  gdas.t00z.atmf024.nemsio
e0910ff62b1ee31357ce22131967bb2ba3d4a91e  gdas.t00z.atmf027.nemsio
22c341439619868cb02c131f6b1e44cae142d567  gdas.t00z.atmf030.nemsio
272c9bf4d4b28da065ec3a55d99f21c4ee706893  gdas.t00z.atmf033.nemsio
ce78eb0a4b1e6c5a0e9bbf93600a157141f91743  gdas.t00z.atmf036.nemsio
274e253394cd3deffb9ece1bc4c14aefff4cbce8  gdas.t00z.atmf039.nemsio
c5debb8c639a7da07fe7344381b3547e8309438e  gdas.t00z.atmf042.nemsio
9f92b29e5163c2804a412b29e3d934bb6a2eaab4  gdas.t00z.atmf045.nemsio
6904a266f2a03648cb99270eda3bf6b4f388da10  gdas.t00z.atmf048.nemsio
...
4b361a1111e654c0b1f244c9cf9fb917d85578b2  gdas.t00z.atmf285.nemsio
67813a7239298489194654108ae5fb2cf4db34fc  gdas.t00z.atmf288.nemsio
343a33c2b1bd507ff4c71bd781de34c2e1615a79  gdas.t00z.atmf291.nemsio
```

``` diff
diff --git a/fv3_historical/global_convinfo.txt.2018022818 b/fv3_historical/global_convinfo.txt.2018022818
index 01706df..df0e47c 100755
--- a/fv3_historical/global_convinfo.txt.2018022818
+++ b/fv3_historical/global_convinfo.txt.2018022818
@@ -197,7 +197,8 @@
  dw       100    0   -1     3.0      0      0      0   4.0   5.0   2.0   8.0  0.000001     0    0.     0.      0    0.     0.
  dw       101    0   -1     3.0      0      0      0   4.0   5.0   2.0   8.0  0.000001     0    0.     0.      0    0.     0.
  srw      999    0   -1     2.5      0      0      0  10.0  10.0   1.0  10.0  0.000000     0    0.     0.      0    0.     0.
- rw       999    0   -1     2.5      0      0      0  10.0  10.0   2.0  10.0  0.000000     0    0.     0.      0    0.     0.
+! rw       999    0    1     0.5      0      0      0   5.0  10.0   1.0  10.0  0.000000     0    0.     0.      0    0.     0.
+ rw       999    0    1     2.5      0      0      0  10.0  10.0   2.0  10.0  0.000000     0    0.     0.      0    0.     0.
  gps      004    0    1     3.0      0      0      0  10.0  10.0   1.0  10.0  0.000000     0    0.     0.      0    0.     0.
  gps      041    0   -1     3.0      0      0      0  10.0  10.0   1.0  10.0  0.000000     0    0.     0.      0    0.     0.
  gps      722    0    1     3.0      0      0      0  10.0  10.0   1.0  10.0  0.000000     0    0.     0.      0    0.     0.
```

```
cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow4-2018091100-2018091800
rocoto_viewer.py -w FreeRunLow4-2018091100-2018091800.xml -d FreeRunLow4-2018091100-2018091800.db
boot the analysis of next cycle, forecast, and post

cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/model_spinup
ksh nemsio2nc4_run.ksh

cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/model_spinup/archive
bsub < copy.ksh
bsub < arch.FreeRunLow4.ksh
```

</p></details>



