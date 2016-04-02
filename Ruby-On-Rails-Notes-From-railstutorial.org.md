# Initialization

[Fetch setup and deploy steps on gorails](https://gorails.com/setup/osx/10.10-yosemite)
```
$ rails _4.2.2_ new projectName
$ cd projectName
$ bundle install --without production
$ git init
$ git add -A
$ git commit -m "Initialize repository"
$ git remote add origin git@bitbucket.org:username/project.git // before this command create repo on bitbucket
$ git push -u origin --all
```