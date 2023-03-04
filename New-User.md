## Steps to add a new user for Ubuntu Linux

1. SSH into server as ROOT user
   1. `ssh root@<HOSTNAME>`

1. create a new user, you will be asked to create a password
   1. `adduser <USERNAME>`


1. add the user to the “sudo” group
    1. `usermod -aG sudo <USERNAME>`

1. remove the need to enter password when user does SUDO
    1. as the ROOT user, create/edit a new permission file
       1. `EDITOR=vim visudo -f /etc/sudoers.d/friends`
    1. add the following for each new user
       1. `<USERNAME> ALL=(ALL) NOPASSWD:ALL`
    1. save the file

1. allow user to SSH using public key / private key authentication
   1. become the new user
      1. `sudu su - <USERNAME>`
   1. add the user's public key to the `authorized_keys` file
      1. `mkdir .ssh`
      1. `chmod 700 .ssh`
      1. `vi -f .ssh/authorized_keys`
      1. ADD THE PUBLIC KEY and save the file
      1. `chmod 600 .ssh/authorized_keys`

1. verify the setup
   1. SSH as the new user
      1. `ssh <USERNAME>@<HOSTNAME>`
   1. run a COMMAND with SUDO
      1. `sudo whoami`

1. turn off password authentication
    1. see [documentation](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server#step-4-disabling-password-authentication-on-your-server)

### Reference
1. [add a new user](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-sudo-enabled-user-on-ubuntu-22-04-quickstart)
1. [creating local SSH keys](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu-22-04)
1. [SSH key-based authentication](https://www.digitalocean.com/community/tutorials/how-to-configure-ssh-key-based-authentication-on-a-linux-server)