In some cases RAs may want to submit an SBATCH job on M2. 

This page answers: What is an SBATCH job? When might I want to submit one? What are the steps for doing so? 

#### What is an SBATCH job? 
M2 uses a workload manager named "SLURM." SLURM is responsible for making sure that everyone who wants to use M2 is able to request resources. One way to request resources from SLURM is to submit an SBATCH job. 

You can submit an sbatch job using the `sbatch` command followed by the name of your SBATCH script. For example: `sbatch <my job>.sbatch`.

An SBATCH script should contain information about (enter). 
More information about SBATCH scripts will be described 


SBATCH jobs are submitted with SBATCH files. An SBATCH file outlines the rules 

SBATCH jobs are submitted non-interactively, meaning that unlike using JupyterNotebooks or RStudio, once a 

You don't need to have a complex understanding of SLURM to submit an SBATCH job. In fact, the purpose of this page is to help you navigate the world of SBATCH submissions without getting into the nitty-gritty. However, if you're interested in the details, see the official SLURM workload Manager [quick start guide](https://slurm.schedmd.com/quickstart.html).

#### When might I want to submit one?


#### What are the steps for doing so? 


##### Custom configuration of SBATCH jobs

Submit a Python sbatch file and source a Python script in another file:
- Instead of python <file name>, run it as python -m <modulename>
- So if I wanted to run hansardworker.py I would do: python -m hansard.worker
