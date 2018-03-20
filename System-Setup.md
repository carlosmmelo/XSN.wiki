## System Setup

I will assume that you are either using Linux or Mac, however if you are on windows, please download PuTTY and follow the same steps. (I am not going to cover where and how to use/configure putty; please google it).

_You can copy and paste any of the following commands on your terminal app._

1. Connect to your server (password is the one from Vultr management screen):
```
ssh root@{server_ip_address}
```

2. You should immediately change the root password and store it in a safe place for security. 
```
passwd root
```
Enter and confirm a new password (preferably long and randomly generated).

3. Create a new user with the following command, replacing {username} with a username of your choice.
```
adduser {username}
```
You will be prompted for a password. Enter and confirm using a new password (different to your root password) and store it in a safe place. You will also see prompts for user information, but this can be left blank.

4. Once the user has been created, we will add them to the sudo group so they can perform commands as root.
```
usermod -aG sudo {username}
```

5. While still as root, we will update the system from the Ubuntu package repository. Once you enter the command, Press Y (as in YES) and Enter to install the packages.
```
apt update
apt upgrade
```

6. Install a firewall (and some other packages we will use later), add swap memory and reboot the server to apply any necessary kernel updates.
```
apt install ufw python virtualenv git unzip pv
```
```
ufw allow ssh/tcp
ufw limit ssh/tcp
ufw allow 62583/tcp
ufw logging on
ufw enable
```
```
fallocate -l 4G /swapfile
chmod 600 /swapfile
mkswap /swapfile
swapon /swapfile
nano /etc/fstab
```

7. Add the following line at the end of the file (press tab to separate each word/number, for some reason it didnt paste well), then press Ctrl + X to close the editor, then Y and Enter save the file.
```
/swapfile none swap sw 0 0
```

8. Then reboot the server:
```
reboot now
```