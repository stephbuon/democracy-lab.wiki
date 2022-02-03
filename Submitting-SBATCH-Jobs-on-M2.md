In some cases RAs may want to submit an SBATCH job on M2. 

This page answers: What is an SBATCH job? When might I want to submit an SBATCH job? What are the steps for submitting an SBATCH job? 

### What is an SBATCH job? 
M2 uses a workload manager named "SLURM." SLURM is responsible for making sure that everyone who wants to use M2 is able to request resources. One way to request resources from SLURM is to submit an SBATCH job. 

> Note: You don't need to have a complex understanding of SLURM to submit an SBATCH job. In fact, the purpose of this page is to help you navigate the world of SBATCH submissions without getting into the weeds. However, if you're interested in the details, see the official SLURM workload Manager [quick start guide](https://slurm.schedmd.com/quickstart.html).

### When might I want to submit an SBATCH job?
You probably want to submit an SBATCH job if: a) your code is past the troubleshooting stage; b) you are requesting a lot of resources; c) you expect your code to run for multiple hours. In this last example, running a job for several hours can be unstable if you are using an interactive portal or running code via terminal. An Internet outage can break your connection. 

> Note: We recommend submitting a job after your code is past the troubleshooting stage because SBATCH jobs are non-interactive. This means that unlike when using JupyterNotebooks or RStudio, once a job begins you won't be able to edit the code. Instead, if you want to revise the code you can cancel your job. You can use `scancel <job ID>` to cancel a single job, or `scancel -u $USER` to cancel all jobs.

### What are the steps for submitting an SBATCH job? 
First you will need to create an sbatch file. On M2 you can do this with nano or vim.

To use nano to create and open an sbatch file: `nano <my file>.sbatch`

An SBATCH file should contain information such as: a) the name of the job; b) the name for an out file (which will serve as a log for print statements, errors, etc.); c) the compute nodes that the job can run on; d) the amount of memory to be allocated to the job; and e) the names of the modules to be used. If running the job in parallel, the SBATCH job should also contain the amount of cores requested. For more information about submitting multi-threaded jobs, see the [CRC's page](). 

Example:
```
#!/bin/bash
#SBATCH -J topic_model # the name of the job
#SBATCH -o topic_model.out # the name of the out file
#SBATCH -p standard-mem-m,standard-mem-l,medium-mem-2,medium-mem-1-m # the compute nodes requested
#SBATCH --mem=250G # the amount of memory requested
#SBATCH --exclusive

module purge # it's a good habit to purge modules before loading one
module load python/3 # load python/3 for Python or Rscript for R

python topic_model.py # point to your file
```

Type `ctrl` + `x` to exit nano and `ctrl` + `s` to save your work. 

You can submit an sbatch job using the `sbatch` command followed by the name of your SBATCH script. For example: `sbatch <my job>.sbatch`.

### Custom configuration of SBATCH jobs
In some cases you may want to configure your SBATCH file so you can allocate additional cores for parallelization or (enter).  


To submit an sbatch job
Submit a Python sbatch file and source a Python script in another file:
- Instead of python <file name>, run it as python -m <modulename>
- So if I wanted to run hansardworker.py I would do: python -m hansard.worker
