Remember that _all important workflows are local_ and versioning has benefits even if you use it on your own.

So lets start offline.

1) Launch Git Bash ( from the Start Menu)
1) Go to you git folder `cd /c/Users/Public/dev/git` and create a new folder and enter it `mkdir HelloGit1 && cd HelloGit1 `.
1) Have a look
   1) `git status` --> you are not yet in a git repository 
   1) `ls -la` --> nothing special
1) Now comes the magic 🧙 `git init` --> notice your prompt changed an indicates that you are on the master branch now
1) Have another look as above and notice the .git folder with your local repo. Remember that everything except the .git folder is called your working directory
