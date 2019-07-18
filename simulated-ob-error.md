# **REAL OBS CASE**
```
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE
ksh run_realobs.ksh

cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/global-workflow-20190306/ush
bsub < fv3gfs_chgres.sh

cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2019051900/realobs/
rm -rf enkfgdas.20190519 gdas.20190519
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2019051900/FV3ICS/realobs/enkfgdas.20190519 .
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2019051900/FV3ICS/realobs/gdas.20190519 .

cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2019051900/realobs
vi realobs.xml [take out vrfy and arch steps]
ksh run.ksh

cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/rw_tools
ksh getnexrad.ksh

cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/global-workflow-20190306/sorc/gsi.fd/scripts
vi exglobal_analysis_fv3gfs.sh.ecf.realobs

jobs/JGLOBAL_ENKF_INNOVATE_OBS:export COMIN_GES_ENS="$ROTDIR/enkf.gdas.$gPDY/$gcyc"
jobs/JGLOBAL_ENKF_UPDATE:export COMIN_GES_ENS="$ROTDIR/enkf.gdas.$gPDY/$gcyc"
jobs/JGLOBAL_ANALYSIS:export COMIN_GES_ENS="$ROTDIR/enkf.gdas.$gPDY/$gcyc"
jobs/JGLOBAL_ENKF_SELECT_OBS:export COMIN_GES_ENS="$ROTDIR/enkf.gdas.$gPDY/$gcyc"

cd /gpfs/hps2/stmp/Donald.E.Lippi/RUNDIRS/realobs/2019051906/gfs/realobs_gfsanal_06
cp fort.209 fort.209.realobs
htar -cvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/realobs_vs_simobs/fort.209.realobs.tar fort.209.realobs

cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/rwfits/realobs_vs_simobs
htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/realobs_vs_simobs/fort.209.realobs.tar
ksh run_plot_rwfits.ksh

```

# **SIMULATED OBS CASE**
```
cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/PhD-globalRadarOSSE
ksh run_simobs.ksh

cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/global-workflow-20190306/ush
bsub < fv3gfs_chgres.sh

cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2019051900/simobs/
rm -rf enkfgdas.20190519 gdas.20190519
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2019051900/FV3ICS/simobs/enkfgdas.20190519 .
mv /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2019051900/FV3ICS/simobs/gdas.20190519 .

!cd /gpfs/hps2/ptmp/Donald.E.Lippi/fv3gfs_dl2rw/2019051900/realobs/gfs.20190519/06
!htar -cvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/realobs_vs_simobs/gfs.t06z.atmges.nemsio.tar gfs.t06z.atmg*

cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/rwfits/realobs_vs_simobs
ksh getatmges.ksh

cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run
ksh run_real_vs_sim.ksh

cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/obssim/fortran/run/simbufr
htar -cvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/realobs_vs_simobs/simbufr.tar nexrad_2019051906_fv3.t06z_drw.bufr

cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/rw_tools
htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/realobs_vs_simobs/diag_conv_ges.2019051906_perturbed_1p00_250.tar
htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/realobs_vs_simobs/simbufr.tar
htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/realobs_vs_simobs/simbufr_perturbed.tar

cd /gpfs/hps3/emc/meso/save/Donald.E.Lippi/global-workflow-20190306/sorc/gsi.fd/scripts
vi exglobal_analysis_fv3gfs.sh.ecf.simobs
ln -sf exglobal_analysis_fv3gfs.sh.ecf.simobs exglobal_analysis_fv3gfs.sh.ecf

cd /gpfs/hps3/emc/meso/noscrub/Donald.E.Lippi/fv3gfs_dl2rw/2019051900/simbufr

cd /gpfs/hps2/stmp/Donald.E.Lippi/RUNDIRS/simobs/2019051906/gfs/simobs_gfsanal_06
cp fort.209 fort.209.simobs.perfect
htar -cvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/realobs_vs_simobs/fort.209.simobs.perfect.tar fort.209.simobs.perfect
cp fort.209 fort.209.perturbed_1p00_250
htar -cvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/realobs_vs_simobs/fort.209.perturbed_1p00_250.tar fort.209.perturbed_1p00_250
cp fort.209 fort.209.perturbed_1p42_250
htar -cvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/realobs_vs_simobs/fort.209.perturbed_1p42_250.tar fort.209.perturbed_1p42_250
cp fort.209 fort.209.perturbed_1p00_1000
htar -cvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/realobs_vs_simobs/fort.209.perturbed_1p00_1000.tar fort.209.perturbed_1p00_1000

cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/PhD-globalOSSE/rwfits/realobs_vs_simobs
htar -xvf /NCEPDEV/emc-meso/5year/Donald.E.Lippi/rw_FV3GFS/realobs_vs_simobs/fort.209.simobs.perfect.tar

ksh run_plot_rwfits.ksh

```

