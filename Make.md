Make
====

Make is a build automation tool that also documents our workflow. A
basic make file declares a set of inputs, a set of outputs, and the
recipes by which output get produced from inputs. A recipe for an output
declares all its inputs (e.g., data files) and the code files that
generate the output from the inputs. Just like real recipe it tells us
what we need to produce the output we want.

In this way Make documents the dependencies between the files in our
project folder. If you want to know how outputs are made from inputs,
you just need to look at the make file. Makefiles are machine-readable
documentation that make your workflow reproducible.

To execute a makefile run go to the directory and type `make` in the
command line. That’s it. Make will execute all the recipes and produce
outputs from inputs.

If you execute `make` again (try it), it won’t do anything. Why? Because
make sees that the outputs are more recent than their dependencies
(inputs). From this fact it infers that no dependency has changed since
the last execution of `make`. And since no dependency has changed, the
output would also not change. So it is a waste of our time to run
everything again. Make only reruns a recipe if its dependencies have
changed more recently than its outputs.

By using Make throughout our project we make sure that whenever we make
a code change, then the downstream tasks (and only the downstream tasks)
are updated as well.

Learn Make
----------

Make is not a particularly transparent language, but we tend to use only
its basic functionality. The following resources are helpful:

-   Mike Bostock: [Why Use Make](https://bost.ocks.org/mike/make/)

-   Software Carpentry’s [Introductory Make
    class](http://swcarpentry.github.io/make-novice/)

-   Karl Broman: [minimal make](http://kbroman.org/minimal_make/)

-   Kieran Healy: [Pull It
    Together](http://plain-text.co/pull-it-together.html) (The Plain
    Person’s Guide to Plain Text Social Science)

-   Zachary M. Jones: [GNU Make for Reproducible Data
    Analysis](http://zmjones.com/make/)

-   The [first fifteen minutes of Lecture
    8](https://www.youtube.com/watch?v=_Ms1Z4xfqv4) in MIT’s “Missing
    Semester” CS class are a nice introduction to Make.

Writing Makefiles
-----------------

Below is an example of a simple makefile. Most make files we want to
write have a similar structure.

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

-   The first three lines of code (excluding comments) declare variables
    using `=`

    -   `folders` are the folders we want to create if they do not
        already exist. These are `../input ../output` where `../`
        indicates they exist in the directory just above the current
        directory.

    -   `inputs` are the dependencies. These are the data files we need
        to create the outputs. Note that we are looking for these files
        in the input folder. The backslash ` ` indicates a line break,
        so we can stack the input files rather than putting them all on
        one line.

    -   `outputs` the outputs we want to produce.

-   The next set of lines tell make how the outputs are produced from
    the inputs.

    -   `all:` lists all the targets that Make has to create.

    -   `$(folders): mkdir $@`. This is a recipe for creating folder. To
        create the folders `../input ../output` (stored in the variable
        folders) we want to execute the command
        `mkdir ../input ../output`. Make interprets the placeholder `$@`
        as the file name of the target.

    -   The next line creates symbolic links. We produced the files
        mtbimonthly.parquet as part of a different task, so they are in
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

