A collection of scripts that wrap the rocoto* commands to help us check the workflow running status quickly, as well as a few other utilities.

FYI, [this presentation](https://docs.google.com/presentation/d/1H2pwch3QO26CwsYdg2Jb1iJCiigMIjU0RGddUJTZxs8/edit#slide=id.g2e928ff665d_0_0) documented how Craig and I used the qrocoto tool to monitor the realtime RRFS_B/RTMA_B running status and identify the causes for any potential problems.

### 1. Clone and load `qrocoto`
##### 1.1 Use the qrocoto under RRFS.v2 expdir
`qrocoto` is installed under each RRFS.v2 experiment directory. You can load `qrocoto` as follows:
```
source qrocoto/load_qrocoto.sh
```

##### 1.2 Use a standalone qrocoto
```
git clone https://github.com/rrfsx/qrocoto.git
source /PATH_TO_YOUR_qrocoto_location/load_qrocoto.sh
```
**NOTE**:  
1. Replace the above **/PATH_TO_YOUR_qrocoto_location** with your actual clone location.
2. You may put the above lines into your .bashrc file; hence, you can always use qrocoto.
3. The `qrocoto` is the same in 1.1 and 1.2

### 2. General information
**2.1** qrocoto can run with and without specifying an XML file name at the command line. 
If you don't specify, the qrocoto package will automatically check whether the following XML files exist under the current directory:
```
RTMA_3D.xml
HRRR_primary.xml
RAP_primary.xml
FV3LAM_wflow.xml
rrfs.xml
```
and if found, qrocoto will run based on that XML file.
    
If none of the above conditions exist, qrocoto will check how many XML files exist under the current directory.    
If multiple XML files, then qrocoto quits, and you will need to specify which XML file to use explicitly.   
If only one XML file, qrocoto will run based on that XML file

**2.2** qrocoto will define a **current cycle**. For real-time runs, it is the current UTC time; for retro runs, it is the first **active **cycle. If no active cycles, then output the cycle summary.

**2.3** qrocoto accepts task names **WITHOUT** the "-t" prefix, but needs a "-m=" prefix for a metatask (such as `-m=lbc`)

**2.4** For every command in qrocoto, you can add a command line option `-v10` at the end to run the rocoto command in verbose mode.

**2.5** In the following examples, `[]` indicates optional, `<>` means required, `|` means `or`

### 3. Examples:
#### 3.1 rinfo
```
rinfo [xmlfile]
```
This is to get the general information of a workflow, such as real-time or retro, current cycle. It outputs a cycle summary if no active cycle in a retro workflow.

#### 3.2 rrun
wrapper to the rocotorun command
```
rrun [xmlfile]
rrun [xmlfile] [offset]
```
`rrun` is to run the whole workflow (all possible cycles)    
`rrun 0` is to run the current cycle  
`rrun 0 ic` is to run the ic task in the current cycle   
`rrun 2024052700 ic` is to run the ic task in the 2024052700 cycle   

#### 3.3 rstat
wrapper to the rocotostat command
```
rsat [xmlfile]
rstat -1 [xmlfile]
rstat -2 [xmlfile]
rstat -20 [xmlfile]
rstat [+]1 [xmlfile]
rstat [+]2 [xmlfile]
rstat [+]20 [xmlfile]
rstat.all > tmp.txt
``` 
The above command checks the running status of the current cycle, the previous, the 2 cycles and 20 cycles before the current cycle; the next, 2 cyles and 20 cycles after the current cycle.

#### 3.4 rboot
```
rboot <cycles> <tasks>
rboot 202405270000 lbc_g01
rboot 202405270000 -m=lbc
```
This is to rocotoboot tasks at the given cycles. The second line means to reboot the `lbc_g01` task at the 202405270000 cycle and the third line to reboot the `lbc` metatask at the 202405270000 cycle.

#### 3.5 rcheck
similar as `rboot`, but do rocotocheck

#### 3.6 rwind
similar as `rboot`, but do rocotowind

#### 3.7 rtasks
```
rtasks <tasks> [number] [xmlfile]
```
This is to check specified `tasks` for the past(realtime) or next(retro) `number` of cycles. If `number` is missing at the command line, rtasks will default it to 10.

#### 3.8 rcomplete
similar as `rboot`, but do rocotocomplete

### 4. other handy tools
#### 4.1 findrrfsdirs
Help to quickly find the COM, STMP, and LOG directories based on the current directory.   
For example, if the current directory is   
`/scratch1/BMC/wrfruc/gge/OPSROOT/hrly_12km/com/rrfs/v2.0.9/rrfsdet.20240527/09`,     
   
`findrrfsdirs` will output:
```
exp: /scratch1/BMC/wrfruc/gge/OPSROOT/hrly_12km/exp                                   
logs: /scratch1/BMC/wrfruc/gge/OPSROOT/hrly_12km/com/rrfs/v2.0.9/logs/rrfsdet.20240527/09                                                                                   
com: /scratch1/BMC/wrfruc/gge/OPSROOT/hrly_12km/com/rrfs/v2.0.9/rrfsdet.20240527/09   
stmp: /scratch1/BMC/wrfruc/gge/OPSROOT/hrly_12km/stmp
```   
#### 4.2 bkg_rrun [num_seconds] [YYYYMMDDHHMM]
This command is to execute the `rrun [YYYYMMDDHHMM]` command repeatedly every `num_seconds` (if `num_seconds`is missing, every 60 seconds).       
It can emulate the effect of continuously executing the `rocotorun` command in the background, especially if `bkg_rrun` is launched inside [`screen`](https://www.youtube.com/watch?v=HomIzLB-HBc) or [`tmux`](https://www.youtube.com/watch?v=o-fwkpOy4j8) (both screen and tmux have been already installed and hence are available on all NOAA RDHPCS).   
This command may be helpful to act as `crontab` or `scrontab ` on Gaea; it is also helpful to reboot rrfs-workflow tandem tasks on a given cycle and make sure the next task runs upon the completion of the first task (eg. `bkg_rrun 202405270000`)

#### 4.3 prep_stabias
This is used to prepare the initial satibas files. Check the `rrfs-workflow in depth` slides.

#### 4.4 checkrrfsxml
This is to get a quick summary of what tasks and cycledefs are defined in `rrfs.xml`

#### 4.5 checkDA
This is to get a quick summary of current DA settings based on `rrfs.xml`, `config/convinfo`, `config/satinfo` and `config/jedivar.yaml`.

#### 4.6 yaml_list_obs, yaml_keep_obs, yaml_remove_obs
`yaml_list_obs jedivar.yaml` lists available observers in the given super YAML file (jedivar.yaml or getkf.yaml).  
`yaml_keep_obs jedivar.yaml "t133,q133,uv233"` keeps **ONLY** the specified t133,q133,uv233 observers in the given super YAML file.  
`yaml_remove_obs jedivar.yaml "t133,q133,uv233"` removes the specified t133,q133,uv233 observers from the given super YAML file.  

#### 4.7 satinfo_list_sis, satinfo_keep_sis, satinfo_remove_sis
Note: `sis` stands for `Senor/Instrument/Satellite`.  
`satinfo_list_sis satinfo` lists available SISs in the satinfo file.  
`satinfo_keep_sis satinfo "abi_g16,abi_g18"` keeps **ONLY** the specified SISs in the satinfo file.  
`satinfo_remove_sis satinfo "abi_g16,abi_g18"` removes the specified SISs from the satinfo file.  

#### 4.8 convinfo_list_obs, convinfo_keep_obs, convinfo_remove_obs, convinfo_use_obs, convinfo_monitor_obs, convinfo_unuse_obs
```
# under expdir/config, assume qrocoto has been loaded 
convinfo_list_obs   convinfo
convinfo_remove_obs   convinfo  "t133,q133"        # remove the t133, q133 lines from convinfo
mv  convinfo_old001  convinfo                      # restore the original convinfo
convinfo_keep_obs    convinfo   "t133,q133,uv233"  # keep only the "t133, q133, uv233" lines in convinfo, remove all other entries
convinfo_monitor_obs   convinfo   "t133,uv233"     #  set the iuse=-1 for t133, ie. monitor
convinfo_unuse_obs   convinfo   "t133,uv233"       #  set the iuse=0 for t133, ie. do not use
convinfo_use_obs   convinfo   "t133,uv233"         #  set the iuse=1 for t133, ie. assimilate
```

#### 4.9 taskinfo
Quickly locate the log file, com and stmp directory of a task
For example,
```
taskinfo 202405060000 fcst
```
will return the following information instantly:
```
----log file:
/gpfs/f6/arfs-gsl/world-shared/gge/rrfs2/regressionTests/3km133tquv/com/rrfs/v2.1.2/logs/rrfs.20240506/00/det/rrfs_fcst_d3km_2024050600.log

---com output:
/gpfs/f6/arfs-gsl/world-shared/gge/rrfs2/regressionTests/3km133tquv/com/rrfs/v2.1.2/rrfs.20240506/00/fcst/det

---stmp output:
/gpfs/f6/arfs-gsl/world-shared/gge/rrfs2/regressionTests/3km133tquv/stmp/20240506/rrfs_fcst_00_v2.1.2/det
```

#### 4.10 sc, sq, sqq
These three commands wrap the `scontrol`, `squeue` commands.    
`sc <jobid>` shows the detailed information of a job    
`sq [len]` checks jobs of the current user   
`sq <user_name> [len]` checks jobs of the given user    
`sq all [len]` checks all jobs    
where `len` can be specified to change the maximum length for displaying job names.    
`sqq` is to run `sq` continuously every 30 seconds

#### 4.11 clean.comroot
This helps users clean the comroot directory after a retro is completed.
Users may want to modify the following sections to meet specific needs:
```
cleans["ungrib_ic"]=true
cleans["ungrib_lbc"]=true
cleans["ic"]=true
cleans["lbc"]=true
cleans["ioda_bufr"]=true

cleans["prep_ic"]=true
cleans["prep_lbc"]=true
cleans["fcst"]=true
cleans["jedivar"]=true
cleans["mpassit"]=true
```
