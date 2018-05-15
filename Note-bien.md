# Biblioplus wiki
## Qui pourrait vous interessé

**Create a new repository on the command line**

touch README.md
**initialise le repository**
git init

**ajouter le file README**
git add README.md

**valide les modification 'commit'**
git commit -m "first commit"

**suprimer ou ajoute des files au repository**
git remote add origin https://github.com/SMITHBOUZI/Biblioplus.git
git push -u origin master

**Push an existing repository from the command line** 
git remote add origin https://github.com/SMITHBOUZI/Biblioplus.git
git push -u origin master

**Force la mise a jour du depot**
git push -f origin master

**valide les modification 'commit'**
git commit -a -m "files modifier"

**pour resoude le probleme des fin de ligne CRLF, LF**
git config core.autocrlf true|false|input
