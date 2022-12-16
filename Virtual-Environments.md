# What are Virtual Environments?

When we work on separate computers, then our environments are generally different. Some have the most recent version of Stata, some older versions of Matlab. And even for the same software version, some installations will include certain packages and others do not. This makes collaboration and reproducibility difficult since our code may run on one machine but not on another.

Virtual environments is a local space on your computer with *fixed versions* of installed software. Another computer with the same virtual environment, i.e., the same fixed versions, should be able to run your code and exactly reproduce your output.

# How to Install Virtual Environments

How difficult it is to set up virtual environments up varies by software. 

### Python

Python makes is particularly easy. First you create a text file, commonly called `requirements.txt`, at the bottom of your git directory. This requirements file will look like this:
```
openpyxl==3.0.0
pandas==1.3.2
pandas-datareader==0.9.0
pyarrow==4.0.0
PyYAML==5.4.1
```
It is a list of software that is needed with associated version numbers.

Then you execute the two commands:
```
test -d venv || python3 -m venv venv
. venv/bin/activate && pip install -r requirements.txt
```
The first command checks if a directory `vent` exists. If it does not, then we tell python that a virtual environment is created in the folder `vent` using `python3 -m venv venv`. The second command installs the packages listed in `requirements.txt` into that `vent` folder. 

How does it work? When you ask Python to `import`, it will look for them in the `venv` folder before looking them into global environment. In this case you can be assured that you are always using `pandas` version 1.3.2, irrespective of whether you recently updated your local Anaconda distribution.

A final step is to add `venv` to the `.gitignore` file.