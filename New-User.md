Steps to add a new SUDO user to Ubuntu Linux
***
1. create a new user
1. add the user to the “sudo” group
    1. `usermod -aG sudo <USERNAME>`
1. allow user to SSH using public key / private key authentication
   1. become the new user
      `sudu su - <USERNAME>`
   1. add the user's public key
        `mkdir .ssh`
        `chmod 700 .ssh`
        `vi -f .ssh/authorized_keys`

        `ADD THE PUBLIC KEY and save the file`

        `chmod 600 .ssh/authorized_keys`

    1. exit from the ssh session and then try to login as the new user:
        `ssh <USERNAME>@<HOSTNAME>`


1. remove the need to enter password
    1. as the ROOT user, create/edit a new permission file
    1. `sudo visudo -f /etc/sudoers.d/friends`
    1. add the following for each new user
    1. `<USERNAME> ALL=(ALL) NOPASSWD:ALL`
    1. save the file
1. verify the setup
    1.

