# Backup Directories Upon WiFi Connect over SSH
This guide is for the ssh-backup-on-wifi script.

This script is an automated way to backup directories on a local machine to a remote machine over SSH when your local machine connects to a specific WiFi network. Basically, I wanted an easy way to backup my laptop to my home server each night when I connected to the home wifi network.

As written, the script will not delete anything from the remote directories if deleted from the local machine. It will overwrite the remote machine if you change a file. Rather than creating a perfect mirror, I thought it best to keep backup deleted copies on my home server. It is easy to change, just use the rsync --delete switch.

# Operating Systems
This will work with Debian (e.g. Ubuntu) and RHEL / CentOS. It should work with BSD derivatives.

For Mac OS X, you'll need to change 'iwgetid -r' in line 47 to 'airport -I' and then parse the output. I'm not sure how to trigger the script upon network up with OS X.

# Dependencies
[Rsync](https://rsync.samba.org/) for backup
[iwgetid](https://www.systutorials.com/docs/linux/man/8-iwgetid/) to get the current WiFi SSID. Alternatively use iwconfig and parse the output if you do not want to install the utility. iwgetid is installed by default on my distros.

Debian / Ubuntu
```
sudo apt install rsync iwgetid
```
or RHEL / CentOS
```
sudo yum install rsync iwgetid
```

# Setup Instructions
## 1. Setup SSH access to remote machine
First make sure you can ssh into your remote machine. For example:
```
ssh user@192.168.0.2
```
If you're on your local network, you can probably just use the remote name. For example, my home server's user is backup and the server is called skynet, so my ssh looks like:
```
ssh backup@skynet
```
If everything connects fine, we need to exchange ssh keys so the script can run automatically. This will ensure that you do not need to enter a password every time. First create your keys.
```
ssh-keygen
```
Then copy the keys to your remote server. User in this example is the user name of the remote and host is the ip address or machine name.
```
ssh-copy-id user@host
```
Finally ssh into the remote and type yes to accept the key.
```
ssh user@host
yes
```

## 2. Install rsync on both remote and local
See install instructions above. It is very important rsync is also installed on your remote machine!

## 3. Change variables
Located at the top of the script. Add your SSID, SSH details, and so on

From the command line you can:
```
cd /DIR/YOU/PUT/SCRIPT/IN
nano ssh-backup-on-wifi
```
Save and close the file (e.g. ctrl+x and y for nano). 

## 4. Transfer script to if-up.d and make executable
if-up.d is a folder that holds scripts that will always trigger upon network connection. Unless you are logged in as root, you will need to do this with elevated permissions. 
```
sudo cp /path/to/downloaded/script /etc/network/if-up.d
sudo chmod a+x /etc/network/if-up.d/ssh-backup-on-wifi
```

## 5. All Done
You should now have automated backups to a remote machine over SSH that trigger when you connect to a specific wifi network =)