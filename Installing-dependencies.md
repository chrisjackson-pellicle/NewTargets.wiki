All dependencies can be installed manually, as long as they in your `$PATH`. However, one of the options below is recommended. 

## filter_mega353.py

The only dependencies for `filter_mega353.py` are Python (tested with Python version 3.7), [BioPython][1] (tested with version 1.76) and [pandas][3].

### Installing with conda 
If you are using the [conda][2] package and environment manager (recommended), you can create a new environment for the NewTarget scripts and install the dependencies as follows:

```
conda create --name NewTargets python=3.7
conda activate NewTargets
conda install -c anaconda biopython
conda install pandas
```

You should then be able to run the script successfully.

### Using a Singularity container

---
## BYO_transcriptomes.py

### Installing with conda  

### Using a Singularity container


[1]: https://biopython.org/wiki/Download "Link to BioPython download page"
[2]: https://docs.conda.io/en/latest/miniconda.html "Link to miniconda download page"
[3]: https://pandas.pydata.org/pandas-docs/stable/getting_started/install.html "Link to pandas installation instructions"