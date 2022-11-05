I did this setup using the `Visual Studio Code` IDE and it's remote development environment. 

## Install Prerequisite Dependancies
In order for Ruby and Rails to run on a system, we need certain libraries and executables. I am running all of this as the ROOT user. If you are not the ROOT user, you needed to add `sudo` to these commands.

For Linux, you install the 'Prerequisite Dependancies' with the following command: 

`apt-get install git-core zlib zlib-devel gcc-c++ patch readline readline-devel libyaml-devel libffi-devel openssl-devel make bzip2 autoconf automake libtool bison curl sqlite-devel`


### Linux OS version

`# cat /etc/os-release`

## Install Git
We use git to manage software versions, better make sure it is installed.

`# apt install git`


## Update Linux libs
 I am running all of this as the ROOT user. As with any OS, you need to update the Linux OS (and libraries) with new versions (bug fixes and improvements). I usually create a `~/bin/update.sh` script. The script has these commands:
* `sudo apt upgrade`
* `sudo apt update -y`
* `sudo apt autoremove`
* `sudo apt autoclean`
