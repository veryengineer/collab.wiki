## Machine: Ubuntu Focal x64 VM
```
lsb_release -a
```
Distributor ID: Ubuntu
Description:    Ubuntu 20.04.5 LTS
Release:        20.04
Codename:       focal
```
uname -mrs
```
Linux 5.4.0-167-generic x86_64
```
ldd --version
```
ldd (Ubuntu GLIBC 2.31-0ubuntu9.9) 2.31
Copyright (C) 2020 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
Written by Roland McGrath and Ulrich Drepper.

#

## These packages are necessary for everything: 

```
sudo apt-get install autoconf automake make binutils ca-certificates curl faketime git-core libtool pkg-config python bison
sudo apt install g++-multilib bc python3-zmq
```
#

### Clone Dogecoin Core

#### From the terminal in the /home directory:

```
git clone https://github.com/dogecoin/dogecoin.git
```

#### Change working directory to dogecoin:

```
cd dogecoin
```


#### Install build tools and dependencies:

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
sudo apt upgrade
```
#
# Hosts (Build without sudo and as non-root):


### Name: x86_64-linux-nowallet
### Host: x86_64-unknown-linux-gnu


#
#### 
#

#### Clean build cache:

```
make distclean
```

Run autogen: (*Dependencies are installed from packages above when compiling native;)

```
./autogen.sh
```

Run configure with options:

```
./configure --with-gui=qt5 --enable-glibc-back-compat --disable-wallet LDFLAGS=-static-libstdc++
```

Make and Check:

```
make -j$(nproc) check
```
![image](https://github.com/veryengineer/collab/assets/119521071/96f31edf-f87d-420c-a169-2914bb6f5f10)
![image](https://github.com/veryengineer/collab/assets/119521071/4a721bfa-bc91-40c5-842a-9c035216d06f)

**No rpc tests to run. Wallet, utils, and bitcoind must all be enabled




### Name: x86_64-linux-dbg
### Host: x86_64-unknown-linux-gnu

```
make distclean
```


```
./autogen.sh
```

Run configure with options:

```
./configure --with-gui=qt5 --enable-zmq --enable-glibc-back-compat CPPFLAGS=-DDEBUG_LOCKORDER
```

Make and Check:

```
make -j$(nproc) check
```
![image](https://github.com/veryengineer/collab/assets/119521071/e1a48610-9977-43c3-86a9-e53ed46a105b)
![image](https://github.com/veryengineer/collab/assets/119521071/270397e9-687b-4f0d-9918-9b0b61a61656)


Install packages for regression testing:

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
![image](https://github.com/veryengineer/collab/assets/119521071/ea9e0cc5-6ab8-41dd-9844-1625f9fea7c4)

```
qa/pull-tester/rpc-tests.py -extended
```
![image](https://github.com/veryengineer/collab/assets/119521071/f428fa17-05e9-462d-847e-c55e5da404fd)

```
qa/pull-tester/rpc-tests.py --coverage
```
![image](https://github.com/veryengineer/collab/assets/119521071/8d7f66be-cc95-4768-ac6d-9a3f4fcf8bfa)
#

### Name: x86_64-linux-experimental
### Host: x86_64-linux-gnu
```
make distclean
```

Remove previous sources: 
```
sudo rm -rf depends/built depends/work depends/sources
```
```
make -j$(nproc) -C depends # (without AVX2 for now)
```
```
./autogen.sh
```

Run configure with options:
```
./configure --prefix=`pwd`/depends/x86_64-linux-gnu --enable-experimental --enable-scrypt-sse2 --enable-reduce-exports LDFLAGS="-static-libstdc++" # (without AVX2 for now)
```
Make and Check:

```
make -j$(nproc) check (currently this requires compiling NASM and IPSec from source for AVX2)
```
![image](https://github.com/veryengineer/collab/assets/119521071/c83e687a-f174-45ad-9e5b-7ba96d40f4e7)
![image](https://github.com/veryengineer/collab/assets/119521071/49bfcff4-a12b-4ecc-9d91-5de489a1c5d2)
![image](https://github.com/veryengineer/collab/assets/119521071/6ca50465-fb8f-4458-b984-1d312ead86d1)

Now run the regression test with:

```
qa/pull-tester/rpc-tests.py
```
![image](https://github.com/veryengineer/collab/assets/119521071/d5b6a99e-2646-467f-b154-144db831ebe0)

```
qa/pull-tester/rpc-tests.py --coverage
```



#

# _Very nice work and Much well done!_

# _Let's build Doge together...  and have Such fun!_













