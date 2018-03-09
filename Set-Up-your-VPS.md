## Since I'm using Vultr, I made this guide with [Vultr Hosting](https://www.vultr.com/), however you could use the VPS service of your preference. *** Also XSN Partner is [Evolution Host](https://evolution-host.com/) ***

### Installation

1. Create an account and Add Credits

2. Go to Servers and click on the **+** icon to add a new one; Select your preferred location


![Vultr server location screen](https://image.ibb.co/gtvvk7/Screen_Shot_2018_03_09_at_1_08_35_AM.png "Vultr server location screen")

3. Select Ubuntu 16.04 x64 as the OS:


![Vultr server OS type](https://image.ibb.co/d0m1Q7/Screen_Shot_2018_03_09_at_1_10_22_AM.png "Vultr server OS type")

4. Select a server size offering at least 1GB of ram for a single Masternode (2GB is recommended):

Hardware | Minimum | Recommended
--- | --- | ---
CPU     | 1x 1 GHz   | 1x 2 GHz
RAM     | 1 GB       | 2 GB
Disk    | 8 GB       | 16 GB
Network | 400 GB/mth | 1 TB/mth


![Vultr server size screen](https://image.ibb.co/dH3WQ7/Screen_Shot_2018_03_09_at_1_12_08_AM.png "Vultr server size screen")

5. Enter a hostname and label for your server and click on Deploy Now button.


![Vultr hostname and label config](https://image.ibb.co/hghak7/Screen_Shot_2018_03_09_at_1_13_55_AM.png "Vultr hostname and label config")

6. Wait for the installation to complete, click on Manage and take note of the IP Address, username and password:


![Vultr server management screen](https://image.ibb.co/ju22Xn/Screen_Shot_2018_03_09_at_1_15_42_AM.png "Vultr server management screen")

## System Setup

I will assume that you are either using Linux or Mac, however if you are on windows, please download PuTTY and follow the same steps. (I am not going to cover where and how to use/configure putty; please google it).

_You can copy and paste any of the following commands._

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

5. While still as root, we will update the system from the Ubuntu package repository. Press Y and Enter to install the packages.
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