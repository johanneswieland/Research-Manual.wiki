To make our work reproducible we need to document our datasources. 
It will generally not be
enough to look at a dataset to understand where it is coming from.

Automatic Downloads
-------------------

If the data is automatically downloaded from a server, then no further
documentation is needed. Our code files executes the steps and thereby
do the documentation for us. Because documentation is straightforward,
automatic downloads we prefer them over other methods when available.

Downloading data should always be a distinct [task](https://github.com/johanneswieland/RA-Manual/wiki/Tasks).
Other tasks will use downloads as inputs. When we share our repository we can then point these downstream tasks to a fixed download file 
to ensure that our output is exactly reproducible.

While we are working on our project we will need to periodically update the download data. This will be a distinct [issue](https://github.com/johanneswieland/RA-Manual/wiki/Issues).

Documentation of the downloaded data can be either automatically downloaded or manually downloaded. It must be stored in the `doc` folder for the task. The task must also contain a markdown file `readme.md` that points to the `doc` folder. Any documentation that cannot be stored in `doc` should be included in `readme.md`. For example:

``` {language="md"}
Steps to Obtain the Data
------------------------
1. Execute the file `downloaddata.py` in the `code/` subfolder.

Documentation
-------------
Variable definitions and data collection procedures are contained in the pdf files in the `doc/` folder.
```


Manual Downloads
-------------------

Sometimes we cannot automatically download data. Either the data is sent
to us, is proprietary, or we can obtain it online but not through automated steps. In
this case, the data should be stored in a separate folder (e.g.,
“manualdata”). 

The steps by which these data can be obtained should be
stored in the corresponding task folder in markdown file called “readme.md.” For example:

``` {language="md"}
Steps to Obtain the Data
------------------------
1. Go to website https://cooldata.com/nicedataset.html
2. Click the download button and agree to terms and conditions.
Valid as of July, 8, 2019.

Documentation
-------------
Variable definitions and data collection procedures are contained in the pdf files in the `doc/` folder.
```

The steps should be clear and simple enough that any graduate student
can execute them. The date is for our records in case the procedure for
accessing the data changes.

