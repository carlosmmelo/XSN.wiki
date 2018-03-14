Now we are going to download XSN Core and configure it with the information from the previous step to start running the Masternode.

### 1. Connect to your VPS server, this time as the username you created (**NOT** as `root`)
```
ssh {username}@{server_ip_address}
```

### 2. Create XSN core dir on you home folder:
```
mkdir ~/.xsncore/
```
### 3. Download the latest wallet version from [XSN Official Repo](https://github.com/X9Developers/XSN/releases). AGAIN this guide is for Linux; as of this writing Mac version will be out in few days (but it should be the same steps).
```
wget https://github.com/X9Developers/XSN/releases/download/v1.0.1/xsncore-1.0.1-linux64.tar.gz
```
Please take a closer look at the URL, and replace with whatever the latest version it is today.

### 4. Extract the compressed archive you just downloaded above and copy the necessary files to the xsncore dir:
```
tar xfvz xsncore-1.0.1-linux64.tar.gz
cp xsncore-1.0.1/bin/xsnd ~/.xsncore/
cp xsncore-1.0.1/bin/xsn-cli ~/.xsncore/
chmod 777 ~/.xsncore/xsn*
```

Clean up unneeded files:
```
rm xsncore-1.0.1-linux64.tar.gz
rm -r xsncore-1.0.1/
```

### 5. Create/Modify the XSN Core configuration file using the following command. 
```
nano ~/.xsncore/xsn.conf
```
Copy and paste the following text to get started, then replace the variables specific to your configuration as follows:
```
#----
rpcuser=XXXXXXXXXXXXX
rpcpassword=XXXXXXXXXXXXXXXXXXXXXXXXXXXX
rpcallowip=127.0.0.1
#----
listen=1
server=1
daemon=1
maxconnections=24
#----
masternode=1
masternodeprivkey=XXXXXXXXXXXXXXXXXXXXXXX
externalip=XXX.XXX.XXX.XXX
#----
```
Replace the fields marked with XXXXXXX as follows:

* `rpcuser`: enter any string of numbers or letters, no special characters allowed (random values this will grant better security)
* `rpcpassword`: enter any string of numbers or letters, no special characters allowed (random values this will grant better security)
* `masternodeprivkey`: this is the private key you generated in the previous step
* `externalip`: this is the IP address of your VPS

**NOTE:** Everytime you generate a new masternode private key (from your Local Wallet), you will need to update the remote xsn.conf files. Make sure the Daemon (`xsnd`) is not running when updating this file.

