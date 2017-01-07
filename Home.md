Welcome to the tool wiki!




…or create a new repository on the command line
echo "# tool" >> README.md

git init

git add README.md

git commit -m "first commit"

git remote add origin https://github.com/wdinge/tool.git

git push -u origin master




…or push an existing repository from the command line

git remote add origin https://github.com/wdinge/tool.git
git push -u origin master

…or import code from another repository

You can initialize this repository with code from a Subversion, Mercurial, or TFS projec


1. git clone https://github.com/wdinge/tool.git  clonedir
2. cd clonedir


---------
cached git username


* git credential-osxkeychain
* usage: git credential-osxkeychain <get|store|erase>

* Weis-MBP:.ssh weiding$ git credential-osxkeychain get

* password=3edcfdsa
* username=wdinge
