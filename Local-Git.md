Remember that _all important workflows are local_ and versioning has benefits even if you use it on your own.

So lets start offline.

# Init 

1) Launch Git Bash ( from the Start Menu)
1) Go to you git folder `cd /c/Users/Public/dev/git` and create a new folder and enter it `mkdir HelloGit1 && cd HelloGit1 `.
1) Have a look
   1) `git status` --> you are not yet in a git repository 
   1) `ls -la` --> nothing special
1) Now comes the magic 🧙 `git init` --> notice your prompt changed an indicates that you are on the master branch now
1) Have another look as above and notice the .git folder with your local repo. Remember that everything except the .git folder is called your working directory

# Commit

1) Create a file `echo "Hello git world" >> hello.txt`
1) `git status`
1) `git add hello.txt`
1) `git status`
1) `git commit -m "inital commit"`
1) `git log`
1) create another commit `echo "Basel is in Switzerland" >> hello.txt && git add . && git commit -m "description of basel"`
1) `git log`

# Ignore

1) Git takes a capital G :  `sed -i.bckp 's/git/Git/' hello.txt`
1) `git status`
1) `echo "/*.bckp" >>.gitignore`
1) `git status`
1) `git add .gitignore && git commit -m "ignoring backup files"`
1) `git add . && git commit -m "Git takes a capital G"`

⚡️ You can also use the .gitignore file to [check in an (almost) empty directory](https://stackoverflow.com/questions/115983/how-can-i-add-an-empty-directory-to-a-git-repository?page=1#932982).



# Tag

1) `git tag v1.0.0`
1) `git log`
1) `git tag v1.0.0 head^`
1) `git help tag`
1) `git tag -f v1.0.0 head^`
1) `git log`

# Diff
1) `git diff HEAD HEAD^`

# Checkout

1) `git checkout v1.0.0`
1) `git log master`
1) `git checkout master`
1) `git log`

# Branch

1) Create branch Bern with some content
   1) `git checkout -b Bern`
   1) `gitk --all &`
   1) `echo "Bern is in Switzerland" >> bern.txt`
   1) `git add . && git commit -m "added Bern"`
1) Switch branch and commit
   1) `git checkout master`
   1) `sed -i.bckp 's/world/world!/' hello.txt`
   1) `git add . && git commit -m "punctuation"`

# Merge 

1) `git merge -m "merge Bern into master" Bern`

## Merge conflict

1) Prepare master
   1) `sed -i.bckp 's/Basel/Chur/' hello.txt`
   1) `git add . && git commit -m "Chur is it"`
1) Prepare Bern
   1) `git checkout Bern`
   1) `sed -i.bckp 's/Basel/Zug/' hello.txt`
   1) `git add . && git commit -m "Zug is it"`
1) Merge and solve conflict
   1) `git checkout master`
   1) `git merge -m "merge Bern into master" Bern`
   1) Fix hello.txt manually with an editor
   1) `git add . && git commit -m "merge conflict solved"`











 




