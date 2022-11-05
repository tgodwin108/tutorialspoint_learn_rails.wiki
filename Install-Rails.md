`# gem install rails`


but golly gee, there sure are lots of other issues with installing [Rails](https://rubyonrails.org)
## Rails needs a database
> * SQLite - [www.sqlite.org](https://www.sqlite.org/index.html)
> * MySQL - [www.mysql.com](https://www.mysql.com)
> * PostgreSQL - [www.postgresql.org](https://www.postgresql.org)

However, here are some pages I found that seem to do a good job documenting options:
* [this](https://gorails.com/setup/ubuntu/22.04) looked to have a great pick and choose menu to guide installing Rails
* [this](https://www.howtoforge.com/tutorial/ubuntu-ruby-on-rails/) looked like a good page for installation with PostgreSQL DB

## Rails needs JavaScript?
* Rails needs `node.js` - why? [nodejs.org](https://nodejs.org/en/)
* Rails needs `yarn` - why? [yarnpkg.com](https://yarnpkg.com)

Here are some commands to install `node.js` and `yarn` on Ubuntu Linux. Theses commands come from [here](https://serverspace.io/support/help/install-ruby-on-rails-ubuntu-20-04). The second command adds the YARN distribution repository (aka distro server) to the Ubuntu package management system. 
```
apt-get install -y nodejs

curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add - 

sudo apt-get install zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev software-properties-common libffi-dev nodejs yarn -y
```


It looks like my Linode server already has `node.js` and `yarn`
* `# node --version` => v12.22.9
* `# yarn --version` => 1.22.19


As this wiki is about following a specific tutorial, I will install Rails using the steps (and versions) they document. Read that documentation [here](https://www.tutorialspoint.com/ruby-on-rails/rails-installation.htm) 

# Rails Setup from [tutorialspoint.com](https://www.tutorialspoint.com/ruby-on-rails/rails-installation.htm) 
The first thing to note is that this tutorial installs Rails version 4.2.4. It does not have any documentation about using `node.js` or 'yarn` either. So my guess is that Rails 4.2.4 is a version that does not use/need these newer utilities.