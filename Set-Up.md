Set-Up
========

The following lists the main tools we use in our workflow and the basic set-up steps.

**If you use a Windows computer**, you will need to [first install the Windows Subsystem for Linux (WSL)](https://github.com/johanneswieland/RA-Manual/wiki/Windows).

Git
-----------

We use Git for [version control](https://github.com/johanneswieland/RA-Manual/wiki/Version-Control). You will need to install a Git command line tools and, optionally, a GUI. See the [Git homepage](https://git-scm.com/downloads) for installation instructions.

After installing, you will need to configure your profile.

1. Set your name and email. This will be part of your commit messages so we know where they are coming from.
    1. `git config --global user.name "John Doe"`
    1. `git config --global user.email johndoe@example.com`

1. Set up your editor for commit messages. 
    1. Run `git config --global core.editor <editor>`, where `<editor>` can be emacs, vi, code etc. 
        * The editor must be part of your `PATH` variable. 
It is if `<editor> -help` executes without error. For Visual Studio Code you can follow 
[these steps](https://code.visualstudio.com/docs/editor/versioncontrol#_vs-code-as-git-editor) 
to add VSC to your path.

For instructions on how to get a repository on your computer and a typical workflow in git, see the section on [version control](https://github.com/johanneswieland/RA-Manual/wiki/Version-Control).

Github
-----------

We use Github for two purposes:
1. As our main repository for our project.
1. As task manager.

To access and contribute to any of our repositories you will need to create a Github account.

We use Github Issues to track tasks. It will be the main tool by which we communicate what has been accomplished and 
what needs to be done. The main advantage of this system is that  all our communication about the project is preserved and be searched and accessed in the future if needed.

Github Issues naturally fits with the task-based approach we take in our projects.

Text Editor
-----------

Modern text editors include syntax highlighting, completion, and allow
you to execute code interactively. I recommend using a single text
editor for use across all code files.

Many choices are available and you should experiment and see what works
best for you. Emacs and Vim are classics. I currently use Visual Studio
Code, which has an integrated terminal and Git as well as excellent extensions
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

2.  With `conda install <package>` the following package:
    `wget, pyarrow`.

3.  Using `conda install -c anaconda <package>` install `pandas-datareader`

4.  Using `conda install -c conda-forge <package>` install `linearmodels`.

5.  The general advice is to use `conda install` whenever possible and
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

3. **At the end of the file** add the line
    - MacOS: `export PATH=$PATH:/Applications/Stata/StataSE.app/Contents/MacOS` 
    - Linux / WSL: `export PATH=$PATH:/usr/local/stata`. 
      If you installed in a different directory (e.g. `/usr/local/stataXX`, modify the path accordingly.

4.  Save the file and exit.

5.  Close all terminal windows, reopen, and verify that that Stats is
    part of your path by typing `echo $PATH`

6. If you see Stata in your `PATH`, run `stata`. If you get a `shared library` error on Linux, make sure you have a recent version of [glib installed](https://www.gnu.org/software/libc/).

Alternatively (MacOS only) you can:

1.  In any directory create a file called “stata” using `nano stata`.

2.  Copy the directory path
    `/Applications/Stata/StataSE.app/Contents/MacOS` into the file.

3.  Save and exit.

4.  In finder, select `go to folder` and type `/etc/paths.d`.

5.  Copy the “stata” file into that the `/etc/paths.d`. You will have to
    enter your password.

If you use StataMP or plain Stata, you will need to substitute that for StataSE in the Path variable.
