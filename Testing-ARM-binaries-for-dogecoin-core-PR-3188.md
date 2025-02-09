We ought to test [dogecoin#3188](https://github.com/dogecoin/dogecoin/pulls/3188) on different arm64 boxes, to measure performance. Because this PR implements capability selection at runtime, we really only need the ARMv8.2 binaries with crypto extensions. Boards that do not implement these (i.e. pi4) will simply not use that particular optimization.

### Resources

Rebased upon `dogecoin/master` as of 2025-01-25.

- Tracking branch: [`patricklodder/dogecoin:3188-rebase-20250125`](https://github.com/patricklodder/dogecoin/tree/3188-rebase-20250125)
- x-compile Dockerfiles (for x86_84 hosts):
    - [ARMv8.2](https://gist.github.com/patricklodder/81e00ead28b8134bf6c00ea35901212b#file-dockerfile-aarch64-armv82)
    - [ARMv8.0](https://gist.github.com/patricklodder/81e00ead28b8134bf6c00ea35901212b#file-dockerfile-aarch64-armv80)
- Binaries: 
    - [ARMv8.2](https://archive.very.engineer/3188/rebased-20250125/dogecoin-eb0ed9783-3188-rebased-armv82.tgz)
    - [ARMv8.0](https://archive.very.engineer/3188/rebased-20250125/dogecoin-eb0ed9783-3188-armv80.tgz)
- 5M testnet blocks bootstrap:
    - [bootstrap.dat.xz](https://archive.very.engineer/bootstrap.dat.xz) (unxz this)
    - [`linearize.cfg`](https://gist.github.com/patricklodder/81e00ead28b8134bf6c00ea35901212b#file-linearize-testnet-cfg) to make your own bootstrap in case the above link ever dies

Binary archives contain the following executables:

```
bench_dogecoin
dogecoin-cli
dogecoin-tx
dogecoind
test_dogecoin
```

### Process

1. Make sure tests succeed: `test_dogecoin`
2. Run bench and save it: `bench_dogecoin > myarch-mydistro-eb0ed9783-bench.csv`
3. Optionally, sync with the 5M testnet bootstrap (using `-testnet -loadblock=path/to/your/bootstrap.dat`). Adding `-debug=bench` will add tons of information to `debug.log` which may be interesting to analyze (but heavy on the effort)

