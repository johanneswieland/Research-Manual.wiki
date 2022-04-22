A task is a single chunk of work, [a quantum of workflow](https://hrdag.org/2016/06/14/the-task-is-a-quantum-of-workflow/). A task is **self-contained** and **self-documenting**.

Why Tasks?
---------
- Tasks can be easily *ported* to different projects. The only step required is to copy the task folder.
- The structure of the task folder automatically *documents* the task: inputs are transformed with code into outputs.
- *Collaboration* is simple as each member is assigned separate tasks.

Inputs and Outputs
-------
A task generally involves taking some inputs, manipulating these inputs, and storing the output (possibly for further processing). The organization of our task reflects this model.

Organizing tasks
---------
My preferred organization is:
1. Each task is contained in a separate folder. The folder name should identify the task. E.g., the folder `downloaddata` will download the data for the project.
1. Within each task folder there are the following subfolders:
    1. `Code`
       Code contains all the scripts we need to execute the task. 
    1. `Input`
       Contains all the inputs needed to execute the task.
    1. `Output`
       Folder to store all the outputs of the task
    1. `Notes`
       Notes specific to the task. 

Symbolic Links
-------
Usually our the input to one of our tasks is an output of a previous (upstream) task. How do we share the output of the upstream task with the downstream (current) task? We could copy the contents of the upstream output folder into the downstream input folder. But doing so is not only tedious, but it breaks reproducibility, creates room for error as we update upstream tasks, and duplicates storage space.

We solve all these issues with symbolic links. In the input folder we create a symbolic link the the files we need in the upstream output folder. This allows our current task to use the file we need. Furthermore, if we update the upstream output, the downstream file will automatically use the new file as input.

While we can create symbolic links manually, the most consistent and reproducible method is to code them in a [make file](https://github.com/johanneswieland/Research-Manual/wiki/Make).

Managing tasks
-------
We manage tasks using [GitHub Issues](https://github.com/johanneswieland/Research-Manual/wiki/Issues)