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

## Setting up Git

We use Git for version control.

### Configure Your Profile

1. Set your name and email. This will be part of your commit messages so we know where they are coming from.
    1. `git config --global user.name "John Doe"`
    1. `git config --global user.email johndoe@example.com`

1. Set up your editor for commit messages. 
    1. Run `git config --global core.editor <editor>`, where `<editor>` can be emacs, vi, code etc. 
        * The editor must be part of your `PATH` variable. 
It is if `<editor> -help` executes without error. For Visual Studio Code you can follow 
[these steps](https://code.visualstudio.com/docs/editor/versioncontrol#_vs-code-as-git-editor) 
to add VSC to your path.
    
1. Add a default commit message. 

    * I like [Chris Beams' Template](https://chris.beams.io/posts/git-commit/) and I usually include it in the root of the repository as `.gitmessage.txt`. 
You can add it using `git config --global commit.template .gitmessage.txt`.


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



# A Typical Workflow in Git

As you learn Git, it may be useful to reference the following workflow.

I am assuming that you start on a new repo, with "master" (or "main") as the only branch.

[For more details on git commands see below](#common-git-commands)

1. `git status`
    * This should always be your first command. You want to check:
        1. Are there leftover branches other than master?
        1. Do I have any changes that I have not committed yet?
    * If you followed this check list the answer should be no to both questions.

1. `git pull`
    * Syncs your repo with the remote server.
    * ALWAYS NEEDS TO BE RUN BEFORE CREATING A NEW BRANCH

1. `git checkout -b <branch_name>`
    * Creates a new branch named `<branch_name>`
    * You should never work on master.
    * If you need to create a new branch use `git checkout -b <branch_name>'

1. `git status`
    * Verify that you are on the new branch.
    * You can start editing your code now.

1. `git status`
    * As you edit, this command will tell you what files can be added ("staged").

1. `git add <file_name>`
    * You can see what filenames can be added by running `git status'
    * If you are happy with your code, stage it using git add.

1. `git commit`
    * After you type this command you can write your commit message.

1. `git push`
    * Sends your changes to remote depository.

1. Go to the remote repository and start a pull request from your commit.
    * You may need to change your code based on the comments you receive.
    * To do so, keep working on your local branch. When you are done with the edits, add the new files, commit again, and push.
    * Especially as you learn you may run into merge conflicts. This is generally not problematic: [see the guide below](#merge-conflicts).

1. Only when your code is merged into the remote repository: 
    1. `git checkout master` (or `main`) 
    1. `git pull`
        * This syncs your master branch with the repository, including the changes you made on `<branch_name>'
    1. `git branch -d <branch_name>`
        * This deletes your branch. The master branch should be the only one left.

You are now back at Step 1.

### Merge Conflicts

Merge conflicts are not uncommon but often can be resolved without much trouble. You can follow these steps:
1. `git checkout <the branch you have been working on>`
1. `git pull origin <master branch on your machine>` (on my machine this is called "master").
1. You should see a message that the merge failed because of file conflicts.
1. Navigate to the conflicted files in your code editor (VSC, Atom). 
In the sections with conflicts you should see options to accept either the incoming change or the outgoing change (or both). 
Select the appropriate one.
1. Add and commit the resolved files.
1. `git push origin <the branch you have been working on>`

# *Large* Files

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

Note that anyone should be able to recreate the datafiles by running make (see below), so 
do not loose anything from not storing the input and output folders.

# Common Git Commands

For the most part we only need a few commands in our daily use of git:

1. `git status`
     Gives you an overview of the status of your repository:
    * Whether your repository is up to date.
    * Files that have changes and files that are staged for commit.
    * Files that are not tracked.


1. `git pull`
    * Updates your local code base with the contents of the remote repository.
    * Your code base should be up to date after running this command.

1. `git branch`
    * List all of the branches in your repository.

1. `git branch <branch>`
    * Create a new branch called <branch>. This does not check out the new branch.

1. `git branch -d <branch>`
    * Delete the specified branch. This is a "safe" operation in that Git prevents
you from deleting the branch if it has unmerged changes.

1. `git checkout <existing-branch>`
    * Check out the specified branch, which should have already been created with
git branch. This makes <existing-branch> the current branch, and updates the 
working directory to match.

1. `git checkout -b <new-branch>`
    * Create and check out <new-branch>. The -b option is a convenience flag that 
tells Git to run git branch <new-branch> before running git checkout
<new-branch>. git checkout -b <new-branch> <existing-branch>

1. `git add <filename>`
    * Stages files that have been modified for a commit to the remote depository.
    * You have to repeat this command for every file you want to add.

1. `git commit`
    * Commits the files that have been staged (added) to the remote depository.
    * If you followed the directions in [setting up your profile](#configure-your-profile), 
then the editor will open and you can edit the commit message.
    * The commit message should describe the key objectives and changes that were made.
    * You can cancel a commit by deleting all the contents of the commit message and closing the file.
    * You can sequentially commit individual files, though that complicates writing the commit message. 
    * Git bundles these commits and displays the individual commit messages for each part.