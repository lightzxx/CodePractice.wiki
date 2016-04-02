# Initialization

[Fetch setup and deploy steps on gorails](https://gorails.com/setup/osx/10.10-yosemite)

following is setuping on Cloud9

```
$ rails _4.2.2_ new projectName
$ cd projectName
\\ modify Gemfile
$ bundle install --without production
$ git init
$ git add -A
$ git commit -m "Initialize repository"
$ git remote add origin git@bitbucket.org:username/project.git \\ before this command create repo on bitbucket
$ git push -u origin --all
\\modify application controller
$ git commit -a -m "Add Hello"
$ heroku create
$ git push heroku master

```