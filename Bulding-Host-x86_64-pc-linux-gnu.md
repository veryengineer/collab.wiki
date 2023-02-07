# Bulding Host x86_64-pc-linux-gnu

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







