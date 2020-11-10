We assume that you
 - are on Windows and in the Baloise network
 - have created a place to store your local files as follows
```
cd C:\Users\Public
mkdir dev
cd dev
mkdir git
cd git
```
 - have an authenticating proxy installed and configured as [described here](https://confluence.baloisenet.com/atlassian/x/hhj8d)
 - have [git bash](https://git-scm.com/downloads) installed and configured as follows<br/>⚠️ replace "Vorname Name" and "vorname.name@baloise.ch" with your name and email
```
git config --global user.name "Vorname Name"
git config --global user.email "vorname.name@baloise.ch"
git config --global credential.helper manager
git config --global http.sslverify false
git config --global http.proxy http://localhost:8888
git config --global url.https://github.com.insteadof git://github.com
```

Check your configuration
Open git bash
```
cd /c/Users/Public/dev/git/ 
git clone https://github.com/baloise/HelloGit.wiki.git
rm -rf HelloGit.wiki
```


If you are a Baloise employee, we would ❤️  to see you [join the Baloise Open Source team](https://baloise.github.io/open-source/docs/md/guides/starting.html#become-a-member).


