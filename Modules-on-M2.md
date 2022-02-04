### R Modules


### Python Modules 



### Custom Python Modules 
Running a Python script over M2's terminal is usually as easy as loading the module (i.e., `module load python/3`) and then executing the script (i.e., `python <script name>`). However, you may want to run a custom module that does not live on PyPI (like the democracy-lab module). This section describes how to submit a Python job while sourcing the code from another module (folder). 

In your terminal or SBATCH file, use: `python -m <module name>`.

So, if you wanted to run `hansard/worker.py` from (enter), you would write: `python -m hansard.worker`