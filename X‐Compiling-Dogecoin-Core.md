# Dogecoin Core 1.14.7-dev
 - [Build specs](#specs) 
 - [Global Dependencies](#dependencies) 
 - [Architecture](#architecture)  
#
## Specs: 
- Ubuntu Focal Live Server VM (Second test with Ubuntu Legacy Server VM)
   - 4 cores/4G RAM minimum

```
lsb_release -a
```
Distributor ID: Ubuntu
Description:    Ubuntu 20.04.5 LTS (Ubuntu 20.04.6 LTS)
Release:        20.04
Codename:       focal
```
uname -mrs
```
Linux 5.4.0-167-generic x86_64 (Linux 5.4.0-42-generic x86_64)
```
ldd --version
```
ldd (Ubuntu GLIBC 2.31-0ubuntu9.9) 2.31
Copyright (C) 2020 Free Software Foundation, Inc.
This is free software; see the source for copying conditions.  There is NO
warranty; not even for MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
Written by Roland McGrath and Ulrich Drepper.

#

## Dependencies:
### The following packages are necessary for everything: 

```
sudo apt-get install autoconf \
automake \
make \
binutils \
ca-certificates \
curl \
faketime \
git-core \
libtool \
pkg-config \
python \
bison \
g++-multilib \
bc \
python3-zmq
python3-pip -y
```

```
git clone -b 1.14.7-dev https://github.com/dogecoin/dogecoin.git
```
```
cd dogecoin
```

### Install regression testing dependencies from script:
```
./qa/pull-tester/install-deps.sh
```
```
./qa/pull-tester/install-deps.sh -extended
```

#

## Architecture:

### i686:
 - [-i686-linux](#i686-pc-linux-gnu)
 - [-i686-win](#i686-w64-mingw32)

### armf:
 - [-armhf-linux](#arm-linux-gnueabihf)

### aarch64:
 - [-aarch64-linux-experimental](#aarch64-linux-experimental)
 - [-aarch64-linux-sha512-experimental](#aarch64-linux-sha512-experimental)
 - [-aarch64-linux](#aarch64-linux)

### x86_64:
 - [x86_64-macos](#x86_64-macos)
 - [x86_64-win](#x86_64-win)
 - [x86_64-win-experimental](#x86_64-win-experimental)
 - [x86_64-linux-experimental](x86_64-linux-experimental)
#

# 
#### i686-pc-linux-gnu:
##### *With Qt-Gui and wallet/ static libraries
#

Clean build cache:
```
make distclean
```

Remove previous dependencies:
```
sudo rm -rf depends/built depends/work depends/sources
```

```
make -j$(nproc) -C depends HOST=i686-pc-linux-gnu LIBTOOL_APP_LDFLAGS="$LIBTOOL_APP_LDFLAGS \
-all-static -no-undefined"
```
```
./autogen.sh
```
```
./configure --prefix=`pwd`/depends/i686-pc-linux-gnu --with-gui=qt5 --enable-reduce-exports \
--enable-glibc-back-compat LDFLAGS=-static-libstdc++ --disable-shared --enable-static --enable-zmq
```
```
make -j$(nproc) check
```
![image](https://github.com/veryengineer/collab/assets/119521071/718e1385-23ab-4934-a017-119c49f24ba6)
![image](https://github.com/veryengineer/collab/assets/119521071/a3e72f61-1e9c-4d71-bacc-b9dae7f39ab1)



#### Now run the regression test with:
```
qa/pull-tester/rpc-tests.py
```
![image](https://github.com/veryengineer/collab/assets/119521071/ed2bee60-af09-4379-b13a-36fdcc15790e)

```
qa/pull-tester/rpc-tests.py -extended
```
![image](https://github.com/veryengineer/collab/assets/119521071/085307ce-be77-4a5c-a5c4-d82da8b4377d)

```
qa/pull-tester/rpc-tests.py --coverage
```
![image](https://github.com/veryengineer/collab/assets/119521071/1100bacf-9f22-4b34-abc7-c800d03c1a3b)

#
#### arm-linux-gnueabihf:
##### *With wallet- NO Qt-Gui/ static libraries
#

Clean build cache:
```
make distclean
```

Remove previous dependencies:
```
sudo rm -rf depends/built depends/work depends/sources
```

```
sudo apt install g++-arm-linux-gnueabihf qemu-user-static qemu-user
```
```
make -j$(nproc) -C depends HOST=arm-linux-gnueabihf LIBTOOL_APP_LDFLAGS="$LIBTOOL_APP_LDFLAGS -all-static -no-undefined" 
```
```
./autogen.sh
```
```
./configure --prefix=`pwd`/depends/arm-linux-gnueabihf --enable-reduce-exports --enable-glibc-back-compat LDFLAGS=-static-libstdc++ --disable-shared --enable-static
```
```
make -j$(nproc)
```

### Test with following script:
(Thank you EdTubbs)

```
qemu-arm -E LD_LIBRARY_PATH=/usr/arm-linux-gnueabihf/lib/ /usr/arm-linux-gnueabihf/lib/ld-linux-armhf.so.3 src/test/test_dogecoin
```
![image](https://github.com/veryengineer/collab/assets/119521071/4e637f7e-3d33-4e8e-8580-e15972161c0a)


#
#### aarch64-linux-experimental:
##### *With wallet- NO Qt-Gui/ static libraries
#

Clean build cache:
```
make distclean
```

Remove previous dependencies:
```
sudo rm -rf depends/built depends/work depends/sources
```

```
sudo apt install g++-aarch64-linux-gnu qemu-user-static qemu-user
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


#
#### aarch64-linux-experimental-with-gui:
##### With wallet and Qt-Gui/ static libraries
#

(Thanks to Xanimo for porting Qt!)

Clean build cache:
```
make distclean
```

Remove previous dependencies:
```
sudo rm -rf depends/built depends/work depends/sources
```

```
sudo apt install g++-aarch64-linux-gnu qemu-user-static qemu-user
```
```
git remote add xanimo https://github.com/xanimo/dogecoin
```
```
git fetch xanimo
```
```
git checkout -b 1.14.7-dev-qt xanimo/1.14.7-dev-qt
```
```
git remote -v
```
```
make -j$(nproc) -C depends HOST=aarch64-linux-gnu LIBTOOL_APP_LDFLAGS="$LIBTOOL_APP_LDFLAGS -all-static -no-undefined"
```
```
./autogen.sh
```
```
./configure --prefix=`pwd`/depends/aarch64-linux-gnu --with-gui=qt5 --enable-reduce-exports --enable-glibc-back-compat LDFLAGS=-static-libstdc++ --with-armv8-crypto --enable-experimental --disable-shared --enable-static
```
```
make -j$(nproc)
```
```
qemu-aarch64 -E LD_LIBRARY_PATH=/usr/aarch64-linux-gnu/lib/ /usr/aarch64-linux-gnu/lib/ld-linux-aarch64.so.1 src/test/test_dogecoin
```

![image](https://github.com/veryengineer/collab/assets/119521071/b794c298-a688-4c8b-8338-2cf734e172ba)
![image](https://github.com/veryengineer/collab/assets/119521071/12ac50d4-d109-4326-8d6e-e49f32dbdf43)
## *This is still experimental but this is Armv8 tested on Rockchip 
(Thanks to EdTubbs for working on and help with CPU cryptography intrinsics!)


#
#### aarch64-linux-sha512-experimental:
##### *With wallet- NO-Qt Gui/ static libraries
#

Clean build cache:
```
make distclean
```

Remove previous dependencies:
```
sudo rm -rf depends/built depends/work depends/sources
```

```
sudo apt install g++-aarch64-linux-gnu qemu-user-static qemu-user
```
```
make -j$(nproc) -C depends HOST=aarch64-linux-gnu LIBTOOL_APP_LDFLAGS="$LIBTOOL_APP_LDFLAGS -all-static -no-undefined" 
```

```
./autogen.sh
```
```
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

#
#### aarch64-linux:
##### *With wallet- NO-Qt Gui/ static libraries
#

Clean build cache:
```
make distclean
```

Remove previous dependencies:
```
sudo rm -rf depends/built depends/work depends/sources
```

```
sudo apt install g++-aarch64-linux-gnu qemu-user-static qemu-user
```

```
./configure --prefix=`pwd`/depends/aarch64-linux-gnu --enable-reduce-exports --enable-glibc-back-compat LDFLAGS=-static-libstdc++ --disable-shared --enable-static --enable-experimental  --enable-zmq
```
```
make -j$(nproc)
```
#

#### Test with following script:
```
qemu-aarch64 -E LD_LIBRARY_PATH=/usr/aarch64-linux-gnu/lib/ /usr/aarch64-linux-gnu/lib/ld-linux-aarch64.so.1 src/test/test_dogecoin
```

![image](https://github.com/veryengineer/collab/assets/119521071/631fe95e-ba0e-4fce-8b0a-fefc6983f326)
#

#
#### aarch64-linux:
##### *With wallet and Qt-Gui/ static libraries
#
(Thanks to Xanimo for porting Qt)


Clean build cache:
```
make distclean
```

Remove previous dependencies:
```
sudo rm -rf depends/built depends/work depends/sources
```

```
sudo apt install g++-aarch64-linux-gnu qemu-user-static qemu-user
```
```
git remote add xanimo https://github.com/xanimo/dogecoin
```
```
git fetch xanimo
```
```
git checkout -b 1.14.7-dev-qt xanimo/1.14.7-dev-qt
```
```
git remote -v
```
```
make -j$(nproc) -C depends HOST=aarch64-linux-gnu LIBTOOL_APP_LDFLAGS="$LIBTOOL_APP_LDFLAGS -all-static -no-undefined"
```
```
./autogen.sh
```
```
./configure --prefix=`pwd`/depends/aarch64-linux-gnu --with-gui=qt5 --enable-reduce-exports --enable-glibc-back-compat LDFLAGS=-static-libstdc++ --enable-experimental --disable-shared --enable-static
```
```
make -j$(nproc)
```
```
qemu-aarch64 -E LD_LIBRARY_PATH=/usr/aarch64-linux-gnu/lib/ /usr/aarch64-linux-gnu/lib/ld-linux-aarch64.so.1 src/test/test_dogecoin
```


![image](https://github.com/veryengineer/collab/assets/119521071/0241cbc0-916f-431b-aa4c-ae59a640df4b)
![image](https://github.com/veryengineer/collab/assets/119521071/08c2cf94-f3c1-4189-8cf4-151d16bea61b)

## *This is still experimental but this is Armv8 tested on Raspberry Pi 3/4
#


#
#### i686-w64-mingw32:
##### *With wallet and Qt-Gui/ static libraries
#

##### Install additional dependencies for this specific architecture:

```
## sudo wget -O /etc/apt/keyrings/winehq-archive.key https://dl.winehq.org/wine-builds/winehq.key  ## : No such file or directory- needs review

```
```
## sudo wget -NP /etc/apt/sources.list.d/ https://dl.winehq.org/wine-builds/ubuntu/dists/$OS_FLAVOR/winehq-$OS_FLAVOR.sources ## needs review
```
```
sudo apt install python3 nsis g++-mingw-w64-i686 wine-stable bc wine-binfmt binfmt-support winehq-stable
```

#### Setup architecture and compiler:

```
sudo dpkg --add-architecture i386
```
```
OS_FLAVOR=$(cat /etc/*ease | grep UBUNTU_CODENAME | cut -d "=" -f 2)
```
```
if [ ! -d "/etc/apt/keyrings" ]; then sudo mkdir -pm755 /etc/apt/keyrings; fi
```

```
sudo rm -f /etc/apt/sources.list.d/microsoft-prod.list
```
```
sudo apt-get update
sudo apt-get install -y --allow-downgrades libgd3/$OS_FLAVOR libpcre2-8-0/$OS_FLAVOR libpcre2-16-0/$OS_FLAVOR libpcre2-32-0/$OS_FLAVOR libpcre2-posix2/$OS_FLAVOR
```
```
sudo apt-get purge -yq libmono* moby* mono* php* libgdiplus libpcre2-posix3 libzip4

```
```
sudo update-alternatives --set i686-w64-mingw32-gcc /usr/bin/i686-w64-mingw32-gcc-posix
sudo update-alternatives --set i686-w64-mingw32-g++  /usr/bin/i686-w64-mingw32-g++-posix
sudo update-binfmts --import /usr/share/binfmts/wine
```
```
make distclean
```
```
sudo rm -rf depends/built depends/work depends/sources
```
```
make -j$(nproc) -C depends HOST=i686-w64-mingw32
```
```
./autogen.sh
```
```
./configure --prefix=`pwd`/depends/i686-w64-mingw32 --with-gui=qt5
```
```
make -j$(nproc) check
```
![image](https://github.com/veryengineer/collab/assets/119521071/d618a7f1-885c-4f59-8721-e888da25d9be)
![image](https://github.com/veryengineer/collab/assets/119521071/5ae49107-caee-4d12-9b30-be2f5e24389c)
![image](https://github.com/veryengineer/collab/assets/119521071/9c9e0ad0-0d8b-4179-80a1-78c590fd441b)



#
### x86_64-win:
##### *With wallet and Qt-Gui/ static libraries
#

```
sudo apt install python3 nsis g++-mingw-w64-x86-64 wine64 bc wine-binfmt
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
sudo rm -rf depends/built depends/work depends/sources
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

![image](https://github.com/veryengineer/collab/assets/119521071/d4201f66-2826-473e-a4f3-ba0a044aa1e4)
![image](https://github.com/veryengineer/collab/assets/119521071/06cfb38b-3852-47af-8d88-a316155f7fb5)
![image](https://github.com/veryengineer/collab/assets/119521071/5bd1ae80-e65f-4200-ad9d-9d65b1d76f70)


#
#### x86_64-win-experimental
##### *With wallet and Qt-Gui/ static libraries
#

```
sudo apt install python3 nsis g++-mingw-w64-x86-64 wine64 bc wine-binfmt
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
sudo rm -rf depends/built depends/work depends/sources
```


Build dependencies:

```
make -j`nproc` -C depends HOST=x86_64-w64-mingw32 MINGW=1 AVX2=1 
```

Configure Build options:


```
./autogen.sh
```

```
./configure --prefix=`pwd`/depends/x86_64-w64-mingw32 --enable-experimental --enable-scrypt-sse2 --with-gui=qt5 --with-intel-avx2 
```

Build and check:


```
make -j`nproc` check
```

![image](https://github.com/veryengineer/collab/assets/119521071/e362a617-7708-4ebe-a465-cdb4c4e616bf)
![image](https://github.com/veryengineer/collab/assets/119521071/68dcb3c4-02d8-4a9d-b08b-4438d348c25c)
![image](https://github.com/veryengineer/collab/assets/119521071/4366eaa3-e0f7-41b1-8ae2-a2ebcea5aee0)


#
#### x86_64-apple-darwin11:
#####  

``````
make distclean
sudo rm -rf depends/built depends/work depends/sources
sudo apt update
sudo apt install build-essential libtool autotools-dev automake pkg-config bsdmainutils curl ca-certificates ccache cmake imagemagick libcap-dev librsvg2-bin libz-dev libtiff-tools libtinfo5 python-is-python3 python3-setuptools wget xorriso libtinfo5 libbz2-dev python3 rsync git procps bison

wget https://gist.githubusercontent.com/xanimo/7b3ae8f43e3b8b3834e7e281dc263de2/raw/22c72d80ce1d8e5710a9a2d1edaa8efe2c6f621d/macos-sdk.sh
sudo chmod +x macos-sdk.sh
./macos-sdk.sh
make -C depends HOST=x86_64-apple-darwin11
./autogen.sh
./configure --prefix=`pwd`/depends/x86_64-apple-darwin11 --with-gui=qt5 --disable-tests
make -j$(nproc)
``````



