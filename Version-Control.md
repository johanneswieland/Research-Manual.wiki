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

It will take a while to get used to Git and understand how to use it. The good news is that Git is **very hard to screw up**. Git will prevent you from deleting work that has not been saved or undoing work by others.

# Setting up Git

We use Git for version control.

The [Pro Git book](https://git-scm.com/book/en/v2) is the standard reference for git. I highly recommend reading (at least) the first three chapters of the book. Working with git becomes much easier once you to know the basics of how git works.

## Getting an *Existing* Git Repository onto Your Computer

To get started with working on an *existing* repository: 

1. Navigate to the dropbox folder of the project, e.g. `~/Dropbox/CoolProject`

1. Create an empty local folder, in which the code will be stored, such as `~/Dropbox/CoolProject/Tasks`.

1. IMPORTANT: Disable Dropbox syncing for this folder. 
You can do this in the dropbox window (if installed) or on the command line by typing
`xattr -w com.dropbox.ignored 1 <folder path>`. 
In our example `<folder path>` is `~/Dropbox/CoolProject/Tasks`.
    * By syncing all changes at once across computers Dropbox undoes all the benefits of version controls.

1. In terminal type `git clone <REMOTE GIT ADDRESS> <LOCAL FOLDER DIRECTORY>`.
    * `<REMOTE GIT ADDRESS>` will be usually of the form:
		 `https://username@[bitbucket/github].org/jfwieland/repositoryname.git`
		 `https://github.com/johanneswieland/jfwieland/repositoryname.git`
    * The `<LOCAL FOLDER DIRECTORY>` is the directory of the folder you created in step 2.

1. To be able to push to the repo you have to add it as a remote.
    * This may require you to configure an [access token](https://stackoverflow.com/questions/68775869/support-for-password-authentication-was-removed-please-use-a-personal-access-to)

# A Typical Workflow in Git

As you learn Git, it may be useful to reference the following workflow.

I am assuming that you start on a new repo, with "master" (or "main") as the only branch.

For more details on git commands see the [reference manual](https://git-scm.com/docs) and the [Pro Git book](https://git-scm.com/book/en/v2)

1. `git status`
    * This should always be your goto command. The status will tell you:
        - On which branch you are on.
        - Whether your branch is up to date.
    * Files that have changes and files that are staged for commit.
    * Files that are not tracked.
    * You want to check:
        1. Are there leftover branches other than master?
        1. Do I have any changes that I have not committed yet?
    * If you followed this check list the answer should be no to both questions.

1. `git pull`
    * Syncs your repo with the remote server.
    * ALWAYS NEEDS TO BE RUN BEFORE CREATING A NEW BRANCH

1. `git checkout -b <branch_name>`
    * Creates a new branch named `<branch_name>`.
    * You should never work on master.
    * Equivalent to `git branch <branch_name>' followed by `git checkout <branch_name>'.

1. `git status`
    * Verify that you are on the new branch.
    * You can start editing your code now.

1. `git status`
    * As you edit, this command will tell you what files can be added ("staged").

1. `git add <file_name>`
    * You can see what filenames can be added by running `git status'
    * If you are happy with your code, stage it using git add.
    * You have to execute this command for each file you want to add.

1. `git commit`
    * If you follow the directions in [Commit Message](#commit-messages), 
then the editor will open and you can write the commit message.
    * The commit message should describe the key objectives and changes that were made.
    * ***Save the message***, then close the file in the editor to complete your commit.
    * If you do not save your commit will be cancelled. Similarly, you can cancel a commit by deleting all the contents of the commit message and closing the file.

1. `git push`
    * Sends your changes to remote depository.

1. You should use adding, committing, and pushing regularly as you work on your task. These commands [create a backup of your current work.](#commit-early-commit-often)

1. Go to the remote repository and start a pull request from your commit.
    * In order for others to review your code before merging, *you* have to start a pull request.
    * You may need to change your code based on the comments you receive.
    * To do so, keep working on your local branch. When you are done with the edits, add the new files, commit again, and push.
    * Especially as you learn you may run into merge conflicts. This is generally not problematic: [see the guide below](#merge-conflicts).

1. Only when your code is merged into the remote repository: 
    1. `git checkout master` (or `main`) 
    1. `git pull`
        * This syncs your master branch with the repository, including the changes you made on `<branch_name>'
    1. `git branch -d <branch_name>`
        * This deletes your branch. The master branch should be the only one left.
        * This is a "safe" operation in that Git prevents you from deleting the branch if it has unmerged changes.

You are now back at Step 1.

## Commit early, commit often

When you commit your branch, Git will store this version of your project locally. When you then *push* your branch, Git will also store the branch remotely on GitHub. For example, if you work on the branch `issue-XYZ` locally, then committing will store a new version of the branch locally. Pushing will store the same version under branch `issue-XYZ` on GitHub. It will *not* override anyone else's code. Rather, you should think of committing and pushing as saving a snapshot of your current work on an external drive. 

If anything goes wrong with your computer and you loose your current work, then you can always restore your last commit on GitHub. Since committing acts as a backup, the standard programming mantra is: **commit early, commit often.**


## Commit Message

To make sure we have consistent commit messages, it is useful to start from a template. I usually include it in the root of the repository as `.gitmessage.txt`. This message is [Chris Beams' Template](https://chris.beams.io/posts/git-commit/).
- You can make it your default template by executing `git config --local commit.template .gitmessage.txt`.


## Merge Conflicts

Merge conflicts are not uncommon but often can be resolved without much trouble. You can follow these steps:
1. `git checkout <the branch you have been working on>`
1. `git pull origin <master branch on your machine>` (on my machine this is called "master").
1. You should see a message that the merge failed because of file conflicts.
1. Navigate to the conflicted files in your code editor (VSC, Atom). 
In the sections with conflicts you should see options to accept either the incoming change or the outgoing change (or both). 
Select the appropriate one.
1. Add and commit the resolved files.
1. `git push origin <the branch you have been working on>`

# .gitgnore

You can instruct git not to track certain files using the `.gitignore` file. 

If you download an existing repository it will usually include a `.gitignore` file. For your own repositories you can create it using `touch .gitignore` in the command line.

You can edit the `.gitignore` file just like a text file. For instance, in my repos the first two lines are usually `*/input` and `*/output`. This instructs git to ignore all files in folders called "input" and "output". See [large files](#large-files) to see why I want those folders ignored. You can also ignore all files of a certain class by adding `*.[filetype]` to the `.gitignore` file. For example, `*.pdf` will ignore all PDF documents.

## Large Files

Git is very good at handling code files because these are generally small and 
some version of pure text. 

Git is not very good at handling data files. Usually data is hashed, which means
that everytime you change one value in a datafile the entire data structure 
changes. So git will store an entire new version of the datafile since everything
changed. Even with data files as small as a few MB, we will quickly exhaust storage
space in git. The same applies to pdf files. For this reason, you should only 
add files to git if they are readable in a text editor. To implement this 
policy the input and output folders of each task directory need to be included in the 
gitignore file.

Note that anyone should be able to recreate the datafiles by running [make](https://github.com/johanneswieland/RA-Manual/wiki/Make), so 
do not loose anything from not storing the input and output folders.

Small data files (a few KB) that are stored in text files (e.g., tab-delimited, csv) are fine to store in git.
