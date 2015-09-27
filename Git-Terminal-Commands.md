**Pull**

To retrieve the latest version of the code.    
 
    $ git pull  
    Already up-to-date.

=

**Commit**

Takes all of the changes written in the index, creates a new commit object pointing to it and sets the branch to point to that new commit.  

    $ git commit -a -m "YOUR_MESSAGE"  

> Note: -a equals to git add. -m is used to enter a short message.  
> <b>To exit git commit press ESC then :wq</b>  

=

**Push**

Fetches the files from the remote repository and merges it with your local one. This command is equal to the git fetch and the git merge sequence. 

    $ git push
    Counting objects: 3, done.
    Delta compression using up to 4 threads.
    Compressing objects: 100% (3/3), done.
    Writing objects: 100% (3/3), 288 bytes | 0 bytes/s, done.
    Total 3 (delta 2), reused 0 (delta 0)
    To https://github.com/themrburrelly/server.git
       e029eaa..8eb12bc  tiles -> tiles

=

**Status**

Shows you the status of files in the index versus the working directory. It will list out files that are untracked (only in your working directory), modified (tracked but not yet updated in your index), and staged (added to your index and ready for committing).    

    $ git status  
    On branch tiles  
    Your branch is up-to-date with 'origin/tiles'.  
    nothing to commit, working directory clean  

=

**Clone**  

Makes a Git repository copy from a remote source. Also adds the original location as a remote so you can fetch from it again and push to it if you have permissions.  

    $ git clone https://github.com/themrburrelly/server.git  

=

**Branch**  

Lists existing branches, including remote branches if ‘-a’ is provided. Creates a new branch if a branch name is provided.  

    $ git branch
      master
    * tiles

=

**Checkout**

Checks out a different branch – switches branches by updating the index, working tree, and HEAD to reflect the chosen branch.  

    $ git checkout YOUR_BRANCH

=

**Create a new repository**  

    $ echo "# server-RBpi-" >> README.md  
    $ git init  
    $ git add README.md  
    $ git commit -m "first commit"  
    $ git remote add origin https://github.com/themrburrelly/server-RBpi-.git
    $ git push -u origin master  

=

**Push an existing repository**  

    $ git remote add origin https://github.com/themrburrelly/server-RBpi-.git
    $ git push -u origin master  

=

**Force Git to overwrite local files on pull**

    $ git fetch --all
    $ git reset --hard origin/master

=

**For more information visit**  

[GIT Tutorial: Commands](https://www.siteground.com/tutorials/git/commands.htm)

=