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

when visiting the URL/static_pages/home, Rails looks in the Static Pages controller and executes the code in the home action, and then renders the view corresponding to the action.

An action like home has a corresponding view called `home.html.erb`


## When to test

* When a test is especially short or simple compared to the application code it tests, lean toward writing the test first.
* When the desired behaviour isn't yet crystal clear, lean toward writing the application code first, then write a test to codify the result.
* Because security is a top priority, err on the side of writing tests of the security model first.
* Whenever a bug is found, write a test to reproduce it and protect against regressions, then write the application code to fix it.
* Lean against writing tests for code (such as detailed HTML structure) likely to change in the future.
* Write tests before refactoring code, focusing on testing error-prone code that's especially likely to break

In practice, the guidelines above mean that we'll usually write controller and model tests first and integration tests (which test functionality across models, views, and controllers) second. And when we're writing application code that isn't particularly brittle or error-prone, or is likely to change (as is often the case with views_, we'll often skip testing altogether.


`$ touch app/view/static_pages/about.html.erb`

*touch* is designed to update the modification timestamp of a file or directory without otherwise affecting it, as a side-effect it creates a new (blank) file if one doesn't already exist. 