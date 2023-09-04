## This page describes how to set up a dedicated server on Linux

### System Preparation

#### Centos 7-9

Install EPEL

`yum install -y epel-release`

Install required packages for LinuxGSM

`yum install -y curl wget tar bzip2 gzip unzip python3 binutils bc jq tmux glibc.i686 libstdc++ libstdc++.i686`

Add an account to run the server

`useradd -g nobody loserver`

Set the account password

`passwd loserver`









### Installing GSM
### Installing Steam
### Installing LastOasis (Mist)