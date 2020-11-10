**Prerequisites**

- [a github account ](https://baloise.github.io/open-source/docs/md/guides/starting.html#become-a-member) with [write permission on this repo](https://github.com/baloise/HelloGit/settings/access).

# Add Origin

1) `git remote add origin https://github.com/baloise/HelloGit.git`

# Create new branch

let's assume its name is _workshop_ . You can also call it workshop-yourname if you are working through this tutorial with other people.
make sure it [does not yet exist remotely](https://github.com/baloise/HelloGit/branches)

1) `git checkout -b workshop`

# Push
If you called your branch anything else but workshop, make sure you select your own branch in the next step
1) `git push -u origin workshop`
1) view the [contents of your new branch online](https://github.com/baloise/HelloGit/tree/workshop)

# Fetch & Pull 

1) modify the [contents of hello.text on the branch](https://github.com/baloise/HelloGit/edit/workshop/hello.txt)
1) `git fetch`
1) `git status`
1) `git pull`

# Conflict

1) modify the [contents of hello.text on the branch](https://github.com/baloise/HelloGit/edit/workshop/hello.txt)
1) `touch another_file.txt`
1) `git add . && git commit -m "added another file"`
1) `git push`
1) `git pull`
1) `git push`

# Clone

1) `cd ..` (you should be in your git folder now)
1) `git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git`
1) :astonished: find some stats on the [github mirror](https://github.com/torvalds/linux) 

or maybe `git clone https://github.com/wikimedia/mediawiki.git`

this wiki is also a git repo: clone it! `git clone https://github.com/baloise/HelloGit.wiki.git`