## This page describes how to set up a single-tile dedicated server on Linux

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

Run the `loserver` install script from the current directory.

`./loserver install`

A whole bunch of text, including some fancy ascii art, will scroll by. Once you see this:

```
Server Directory
=================================
/home/loserver
Continue? [Y/n] Y
```

Hit enter to continue

You may notice some failed dependencies along the way, like this:

```
Warning! Missing dependencies: nmap-ncat
Warning! loserver does not have sudo access. Manually install dependencies.
sudo dnf install nmap-ncat
```

GSM will try to use sudo to install anything missing, so a natural tendency is to give `loserver` sudo privileges.
**It's not recommended that you do this**.  Since GSM is a service, it should run at the lowest privilege possible.  Please install any missing dependencies by hand.

Eventually it'll download SteamCMD, which you'll need to interact with the Steam content server.

```
Connecting anonymously to Steam Public...OK
Waiting for client config...OK
Waiting for user info...OK
 Update state (0x3) reconfiguring, progress: 0.00 (0 / 0)
 Update state (0x61) downloading, progress: 0.00 (0 / 4154364040)
 Update state (0x61) downloading, progress: 1.08 (44969376 / 4154364040)
...etc
 Update state (0x81) verifying update, progress: 65.63 (2726600670 / 4154364040)
 Update state (0x81) verifying update, progress: 78.40 (3257114119 / 4154364040)
 Update state (0x81) verifying update, progress: 91.49 (3800655788 / 4154364040)
Success! App '920720' fully installed.
Complete! Installing loserver: SteamCMD

=================================
Was the install successful? [Y/n] Y
```
Answer 'Y' to continue.

Later it'll ask about anonymous stats:

```
LinuxGSM Stats
=================================
Assist LinuxGSM development by sending anonymous stats to developers.
More info: https://docs.linuxgsm.com/configuration/linuxgsm-stats
The following info will be sent:
* game server
* distro
* game server resource usage
* server hardware info
Allow anonymous usage statistics? [Y/n]
```
Up to you, but I said `N`o

Eventually it'll finish with a happy ending.

```
=================================
Install Complete!

To start server type:
./loserver start

fetching GitHub core_exit.sh...OK
```









### Installing GSM
### Installing Steam
### Installing LastOasis (Mist)