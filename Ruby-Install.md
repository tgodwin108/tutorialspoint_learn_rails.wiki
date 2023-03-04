Once the Ubuntu Linux VM was setup. I needed a version of Ruby.  I have used the [Ruby Version Manager (RVM)](https://rvm.io) for some time, so I started with installing RVM. 


## Install RVM
Using the [RVM Install](https://rvm.io/rvm/install) page, I was directed to [this GitHub page](https://github.com/rvm/ubuntu_rvm) for instructions on how to install RVM on Ubuntu Linux. This will add RVM as a Linux Ubuntu package. This install makes RVM available for all users on the Linux system. Here are the steps I did:
* `gpg --keyserver keyserver.ubuntu.com --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB`
* `sudo apt-get install software-properties-common`
* `sudo apt-add-repository -y ppa:rael-gc/rvm`
* if needed, update the Linux libs
* `sudo apt-get install rvm`
* `sudo usermod -a -G rvm $USER`

### Update RVM
In the previous step we installed RVM as an Ubuntu Linux package. This means updates should happen with the normal Linux OS update commands (my `~/bin/update.sh` script). If, for some reason, you need to move to a newer version of RVM, you can run this command: 
* `rvmsudo rvm get master`

The "normal" way to to update RVM to the latest version is with this command:
* `rvm get stable`

You can uninstall RVM with the command:
* `rvm implode`

### verify RVM install
I ran this command to get the RVM version

`# rvm --version`

This gave me the version, but also a warning that RVM was not listed first in my $PATH. When I checked my path I found that Visual Studio Code had installed a `bin` directory in the path. RVM said I could update the $PATH for the current session with the `rvm use ruby-2.7.2` command. When I ran that command, I saw that my $PATH had been updated and now the RVM `bin` directories were listed first. 

`# rvm -version` => rvm 1.29.12 (manual) by Michal Papis, Piotr Kuczynski, Wayne E. Seguin [https://rvm.io]

### Turn off RVM Gemsets
I use [Bundler](https://bundler.io/) to manage gem version. Perhaps RVM does a good job with [GEMSETS](https://rvm.io/gemsets), but I didn't take the time to learn it.  So, by default, I tell RVM to turn off its GEMSET logic

`# echo "export rvm_ignore_gemsets_flag=1" >> ~/.rvmrc`

## Install Ruby
I wanted to install 2.7.2. When I used the command `rvm install 2.7` I got an error. I think the problem was that RVM needed a specific version of openssl to build parts of ruby 2.7.2. I ran this command `rvm pkg install openssl` and was told to use the `autolibs`option and not `pkg` option.

However, when I used the `autolibs` option, I still got an error:
* `rvm install 2.7`. => ERROR => `didn't save error message`
* `rvm install --autolibs=packages 2.7` => ERROR => `didn't save error message`

These two commands seemed to work: 
* `rvm pkg install openssl`
* `rvm reinstall 2.7.2 --force -C --with-openssl-dir=/usr/local/rvm/usr`

The last command to run after using RVM to install Ruby is the `rvm use` command. When I ran the command, I got an error about finding RVM. I had to run `/bin/bash --login` to re-load my $PATH variable. I guess that the `rvm use ruby-2.7.2` command might have worked. Once I fixed that RVM problem, I indicated I wanted Ruby 2.7.2 to be the default Ruby.

`# rvm --default use 2.7.2`


### No Documentation for GEMS
To save space on your hard drive, you can configure an option so Ruby Gems are installed without any documentation. This option is configured like this:

`#  echo "gem: --no-document" > ~/.gemrc`
## Verify Ruby install
As a part of any setup, you need to verify the tools you installed. Here are the commands I used and I found an error. So I also document what I did to fix the error.

`# which ruby` => /usr/share/rvm/rubies/ruby-2.7.2/bin/ruby

`# ruby --version` => ruby 2.7.2p137 (2020-10-01 revision 5445e04352) [x86_64-linux]

`# gem --version` => 3.0.9

`# irb --version` => ERROR => `ruby-2.1.7: kernel_gem.rb:67:in `synchronize': deadlock; recursive locking (ThreadError)`

`# bundler --version` => ERROR => `ruby-2.1.7: kernel_gem.rb:67:in `synchronize': deadlock; recursive locking (ThreadError)`

### OOPS - Check showed a bug
As I was checking the versions of the Ruby tools, I got an error for `irb` and `bundler` utilities. I did a Google search and found this fix:
 
`gem update --system` => install new version of gem and bundler

### Ruby version
`# ruby --version` => ruby 2.7.2p137 (2020-10-01 revision 5445e04352) [x86_64-linux]

`# irb --version` => irb 1.2.6 (2020-09-14)

`# gem --version` => 3.3.24

`# bundler --version` => Bundler version 2.3.24
