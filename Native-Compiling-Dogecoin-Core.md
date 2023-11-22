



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


### Install build tools and dependencies:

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

### Name: x86_64-linux-nowallet
### Host: x86_64-unknown-linux-gnu



### Build (without sudo):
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



### Name: x86_64-linux
### Host: x86_64-unknown-linux-gnu


![image](https://github.com/veryengineer/collab/assets/119521071/54b681f6-a47f-44b2-b133-638074d1426b)
![image](https://github.com/veryengineer/collab/assets/119521071/9cd707ae-d0e0-43cc-b693-4cbee7efbe50)

**No rpc tests to run. Wallet, utils, and bitcoind must all be enabled




### Name: x86_64-linux-dbg
### Host: x86_64-unknown-linux-gnu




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


### Name: x86_64-linux-dbg
### Host: x86_64-unknown-linux-gnu




As long as the regression tests passed True then your local build environment for Dogecoin Core is Ready to go.

![image](https://user-images.githubusercontent.com/119521071/217140186-e5da361a-3d86-4f8a-96b3-d390939b28e5.png)

#

# _Very nice work and Much well done!_

# _Let's build Doge together...  and have Such fun!_













