# Building Host X86_64-w64mingw32-gcc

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





