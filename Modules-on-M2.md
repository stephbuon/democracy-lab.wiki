### R Modules


### Python Modules 



### Custom Python Modules 
Running a Python script over M2's terminal is usually as easy as loading the module (i.e., `module load python/3`) and then executing the script (i.e., `python <script name>`). However, you may want to run a custom module that does not live on PyPI (like the democracy-lab module). 

To submit a Python job while sourcing the code from another, custom module (which would live in another folder), in your terminal or [SBATCH file](https://github.com/stephbuon/democracy-lab/wiki/Submitting-SBATCH-Jobs-on-M2), type: `python -m <module name>`.

So, if you wanted to run `hansard/worker.py` from [hansard-speakers](https://github.com/stephbuon/hansard-speakers), you would write: `python -m hansard.worker`