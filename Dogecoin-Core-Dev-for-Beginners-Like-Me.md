# Dogecoin Core Development for beginners

_A more detailed set of instructions with different OS and options can be found [HERE](https://github.com/dogecoin/dogecoin/blob/master/doc/build-unix.md#ubuntu--debian-example) on Dogecoin GitHub_

### 1st things:

- Setup Linux Workstation (These are instructions for Debian/Ubuntu)
- Setup GitHub account
- Secure GitHub account with 2FA (Authenticator Recommended)
- Generate SSH keys and link to GitHub account
#
## New Workstation

Install sudo from root user account:

```
apt install sudo
```

Modify non-root user priveleges:

```
sudo usermod -aG sudo your-non-root-user
```

Switch to your non-root user:

```
su your-non-root-user
```

Update your system:

```
sudo apt update
```

```
sudo apt dist-upgrade
```


As non-root user install git:

```
sudo apt install git
```
#
## SSH

### Generate SSH keys (pair) and link your GitHub account:

From terminal:

```
ssh-keygen -t ed25519 -C "your_email@example.com"
```

This will display your PRIVATE key on screen (always keep these safe like any keys).

Your GitHub account needs the PUBLIC key from the pair that you just generated you can get that with:

```
cat ~/.ssh/id_ed25519.pub
```

This will display your public key from the pair onscreen, copy that and paste it into your GitHub profile settings under "SSH Keys."

#
## Clone Dogecoin Core

From the terminal in the /home directory:

```
git clone https://github.com/dogecoin/dogecoin.git
```

Set global ID's and safe directory for git:

```
git config --global user.email "you@example.com"
```

```
git config --global user.name "Your Name"
```

```
git config --global --add safe.directory /home/dogecoin
```

Change working directory to dogecoin:

```
cd dogecoin
```

Get familiar with git:

```
git remote -v
```

Sample output:

````

origin  https://github.com/dogecoin/dogecoin.git (fetch)
origin  https://github.com/dogecoin/dogecoin.git (push)

````
#

While logged into GitHub, from your account create a fork of Dogecoin Core https://github.com/dogecoin/dogecoin
#

From your terminal (in /dogecoin directory) remove the git origin:

```
git remote remove origin
```

Now add the origin from your fork:

```
git remote add origin https://github.com/your-github-account-name/dogecoin
```

Now check the origin again:

```
git remote -v
```

Sample output:

````

origin  https://github.com/DogestMaximus/dogecoin (fetch)
origin  https://github.com/DogestMaximus/dogecoin (push)

````
#

Now add your upstream branch which is Dogecoin Core:

```
git remote add upstream https://github.com/dogecoin/dogecoin
```

Check it with:

```
git remote -v
```

Sample output:

````
origin  https://github.com/DogestMaximus/dogecoin (fetch)
origin  https://github.com/DogestMaximus/dogecoin (push)
upstream        https://github.com/dogecoin/dogecoin (fetch)
upstream        https://github.com/dogecoin/dogecoin (push)
````

Checkout the development branch:

```
git checkout -b 1.14.7-dev-depends upstream/1.14.7-dev
```

#
## Time to build

Fetch the branches from GitHub:

```
git fetch origin
```

```
git fetch upstream
```

Sample output:

```````````
From https://github.com/dogecoin/dogecoin
 * [new branch]          1.10-archive -> upstream/1.10-archive
 * [new branch]          1.14-maint   -> upstream/1.14-maint
 * [new branch]          1.14.7-dev   -> upstream/1.14.7-dev
 * [new branch]          1.21-dev     -> upstream/1.21-dev
 * [new branch]          1.4-archive  -> upstream/1.4-archive
 * [new branch]          1.6-archive  -> upstream/1.6-archive
 * [new branch]          1.7-archive  -> upstream/1.7-archive
 * [new branch]          1.8-archive  -> upstream/1.8-archive
 * [new branch]          1.8-safemode -> upstream/1.8-safemode
 * [new branch]          master       -> upstream/master
 ```````````
 #

Check the contents of the dogecoin directory:

```
ls
```

Sample output:

````
autogen.sh    CONTRIBUTING.md  INSTALL.md                 README_fa_IR.md  share
build-aux     COPYING          libbitcoinconsensus.pc.in  README.md        src
configure.ac  depends          Makefile.am                README_pt_BR.md
contrib       doc              qa                         README_zh_CN.md
````

Now we can build:

Install build tools and dependencies:

```
sudo apt install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev autoconf binutils-gold ca-certificates curl faketime git-core libtool pkg-config python bison
```

Install optional tools:

Qt (required for dogecoin-qt GUI)

```
sudo apt-get install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev
```

BerkeleyDB (version 5.3)

```
sudo apt install libdb5.3++-dev libdb5.3++ libdb5.3-dev
```

ZMQ (provides ZMQ API 4.x)

```
sudo apt-get install libzmq3-dev
```

Miniupnpc

```
sudo apt-get install libminiupnpc-dev
```

Update your system:

```
sudo apt update
```

```
sudo apt dist-upgrade
```

## Build (without sudo):


Clean build cache:

```
make distclean
```


Run autogen:

```
./autogen.sh
```

Run configure with options:

```
./configure --without-gui --without-gui-tests
```

Make it:

```
make -j$(nproc)
```

Check it:

```
make check
```

If all went well you should see this:

![image](https://user-images.githubusercontent.com/119521071/217133718-753aac35-957f-4e14-a1c1-20eb9bf8864c.png)



Install python curl and compiler:

```
sudo apt-get install -y curl gcc python3-pip python3-setuptools python3-zmq
```

Install regression testing dependencies from script:

```
./qa/pull-tester/install-deps.sh
```

```
./qa/pull-tester/install-deps.sh -extended
```

Now run the regression test with:

```
qa/pull-tester/rpc-tests.py
```

```
qa/pull-tester/rpc-tests.py -extended
```

As long as the regression tests passed True then your local build environment for Dogecoin Core is Ready to go.

![image](https://user-images.githubusercontent.com/119521071/217140186-e5da361a-3d86-4f8a-96b3-d390939b28e5.png)

#

# _Very nice work and Much well done!_

# _Let's build Doge together...  and have Such fun!_
