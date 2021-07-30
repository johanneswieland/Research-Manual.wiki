Version control means we can edit without fear:
* Fear of breaking our own code.
* Fear of breaking the code for anyone else.
Did you ever spend a day working on code, only to then realize that it broke other parts? And that you now have to work another day to undo your changes to understand what went wrong?

Version control is for you!

The basics of version control are:
* You can work on your own distribution of the software without impacting others.
* Once you are done run make: If it works, you can commit to the common repository. If not, you must fix your error messages before uploading to the repo.
* By pulling from the repo you update your code base with the changes others have made.

Why not Dropbox? Michael Stepner: [Git vs Dropbox](https://michaelstepner.com/blog/git-vs-dropbox/)

# Starting Git

We use Git for version control.

To get started with working on an *existing* repository: 
1. Navigate to the dropbox folder of the project.
1. Create an empty local folder, in which the code will be stored.
1. IMPORTANT: Disable Dropbox syncing for this folder. You can do this in the dropbox window (if installed) or on the command line by typing
`xattr -w com.dropbox.ignored 1 [folderpath]`
    * By syncing all changes at once across computers Dropbox undoes all the benefits of version controls.
1. In terminal type `git clone REMOTE\_GIT\_ADDRESS LOCAL\_FOLDER\_DIRECTORY`.
    * `REMOTE\_GIT\_ADDRESS` will be usually of the form:\\
		 `https://username@[bitbucket/github].org/jfwieland/repositoryname.git`
		 `https://github.com/johanneswieland/jfwieland/repositoryname.git`
    * The `LOCAL\_FOLDER\_DIRECTORY` is the directory of the folder you created in step 2.
1. To be able to push to the repo you have to add it as a remote.



