# Dogecoin Full Node in a Nutshell
## Well, in a container using X forwarding...

![image](https://user-images.githubusercontent.com/119521071/216610159-7965cf02-1d1d-4740-80d0-4b4c7e6d8379.png)

### This article describes how to run a Dogecoin Core with very little overhead on a Linux server inside a LXC container with no GUI; but allows you to see the Dogecoin Core application GUI as if you were sitting there (it’s easy- trust me).

#### So without further ado; let’s do- what you’ll need:

- Container software (I’m using Proxmox, but instructions for Docker should be somewhat similar).
- A basic Linux container template image (I’m using Debian 11 for simplicity).
- X11 core package (minimal).
- The ability to ssh into the container from something.

#### Da bild:

We’ll start by assuming you are running a headless server (no display monitor) with container software already installed (Proxmox, Docker, etc.).

We’ll create the container and allocate a minimal amount of resources to that instance:

Give the container a name and a password:

![image](https://user-images.githubusercontent.com/119521071/216610334-3a22f8e0-9564-480b-8f87-42eefb8e05b8.png)


Select an image template (I’m using Debian 11):

![image](https://user-images.githubusercontent.com/119521071/216610413-af139b3e-4df1-4f4e-9143-fa728d818362.png)


Give the container at least 250 gigabytes of disk space:

![image](https://user-images.githubusercontent.com/119521071/216610470-fd30cfaa-c24f-4ad0-9803-03623a59d34c.png)

Give the container a minimum of 2 CPU cores:

![image](https://user-images.githubusercontent.com/119521071/216610560-5e11a438-ca83-4219-8b74-ed903cfa9ca7.png)

Give the container a minimum of 2 gigabytes of RAM and a 2 gigabyte SWAP file:

![image](https://user-images.githubusercontent.com/119521071/216610626-c4c665f3-a067-43d8-af02-9f3e3ed672ae.png)

Set network according to your configuration (DHCP for mine with ip reservation):

![image](https://user-images.githubusercontent.com/119521071/216610694-ca55d015-0c18-4fbf-a76e-58fe4616b875.png)

Create the container and start it.

![image](https://user-images.githubusercontent.com/119521071/216610775-4859aea8-0607-4112-9299-fc9df7d57ebd.png)

Start the Console of the local container and configure ssh with:

```
nano /etc/ssh/ssh_config
```

![image](https://user-images.githubusercontent.com/119521071/216611946-7a891713-7283-4b6d-a48c-fb6eb603ff1d.png)

Locate the line for X11 forwarding and uncomment and change to “yes”:

![image](https://user-images.githubusercontent.com/119521071/216612169-37cf7853-3936-4833-ac1b-7f2187c6ac55.png)

Use apt to update the distribution:

```
apt update
```

```
apt update --allow-releaseinfo-change
```

Optional Kali Package Configuration:

```
echo 'deb http://kali.download/kali kali-rolling main non-free contrib'  > /etc/apt/sources.list
wget https://archive.kali.org/archive-key.asc -O /etc/apt/trusted.gpg.d/kali-archive-keyring.asc

```
```
apt update
apt upgrade
```

Install minimal X11 core:

```
apt install xserver-xorg-core
```

Add a user other than root (by default ssh will not permit root remote access):

```
adduser (your username)
```

Add user to group sudo:

```
usermod -aG sudo (your username)
```

Install sudo (probably a good idea):

```
apt install sudo
```

Switch to new user:

```
su (your username)
```

Use wget to grab the current Dogecoin Core 1.14.7 release binary file:

```
sudo wget https://github.com/dogecoin/dogecoin/releases/download/v1.14.7/dogecoin-1.14.7-x86_64-linux-gnu.tar.gz
```

Extract the file with tar:

```
sudo tar xzf dogecoin-1.14.7-x86_64-linux-gnu.tar.gz
```

Install the Dogecoin Core binary:

```
su -c 'install -m 0755 -o root -g root -t /usr/local/bin dogecoin-1.14.7/bin/*'
```

For security, disable root account:

```
sudo nano /etc/passwd
```

Change the line below:

```
root:x:0:0:root:/root:/bin/bash
to
root:x:0:0:root:/root:/sbin/nologin
```

Secure root login for ssh:

```
sudo nano /etc/ssh/sshd_config
```

Scroll down to "PermitRootLogin" - uncomment- and change value to "no"

```
PermitRootLogin no
```

Restart ssh server:

```
sudo systemctl restart sshd 
```

Now that we have a more hardened system we can proceed.

Find the container IP address and make note of it:

```
ip a
```

Close the local console and go to your client device you’ll be logging in from and type the following:

```
sudo ssh -X -C (your non-root username)@ host ip
```

NOTE: the -X is for initializing the remote application GUI, the -C is for compression to speed things up.

Start Dogecoin Core to find which packages you are missing:

```
/usr/local/bin/dogecoin-qt
```

Sample Output:

“/usr/local/bin/dogecoin-qt: error while loading shared libraries: libxkbcommon-x11.so.0: cannot open shared object file: No such file or directory”

Search the repository with “apt-cache search” to find missing packages required:

```
apt-cache search libxkbcommon-x11
```

Sample Output:

“libxkbcommon-x11-0 - library to create keymaps with the XKB X11 protocol

libxkbcommon-x11-dev - library to create keymaps with the XKB X11 protocol - development files”

Use apt to install missing packages:

```
sudo apt install libfontconfig-dev libfontconfig-doc libfontconfig1 libfontconfig1-dev libxkbcommon-x11-0 libxkbcommon-x11-dev 
```

Start the Dogecoin Core Wallet again and repeat the the process until all missing packages are installed;

```
/usr/local/bin/dogecoin-qt
```

If all packages are installed you should see something like this:

![image](https://user-images.githubusercontent.com/119521071/216612354-d2a67a4f-4f33-4794-9a67-70d58f0dd594.png)


NOTE: It may take a few seconds for the the Dogecoin Core window to appear.

Once Dogecoin Core application has started, change the working directory from root to someplace you can access it with your newly created user privileges (this will be important later when restoring a wallet):

![image](https://user-images.githubusercontent.com/119521071/216612446-be1ef330-582f-4b36-81b0-873ec455c749.png)

Mine is stored in “/home/username/.dogecoin.”

![image](https://user-images.githubusercontent.com/119521071/216612541-b2147619-cd8b-474e-a273-625f33d212fd.png)


Once done, click “OK” to start downloading the initial blockchain:

![image](https://user-images.githubusercontent.com/119521071/216612717-a1136e23-f629-4cf7-8aba-ed50a031011c.png)


The blockchain will takes some time to download; on average it takes mine about 7-8 hours:

![image](https://user-images.githubusercontent.com/119521071/216612782-64d75551-f090-46d6-a569-0e444e3a7744.png)


Congratulations! You are now running Dogecoin Core in a Nutshell- errr…. a container if you prefer.


If you have a previous Wallet that you would like to restore, proceed with the following:

From your client device log in to your container with “scp” while bringing your wallet.dat file with you:

```
scp /path/to/wallet/file.dat username@host_ip:/path/to/.dogecoin
```

Restart Dogecoin Core and you should see your existing balance.


## Why a Container?

Personally, for a few reasons:

Containers run with very minimal overhead and resources as you can see:

![image](https://user-images.githubusercontent.com/119521071/216612878-8a7896ba-c0ae-40f1-9e71-1ea7e4ab1d9d.png)


Running on only 2 CPU cores and less than 2 gigabytes of RAM (while downloading initial Blockchain) but more like 1.5G of RAM once initial blockchain download has completed.

Secondly, containers run in isolation from the rest of the operating system making them a fairly secure way to keep both your Node and Wallet in operation 24/7 with a little extra layer of security.

Finally, containers are very simple to backup and restore so in the event of a hardware failure, you could spin up the container without having to download the entire blockchain (which makes them cool).

Much appreciation for taking the time to read this; if you have any thoughts, comments, suggestions, please don’t hesitate to contact me @DogestMaximus on Twitter or leave a comment below.

…and as always; 

# _Do Only Good Everyday!!!_

