Software
========

You should have the following software installed on your computer:

Text Editor
-----------

Modern text editors include syntax highlighting, completion, and allow
you to execute code interactively. I recommend using a single text
editor for use across all code files.

Many choices are available and you should experiment and see what works
best for you. Emacs and Vim are classics. I currently use Visual Studio
Code, which has an integrated terminal as well as excellent extensions
for Python, Stata, and Latex. I have also heard good things about
Sublime, though I have not used it myself.

Python
------

Python is the primary tool we use to download and clean data before
final analysis.

It’s two main advantages over Stata are the ability to chain commands in
a single line of code and to work on datasets without loading.

You should install:

1.  Anaconda Python distribution.

2.  With `conda install PACKAGE` the following pacakges:
    `wget, pyarrow`.

3.  Using `conda install -c anaconda PACKGE` install `pandas-datareader`

4.  Using `conda install -c conda-forge PACKAGE` install `linearmodels`.

5.  General advice is to use `conda install` whenever possible and
    minimize the use of `pip install`. Mixing the two can create
    complicated dependencies and make it difficult to maintain and
    update your Anaconda distribution.

Sometimes executing python from terminal or a shell script will call on
an old version of python, rather than Anaconda. If this happens to you
try the following:

1.  Type `echo $PATH`. If you see `/opt/anaconda3/bin` towards the end
    of the path, after `/usr/local/bin`, then the system finds the systems
    built-in version of python first and executes it.

2.  To give anaconda preference, run `conda init` if you use the bash
    shell or `conda init zsh` if you use the zsh shell.

The best lesson I have found on how to use Python (and Pandas
specifically) are:

-   [The introductory and intermediate lessons on Software
    Carpentry](https://software-carpentry.org/lessons/)

-   [QuantEcon’s data science course](https://datascience.quantecon.org)

-   [The Python Data Science
    Handbook](https://jakevdp.github.io/PythonDataScienceHandbook/)

Stata
-----

Thanks to user-written commands, Stata is excellent at estimating models
and outputting to latex. We will use it frequently for this purpose.

You should install:

1.  The most recent version of Stata SE/MP

2.  With `ssc install PACKAGE` the following pacakges:\
    `esttab, ivreg2, ftools, hdfe, reghdfe, ivreghdfe`

You will need to run Stata in batch mode. This requires that the Stata
executable is stored in your `$PATH` variable, which stores all the
directories of known executables.

1.  The terminal head will tell you which type of shell you are using.
    Common are `bash` and `zsh`.

2.  If you use `bash` type `nano $HOME/.bashrc` if `zsh` type
    `nano $HOME/.zshrc`.

3.  [step:statapath] In the file copy the line\
    `export PATH=$PATH:/Applications/Stata/StataSE.app/Contents/MacOS`.

4.  Save the file and exit.

5.  Close all terminal windows, reopen, and verify that that Stats is
    part of your path by typing `echo $PATH`

Alternatively (MacOS only) you can:

1.  In any directory create a file called “stata” using `nano stata`.

2.  [step:statapath2] Copy the directory path
    `/Applications/Stata/StataSE.app/Contents/MacOS` into the file.

3.  Save and exit.

4.  In finder, select `go to folder` and type `/etc/paths.d`.

5.  Copy the “stata” file into that the `/etc/paths.d`. You will have to
    enter your password.

If you use StataMP or plain Stata, you need to replace StataSE in steps
[step:statapath] or [step:statapath2] accordingly.
