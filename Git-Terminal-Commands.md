**Clone**  

Makes a Git repository copy from a remote source. Also adds the original location as a remote so you can fetch from it again and push to it if you have permissions.  

    $ git clone https://github.com/themrburrelly/server.git  

=

**Pull**

To retrieve the latest version of the code.    
 
    $ git pull  
    Already up-to-date.

=

**Status**

Shows you the status of files in the index versus the working directory. It will list out files that are untracked (only in your working directory), modified (tracked but not yet updated in your index), and staged (added to your index and ready for committing).    

    $ git status  
    On branch tiles  
    Your branch is up-to-date with 'origin/tiles'.  
    nothing to commit, working directory clean  

=

**Commit**

Takes all of the changes written in the index, creates a new commit object pointing to it and sets the branch to point to that new commit.  

    $ git commit -a -m "YOUR_MESSAGE"  

> Note: -a equals to git add. -m is used for entering a short message.  
> <b>To exit git commit press ESC then :wq</b>  

=

**Push**

Fetches the files from the remote repository and merges it with your local one. This command is equal to the git fetch and the git merge sequence. 

    $ git push

=