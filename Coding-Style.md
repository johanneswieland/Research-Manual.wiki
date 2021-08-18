We all have our own coding style. You can maintain that style, so long as you maintain consistent throughout your tasks.

There are, however, a few rules that all of us should follow when we code.

Tests
=====

Forbidden Actions
=================

1. NEVER copy-paste code. Whenever you think about CTRL/CMD + C, an alarm bell should go off in your head!
	
	``Don't repeat yourself`'' is canonical advice given to all coders.
	
	If similar code needs to run more than once, put it in a function or loop.
	
	Why? A (conservative) rule of thumb is that we spend at least twice as much time maintaining code than writing it. By copying code we double our maintenance cost. That is, if we remember to actually update both parts of the code!
	
	General advice is:
	* If you need to change one thing in the code write it as a loop.
	* If you need to change more than one thing in the code write as a function.
	* If you need to use the code in more than one file write it as a separate script (ado, py module, m).
	
1. NEVER hard code values in a function. Parameters, sample selections, etc are arguments.
	
	Best practice is to not include any hard numbers in code files at all. Rather, store them in a separate ``options'' file and import the numbers. This practice ensures that if we change one number (e.g. shorten the sample), we do so for the entire project.
	
	YAML or JSON are good formats for storing numbers. We have a folder called ``globaloptions'' for such files.
	
1. NEVER use absolute file paths. They are almost guaranteed to break the code on any machine but your own.
