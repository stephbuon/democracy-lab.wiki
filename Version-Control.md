(scientific coding practices -- to document the version used to produce results) 


In R, this can be acheived with [packrat](https://rstudio.github.io/packrat/). 

#### Install packrat: 
```
install.packages("packrat")
```
#### Usage:
```
packrat::init("/users/sbuongiorno/democracy-lab/quanteda-networks") # create and/or initalize a Packrat env
install.packages("tidyverse") # install packages like usual
```
#### Export names of packages and versions: 
```
packrat::snapshot() # export: packrat.lock file. To open: nano packrat.lock
```
