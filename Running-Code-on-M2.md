https://s2.smu.edu/hpc/documentation/applications/python.html#running-python-non-interactively-in-batch-mode

Several scripts source other scripts. File paths are absolute (i.e. directories are mapped to the file hierarchy of the present repository). Therefore, code should be run in the (cloned) **democracy-lab** root folder. 

Set working directory to root in R: 
```
setwd("democracy-lab") # set working directory to democracy-lab. Add path if needed. 
```

Set working directory to root in Python: 
```
import os # import the os module
os.chdir('democracy-lab') # set working directory to democracy-lab. Add path if needed. 
```