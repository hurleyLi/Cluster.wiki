The purpose of this wiki is to collect information for using cluster.

# Overview
This information needs confirmation, and more information may be collected in the future
* 4 head node: sug-login1 ~ sug-login4, each has 4 cores, 8G memory. login using ```ssh <username>@sug-login1.hgsc.bcm.edu```. You're not supposed to run anything on these nodes. These nodes are for submitting/managing compute jobs.
* 2 app nodes (more memory): You can some light analysis on these nodes. sug-app1: 8 cores, 32G memory; sug-app2: 4 cores, 16G memory. Can be only accessed through login node (e.g. `ssh sug-app1` within sug-login1)
* x compute node (not sure): each has 24 cores and ~188G memory (some old nodes might have less resources)

# Queues
There're different queues on the cluster, but I think we're only allowed to run on the _analysis_ queue? You may check the queue status using ```qstat -Q```

# Submit jobs
For most operations the qsub command is used to submit a script which will be run on the cluster. Some useful Torque parameters (you may include these options in the header of your script):
```
#!/bin/bash

#PBS -N job_name            ### specify job name
#PBS -l nodes=1:ppn=1       ### specify number of nodes and cores requested (default is 1?)
#PBS -l mem=2048mb          ### specify amount of memory (default is ?)
#PBS -q analysis            ### specify queue
#PBS -V                     ### export your current environment parameters to the job
#PBS -d directory           ### change the working directory
#PBS -e std.err             ### redirect stderr to this file
#PBS -o std.out             ### redirect stdout to this file
#PBS -A project_code        ### specify project code
#PBS -j oe                  ### Joins standard output and standard error
#PBS -t 1-10                ### define array jobs (in this case will run 10 jobs), use $PBS_ARRAYID to get access to the array index
```
If you want to check stdout and stderr in real time, do ```qsub -k oe``` when submitting the job
To submit interactive job, do ```qsub -I```

You can use array id to get certain lines from a file. e.g.
```
line=`sed -n "${PBS_ARRAYID}p" metadata.txt`
arr=($line)
field1=${arr[0]}
field2=${arr[1]}
field3=${arr[2]}
```

# Use ssh key to log in server
Step1: create keys at local computer
```
$ ssh-keygen
```

Step2: `scp` the generated public key from id_dsa.pub to remote server folder: ~/.ssh/, for instance
```
scp id_rsa.pub username@sug-login1.hgsc.bcm.edu:/users/username/.ssh/
```
You can rename it if id_dsa.pub already exist

Step3: In remote server ~/.ssh, add the new public key to the file authorized_keys
```
$ cat id_dsa.pub >> authorized_keys
```
Then you can remove id_dsa.pub

Once you have a key, it would be super easy to e.g. login, upload, or download files using alias, for example (change _username_):
```
alias log1="ssh username@sug-login1.hgsc.bcm.edu"
alias up="bash ~/.up.sh"
alias down="bash ~/.down.sh"

##########################

$cat ~/.up.sh
if [ -z $2 ]; then
    echo "up source destination"
    exit 1
fi
scp -r $1 username@sug-login1.hgsc.bcm.edu:/users/username/$2

###########################

$cat ~/.down.sh
if [ -z $1 ];then
    echo "down source destination"
    exit 1
fi
if [ -z $2 ]; then
    dest="."
else
    dest=$2
fi
scp -r username@sug-login1.hgsc.bcm.edu:/users/username/$1 $dest
```



