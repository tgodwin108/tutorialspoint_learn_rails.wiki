Once the Linode VM was setup. I needed a version of Ruby.  I have used the [Ruby Version Manager (RVM)](https://rvm.io) for some time, so I started with installing RMV. 


## Install RVM
Using the [RVM Install](https://rvm.io/rvm/install) page, I was directed to [this GitHub page](https://github.com/rvm/ubuntu_rvm) for instructions on how to install RVM on Ubuntu Linux. This will add RVM as a Linux Ubuntu package. This install makes RVM available for all users on the Linux system. Here are the steps I did:
* `gpg --keyserver hkp://pgp.mit.edu --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3 7D2BAF1CF37B13E2069D6956105BD0E739499BDB`
* `apt-get install software-properties-common`
* `apt-add-repository -y ppa:rael-gc/rvm`
* if needed, update the Linux libs
* `apt-get install rvm`
* `usermod -a -G rvm $USER`

I need to figure out how to get the Visual Studio Code to open a terminal as a login session. Until I do that, I will need to
`/bin/bash --login`

### Update RVM
In the previous step we installed RVM as an Ubuntu Linux package. This means updates should happen with the normal Linux OS update commands (my `~/bin/update.sh` script). If, for some reason, you need to move to a newer version of RVM, you can run this command: 
* `rvmsudo rvm get master`

The "normal" way to to update RVM to the latest version is with this command:
* `rvm get stable`

You can uninstall RVM with the command:
* `rvm implode`

## Install Ruby
I wanted to install 2.7.2. When I used the command `rvm install 2.7` I got an error. I think the problem was that RVM needed a specific version of openssl to build parts of ruby 2.7.2. I ran this command `rvm pkg install openssl` and was told to use the `autolibs`option and not `pkg` option.

However, when I used the `autolibs` option, I still got an error:
* `rvm install 2.7`. => ERROR => `didn't save error message`
* `rvm install --autolibs=packages 2.7` => ERROR => `didn't save error message`

These two commands seemed to work: 
* `rvm pkg install openssl`
* `rvm reinstall 2.7.2 --force -C --with-openssl-dir=/usr/local/rvm/usr`

To get `rvm use 2.7.2` to work I had to open the shell with `--login` option
  * `/bin/bash --login`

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

