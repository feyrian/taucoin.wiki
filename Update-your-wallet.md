> When there is a code update you need to update your wallet. Here is how to do it.

# Checking version
To check if you have the last version, open a terminal and type:
```
taucoind --version | grep version
``` 
You'll see something like 
```
TauCoin Core Daemon version v0.1.0.0-a0f90a7
```
The last part of the version (*here a0f90a7*) should be the same as the last commit in github:
![](https://cdn.discordapp.com/attachments/491642664815689768/512272998485590028/tau_last_commit.png)

# Updating wallet
For this there is 2 ways:

### 1st way: updating a previous build

If you kept your previous build directory, go in it, clean previous make, do a git pull and redo build process.
Assuming your previous build directory is `~/taucoin` type on a terminal:

```
cp ~/taucoin
make clean
git pull
./autogen.sh
./configure
make
sudo make install
```

Then shutdown your wallet and restart it.

### 2nd way: a fresh new start

If you've deleted your previous build directory, or if anything goes wrong with the 1st way, just do a fresh new install. So, delete your previous build directory, do a git clone and do the build process.
Assuming your previous build directory is `~/taucoin` type on a terminal:

```
cd ~
rm -Rf taucoin
git clone https://github.com/Tau-Coin/taucoin.git
cd taucoin
```

If you are on ubuntu 14.04

```
cat "/usr/share/libtool/config/ltmain.sh" > ltmain.sh
```

If you are on ubuntu 16.04 based distro

```
cat "/usr/share/libtool/build-aux/ltmain.sh" > ltmain.sh
```

Then the classic build process:

```
./autogen.sh
./configure
make
sudo make install
```

Then shutdown your wallet and restart it.
