_Note: This guide is tested under Debian buster with Mingw-w64 GCC 8.3.0. UPnP support is disabled due to cross compiling._

## Install development packages

    sudo apt install g++ g++-mingw-w64-i686 autoconf automake make patch unzip autopoint gettext libtool flex bison p7zip-full git wget

## Set environment variables

    export BUILDDIR=$HOME/amule-build
    export TARGET=i686-w64-mingw32

## Create working directories

    mkdir -p $BUILDDIR
    mkdir -p $BUILDDIR/tmp
    mkdir -p $BUILDDIR/pkg

## Build zlib

    cd $BUILDDIR
    wget http://www.zlib.net/zlib-1.2.11.tar.gz
    tar -xf zlib-1.2.11.tar.gz
    cd zlib-1.2.11/
    CC=$TARGET-gcc AR="$TARGET-ar" RANLIB=$TARGET-ranlib ./configure --prefix=$BUILDDIR/tmp/zlib --static
    make install

## Build Crypto++

    cd $BUILDDIR
    wget http://cryptopp.com/cryptopp610.zip
    mkdir cryptopp
    cd cryptopp
    7z x ../cryptopp610.zip
    wget https://raw.githubusercontent.com/minnyres/amule-win32/main/patches/cryptopp-fix-makefile.patch
    patch -p0 <  cryptopp-fix-makefile.patch
    CXX=$TARGET-g++ RANLIB=$TARGET-ranlib AR=$TARGET-ar LDLIBS=-lws2_32 make static -f GNUmakefile
    PREFIX=$BUILDDIR/tmp/cryptopp make -f GNUmakefile install

## Build libiconv

    cd $BUILDDIR
    wget http://ftp.gnu.org/pub/gnu/libiconv/libiconv-1.16.tar.gz
    tar -xf libiconv-1.16.tar.gz
    cd libiconv-1.16
    ./configure --host=$TARGET --prefix=$BUILDDIR/tmp/libiconv --enable-static=yes --enable-shared=no
    make install

## Build gettext
   
    cd $BUILDDIR
    wget http://ftp.gnu.org/pub/gnu/gettext/gettext-0.18.3.2.tar.gz
    tar -xf gettext-0.18.3.2.tar.gz
    cd gettext-0.18.3.2
    ./configure --host=$TARGET --prefix=$BUILDDIR/tmp/gettext --with-libiconv-prefix=$BUILDDIR/tmp/libiconv --enable-shared=no --enable-static=yes --enable-threads=posix
    make install

## Build Boost

Download and extract

    cd $BUILDDIR
    wget https://boostorg.jfrog.io/artifactory/main/release/1.78.0/source/boost_1_78_0.7z
    7z x boost_1_78_0.7z
    cd boost_1_78_0/
  
Build Boost.Build
  
    cd tools/build/
    ./bootstrap.sh
    ./b2 install --prefix=$BUILDDIR/tmp/boost.build

Build Boost

    export PATH=$PATH:$BUILDDIR/tmp/boost.build/bin
    cd $BUILDDIR/boost_1_78_0/
    echo "using gcc : mingw : $TARGET-g++ ;"  > user-config.jam
    b2 --user-config=./user-config.jam --build-dir=$PWD/build-boost --prefix=$BUILDDIR/tmp/boost link=static runtime-link=static toolset=gcc-mingw target-os=windows variant=release threading=multi  address-model=32 install

## Build wxwidgets

For wxWidgets-2.8.12

    cd $BUILDDIR
    wget http://prdownloads.sourceforge.net/wxwindows/wxWidgets-2.8.12.tar.bz2
    tar -xf wxWidgets-2.8.12.tar.bz2
    cd wxWidgets-2.8.12
    ./configure CPPFLAGS="-I$BUILDDIR/tmp/zlib/include" LDFLAGS="-L$BUILDDIR/tmp/zlib/lib"  --host=$TARGET --prefix=$BUILDDIR/tmp/wxwidgets --with-zlib=sys --with-msw --with-libiconv-prefix=$BUILDDIR/tmp/libiconv --disable-shared --disable-debug_flag --enable-unicode
    make install

For wxWidgets-3.0.5

    cd $BUILDDIR
    wget https://github.com/wxWidgets/wxWidgets/releases/download/v3.0.5/wxWidgets-3.0.5.tar.bz2
    tar -xf wxWidgets-3.0.5.tar.bz2
    cd wxWidgets-3.0.5
    ./configure CPPFLAGS="-I$BUILDDIR/tmp/zlib/include" LDFLAGS="-L$BUILDDIR/tmp/zlib/lib"  --host=$TARGET --prefix=$BUILDDIR/tmp/wxwidgets --with-zlib=sys --with-msw --with-libiconv-prefix=$BUILDDIR/tmp/libiconv --disable-shared --disable-debug_flag
    make install

