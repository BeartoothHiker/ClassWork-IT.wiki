## Initializing a repository, either
`git clone` or `git init ... git push`

See the [GitHub Guide for new repository](https://github.com/git-guides/git-init)

## Create local repository and connect to GitHub (incomplete)

```
cd c:\myRepos
md NewRepo && cd NewRepo
c:\myRepos\NewRepo> git init
echo New empty repository>ReadMe.md
git add *
git commit -m "First commit"

?????? what now?
```

## Connect to GitHub repository using **git clone**

```
cd c:\myRepos
c:\myRepos> git clone https://github.com/BeartoothHiker/ClassWork-IT.git
Cloning into 'ClassWork-IT'...
remote: Enumerating objects: 3, done.
remote: Counting objects: 100% (3/3), done.
remote: Total 3 (delta 0), reused 0 (delta 0), pack-reused 0
Receiving objects: 100% (3/3), done.
```

## Git Branch/Merge/Pull Repeat

Git provides a CLI for many tasks in your Git repository.  It is common for Git users to use the CLI to directly manipulate branches (local & remote).  Some examples include:
* `pull` changes from the Remote repository/branch (or you can `fetch` + `merge`)
* create (`checkout`) local branches
* `add` or `rm` (remove) files from the local repository.  (Note: `add` really means _include_ the file so its changes can be committed.) 
* view history of changes and branches (`log`)
* `diff` changes
* `stash` changes (helpful for saving in-progress work that's not ready for the current commit)
* `commit` changes to a local repository/branch
* `push` local commits to the remote branch

### But not the _One Ring to ..._
Git has a more extensive set of CLI options, but these are the most common commands used for every change. _However_, Git doesn't natively support Pull-Request features.

## GitHub (and others) = **Team Collaboration** features for Git.
There are many features (project work tracking/knowledge sharing/automation) that are common to GitHub (or AzureDevOps/Atlassian), including Pull Requests.

## Pull Requests
A _pull request_ is the final process to your changes merged (from your development branch) into its parent branch.
 
Typical Tasks for Most Pull Requests:
* Create PR (author)
* Code Review (team)
* Change Signoff (Many projects require signoff from specific people)
* Marking tasks with status (Complete)
* Merging / conflict resolution (and maybe another signoff).  (On large projects previous PR's can create conflicts)

Much of this is exposed via a website (e.g. github.com/<user>/<project).  But, GitHub also has a CLI which supports pull requests (among others)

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
[Install GitHub CLI](https://github.com/cli/cli#installation) \
[GitHub CLI Docs](https://cli.github.com/manual/)







