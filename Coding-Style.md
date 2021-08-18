We all have our own coding style. You can maintain that style, so long as you maintain consistent throughout your tasks.

There are, however, a few rules that all of us should follow when we code.

Tests
=====

Tests are excellent ways of verifying that the code does what we want it to do. Almost all of us do informal testing. For example, we check the state of a variable before a line of code and after it executes. However, such informal testing is inefficient. We would have to do it again whenever we change our code.

For this reason, it is common practice in computer science to write formal tests. In our use these come in two main forms.

Assertions
----------

Assertions are statements of the form `assert <statement>`. If the `<statement>` is true, then the code continues. If the `<statement>` is false, then the code stops and will not proceed. 

By including assertions in our code we guard against the possibility carrying out incorrect operations.

In a typical script we include assertions to verify key steps, such as:
1. Is the number of non-missing observations after a merge what we expect?
2. Did our operation correctly handle missing data?

Test Scripts
------------

Each function should have an associated test script. The test script runs a test case on the function and verifies using an assertion that the output is what we expect.

For example, a test script could be a Monte-Carlo simulation that tests whether our function correctly estimates an impulse response function. Does the mean converge to the truth for a large sample? Is the coverage correct?

A test script gives you peace of mind when you modify the function. By running it against the test, we can check whether any modification introduced an error.

Forbidden Actions
=================

Some actions are globally considered bad practice. You should avoid all of the following:

1. NEVER copy-paste code. Whenever you think about CTRL/CMD + C, an alarm bell should go off in your head!
	
	**Don't repeat yourself** is canonical advice given to all programers.
	
	If similar code needs to run more than once, put it in a function or a loop.
	
	Why? A (conservative) rule of thumb is that we spend at least twice as much time maintaining code than writing it. By copying code we double our maintenance cost. That is, if we remember to actually update both parts of the code!
	
	General advice is:
	* If you need to change one thing in the code write it as a loop.
	* If you need to change more than one thing in the code write as a function.
	* If you need to use the code in more than one file write it as a separate script (ado, py module, m).
	
1. NEVER hard code values in a function. Parameters, sample selections, etc are arguments.
	
	Best practice is to not include any hard numbers in code files at all. Rather, store them in a separate ``options'' file and import the numbers. This practice ensures that if we change one number (e.g. shorten the sample), we do so for the entire project.
	
	YAML or JSON are good formats for storing numbers. We have a folder called ``globaloptions'' for such files.
	
1. NEVER use absolute file paths. They are almost guaranteed to break the code on any machine but your own.
