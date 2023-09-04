## This page describes how to set up a dedicated server on Linux

### System Preparation

#### Centos 7-9

Install EPEL

`sudo yum install -y epel-release`

Install required packages for LinuxGSM

`sudo yum install -y curl wget tar bzip2 gzip unzip python3 binutils bc jq tmux glibc.i686 libstdc++ libstdc++.i686`

Add an account to run the server

`sudo useradd -g nobody loserver`

Set the account password

`sudo passwd loserver`

Become the `loserver` account

`sudo su - loserver`

Download LinuxGSM  (As the `loserver` user

`wget -O linuxgsm.sh https://linuxgsm.sh && chmod +x linuxgsm.sh && bash linuxgsm.sh loserver`

When that's complete, you should have the following new files and folders in the loserver home directory

```
drwxr-xr-x. 3 loserver nobody    18 Jun  7 16:03 lgsm
-rwxr-xr-x. 1 loserver nobody 19130 Jun  7 16:03 linuxgsm.sh
-rwxr-xr-x. 1 loserver nobody 19132 Jun  7 16:03 loserver
```






### Installing GSM
### Installing Steam
### Installing LastOasis (Mist)