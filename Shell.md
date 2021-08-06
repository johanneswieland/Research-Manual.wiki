Shell commands can be powerful and simple ways of solving specific problems. I have written a 40-line python script only to figure out later that I can achieve the same result with single line in a Shell script.

As a simple guide, whenever you need to manipulate text-like files (merge, extract, ...) the Shell is likely the most efficient tool.

Shell Basics
============
The best way to learn the Shell is [the Software Carpentry lesson on the Unix Shell](https://software-carpentry.org/lessons/).

A standard shell commands take the form
`<command> <options> <argument>`
- Options will affect how the command operates on the argument. They generally start with one dash `-` or two dashes `--`. The see what options are available for a command, type `man <command>` to access the manual.
- Not all functions require you to specify an argument. When no argument is supplied a default argument is used. For example, the default directory is the current directory.
- Shell commands can be chained together with [pipes](#piping)

Standard Shell Commands
======================

For reference, standard shell commands are listed below.

#### Navigating Files and Directories
- `pwd` lists the present working directory.
- `ls` lists the files in the directory. Arguments can be used to only show files of a certain type.
- `cd <directory>` allows you to navigate to a different directory.

#### Creating Files and Directories
- `mkdir <directory>` creates a new directory `<directory>` in the present working directory.
- `touch <filename>` creates an empty file called `<filename>`. Make sure to supply an extension with the filename.
- `rm <filename>` deletes the file called `<filename>`.

Piping and Filtering
--------------------


Shell Scripts
=============
* `.sh` extension
* first line is `#!/bin/sh` to identify the shell
* to make executable type `chmod +x filename.sh`