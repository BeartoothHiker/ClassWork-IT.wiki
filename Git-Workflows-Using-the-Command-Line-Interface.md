## Installing Git Tools
[Installing Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git) 

## Initializing a repository

Use `git clone` for your GitHub repository. It is possible to create local repository first. See the [GitHub Guide for new repository](https://github.com/git-guides/git-init) 

## Git Pull/Branch/Merge Repeat

Git provides a CLI for many tasks in your Git repository.  It is common for Git users to use the CLI to directly manipulate branches (local & remote). Below is an example workflow that consists of: 
- Updating to latest changes 
- Creating new working branch 
- Editing files and commiting changes 
- Pushing those changes to the 'remote' branch 
- Initiating a pull request 

### Pull Changes in 'main' Branch
```
c:\code\MyRepo> git branch
* BugFix       <== '*' denotes active branch
  main

c:\code\MyRepo> git checkout main
c:\code\MyRepo> git pull
``` 
> **NOTE:** `git checkout` will show errors if there are any modified files. Either `git commit` them to working branch, `git stash` them or discard the changes if they are unwanted.
### Branch
#### Create a (new) working branch
``` 
c:\code\MyRepo> git checkout -b workitem123
Switched to a new branch 'workitem123'

c:\code\MyRepo> git branch
  BugFix
  main
* workitem123      <== '*' denotes active branch
``` 
#### Make edits and check status
Files can be modified directly in the file system.  Unlike some other source control systems (CVS, Perforce) the files are not write protected.  See notes below about adding/removing files below.
```
c:\code\MyRepo> echo "Create a new FooFile">foo.txt
c:\code\MyRepo> git status

On branch main
Your branch is up to date with 'origin/main'.
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        new file:   foo.txt

no changes added to commit (use "git add" and/or "git commit -a")
```
> **NOTE:** The `git add` is used for both **modified** files and **new** files.  To delete a file, use `git rm <file>`. 

#### Stage files and commit
```
c:\code\MyRepo> git add foo.txt
c:\code\MyRepo> git commit -m "Add foo.txt"
```
#### Now push changes to _remote_ repository
```
c:\code\MyRepo> git push
fatal: The current branch workitem123 has no upstream branch.
To push the current branch and set the remote as upstream, use

    git push --set-upstream origin workitem123
```
#### Ah! The server needs to know about new brach created in local repository.  This will create the new 'workitem123' branch on 'remote' and push files.
```
c:\code\MyRepo> git push --set-upstream origin workitem123
``` 
> **NOTE**: 'origin' is just a name for the upstream repository.  This is a default name, and often used in the documentation.  It is the user's choice what to call this repository. 

### Now you can create a Pull Request
Either use the GitHub web interface or you can use the GitHub CLI 

## Pull Requests
A _pull request_ is the final process to your changes merged (from your development branch) into its parent branch.
 
Typical Tasks for Most Pull Requests:
* Create PR (author)
* Code Review (team)
* Change Signoff (Many projects require signoff from specific people)
* Marking tasks with status (Complete)
* Merging / conflict resolution (and maybe another signoff).  (On large projects previous PR's can create conflicts) 

>**NOTE1:** It is likely that changes will be required (code review feedback for example).  These changes will be made in the **local** branch.  Edit and commit changes and `git add` the updated files and use `git commit`.  Finally use `git push` update the remote branch.  That will automatically update the Pull Request.

>**NOTE2:** Once the Pull Request is complete, all change history is now in _main_ branch.  The branch ('workitem123' in this scenario) is obsolete. It is recommended to delete this branch locally `git branch -d workitem123`.

Much of this is exposed via a website GitHub also has a CLI which supports pull requests (among others).

## GitHub CLI
The [GitHub CLI website](https://cli.github.com/) has information about installation and usage.  The basic steps are:
1. Install the GitHub CLI tool (you might need to install a package manager too).
2. When you first use it, you will have to authenticate with GitHub.

At that point, you can use `GH <category> <command>` and for a pull request there are probably 2 things you want to do:
* `gh pr create` Create the pull request (and various options incl. Title/Description body)
* `gh pr view <id>` View details
* `gh pr list` Show outstanding pull requests
* `gh pr merge` Complete the PR by merging the changes into the 'target' branch.
* `gh issue close` (if not closed with merge)

### More information
[Install GitHub CLI](https://github.com/cli/cli#installation)\
[GitHub CLI Docs](https://cli.github.com/manual/)\
[Git Docs](https://git-scm.com/book/en/v2)