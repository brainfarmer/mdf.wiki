## Add Heroku Support to Project

CD into the project directory and login to Heroku

`$ heroku login`

Add the Heroku app target to the project

`$ heroku git:remote -a powerful-chamber-2865`  application is available here: https://powerful-chamber-2865.herokuapp.com/

Set the buildpack for this Heroku app

`$ heroku config:set BUILDPACK_URL="https://github.com/HashNuke/heroku-buildpack-elixir.git"`

Pushing non-master branch from Git to Heroku. (Forces a build, only master branches are built by default)

`$ git push heroku <branch name>:master`

## Deploying to Heroku from Wercker

(under development - this is what I think needs to happen)

* Generate ssh key in wercker
* Add wercker ssh key to heroku
* Set environment variables in wercker (see heroku deploy step in references for variables)
* Run it and see what fails


### References:
[Heroku Deploying from Git](https://devcenter.heroku.com/articles/git)

[Heroku buildpack for Elixir](https://github.com/hashnuke/heroku-buildpack-elixir)

[Wercker heroku deploy step source on Github](wercker/step-heroku-deploy)





