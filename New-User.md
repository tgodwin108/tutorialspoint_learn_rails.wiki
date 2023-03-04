Steps to add a new SUDO user to Ubuntu Linux
***
1. create a new user
1. add the user to the “sudo” group
    1. `usermod -aG sudo <USERNAME>`
1. remove the need to enter password
    1. as the ROOT user, create/edit a new permission file
    1. `sudo visudo -f /etc/sudoers.d/friends`
    1. add the following for each new user
    1. `<USERNAME> ALL=(ALL) NOPASSWD:ALL`
    1. save the file
1. verify the setup
    1.

