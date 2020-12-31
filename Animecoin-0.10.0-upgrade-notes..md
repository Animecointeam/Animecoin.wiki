
0.10.0 is there to test out new features before the upcoming softfork.
Softfork blocks are **NOT** generated yet.

**Database format has been changed! Existing installations will require reindex.**

### Upgrade path:
- **back up your data** (default locations: ~/.animecoin for Linux, %APPDATA%\Animecoin for Windows 10);
- start the wallet software and accept its reindex request;
- reindex is a heavy operation and should take about half an hour on a middle range PC. It might be faster to sync from scratch for a lowend machine. 32bit builds might run out of available memory even with LAA feature and are no longer supported.
- first shutdown/startup cycle following reindex will also take longer than usual. Shutdown might take a couple minutes (if you let the wallet run idle for a while, it might also start flushing the database while working, which may result in a respective UI freeze). **LET THIS PROCESS FINISH WITHOUT INTERRUPTION.**
- once the database is rearranged, startup should be much faster than before (~30 sec vs 90 sec, SPV wallets with data residing on a SSD should take as little as 15 sec).

### Alternative upgrade path (syncing from scratch)
- create a new directory to store the data;
- copy your old wallet.dat to the new location;
- start wallet with _-choosedatadir_ commandline switch and select the new location;
- SPV mode checkbox is ON by default, uncheck it if you wish to run a full node.

### What is SPV mode?
While in SPV mode, your wallet will only download block headers and blocks that were mined after your wallet was created. This mostly benefits the newly created wallets, reducing the amount of data for the initial sync by ~75% Transaction validation will be entrusted to network.
Solo mining, multisig capabilities and importing keys with a rescan are not available in SPV mode.
See the release notes at https://github.com/Animecointeam/Animecoin for the full list of new modes and https://animeco.in/news/89QZgE2yuOYCTXBxYjhH0g%3D%3D for the popular explanation.

### My solo mining setup no longer works? (I run the full node.)
An obsolete _getwork_ RPC call has been removed following the bitcoin upstream. Kindly check if your mining software supports new _getblocktemplate_ call for solo instead and adjust your setup accordingly. Alternatively, use pool mining.

New command line example for the modded ccminer-klausT:

ccminer -a anime -o http://127.0.0.1:8332 -u user -p pass --no-getwork --no-longpoll --coinbase-addr AU9xBSdke8grkPugQ8op4QAfcGFBYMAjvu