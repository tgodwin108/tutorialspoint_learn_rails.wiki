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

## Rails needs JavaScript - [why?](https://samuelmullen.com/articles/embracing-change-rails51-adopts-yarn-webpack-and-the-js-ecosystem/)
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




___
# Reference Web-Sites

Here are some pages I found that seem to do a good job documenting options for installing Rails on Ubuntu Linux:
* [this](https://gorails.com/setup/ubuntu/22.04) looked to have a great pick and choose menu to guide installing Rails
* [this](https://www.howtoforge.com/tutorial/ubuntu-ruby-on-rails/) looked like a good page for installation with PostgreSQL DB
* [this](https://serverspace.io/support/help/install-ruby-on-rails-ubuntu-20-04) looked good for installation with PostgreSQL DB or MySQL

