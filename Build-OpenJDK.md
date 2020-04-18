This wiki page describes how to build OpenJDK **11.0.7+8** (which, at the time of writing, the latest OpenJDK 11) on Ubuntu 19.10.

- [Original documentation](https://github.com/openjdk/jdk11u-dev/blob/ee5ef36b9ef19c4c34895efc3ba7a7c6d081b610/doc/building.md)

### GCC Version Issue

OpenJDK 11 requires GCC-7/G++-7, higher versions may result in errors. Ubuntu 19.10 comes with default GCC-9 toolchain. To switch to GCC-7, do the following:

```sh
sudo apt install gcc-7 g++-7
```

```sh
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 20
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 10
sudo update-alternatives --config gcc
```

```sh
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-7 20
sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-9 10
sudo update-alternatives --config g++
```

### Instruction

Clone the jdk11u-dev source code.

```sh
git clone https://github.com/openjdk/jdk11u-dev/tree/master
```

Run configuration file, and install any missing dependencies as instructed. For more configuration flags, check the link at top. The following command will build `linux-x86_64-normal-server-fastdebug` version. Below are simple dependencies I collected.

```sh
sudo apt install \
    autoconf pigz pandoc zip systemtap-sdt-dev \
    libcups2-dev libfontconfig1-dev libasound2-dev \
    libx11-dev libxext-dev libxrender-dev libxrandr-dev libxtst-dev libxt-dev \
```

```sh
bash configure --enable-debug --with-jvm-variants=server --enable-dtrace
```

After every dependencies installed, and the correct toolchain, you should be able to start building OpenJDK.

```
make
```

### Verifying Compilation

```
$ build/linux-x86_64-normal-server-fastdebug/jdk/bin/java --version
openjdk 11.0.7-internal 2020-04-14
OpenJDK Runtime Environment (fastdebug build 11.0.7-internal+0-adhoc.ubuntu.jdk11u-dev)
OpenJDK 64-Bit Server VM (fastdebug build 11.0.7-internal+0-adhoc.ubuntu.jdk11u-dev, mixed mode)
```
