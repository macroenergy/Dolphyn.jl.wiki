Please watch the following video for an explanation for how to submit a job arrays with LLsub triples

[Submitting DOLPHYN Job Arrays using LLsub Triples](https://youtu.be/sfSFMUG-csM)

Here are some useful resources and scripts:

[MIT Supercloud -  Job Arrays with LLsub Triples in 3 Steps](https://supercloud.mit.edu/job-arrays-llsub-triples-3-steps)

[MIT Supercloud Practical HPC Course](https://learn.llx.edly.io/course/practical-hpc/) 
* Section on Running Jobs and Using the Scheduler is particularly useful
* Need to pass the course to get full node allocation. 


**Example of Julia Script Batching Run.jl Files**

Make sure to change how your dirnames are filtered. For the directory with all the DOLPHYN models in this example, the folder names include 2040 in them, hence why anything without 2040 is filtered out. 

```
# Load the file names
dataLoc = @__DIR__
dirnames = dataLoc.*"/".*readdir(dataLoc)

#Identify directories with DOLPHYN Models
dirnames = filter!(s->occursin(r"2040", s),dirnames)

#print(dirnames)

# Grab the argument that is passed in
# This is the index into fnames for this process
task_id = parse(Int,ARGS[1])
num_tasks = parse(Int,ARGS[2])

print(task_id)
print(num_tasks)

for dir in task_id+1:num_tasks:length(dirnames)
    print(string(dirnames[dir]))
    include(string(dirnames[dir])*"/Run.jl")
end

```


**Example of Bash File**

To use this file, make sure you change the first directory in the last line of code to the DOLPHYNJulEnv folder to where it is on your supercloud account, and to change the second directory to where the script that batches up your models is. 

```
#!/bin/bash                                                                                                                                                                

# Loading Modules                                                                                                                                                          

source /etc/profile
module load julia/1.7.3

echo $LLSUB_RANK
echo $LLSUB_SIZE

# Run the Script                                                                                                                                                           

julia --project=/home/gridsan/yshaker/DOLPHYN-dev_v3/DOLPHYN-dev/DOLPHYNJulEnv /home/gridsan/yshaker/DOLPHYN-dev_v3/DOLPHYN-dev/Example_Systems/passenger_veh_v2_cheaplf/run_jobs.jl $LLSUB_RANK $LLSUB_SIZE

```

**Command to submit job array triple**

If this is your first time submitting the script, the script needs to have execute permissions. First submit:

`chmod u+x batch_sub_v2.sh`

To use this command, navigate to where your sh file is, prior to running the LLsub command. 

`LLsub ./batch_sub_v2.sh [1,6,8]`
