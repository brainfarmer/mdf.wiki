## Add Heroku Support to Project

CD into the project directory and login to Heroku

`$ heroku login`

Add the Heroku app target to the project

`$ heroku git:remote -a powerful-chamber-2865`  application is available here: https://powerful-chamber-2865.herokuapp.com/

Set the buildpack for this Heroku app

`$ heroku config:set BUILDPACK_URL="https://github.com/HashNuke/heroku-buildpack-elixir.git"`

Pushing non-master branch from Git to Heroku. (Forces a build, only master branches are built by default)

`$ git push heroku <branch name>:master`

## Deploying to Heroku from Travis

Install the Heroku and Travis CLI's if you haven't done so already.

For a minimal Heroku deployment configuration add these lines to `.travis.yml`
````
deploy:
  provider: heroku
  api_key: "YOUR API KEY"
````

You can retrieve your api key by running heroku auth:token. It is recommended to encrypt that key. Assuming you have the Heroku and Travis CI command line clients installed, you can do it like this:
````
travis encrypt $(heroku auth:token) --add deploy.api_key
````

See `.travis.yml` and reference links below for further information on deploying to Heroku from Travis CI.

## Deploying to Heroku from Wercker

(under development - This is not working at this time)

* Generate ssh key in wercker
* Add wercker ssh key to heroku
* Set environment variables in wercker (see heroku deploy step in references for variables)
* Run it and see what fails


### References:
[Heroku Deploying from Git](https://devcenter.heroku.com/articles/git)

[Heroku buildpack for Elixir](https://github.com/hashnuke/heroku-buildpack-elixir)

[Wercker heroku deploy step source on Github](wercker/step-heroku-deploy)

[Travis CLI](https://github.com/travis-ci/travis.rb#readme)

[Travis CI Heroku Deployment](http://docs.travis-ci.com/user/deployment/heroku/)





