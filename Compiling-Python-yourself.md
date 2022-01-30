## Requirements
* *nix
* aarch64 gcc (aarch64-linux-gnu-gcc)

# Compiling
To compile python, you first need to download [python](https://python.org/).
Then, decompress it, open a terminal inside it, and run this

```
set -x -e
export HOST_ARCH=aarch64-linux-gnu
export TOOL_PREFIX=/usr/bin/$HOST_ARCH
export CXX=$TOOL_PREFIX-g++
export CPP="$TOOL_PREFIX-g++ -E"
export AR=$TOOL_PREFIX-ar
export RANLIB=$TOOL_PREFIX-ranlib
export CC=$TOOL_PREFIX-gcc
export LD=$TOOL_PREFIX-ld
export READELF=$TOOL_PREFIX-readelf
export LDLAST="-lgcov"

./configure --host=$HOST_ARCH --target=$HOST_ARCH --build=x86_64-pc-linux-gnu --prefix=$HOME/temp --disable-ipv6 ac_cv_file__dev_ptmx=no ac_cv_file__dev_ptc=no ac_cv_have_long_long_format=yes --enable-shared  --with-zlib-dir=/usr/lib64 --with-ensurepip=yes --enable-optimization
make BLDSHARED="$TOOL_PREFIX-gcc -shared" CROSS-COMPILE=$TOOL_PREFIX- CROSS_COMPILE_TARGET=yes
sudo make install BLDSHARED="$TOOL_PREFIX-gcc -shared" CROSS-COMPILE=$TOOL_PREFIX- CROSS_COMPILE_TARGET=yes prefix=$HOME/Python-$HOST_ARCH/_install
```
If you have a different path for gcc, change /usr/bin/ to wherever you have it.

If you have a different filename, change HOST_ARCH

When it finishes compiling, the destination folder is $HOME/Python-aarch64-linux-gnu/_install

# Using this with an android device
Clone the project and replace the python folder with the _install folder

Go to setup.sh and change all the filenames for the executable files to the version of python you chose

Go through the rest of the setup that is on the README