## Build geoip

    cd $BUILDDIR
    git clone https://github.com/maxmind/geoip-api-c.git
    cd geoip-api-c
    ./bootstrap
    ./configure --host=$TARGET --prefix=$BUILDDIR/tmp/geoip --enable-shared=no
    make install

## Build libpng

    cd $BUILDDIR
    wget https://download.sourceforge.net/libpng/libpng-1.6.37.tar.xz
    tar -xf libpng-1.6.37.tar.xz
    cd libpng-1.6.37
    ./configure CPPFLAGS="-I$BUILDDIR/tmp/zlib/include" CFLAGS="-I$BUILDDIR/tmp/zlib/include" LDFLAGS="-L$BUILDDIR/tmp/zlib/lib" --host=$TARGET --prefix=$BUILDDIR/tmp/libpng --with-zlib-prefix=$BUILDDIR/tmp/zlib --enable-shared=no 
    make install
    sed -i 's/libs="-lpng16"/libs="-lpng16 -lz"/g'  $BUILDDIR/tmp/libpng/bin/libpng-config

## Build aMule

aMule is installed to `$BUILDDIR/pkg`

    cd $BUILDDIR
    wget http://prdownloads.sourceforge.net/amule/aMule-2.3.3.tar.xz
    tar -xf aMule-2.3.3.tar.xz
    cd aMule-2.3.3

### To compile without Boost

    ./configure CPPFLAGS="-I$BUILDDIR/tmp/zlib/include -I$BUILDDIR/tmp/libpng/include" LDFLAGS="-L$BUILDDIR/tmp/zlib/lib -L$BUILDDIR/tmp/libpng/lib"  --prefix=$BUILDDIR/pkg --host=$TARGET --enable-amule-daemon --enable-webserver --enable-amulecmd --enable-amule-gui --enable-cas --enable-wxcas --enable-alc --enable-alcc --enable-fileview --enable-static --enable-geoip --disable-debug --enable-optimize --enable-mmap --with-zlib=$BUILDDIR/tmp/zlib  --with-wx-prefix=$BUILDDIR/tmp/wxwidgets --with-wx-config=$BUILDDIR/tmp/wxwidgets/bin/wx-config --with-crypto-prefix=$BUILDDIR/tmp/cryptopp --with-libintl-prefix=$BUILDDIR/tmp/gettext --with-libiconv-prefix=$BUILDDIR/tmp/libiconv --with-geoip-static -with-geoip-lib=$BUILDDIR/tmp/geoip/lib --with-geoip-headers=$BUILDDIR/tmp/geoip/include  --with-libpng-prefix=$BUILDDIR/tmp/libpng --with-libpng-config=$BUILDDIR/tmp/libpng/bin/libpng-config
    make install
    $TARGET-strip $BUILDDIR/pkg/bin/*

### To compile with Boost

    wget https://raw.githubusercontent.com/minnyres/amule-win32/main/patches/amule-fix-wchar_t.patch
    patch -p0 < amule-fix-wchar_t.patch
    ./configure CPPFLAGS="-I$BUILDDIR/tmp/zlib/include -I$BUILDDIR/tmp/libpng/include" LDFLAGS="-L$BUILDDIR/tmp/zlib/lib -L$BUILDDIR/tmp/libpng/lib"  --prefix=$BUILDDIR/pkg --host=$TARGET --enable-amule-daemon --enable-webserver --enable-amulecmd --enable-amule-gui --enable-cas --enable-wxcas --enable-alc --enable-alcc --enable-fileview --enable-static --enable-geoip --disable-debug --enable-optimize --enable-mmap --with-zlib=$BUILDDIR/tmp/zlib  --with-wx-prefix=$BUILDDIR/tmp/wxwidgets --with-wx-config=$BUILDDIR/tmp/wxwidgets/bin/wx-config --with-crypto-prefix=$BUILDDIR/tmp/cryptopp --with-libintl-prefix=$BUILDDIR/tmp/gettext --with-libiconv-prefix=$BUILDDIR/tmp/libiconv --with-geoip-static -with-geoip-lib=$BUILDDIR/tmp/geoip/lib --with-geoip-headers=$BUILDDIR/tmp/geoip/include  --with-libpng-prefix=$BUILDDIR/tmp/libpng --with-libpng-config=$BUILDDIR/tmp/libpng/bin/libpng-config --enable-static-boost --with-boost=$BUILDDIR/tmp/boost 
    make install BOOST_SYSTEM_LIBS="$BUILDDIR/tmp/boost/lib/libboost_system.a -lws2_32"
    $TARGET-strip $BUILDDIR/pkg/bin/*

## Archive with 7-Zip

    cd $BUILDDIR
    mkdir amule
    cp pkg/bin/*.exe amule
    cp -r pkg/share/locale/ amule
    cp -r pkg/share/amule/* amule
    mkdir amule/docs
    cp pkg/share/doc/amule/* amule/docs
    7z a amule-2.3.3-win32.7z amule