_Note: This guide is tested under Debian buster with Mingw-w64 GCC 8.3.0._

## Install development packages:

    sudo apt install g++ g++-mingw-w64-i686 autoconf automake make patch unzip autopoint gettext libtool flex bison p7zip-full git wget

## Set environment variables:

    export BUILDDIR=$HOME/amule-build
    export TARGET=i686-w64-mingw32

## Create working directories:

    mkdir -p $BUILDDIR
    mkdir -p $BUILDDIR/tmp
    mkdir -p $BUILDDIR/pkg

## Build Zlib

    cd $BUILDDIR
    wget http://www.zlib.net/zlib-1.2.11.tar.gz
    tar -xf zlib-1.2.11.tar.gz
    cd zlib-1.2.11/
    CC=$TARGET-gcc AR="$TARGET-ar" RANLIB=$TARGET-ranlib ./configure --prefix=$BUILDDIR/tmp/zlib --static
    make install