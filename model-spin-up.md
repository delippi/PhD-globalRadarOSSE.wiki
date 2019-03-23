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

## 2. Run 3rd experiment to run forecast from the analysis in Step 2.

<details><summary>CLICK HERE TO SEE DETAILS</summary><p>

```
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE/get_ics
ksh get_ics.ksh.improved
mkdir -p /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/FreeRunLow3-2018091100-2018091800
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE
ksh run_FreeRunLow3.ksh

#rm -rf /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow3-2018091100-2018091800/gdas.20180911
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS.getics
mv NODA-2018091100-2018091800 FreeRunLow3-2018091100-2018091800
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100
mkdir -p /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS
mv ./FV3ICS.getics/FreeRunLow3-2018091100-2018091800/ ./FV3ICS/.
mkdir -p /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow3-2018091100-2018091800
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow3-2018091100-2018091800
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/FreeRunLow3-2018091100-2018091800/gdas.20180911 .
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FV3ICS/FreeRunLow3-2018091100-2018091800/enkf.gdas.20180911 ./enkfgdas.20180911
cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow3-2018091100-2018091800/gdas.20180911/00/INPUT
htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/FreeRunLow2-2018091100-2018091800.ics.tar
mv INPUT/* .

cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow3-2018091100-2018091800
vi config.base
export FHMIN=0
export FHMAX=9
export gfs_cyc=1
export DOHYBVAR="NO"
export FHCYC=24
export DONST="YES"
export nst_anl=.false.

vi config.resources
export wtime_fcst="06:00:00"

vi config.fcst
export hord_mt_nh_nonmono=5
export hord_xx_nh_nonmono=5
export DIAG_TABLE="$HOMEgfs/parm/parm_fv3diag/diag_table"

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

cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/global-workflow-20190306/sorc/gsi.fd/scripts
vi exglobal_analysis_fv3gfs.sh.ecf.spinup
ln -sf exglobal_analysis_fv3gfs.sh.ecf.spinup exglobal_analysis_fv3gfs.sh.ecf
export DIAG_TABLE=${DIAG_TABLE_ENKF:-${DIAG_TABLE:-$PARM_FV3DIAG/diag_table}}


cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2018091100/FreeRunLow3-2018091100-2018091800
ksh run.ksh
```

</p></details>




