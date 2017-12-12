The purpose of this wiki is to collect information for using cluster.

# Overview
This information needs confirmation, and more information may be collected in the future
* 4 head node: sug-login1 ~ sug-login4, each has 4 cores, 8G memory
* 1 head node: sug-app1, 4 cores, 16G memory, can be only accessed through sug-login1 (ssh sug-app1 within sug-login1)
* x compute node (not sure): each has 24 cores and ~200G memory

# Queues
There're different queues on the cluster, but I think we're only allowed to run on the _analysis_ queue? You may check the queue status using ```qstat -Q```

# Submit jobs
For most operations the qsub command is used to submit a script which will be run on the cluster. Some useful Torque parameters (you may include these options in the header of your script):
```
#!/bin/bash

#$ -N job_name
#$ -I ppn=[count] ### specify number of cores requested (default is 1?)
#$ -I mem=2048mb  ### specify amount of memory (default is ?)
#$ -q analysis    ### specify queue
#$ -V             ### export your current environment parameters to the job
#$ -d             ### change the working directory ()
#$ -e ~/std.err   ### redirect stderr to this file
#$ -o ~/std.out   ### redirect stdout to this file
#$ -t 1-10        ### define array jobs (in this case will run 10 jobs), use $SGE_TASK_ID to get access to the array index
```

# Storage

