
          - i686-win
          - x86_64-linux-dbg
          - x86_64-linux-nowallet
          - x86_64-macos
          - x86_64-win
          - x86_64-win-experimental
          - x86_64-linux-experimental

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

## These packages are necessary for everything: 

```
sudo apt-get install autoconf automake make binutils ca-certificates curl faketime git-core libtool pkg-config python bison
sudo apt install g++-multilib bc python3-zmq
```


### Host: i686-pc-linux-gnu
#### With Qt Gui and wallet/ static 

```
git clone -b 1.14.7-dev https://github.com/dogecoin/dogecoin.git
cd dogecoin
make -j$(nproc) -C depends HOST=i686-pc-linux-gnu LIBTOOL_APP_LDFLAGS="$LIBTOOL_APP_LDFLAGS -all-static -no-undefined"
./autogen.sh
./configure --prefix=`pwd`/depends/i686-pc-linux-gnu --with-gui=qt5 --enable-reduce-exports --enable-glibc-back-compat LDFLAGS=-static-libstdc++ --disable-shared --enable-static --enable-zmq
make -j$(nproc) check
```
![image](https://github.com/veryengineer/collab/assets/119521071/718e1385-23ab-4934-a017-119c49f24ba6)
![image](https://github.com/veryengineer/collab/assets/119521071/a3e72f61-1e9c-4d71-bacc-b9dae7f39ab1)

## Regression test: 

```
sudo apt-get install -y python3-pip
```

### Install regression testing dependencies from script:
```
./qa/pull-tester/install-deps.sh
```
```
./qa/pull-tester/install-deps.sh -extended
```

#### Now run the regression test with:
```
qa/pull-tester/rpc-tests.py
```
```
qa/pull-tester/rpc-tests.py -extended
```



### Host: arm-linux-gnueabihf
#### With wallet- NO Qt Gui/ static 

```
make distclean
sudo rm -rf depends/built depends/work depends/sources
```
```
sudo apt install g++-arm-linux-gnueabihf qemu-user-static qemu-user
```
```
make -j$(nproc) -C depends HOST=arm-linux-gnueabihf LIBTOOL_APP_LDFLAGS="$LIBTOOL_APP_LDFLAGS -all-static -no-undefined" 
./autogen.sh
./configure --prefix=`pwd`/depends/arm-linux-gnueabihf --enable-reduce-exports --enable-glibc-back-compat LDFLAGS=-static-libstdc++ --disable-shared --enable-static
make -j$(nproc)
```

### Test with following script:
```
qemu-arm -E LD_LIBRARY_PATH=/usr/arm-linux-gnueabihf/lib/ /usr/arm-linux-gnueabihf/lib/ld-linux-armhf.so.3 src/test/test_dogecoin
```
![image](https://github.com/veryengineer/collab/assets/119521071/4e637f7e-3d33-4e8e-8580-e15972161c0a)


## Name: aarch64-linux-experimental
### Host: aarch64-linux-gnu
#### With wallet- NO Qt Gui/ static 

```
make distclean
sudo rm -rf depends/built depends/work depends/sources
```
```
make -j$(nproc) -C depends HOST=aarch64-linux-gnu LIBTOOL_APP_LDFLAGS="$LIBTOOL_APP_LDFLAGS -all-static -no-undefined" 
```
```
./autogen.sh
```
```
./configure --prefix=`pwd`/depends/aarch64-linux-gnu --enable-reduce-exports --enable-glibc-back-compat LDFLAGS=-static-libstdc++ --disable-shared --enable-static --enable-experimental --with-armv8-crypto --enable-zmq
```
```
make -j$(nproc)
```

### Test with following script:
```
qemu-aarch64 -E LD_LIBRARY_PATH=/usr/aarch64-linux-gnu/lib/ /usr/aarch64-linux-gnu/lib/ld-linux-aarch64.so.1 src/test/test_dogecoin
```
![image](https://github.com/veryengineer/collab/assets/119521071/78c0a117-95d5-409c-ae4e-ff9f97bf001a)


## Name: aarch64-linux-sha512-experimental
### Host: aarch64-linux-gnu
#### With wallet- NO Qt Gui/ static 

(Dependencies are static from previous build)

```
./autogen.sh
./configure --prefix=`pwd`/depends/aarch64-linux-gnu --enable-reduce-exports --enable-glibc-back-compat LDFLAGS=-static-libstdc++ --disable-shared --enable-static --enable-experimental --with-armv82-crypto --enable-zmq
```
```
make -j$(nproc)
```

### Test with following script:
```
qemu-aarch64 -E LD_LIBRARY_PATH=/usr/aarch64-linux-gnu/lib/ /usr/aarch64-linux-gnu/lib/ld-linux-aarch64.so.1 src/test/test_dogecoin
```

![image](https://github.com/veryengineer/collab/assets/119521071/890c56ae-c987-4cd1-bea3-9a7edec35f3c)

## Name: aarch64-linux
### Host: aarch64-linux-gnu
#### With wallet- NO Qt Gui/ static 



```
./configure --prefix=`pwd`/depends/aarch64-linux-gnu --enable-reduce-exports --enable-glibc-back-compat LDFLAGS=-static-libstdc++ --disable-shared --enable-static --enable-experimental  --enable-zmq
```
```
make -j$(nproc)
```


### Test with following script:
```
qemu-aarch64 -E LD_LIBRARY_PATH=/usr/aarch64-linux-gnu/lib/ /usr/aarch64-linux-gnu/lib/ld-linux-aarch64.so.1 src/test/test_dogecoin
```
![image](https://github.com/veryengineer/collab/assets/119521071/631fe95e-ba0e-4fce-8b0a-fefc6983f326)

############################
I gotta keep running the gauntlet here but I'll come back to aarch64 with Qt
############################


## Name: aarch64-linux
### Host: aarch64-linux-gnu
#### With wallet- NO Qt Gui/ static 





## Bulding Host x86_64-pc-linux-gnu (Linux)

### _This assumes you have already forked and locally built Dogcoin Core_

#
#### Install additional dependencies for this specific architecture:

```
sudo apt install autoconf automake binutils-gold ca-certificates curl faketime git-core libtool pkg-config python bison
```

Clean your previous build cache:

```
make distclean
```

Checkout development branch 1.14.7-dev

```
git checkout -b 1.14.7-dev-depends upstream/1.14.7-dev
```

Build dependencies w/o qt first (do another later without "NO_QT=1"):

```
make -j`nproc` -C depends HOST=x86_64-pc-linux-gnu NO_QT=1
```

Configure to use depends:


```
./autogen.sh
```

```
./configure --prefix=`pwd`/depends/x86_64-pc-linux-gnu
```

Build and check:


```
make -j`nproc` check
```


If all went well you should have:

![image](https://user-images.githubusercontent.com/119521071/217271991-b802290f-391b-4091-bc96-23c15e8b5103.png)


![image](https://user-images.githubusercontent.com/119521071/217271773-4c38e0c9-361a-4d41-ba3e-bc0df5fbfcaf.png)


![image](https://user-images.githubusercontent.com/119521071/217270601-c2863fdb-eea8-4288-ae65-e43e02899f11.png)


### Very Nice!

#
# Build with QT


Dependencies required for QT build:

```
sudo apt install build-essential libtool autotools-dev automake pkg-config libssl-dev libevent-dev bsdmainutils libboost-system-dev libboost-filesystem-dev libboost-chrono-dev libboost-program-options-dev libboost-test-dev libboost-thread-dev autoconf binutils-gold ca-certificates curl faketime git-core libtool pkg-config python bison
```

```
sudo apt install libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools libprotobuf-dev protobuf-compiler libqrencode-dev libxcb-xkb-dev
```

Clean previous build cache:

```
make distclean
```

Build depends without "NO_QT=1"

```
make -j`nproc` -C depends HOST=x86_64-pc-linux-gnu
```

```
./autogen.sh
```

```
./configure --prefix=`pwd`/depends/x86_64-pc-linux-gnu
```

```
make -j`nproc` check
```

If all went well you should have something like the following:

![image](https://user-images.githubusercontent.com/119521071/217341055-893a1da8-e735-4b3f-8d04-8065828ef648.png)

![image](https://user-images.githubusercontent.com/119521071/217341141-e1a4145e-d38d-4c6b-a5a7-75ac9ff24758.png)

![image](https://user-images.githubusercontent.com/119521071/217341180-65b65d01-c725-41f4-b640-0bab1169f20c.png)


## Very Nice!









# Building Host X86_64-w64mingw32-gcc (Windows)

### _This assumes you have already forked and locally built Dogcoin Core_

#

Checkout development branch 1.14.7-dev if you haven't already:

```
git checkout -b 1.14.7-dev-depends upstream/1.14.7-dev
```

Change directory to /dogecoin

```
cd dogecoin
```

Add i-386 architecture:

```
sudo dpkg --add-architecture i386
```

Update system:

```
sudo apt update
```

```
sudo apt dist-upgrade
```


#### Install additional dependencies for this specific architecture:

```
sudo apt install build-essential libtool autotools-dev automake pkg-config bsdmainutils curl ca-certificates ccache python3 rsync git procps bison nsis g++-mingw-w64-x86-64 wine64 bc wine-binfmt g++ mingw-w64 nsis zip
```

Force remove mono-runtime for Windows Builds:


```
sudo dpkg -s mono-runtime && sudo apt-get remove mono-runtime || echo "Very nothing to uninstall."
```

Set symbolic links and defaults for gcc and g++ compilers:

```
sudo update-alternatives --set x86_64-w64-mingw32-gcc  /usr/bin/x86_64-w64-mingw32-gcc-posix
```

```
sudo update-alternatives --set x86_64-w64-mingw32-g++  /usr/bin/x86_64-w64-mingw32-g++-posix
```

Update registered binary formats and definitions for Wine:

```
sudo update-binfmts --import /usr/share/binfmts/wine
```

Clean your previous build cache:

```
make distclean
```


Build dependencies:

```
make -j`nproc` -C depends HOST=x86_64-w64-mingw32
```

Configure Build options:


```
./autogen.sh
```

```
./configure --prefix=`pwd`/depends/x86_64-w64-mingw32 --enable-gui=qt5
```

Build and check:


```
make -j`nproc` check
```


If all went well you should have:

![image](https://user-images.githubusercontent.com/119521071/217433563-7f87684c-37e1-4ad3-b0a0-34be28bf63a6.png)

![image](https://user-images.githubusercontent.com/119521071/217433598-fff5b43b-9948-43aa-b581-1b13a277cac1.png)

![image](https://user-images.githubusercontent.com/119521071/217433641-8455d8af-13d0-4ea8-9003-d3d3fa90c332.png)



### Very Nice!





