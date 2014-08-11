Rails is the ideal environment for developer happyness. If you are careful and
you are smart about setting up your Rails project, you are almost
guaranteeing that your project will remain healthy for a long time. What I mean by this is that you should, at least, setup an application.yml file with the ENV vars (thanks to the figaro gem), setup the staging environment and setup Rspec. 

**A strong and well thought out initial setup is a solid foundation to support a project of any size. A weak setup will only make the project crumble in the future.** 

## What you need to know

First things first, let's instanciate your Rails project. (I'm not going into
details on using RVM or RBENV. Choosing one is a matter of preference although
some developers will always argue that one is better than the other.)

`gem install rails`

This will install rails if you don't have it. If you do, make sure to update to
the latest version.

`rails new APPNAME -T -d postgresql`

This will create your new rails project and use postgresql as the default
database. You should use postgresql since this is the database we use in
production. This way your development environment will also closely reflect the
production environment and you will avoid potential problems by using mysqlite
for development. The -T switch tells rails to skip TestUnit, since we use
Rspec/capybara exclusively.

## Gems

This is a list of gems that we often find ourselves using within our apps. Once
you set them up, save your Gemfile and do a bundle install.

**It is of extreme importance for you to take your time to review the repository
of every gem so you know how to set it up and how/why it works.

### Administration

* rails_admin

### User authentication

* devise + rolify, or sorcery + cancancan

### For Apis

* active\_model\_serializers
* grape
* grape-active\_model\_serializers
* grape-swagger-rails
* rack-cors

### Development

* better_errors
* meta_request
* quiet_assets

### Development, Testing

* capybara
* capybara-screenshot
* database_cleaner
* factory\_girl\_rails
* faker
* poltergeist
* pry-rails
* rspec-rails
* shoulda_matchers
* spring-commands-rspec
* debugger
* simplecov or rubocop
* email_spec

### General

* figaro
* draper
* slim-rails
* pg
* simple_form
* unicorn

### Production

* airbrake * - for use with errbit*
* rails_12factor

## Overview

After setting your app, make sure to add an extra environment to your
app by adding a file in the `config/environments/` directory called `staging.rb`.
This is mainly used to have a second heroku app that you can use as staging to
show demos and try new code in a production-like env. Make sure your
application.yml file has separate keys for apis depending on what environment
you are on. For a more detailed explanation on this look into the **figaro** gem.
Also, you need to manually set the Rails.env variable manually on the staging
site, otherwise it will think it is in production. TODO: add heroku command to do this.

## Guides

For a good example on how to setup a Rails api, go to:
[https://devmynd.com/blog/2014-7-rails-ember-js-with-the-ember-cli-redux-part-1-the-api-and-cms-with-ruby-on-rails]

For a good example of a well setup app, look into:
[https://bitbucket.org/poetic/ghba]
files with good configuration:
`spec/spec_helper.rb`
`config/environments/`

# Environments

We run Rails in a few different environments. Development, Staging, and Production. Development is simple, it's what we run locally when developing. Staging and Production are both cloud based environments, usually on Heroku.

**staging**
Staging is meant to be as close to production as possible. It's purpose is to help us catch problems before they appear in production. We also use it to give out development links to websites or development api's that apps use. 

**production**
Production is the real deal. It's the environment that the public uses. It usually is a little beefier than the staging server and has tools like Newrelic and Hirefire installed on it. We monitor this server for performance and if it starts throwing exceptions or crashing we have to fix it asap. 

A note about pushing to Heroku: When you do a push, good practice is to provide the remote name and branch. The reason is that it's very possible to push to a non-master branch and that's pretty pointless since Heroku runs apps from the master branch. So when you push, run `git push remotename localBranch:master` to make sure you push to the master branch. localBranch is the local branch that you want to push. If you are wanting to push the 'sprint/1' branch to a remote called staging you would run: `git push staging sprint/1:master`