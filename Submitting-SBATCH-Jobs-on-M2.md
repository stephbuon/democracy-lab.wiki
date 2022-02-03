In some cases RAs may want to submit an SBATCH job on M2. 

This page answers: What is an SBATCH job? When might I want to submit one? What are the steps for doing so? 


#### What is an SBATCH job? 


You don't need to have a complex understanding of SLURM to submit an SBATCH job. In fact, the purpose of this page is to enable you to navigate the world of SBATCH submission without getting into the nitty-gritty. However, if you're interested in the details, see the SLURM workload Manager [quick start](https://slurm.schedmd.com/quickstart.html).

#### When might I want to submit one?


#### What are the steps for doing so? 


##### Custom configuration of SBATCH jobs

Submit a Python sbatch file and source a Python script in another file:
- Instead of python <file name>, run it as python -m <modulename>
- So if I wanted to run hansardworker.py I would do: python -m hansard.worker
