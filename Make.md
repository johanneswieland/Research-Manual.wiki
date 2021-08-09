How often have you updated your code only to find out days (or weeks) later that you did not update a subset of your results because you forgot to re-run that particular script? It is not just you. Manual execution order is naturally error-prone. 

Perhaps you learned your lesson and now include a master build script that executes all commands in the right sequence? But since some of your code takes several hours (or days) to run, you only run the full script occasionally. Once you do run the full script, you find out that updates in the initial stages of the script break parts of the code in later stages. 

What a mess! Which is why software has not been built this way for decades. In our work, we use build automation tool called Make to prevent manual execution error while making our compilation as efficient as possible.

Make Basics
===========

To use Make we have to write a makefile for each of our [tasks](https://github.com/johanneswieland/RA-Manual/wiki/Tasks). A basic makefile contains first a statement of what output the makefile should generate.
``` {.makefile language="make"}
all: <list of files that will be created>
```
This says that when we run `make`, we want to makefile to create all the files (or directories) that are listed after `all:`.

Of course, at this stage the makefile does not know how to create this output. This is the second piece of information we need to write in the makefile. It will look like this:
``` {.makefile language="make"}
<one or more of the outputs >: <list of files that are needed to create the output>
    <sequence of commands that generate the output files from the inputs>
```
This part of the code is called a "recipe". Just like a cookbook, it tells us what steps we need to follow to create a desired output from a set of inputs. **Note**: the commands must be indented or separated by four spaces from the left edge.

You can write multiple recipes in a makefile. One recipe's output may be an input to another recipe. Make will see these dependencies and automatically execute the recipes in the correct order.

A makefiles thereby documents the dependencies between the data and code files in our
project folder. If you want to know how outputs are made from inputs and code scripts,
you just need to look at the make file. Makefiles are machine-readable
documentation that make your workflow reproducible.

To make it a bit more concrete, suppose you have some dataset `downloadeddata.csv` and a script that cleans the data `cleandata.py` and stores the output as `cleandata.csv`. The `cleandata.csv` dataset is then used as an input in `analysis.py`, which produces `coolplot.eps` and `evenbetterplot.eps`.

Your makefile would look like this:
``` {.makefile language="make"}
all: cleandata.csv coolplot.eps evenbetterplot.eps

cleandata.csv: cleandata.py downloadeddata.csv
    python cleandata.py

coolplot.eps evenbetterplot.eps: analysis.py cleandata.csv
    python analysis.py
```
With this makefile we have encoded the workflow. We do not need to write a separate metadata heading at the top of `cleandata.py` to explain what it does. The makefile already tells us what is going on: `cleandata.py` creates `cleandata.csv` from `downloadeddata.csv`.

Software Building
-----------------
To execute a makefile run go to its directory and type `make` in the
command line. Make will execute all the recipes and produce
outputs from inputs.

If you execute `make` again (try it), it will not do anything. Why? Because
make sees that the outputs have been more recently created than the inputs. 
From this fact it infers that no dependency has changed since
the last execution of `make`. And since no dependency has changed, the
output would also not change. So Make rightly concludes that it is a waste of time to run
everything again. Make only executes a recipe if its dependencies have
changed more recently than its outputs.

If we do change to either a script and an input file then Make will recreate the output file. Further, if the output is also an input to another downstream task, Make will also know that it needs to rerun the downstream task since its dependencies have now changed as well. Thus, by using Make we can make sure that whatever changes we do in our project propagate to all affected downstream tasks. Thereby we avoid the error-prone manual execution of scripts, but we only rerun the parts of our project that need updating.

By using Make throughout our project we make sure that whenever we make
a code change, then the downstream tasks (and only the downstream tasks)
are updated as well.

Learn Make
==========

Make is not a particularly transparent language, but we tend to use only
its basic functionality. The following resources are helpful:

-   Mike Bostock: [Why Use Make](https://bost.ocks.org/mike/make/)

-   Software Carpentry’s [Introductory Make
    class](http://swcarpentry.github.io/make-novice/)

-   Karl Broman: [minimal make](http://kbroman.org/minimal_make/)

-   Zachary M. Jones: [GNU Make for Reproducible Data
    Analysis](http://zmjones.com/make/)

-   The [first fifteen minutes of Lecture
    8](https://www.youtube.com/watch?v=_Ms1Z4xfqv4) in MIT’s “Missing
    Semester” CS class are a nice introduction to Make.

-   Kieran Healy: [Pull It
    Together](http://plain-text.co/pull-it-together.html) (The Plain
    Person’s Guide to Plain Text Social Science)



Writing More Complex Makefiles
------------------------------

Below is an example of a more complex makefile. Most make files we want to
write have a similar structure.

One can do more complicated things with make, but if you understand the file below you have learned almost all of what we need for our projects. 

``` {.makefile language="make"}
## Definitions

# Folders we will be looking for in the task directory
folders = ../input ../output

# This generates the list of zip files we should see in the input folder    
input =  ../input/fmliquarterly.parquet \
        ../input/mtbimonthly.parquet 

# This generates the list of processed data files and figures
output =   ../output/cohort_graph.png 

## Recipes
all: $(folders) $(input) $(output)

# Create folders if they do not already exist
$(folders):
    mkdir $@

# Create symbolic links
../input/fmliquarterly.parquet ../input/mtbimonthly.parquet: | ../input
    if [ -e ../../createconsumptionvariables/output/$(@F) ] ; then ln -s ../../createconsumptionvariables/output/$(@F) $@ ; else exit 1; fi 

# this is the recipe that creates the png file
../output/cohort_graph.png: cohortgraph.py  $(input)
    python3 $<
```

The first three lines of code (excluding comments) declare variables using `=`

-   `folders` are the folders we want to create if they do not
        already exist. These are `../input ../output` where `../`
        indicates they exist in the directory just above the current
        directory.

-   `inputs` are the dependencies. These are the data files we need
        to create the outputs. Note that we are looking for these files
        in the input folder. The backslash `\` indicates a line break,
        so we can stack the input files rather than putting them all on
        one line.

-   `outputs` the outputs we want to produce.

The next set of lines tell make how the outputs are produced from
    the inputs.

-   `all:` lists all the outputs that Make has to create.
     - Why are the `$(inputs)` listed in `all:`? Should the inputs not already exist?
     The input files `fmliquarterly.parquet` and `mtbimonthly.parquet` do already exist, but the symbolic links may not.
     Here we tell the makefile that it needs to create the symbolic links if they do not yet exist. How? With another recipe (see below).

-   `$(folders): mkdir $@`. This is a recipe for creating folder. To
        create the folders `../input ../output` (stored in the variable
        folders) we want to execute the command
        `mkdir ../input ../output`. Make interprets the placeholder `$@`
        as the file name of the target.

-   The next line creates symbolic links. We produced the file
        `mtbimonthly.parquet` as part of a different task, so they are in
        the output folder of that tasks.

        In this case the file is located in
        `../../createconsumptionvariables/output/mtbimonthly.parquet`.

        Rather than copying the file and duplicating storage, we put a
        symbolic link to the file into our ../input path. This is done
        by `ln -s`.

        The if statement checks whether the file we want to link to does
        in fact exist.

-   `../output/cohort_graph.png: cohortgraph.py $(input)` tells make
        that to produce ../output/cohort\_graph.png it needs both
        cohortgraph.py and the set of inputs contained in the input
        variable. If any of these dependencies gets updated Make knows
        it needs to recreate the output.
If Make does see that the dependencies have changed, it will
        execute the lines below the output and inputs (the recipe). In this case, `python3 $<`
        or, equivalently, `python3 cohortgraph.py`.

-   Note that in each of the three cases, the commands that create
        the outputs are indented. Make will keep executing indented code
        lines of a recipe until the indentation stops. This allows you
        to run multiple scripts in sequence to produce any given output.

Common placeholders in makefiles:

-   `$@` File name of the rule’s target

-   `$<` File name of the first prerequisite

Shell in Make
-------------
A useful feature of Make is that we can execute shell commands. For example, you can directly use commands such as `cat` or `rm` in the sequence of commands for a recipe. 

