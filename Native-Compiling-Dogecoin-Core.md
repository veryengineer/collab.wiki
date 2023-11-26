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
make -j$(nproc) -C depends   ## (without AVX2 for now)
```
```
./autogen.sh
```

Run configure with options:
```
./configure --prefix=`pwd`/depends/x86_64-linux-gnu --enable-experimental --enable-scrypt-sse2 --enable-reduce-exports LDFLAGS="-static-libstdc++"   ## (without AVX2 for now)
```
Make and Check:

```
make -j$(nproc) check  ## (currently this requires compiling NASM and IPSec from source for AVX2)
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
![image](https://github.com/veryengineer/collab/assets/119521071/e533f007-9486-45ab-8172-63636a590ef1)

##
......
getchaintips.py:
Initializing test directory /tmp/testjfm0j5d2/504
JSONRPC error: 'generate' RPC took longer than 30.000000 seconds. Consider using larger timeout for calls that take longer to return.
Stopping nodes
WARN: Unable to stop node: CannotSendRequest('Request-sent')

stderr:
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/test_framework.py", line 145, in main
    self.run_test()
  File "/home/guerilla/dogecoin/qa/rpc-tests/getchaintips.py", line 30, in run_test
    self.nodes[0].generate(10)
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/coverage.py", line 49, in __call__
    return_val = self.auth_service_proxy_instance.__call__(*args, **kwargs)
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/authproxy.py", line 152, in __call__
    response = self._request('POST', self.__url.path, postdata.encode('utf-8'))
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/authproxy.py", line 126, in _request
    return self._get_response()
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/authproxy.py", line 170, in _get_response
    raise JSONRPCException({
Traceback (most recent call last):
  File "/home/guerilla/dogecoin/qa/rpc-tests/getchaintips.py", line 63, in <module>
    GetChainTipsTest ().main ()
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/test_framework.py", line 164, in main
    stop_nodes(self.nodes)
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/util.py", line 386, in stop_nodes
    stop_node(node, i)
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/util.py", line 380, in stop_node
    return_code = bitcoind_processes[i].wait(timeout=BITCOIND_PROC_WAIT_TIMEOUT)
  File "/usr/lib/python3.8/subprocess.py", line 1083, in wait
    return self._wait(timeout=timeout)
  File "/usr/lib/python3.8/subprocess.py", line 1798, in _wait
    raise TimeoutExpired(self.args, timeout)
subprocess.TimeoutExpired: Command '['dogecoind', '-datadir=/tmp/testjfm0j5d2/504/node0', '-server', '-keypool=1', '-discover=0', '-rest', '-mocktime=0']' timed out after 60 seconds

Pass: False, Duration: 122 s


rest.py:
Initializing test directory /tmp/testwux126zz/503
Mining blocks...
JSONRPC error: 'generate' RPC took longer than 30.000000 seconds. Consider using larger timeout for calls that take longer to return.
Stopping nodes
WARN: Unable to stop node: CannotSendRequest('Request-sent')

stderr:
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/test_framework.py", line 145, in main
    self.run_test()
  File "/home/guerilla/dogecoin/qa/rpc-tests/rest.py", line 342, in run_test
    newblockhash = self.nodes[1].generate(1)
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/coverage.py", line 49, in __call__
    return_val = self.auth_service_proxy_instance.__call__(*args, **kwargs)
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/authproxy.py", line 152, in __call__
    response = self._request('POST', self.__url.path, postdata.encode('utf-8'))
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/authproxy.py", line 126, in _request
    return self._get_response()
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/authproxy.py", line 170, in _get_response
    raise JSONRPCException({
Traceback (most recent call last):
  File "/home/guerilla/dogecoin/qa/rpc-tests/rest.py", line 403, in <module>
    RESTTest ().main ()
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/test_framework.py", line 164, in main
    stop_nodes(self.nodes)
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/util.py", line 386, in stop_nodes
    stop_node(node, i)
  File "/home/guerilla/dogecoin/qa/rpc-tests/test_framework/util.py", line 380, in stop_node
    return_code = bitcoind_processes[i].wait(timeout=BITCOIND_PROC_WAIT_TIMEOUT)
  File "/usr/lib/python3.8/subprocess.py", line 1083, in wait
    return self._wait(timeout=timeout)
  File "/usr/lib/python3.8/subprocess.py", line 1798, in _wait
    raise TimeoutExpired(self.args, timeout)
subprocess.TimeoutExpired: Command '['dogecoind', '-datadir=/tmp/testwux126zz/503/node1', '-server', '-keypool=1', '-discover=0', '-rest', '-mocktime=0']' timed out after 60 seconds

Pass: False, Duration: 107 s

##






#

# _Very nice work and Much well done!_

# _Let's build Doge together...  and have Such fun!_













