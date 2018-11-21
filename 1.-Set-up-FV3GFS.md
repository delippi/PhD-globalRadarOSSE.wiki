# Set up FV3GFS

`git clone --recursive gerrit:fv3gfs`  
`cd fv3gfs`  
`cd sorc`  
`sh checkout.sh`  
`sh build_all.sh`  
`sh link_fv3gfs.sh emc[nco] cray[theia]`  


`cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs/sorc/gsi.fd/ush`  
`vi build_all.sh` [compile only GSI and clean=NO]  
`vi build_gsi.sh` [clean=NO]  


modified files:  
`/scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs/ush/fv3ics.py`  
`/scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs/sorc/gsi.fd/scripts/exglobal_analysis_fv3gfs.sh.ecf`  
`/scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs/sorc/gsi.fd/src/gsimod.F90`  
`/scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs/sorc/gsi.fd/src/setuprw.f90`  
`/scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs/sorc/gsi.fd/src/gridmod.F90`  
`/scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs/sorc/gsi.fd/src/gsisub.F90`  
`/scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs/sorc/gsi.fd/src/general_read_gfsatm.f90`  
`/scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs/sorc/gsi.fd/fix/global_anavinfo.l64.txt.w`  

`cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs/sorc`  
`sh build_gsi.sh`  
`sh link_fv3gfs.sh emc[nco] cray[theia]`  

`cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs/sorc/gsi.fd`  
```
git branch 
     [* (HEAD detached at fv3da.v1.0.14)]
```  
`git branch -a`  
`git push --delete origin <branch_name>`  
`git branch -d <branch_name>`  
`git branch -b dl2rw_global`  
`git add [names of modified files]`  
`git commit`  
`git push origin dl2rw_global`  

`cd /scratch4/NCEPDEV/fv3-cam/save/Donald.E.Lippi/fv3gfs-setup-exp`  
`ksh run.ksh`  

`vi config.base`  
`rm -f config.base.default`  

`cd /scratch4/NCEPDEV/fv3-cam/noscrub/Donald.E.Lippi/fv3gfs_dl2rw_DAS_exp_001_2018050218`  
`ksh run.ksh`  