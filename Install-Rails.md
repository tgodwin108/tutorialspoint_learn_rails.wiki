`# gem install rails`

but golly gee, there sure are lots of other issues with installing [Rails](https://rubyonrails.org)

## Rails needs packages
Almost every web page about installing Rails on Linux has a list of packages to install to get a successful Rails system. How do I know what is needed for which version of Rails? Installing Ruby also has a list of packages to install. How do I keep these straight? Does it matter? 

Here are some lists of packages to install and where they come from...

[first](https://serverspace.io/support/help/install-ruby-on-rails-ubuntu-20-04)
```sudo apt install zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev software-properties-common libffi-dev nodejs yarn -y```

[second](https://www.howtoforge.com/tutorial/ubuntu-ruby-on-rails/)
```sudo apt install gnupg2 apt-transport-https curl it-core zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev software-properties-common libffi-dev nodejs yarn -y```

## Rails needs a Database
> * SQLite - [www.sqlite.org](https://www.sqlite.org/index.html)
> * MySQL - [www.mysql.com](https://www.mysql.com)
> * PostgreSQL - [www.postgresql.org](https://www.postgresql.org)

## Rails needs JavaScript - [why-1](https://samuelmullen.com/articles/embracing-change-rails51-adopts-yarn-webpack-and-the-js-ecosystem/) [why-2](https://careers.per-angusta.com/blog/how-to-manage-your-javascript-dependencies-with-sprockets-in-2021/)
* Rails needs `node.js` - [nodejs.org](https://nodejs.org/en/)
* Rails needs `yarn` - [yarnpkg.com](https://yarnpkg.com)

Here are some commands to install `node.js` and `yarn` on Ubuntu Linux. These commands come from my review of the different web sites listed as reference. The first commands add the YARN distribution repositories (aka distro server) to the Ubuntu package management system. 
```
sudo apt install curl
curl -sL https://deb.nodesource.com/setup_lts.x | sudo -E bash -

curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

apt install -y nodejs

apt install -y yarn
```

It looks like my Linode server already has `node.js` and `yarn`
* `# node --version` => v12.22.9
* `# yarn --version` => 1.22.19


As this wiki is about following a specific tutorial, I will install Rails using the steps (and versions) they document. Read that documentation [here](https://www.tutorialspoint.com/ruby-on-rails/rails-installation.htm) 

# Rails Setup from [tutorialspoint.com](https://www.tutorialspoint.com/ruby-on-rails/rails-installation.htm) 
The first thing to note is that this tutorial installs Rails version 4.2.4. It does talk about installing `node.js`, but does not have any documentation about installing the 'yarn` package manager. So my guess is that Rails 4.2.4 is a version that does not use/need 'yarn'?

The second thing is that this tutorial uses the PostgreSQL database. For simplicity, I will try to do the tutorial with the SQLite database. Here are commands to install SQLlite on Ubuntu:

`# sudo apt install libsqlite3-dev sqlite3 -y`

It looks like my Linode server already has `sqlite3` installed:

`# sqlite3 --version` => 3.37.2 2022-01-06 13:25:41 872ba256cbf61d9290b571c0e6d82a20c224ca3ad82971edc46b29818d5dalt1


## Install Rails 4.2.4
The tutorial gives this command to install [Rails version 4.2.4](https://guides.rubyonrails.org/v4.2/)

`# gem install rails -v 4.2.4`

Here is the output from the command
```
Fetching rack-1.6.13.gem
Fetching sprockets-4.1.1.gem
Fetching concurrent-ruby-1.1.10.gem
Fetching json-1.8.6.gem
Fetching activesupport-4.2.4.gem
Fetching thread_safe-0.3.6.gem
Fetching loofah-2.19.0.gem
Fetching rails-html-sanitizer-1.4.3.gem
Fetching crass-1.0.6.gem
Fetching i18n-0.9.5.gem
Fetching nokogiri-1.13.9-x86_64-linux.gem
Fetching erubis-2.7.0.gem
Fetching rails-dom-testing-1.0.9.gem
Fetching sprockets-rails-3.2.2.gem
Fetching actionview-4.2.4.gem
Fetching actionpack-4.2.4.gem
Fetching builder-3.2.4.gem
Fetching rack-test-0.6.3.gem
Fetching rails-deprecated_sanitizer-1.0.4.gem
Fetching tzinfo-1.2.10.gem
Fetching activemodel-4.2.4.gem
Fetching globalid-0.4.2.gem
Fetching mail-2.7.1.gem
Fetching mini_mime-1.1.2.gem
Fetching activerecord-4.2.4.gem
Fetching bundler-1.17.3.gem
Fetching activejob-4.2.4.gem
Fetching thor-1.2.1.gem
Fetching railties-4.2.4.gem
Fetching rails-4.2.4.gem
Fetching arel-6.0.4.gem
Fetching actionmailer-4.2.4.gem
Successfully installed rack-1.6.13
Successfully installed concurrent-ruby-1.1.10
Successfully installed sprockets-4.1.1
Successfully installed thread_safe-0.3.6
Successfully installed tzinfo-1.2.10
Building native extensions. This could take a while...
Successfully installed json-1.8.6
Successfully installed i18n-0.9.5
Successfully installed activesupport-4.2.4
Successfully installed nokogiri-1.13.9-x86_64-linux
Successfully installed crass-1.0.6
Successfully installed loofah-2.19.0
Successfully installed rails-html-sanitizer-1.4.3
Successfully installed rails-deprecated_sanitizer-1.0.4
Successfully installed rails-dom-testing-1.0.9
Successfully installed rack-test-0.6.3
Successfully installed erubis-2.7.0
Successfully installed builder-3.2.4
Successfully installed actionview-4.2.4
Successfully installed actionpack-4.2.4
Successfully installed sprockets-rails-3.2.2
Successfully installed thor-1.2.1
Successfully installed railties-4.2.4
Successfully installed bundler-1.17.3
Successfully installed arel-6.0.4
Successfully installed activemodel-4.2.4
Successfully installed activerecord-4.2.4
Successfully installed globalid-0.4.2
Successfully installed activejob-4.2.4
Successfully installed mini_mime-1.1.2
Successfully installed mail-2.7.1
Successfully installed actionmailer-4.2.4
Successfully installed rails-4.2.4
32 gems installed
```

```
# gem update rails
Updating installed gems
Updating rails
Fetching zeitwerk-2.6.4.gem
Fetching i18n-1.12.0.gem
Fetching rails-dom-testing-2.0.3.gem
Fetching method_source-1.0.0.gem
Fetching activesupport-7.0.4.gem
Fetching rack-2.2.4.gem
Fetching actionview-7.0.4.gem
Fetching marcel-1.0.2.gem
Fetching actionpack-7.0.4.gem
Fetching erubi-1.11.0.gem
Fetching tzinfo-2.0.5.gem
Fetching activejob-7.0.4.gem
Fetching railties-7.0.4.gem
Fetching activerecord-7.0.4.gem
Fetching actiontext-7.0.4.gem
Fetching net-protocol-0.1.3.gem
Fetching activestorage-7.0.4.gem
Fetching actionmailer-7.0.4.gem
Fetching globalid-1.0.0.gem
Fetching activemodel-7.0.4.gem
Fetching net-imap-0.3.1.gem
Fetching nio4r-2.5.8.gem
Fetching actioncable-7.0.4.gem
Fetching rails-7.0.4.gem
Fetching websocket-driver-0.7.5.gem
Fetching actionmailbox-7.0.4.gem
Fetching websocket-extensions-0.1.5.gem
Successfully installed zeitwerk-2.6.4
Successfully installed method_source-1.0.0
Successfully installed tzinfo-2.0.5
Successfully installed i18n-1.12.0
Successfully installed activesupport-7.0.4
Successfully installed rails-dom-testing-2.0.3
Successfully installed rack-2.2.4
Successfully installed erubi-1.11.0
Successfully installed actionview-7.0.4
Successfully installed actionpack-7.0.4
Successfully installed railties-7.0.4
Successfully installed marcel-1.0.2
Successfully installed activemodel-7.0.4
Successfully installed activerecord-7.0.4
Successfully installed globalid-1.0.0
Successfully installed activejob-7.0.4
Successfully installed activestorage-7.0.4
Successfully installed actiontext-7.0.4
Successfully installed net-protocol-0.1.3
Successfully installed net-imap-0.3.1
Successfully installed actionmailer-7.0.4
Successfully installed actionmailbox-7.0.4
Successfully installed websocket-extensions-0.1.5
Building native extensions. This could take a while...
Successfully installed websocket-driver-0.7.5
Building native extensions. This could take a while...
Successfully installed nio4r-2.5.8
Successfully installed actioncable-7.0.4
Successfully installed rails-7.0.4
Gems updated: actioncable actionmailbox actionmailer actionpack actiontext actionview activejob activemodel activerecord activestorage activesupport erubi globalid i18n marcel method_source net-imap net-protocol nio4r rack rails rails-dom-testing railties tzinfo websocket-driver websocket-extensions zeitwerk
```

```
# rails --version
Rails 7.0.4

# gem list rails

*** LOCAL GEMS ***

rails (7.0.4, 4.2.4)
rails-deprecated_sanitizer (1.0.4)
rails-dom-testing (2.0.3, 1.0.9)
rails-html-sanitizer (1.4.3)
sprockets-rails (3.2.2)

# which rails
/usr/share/rvm/gems/ruby-2.7.2/bin/rails
```

## 'rails new demo'
```
root@localhost:~/dev/tutorialspoint_learn_rails# rails new demo
      create  
      create  README.md
      create  Rakefile
      create  .ruby-version
      create  config.ru
      create  .gitignore
      create  .gitattributes
      create  Gemfile
         run  git init from "."
hint: Using 'master' as the name for the initial branch. This default branch name
hint: is subject to change. To configure the initial branch name to use in all
hint: of your new repositories, which will suppress this warning, call:
hint: 
hint:   git config --global init.defaultBranch <name>
hint: 
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint: 
hint:   git branch -m <name>
Initialized empty Git repository in /root/dev/tutorialspoint_learn_rails/demo/.git/
      create  app
      create  app/assets/config/manifest.js
      create  app/assets/stylesheets/application.css
      create  app/channels/application_cable/channel.rb
      create  app/channels/application_cable/connection.rb
      create  app/controllers/application_controller.rb
      create  app/helpers/application_helper.rb
      create  app/jobs/application_job.rb
      create  app/mailers/application_mailer.rb
      create  app/models/application_record.rb
      create  app/views/layouts/application.html.erb
      create  app/views/layouts/mailer.html.erb
      create  app/views/layouts/mailer.text.erb
      create  app/assets/images
      create  app/assets/images/.keep
      create  app/controllers/concerns/.keep
      create  app/models/concerns/.keep
      create  bin
      create  bin/rails
      create  bin/rake
      create  bin/setup
      create  config
      create  config/routes.rb
      create  config/application.rb
      create  config/environment.rb
      create  config/cable.yml
      create  config/puma.rb
      create  config/storage.yml
      create  config/environments
      create  config/environments/development.rb
      create  config/environments/production.rb
      create  config/environments/test.rb
      create  config/initializers
      create  config/initializers/assets.rb
      create  config/initializers/content_security_policy.rb
      create  config/initializers/cors.rb
      create  config/initializers/filter_parameter_logging.rb
      create  config/initializers/inflections.rb
      create  config/initializers/new_framework_defaults_7_0.rb
      create  config/initializers/permissions_policy.rb
      create  config/locales
      create  config/locales/en.yml
      create  config/master.key
      append  .gitignore
      create  config/boot.rb
      create  config/database.yml
      create  db
      create  db/seeds.rb
      create  lib
      create  lib/tasks
      create  lib/tasks/.keep
      create  lib/assets
      create  lib/assets/.keep
      create  log
      create  log/.keep
      create  public
      create  public/404.html
      create  public/422.html
      create  public/500.html
      create  public/apple-touch-icon-precomposed.png
      create  public/apple-touch-icon.png
      create  public/favicon.ico
      create  public/robots.txt
      create  tmp
      create  tmp/.keep
      create  tmp/pids
      create  tmp/pids/.keep
      create  tmp/cache
      create  tmp/cache/assets
      create  vendor
      create  vendor/.keep
      create  test/fixtures/files
      create  test/fixtures/files/.keep
      create  test/controllers
      create  test/controllers/.keep
      create  test/mailers
      create  test/mailers/.keep
      create  test/models
      create  test/models/.keep
      create  test/helpers
      create  test/helpers/.keep
      create  test/integration
      create  test/integration/.keep
      create  test/channels/application_cable/connection_test.rb
      create  test/test_helper.rb
      create  test/system
      create  test/system/.keep
      create  test/application_system_test_case.rb
      create  storage
      create  storage/.keep
      create  tmp/storage
      create  tmp/storage/.keep
      remove  config/initializers/cors.rb
      remove  config/initializers/new_framework_defaults_7_0.rb
         run  bundle install
Don't run Bundler as root. Bundler can ask for sudo if it is needed, and installing your bundle as root will break this application for all
non-root users on this machine.
Fetching gem metadata from https://rubygems.org/...........
Resolving dependencies......
Using rake 13.0.6
Using concurrent-ruby 1.1.10
Using i18n 1.12.0
Fetching minitest 5.16.3
Installing minitest 5.16.3
Using tzinfo 2.0.5
Using activesupport 7.0.4
Using builder 3.2.4
Using erubi 1.11.0
Fetching racc 1.6.0
Installing racc 1.6.0 with native extensions
Using nokogiri 1.13.9 (x86_64-linux)
Using rails-dom-testing 2.0.3
Using crass 1.0.6
Using loofah 2.19.0
Using rails-html-sanitizer 1.4.3
Using actionview 7.0.4
Using rack 2.2.4
Fetching rack-test 2.0.2
Installing rack-test 2.0.2
Using actionpack 7.0.4
Using nio4r 2.5.8
Using websocket-extensions 0.1.5
Using websocket-driver 0.7.5
Using actioncable 7.0.4
Using globalid 1.0.0
Using activejob 7.0.4
Using activemodel 7.0.4
Using activerecord 7.0.4
Using marcel 1.0.2
Using mini_mime 1.1.2
Using activestorage 7.0.4
Using mail 2.7.1
Fetching timeout 0.3.0
Installing timeout 0.3.0
Using net-protocol 0.1.3
Using net-imap 0.3.1
Fetching net-pop 0.1.2
Installing net-pop 0.1.2
Fetching net-smtp 0.3.3
Installing net-smtp 0.3.3
Using actionmailbox 7.0.4
Using actionmailer 7.0.4
Using actiontext 7.0.4
Fetching public_suffix 5.0.0
Installing public_suffix 5.0.0
Fetching addressable 2.8.1
Installing addressable 2.8.1
Fetching bindex 0.8.1
Installing bindex 0.8.1 with native extensions
Fetching msgpack 1.6.0
Installing msgpack 1.6.0 with native extensions
Fetching bootsnap 1.13.0
Installing bootsnap 1.13.0 with native extensions
Using bundler 2.3.24
Fetching matrix 0.4.2
Installing matrix 0.4.2
Fetching regexp_parser 2.6.0
Installing regexp_parser 2.6.0
Fetching xpath 3.2.0
Installing xpath 3.2.0
Fetching capybara 3.38.0
Installing capybara 3.38.0
Fetching childprocess 4.1.0
Installing childprocess 4.1.0
Fetching io-console 0.5.11
Installing io-console 0.5.11 with native extensions
Fetching reline 0.3.1
Installing reline 0.3.1
Fetching irb 1.4.2
Installing irb 1.4.2
Fetching debug 1.6.3
Installing debug 1.6.3 with native extensions
Using method_source 1.0.0
Using thor 1.2.1
Using zeitwerk 2.6.4
Using railties 7.0.4
Fetching importmap-rails 1.1.5
Installing importmap-rails 1.1.5
Fetching jbuilder 2.11.5
Installing jbuilder 2.11.5
Fetching puma 5.6.5
Installing puma 5.6.5 with native extensions
Using rails 7.0.4
Fetching rexml 3.2.5
Installing rexml 3.2.5
Fetching rubyzip 2.3.2
Installing rubyzip 2.3.2
Fetching websocket 1.2.9
Installing websocket 1.2.9
Fetching selenium-webdriver 4.6.1
Installing selenium-webdriver 4.6.1
Using sprockets 4.1.1
Fetching sprockets-rails 3.4.2
Installing sprockets-rails 3.4.2
Fetching sqlite3 1.5.3 (x86_64-linux)
Installing sqlite3 1.5.3 (x86_64-linux)
Fetching stimulus-rails 1.1.1
Installing stimulus-rails 1.1.1
Fetching turbo-rails 1.3.2
Installing turbo-rails 1.3.2
Fetching web-console 4.2.0
Installing web-console 4.2.0
Fetching webdrivers 5.2.0
Installing webdrivers 5.2.0
Bundle complete! 15 Gemfile dependencies, 72 gems now installed.
Use `bundle info [gemname]` to see where a bundled gem is installed.
         run  bundle binstubs bundler
       rails  importmap:install
Add Importmap include tags in application layout
      insert  app/views/layouts/application.html.erb
Create application.js module as entrypoint
      create  app/javascript/application.js
Use vendor/javascript for downloaded pins
      create  vendor/javascript
      create  vendor/javascript/.keep
Ensure JavaScript files are in the Sprocket manifest
      append  app/assets/config/manifest.js
Configure importmap paths in config/importmap.rb
      create  config/importmap.rb
Copying binstub
      create  bin/importmap
       rails  turbo:install stimulus:install
Import Turbo
      append  app/javascript/application.js
Pin Turbo
      append  config/importmap.rb
Run turbo:install:redis to switch on Redis and use it in development for turbo streams
Create controllers directory
      create  app/javascript/controllers
      create  app/javascript/controllers/index.js
      create  app/javascript/controllers/application.js
      create  app/javascript/controllers/hello_controller.js
Import Stimulus controllers
      append  app/javascript/application.js
Pin Stimulus
Appending: pin "@hotwired/stimulus", to: "stimulus.min.js", preload: true"
      append  config/importmap.rb
Appending: pin "@hotwired/stimulus-loading", to: "stimulus-loading.js", preload: true
      append  config/importmap.rb
Pin all controllers
Appending: pin_all_from "app/javascript/controllers", under: "controllers"
      append  config/importmap.rb
```

## 'rails server -b 45.33.12.57'
```
# cd demo

# rails server -b 45.33.12.57
=> Booting Puma
=> Rails 7.0.4 application starting in development 
=> Run `bin/rails server --help` for more startup options
Puma starting in single mode...
* Puma version: 5.6.5 (ruby 2.7.2-p137) ("Birdie's Version")
*  Min threads: 5
*  Max threads: 5
*  Environment: development
*          PID: 135295
* Listening on http://45.33.12.57:3000
Use Ctrl-C to stop
```


___
# Reference Web-Sites

Here are some pages I found that seem to do a good job documenting options for installing Rails on Ubuntu Linux:
* [this](https://gorails.com/setup/ubuntu/22.04) looked to have a great pick and choose menu to guide installing Rails
* [this](https://www.howtoforge.com/tutorial/ubuntu-ruby-on-rails/) looked like a good page for installation with PostgreSQL DB
* [this](https://serverspace.io/support/help/install-ruby-on-rails-ubuntu-20-04) looked good for installation with PostgreSQL DB or MySQL

