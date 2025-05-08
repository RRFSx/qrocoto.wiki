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

### Examples:
#### rinfo
```
rinfo [xmlfile]
```
This is to get the general information of a workflow, such as real-time or retro, current cycle. It outputs a cycle summary if no active cycle in a retro workflow.

### rrun
wrapper to the rocotorun command
```
rrun [xmlfile]
rrun [xmlfile] [offset]
```
`rrun` is to run the whole workflow (all possible cycles)    
`rrun 0` is to run the current cycle  
`rrun 0 ic` is to run the ic task in the current cycle   
`rrun 2024052700 ic` is to run the ic task in the 2024052700 cycle   

### rstat
wrapper to the rocotostat command
```
rsat [xmlfile]
rstat -1 [xmlfile]
rstat -2 [xmlfile]
rstat -20 [xmlfile]
rstat [+]1 [xmlfile]
rstat [+]2 [xmlfile]
rstat [+]20 [xmlfile]
``` 
The above command checks the running status of the current cycle, the previous, the 2 cycles and 20 cycles before the current cycle; the next, 2 cyles and 20 cycles after the current cycle.

### rboot
```
rboot <cycles> <tasks>
rboot 202405270000 lbc_g01
rboot 202405270000 -m=lbc
```
This is to rocotoboot tasks at the given cycles. The second line means to reboot the `lbc_g01` task at the 202405270000 cycle and the third line to reboot the `lbc` metatask at the 202405270000 cycle.

### rcheck
similar as `rboot`, but do rocotocheck

### rwind
similar as `rboot`, but do rocotowind

### rtasks
```
rtasks <tasks> [number] [xmlfile]
```
This is to check specified `tasks` for the past(realtime) or next(retro) `number` of cycles. If `number` is missing at the command line, rtasks will default it to 10.

### rcomplete
similar as `rboot`, but do rocotocomplete

## other handy tools
### findrrfsdirs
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
### bkg_run [num_seconds] [YYYYMMDDHHMM]
This command is to execute the `rrun [YYYYMMDDHHMM]` command repeatedly every `num_seconds` (if `num_seconds`is missing, every 60 seconds).       
It can emulate the effect of continuously executing the `rocotorun` command in the background, especially if `bkg_rrun` is launched inside [`screen`](https://www.youtube.com/watch?v=HomIzLB-HBc) or [`tmux`](https://www.youtube.com/watch?v=o-fwkpOy4j8) (both screen and tmux have been already installed and hence are available on all NOAA RDHPCS).   
This command may be helpful to act as `crontab` or `scrontab ` on Gaea; it is also helpful to reboot rrfs-workflow tandem tasks on a given cycle and make sure the next task runs upon the completion of the first task (eg. `bkg_rrun 202405270000`)
