# qrocoto
A collection of 8 scripts that wrap the rocoto* commands to help us check the workflow running status Quickly.

### 1. Clone and load `qrocoto`
```
git clone https://github.com/rrfs2/qrocoto.git
```
```
module use /path/to/qrocoto/modulefiles
module load qrocoto
```
You may put the above lines into your .bashrc file; hence, you can always use qrocoto.

### 2. General information
2.1 qrocoto package can run with and without specifying an XML file name at the command line. 
If you don't specify what XML file, the qrocoto package will automatically check whether the following XML files exist under the current directory:
```
RTMA_3D.xml
HRRR_primary.xml
RAP_primary.xml
FV3LAM_wflow.xml
rrfs.xml
```
and if found, qrocoto will run based on that XML file.
    
If none of the above conditions exists, qrocoto will check how many XML files exist under the current directory.    
If multiple XML files, then qrocoto quits and you will need to specify what XML file to use.
If only one XML file, qrocoto will run based on that XML file

2.2 qrocoto will define a **current cycle**. For real-time runs, it is the current UTC time; for retro runs, it is the first cycle.

2.3 In the following examples, `[]` indicates optional, `<>` means required, `|` means `or`

### Examples:
#### rinfo
```
rinfo [xmlfile]
```
This is to check the general information of the workflow, such as realtime or retro runs? current cycle (first, last and most recent active cycles for retro runs)

### rrun
wrapper to the rocotorun command
```
rrun
```

### 
