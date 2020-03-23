# Build OpenJDK

This wiki page describes how to build OpenJDK **11.0.7+8** (which, at the time of writing, the latest OpenJDK 11) on Ubuntu 19.10.

> [Building OpenJDK](http://cr.openjdk.java.net/~ihse/demo-new-build-readme/common/doc/building.html) is obsolete, but still usable.

## Instruction

Clone the jdk11u-dev source code

```sh
git clone https://github.com/openjdk/jdk11u-dev/tree/master
```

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
sudo update-alternatives --install /usr/bin/gcc g++ /usr/bin/g++-7 20
sudo update-alternatives --install /usr/bin/gcc g++ /usr/bin/g++-9 10
sudo update-alternatives --config g++
```

Run configuration file, and install any missing dependencies as instructed

```sh
bash configure --enable-debug --with-jvm-variants=server --enable-dtrace
```

After every dependencies installed, and the correct toolchain, you should be able to start building OpenJDK

```
make images
```