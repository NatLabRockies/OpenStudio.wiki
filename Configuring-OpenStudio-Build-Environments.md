> [Wiki](Home) ▸ **Configuring OpenStudio Build Environments**

## Contents
**Recommended**: [Using the Superbuild](#using-the-superbuild)
- [Windows](#windows)
- [Linux](#linux)
- [Mac](#mac)

**Advanced**: [Manual Build Instructions](#manual-build-instructions)
- [Windows Configuration](#windows-configuration)
    * [Prerequisites](#prerequisites)
    * [Windows 7/8.1, Visual Studio 2013](#windows-781-visual-studio-2013)
        - [32-bit](#32-bit)
        - [64-bit](#64-bit)
        - [Express](#express)
- [Linux Configuration](#linux-configuration)
    * [Ubuntu 14.04 (x86 and x64)](#ubuntu-1404-x86-and-x64)
- [Mac Configuration](#mac-configuration)
    * [Prerequisites](#prerequisites-1)
    * [OS X 10.9](#os-x-109)

# Using the Superbuild
This is the fastest, most reliable method of getting a working OpenStudio build.  These instructions assume that you have successfully [cloned the OpenStudio repository](Using-OpenStudio-with-Git-and-GitHub#cloning-the-repository-to-your-local-computer) already.

### Windows
Install Visual Studio 2013, [Visual Studio 2013 Update 3](http://www.microsoft.com/en-us/download/details.aspx?id=43721), [CMake](http://www.cmake.org/files/v3.0/cmake-3.0.1-win32-x86.exe), [Qt](http://qt.mirror.constant.com/archive/qt/5.3/5.3.1/qt-opensource-windows-x86-msvc2013_opengl-5.3.1.exe), [msysGit](http://msysgit.github.io/), and [EnergyPlus 8.1](http://apps1.eere.energy.gov/buildings/energyplus/register.cfm?goto=eplus).

Add `C:\Qt\Qt5.3.1\5.3\msvc2013_opengl\bin` to the System `Path` variable.

Clone the repository, create a build directory, and launch CMake:

[[/images/Configuring-OpenStudio-Build-Environments/cmake.windows.png]]

### Linux
Install the command line tools and [EnergyPlus 8.1](http://apps1.eere.energy.gov/buildings/energyplus/register.cfm?goto=eplus).

    sudo apt-get install dpkg-dev git cmake-curses-gui libqt4-dev libboost-all-dev libxt-dev

Clone the repository, create a build directory, and launch CMake:

[[/images/Configuring-OpenStudio-Build-Environments/cmake.linux.png]]

### Mac
Install Xcode, [CMake](http://www.cmake.org/files/v3.0/cmake-3.0.1-Darwin64-universal.dmg), and [EnergyPlus 8.1](http://apps1.eere.energy.gov/buildings/energyplus/register.cfm?goto=eplus).

Clone the repository, create a build directory, and launch CMake:

[[/images/Configuring-OpenStudio-Build-Environments/cmake.mac.png]]

---

# Manual Build Instructions

## Windows Configuration

### Prerequisites
Install [msysGit](http://msysgit.github.io/)

Install [CMake](http://www.cmake.org/files/v3.0/cmake-3.0.1-win32-x86.exe)
> _Latest v3.0.1 tested and working_

Install [EnergyPlus 8.1](http://apps1.eere.energy.gov/buildings/energyplus/register.cfm?goto=eplus)

#### For Building Documentation
Install [Doxygen](http://ftp.stack.nl/pub/users/dimitri/doxygen-1.8.7-setup.exe)
> _Latest v1.8.7 tested and working_

Install [Graphviz](http://www.graphviz.org/pub/graphviz/stable/windows/graphviz-2.38.msi)
> _Latest v2.38 tested and working_

#### For Using Radiance
Install [Radiance](https://openstudio.nrel.gov/accept/file/1043) using the installer
> _Latest v4.2a tested and working_

#### For Building Installer Packages
Install [NSIS](http://prdownloads.sourceforge.net/nsis/nsis-2.46-setup.exe?download)
> _v2.46 tested and working_

### Windows 7/8.1, Visual Studio 2013

Install Visual Studio 2013, as well as [Visual Studio 2013 Update 3](http://www.microsoft.com/en-us/download/details.aspx?id=43721)

#### 32-bit

Install [Boost](http://sourceforge.net/projects/boost/files/boost-binaries/1.55.0-build2/boost_1_55_0-msvc-12.0-32.exe/download), or use the CMake option `BUILD_BOOST`
> _Latest v1.55.0 build2 tested and working_

Install [Qt](http://download.qt-project.org/official_releases/qt/5.3/5.3.1/qt-opensource-windows-x86-msvc2013_opengl-5.3.1.exe)

Append `C:\Qt\Qt5.3.1\5.3\msvc2013_opengl\bin;` to the System `Path` variable
> _Latest v5.3.1 VS2013 OpenGL tested and working_

Extract [SWIG](http://developer.nrel.gov/downloads/buildings/openstudio/src/swigwin-3.0.2.zip) to `C:\swig`

Append `C:\swig\swigwin-3.0.2;` to the System `Path` variable
> _Latest v3.0.2 tested and working_

#### 64-bit
Install [Boost](http://sourceforge.net/projects/boost/files/boost-binaries/1.55.0-build2/boost_1_55_0-msvc-12.0-64.exe/download)
> _v1.55.0 build2 x64 tested and working_

Install [Qt](http://download.qt-project.org/official_releases/qt/5.3/5.3.1/qt-opensource-windows-x86-msvc2013_64_opengl-5.3.1.exe)
Append `C:\Qt\Qt5.3.1\5.3\msvc2013_64_opengl\bin;` to the System `Path` variable
> _v5.3.1 VS2013 x64 OpenGL tested and working_

The `BUILD_SWIG` CMake option is _required_ for 64-bit builds, so it should be enabled.

Within CMake, choose _Visual Studio 12 2013 Win64_ as the generator for the project.

#### Express
Install [Visual Studio Express 2013](http://www.microsoft.com/en-us/download/details.aspx?id=40787) (all of the optional installs are unnecessary and may be unchecked), as well as [Visual Studio 2013 Update 3](http://www.microsoft.com/en-us/download/details.aspx?id=43721)

The `MSVC_IS_EXPRESS` CMake option is required and should be enabled.

## Linux Configuration

### Ubuntu 14.04 (x64)
Build Dependencies:
```bash
sudo apt-get install dpkg-dev git cmake-curses-gui qt5-default libqt5webkit5-dev libboost1.55-all-dev swig libssl-dev libxt-dev doxygen graphviz

wget ftp://ftp.ruby-lang.org/pub/ruby/2.0/ruby-2.0.0-p451.tar.gz
tar -xzf ruby-2.0.0-p451.tar.gz
rm ruby-2.0.0-p451.tar.gz
cd ruby-2.0.0-p451
./configure --enable-shared --prefix=/usr/local
make -j2
sudo make install
cd ..
rm -rf ruby-2.0.0-p451

sudo ln -fs /usr/local/bin/ruby /usr/bin/ruby
```

For much faster builds, compile with Clang:
```bash
sudo su
wget -O - http://llvm.org/apt/llvm-snapshot.gpg.key|apt-key add -
apt-add-repository 'deb http://llvm.org/apt/trusty/ llvm-toolchain-trusty-3.5 main'
exit
echo 'export CC=/usr/bin/clang-3.5' >> ~/.bashrc
echo 'export CXX=/usr/bin/clang++-3.5' >> ~/.bashrc

```

EnergyPlus 8.1
```bash
sudo su
wget -O - http://llvm.org/apt/llvm-snapshot.gpg.key|apt-key add -
apt-add-repository 'deb http://llvm.org/apt/trusty/ llvm-toolchain-trusty-3.5 main'
exit
echo 'export CC=/usr/bin/clang-3.5' >> ~/.bashrc
echo 'export CXX=/usr/bin/clang++-3.5' >> ~/.bashrc
```

## Mac Configuration

### Prerequisites
Install [EnergyPlus 8.1](http://apps1.eere.energy.gov/buildings/energyplus/register.cfm?goto=eplus)

Install [CMake](http://www.cmake.org/files/v3.0/cmake-3.0.1-Darwin64-universal.dmg) with the option of creating symbolic links in /usr/bin

Install Xcode from the App Store

Install [SWIG](http://developer.nrel.gov/downloads/buildings/openstudio/src/swig-3.0.2.tar.gz)
```bash
curl -LO ftp://ftp.csx.cam.ac.uk/pub/software/programming/pcre/pcre-8.35.tar.gz
tar -xzf pcre-8.35.tar.gz
rm pcre-8.35.tar.gz
cd pcre-8.35
./configure
make
sudo make install
cd ..
rm -rf pcre-8.35
curl -LO http://developer.nrel.gov/downloads/buildings/openstudio/src/swig-3.0.2.tar.gz
tar -xzf swig-3.0.2.tar.gz
rm swig-3.0.2.tar.gz
cd swig-3.0.2
patch -p1 < ~/openstudio/dependencies/swig_ruby_patch.patch
./configure
make
sudo make install
cd ..
rm -rf swig-3.0.2
```

Modify `~/.bash_profile` to help give CMake defaults for the build options

```bash
export CMAKE_OSX_ARCHITECTURES='i386;x86_64'
export MACOSX_DEPLOYMENT_TARGET=10.9
```

#### For Building Installer Packages
> Download the Auxiliary Tools for Xcode - Late July 2012 from https://developer.apple.com/downloads/ then drag PackageMaker.app to `/Applications/`

#### For Building Documentation
Download [Doxygen](http://ftp.stack.nl/pub/users/dimitri/Doxygen-1.8.6.dmg) and drag it to Applications

Install [Graphviz](http://www.graphviz.org/pub/graphviz/stable/macos/mountainlion/graphviz-2.36.0.pkg)

### OS X 10.9
Install [Boost](http://downloads.sourceforge.net/project/boost/boost/1.55.0/boost_1_55_0.tar.gz)
```bash
curl -LO http://downloads.sourceforge.net/project/boost/boost/1.55.0/boost_1_55_0.tar.gz
tar -xzf boost_1_55_0.tar.gz
rm boost_1_55_0.tar.gz
cd boost_1_55_0
patch -p1 < ~/openstudio/dependencies/Boost/xcode_51.patch
sh ./bootstrap.sh
sudo ./b2 toolset=clang cxxflags="-arch i386 -arch x86_64 -std=c11 -std=c++11 -stdlib=libc++" linkflags="-arch i386 -arch x86_64 -std=c11 -std=c++11 -stdlib=libc++" variant=debug,release define=BOOST_CHRONO_HEADER_ONLY --layout=tagged --with-filesystem --with-regex --with-program_options --with-system --with-thread --with-date_time --with-log install --prefix=/usr/local -j2
cd ..
rm -rf boost_1_55_0
```

Install [Qt](http://qt.mirror.constant.com/archive/qt/5.3/5.3.1/single/qt-everywhere-opensource-src-5.3.1.tar.gz)
```bash
curl -LO http://qt.mirror.constant.com/archive/qt/5.3/5.3.1/single/qt-everywhere-opensource-src-5.3.1.tar.gz
tar -xzf qt-everywhere-opensource-src-5.3.1.tar.gz
rm qt-everywhere-opensource-src-5.3.1.tar.gz
cd qt-everywhere-opensource-src-5.3.1
cp -r ~/openstudio/dependencies/qt/macx-clang-32-64 qtbase/mkspecs/
./configure -v -sdk macosx10.9 -platform macx-clang-32-64 -release -opensource -openssl -no-pch -no-ssse3 -qt-sql-sqlite -plugin-sql-sqlite -skip enginio -no-compile-examples -nomake examples -nomake tests -nomake tools -skip qtmultimedia -confirm-license
make -j2
sudo make install
cd ..
rm -rf qt-everywhere-opensource-src-5.3.1
echo 'export PATH=$PATH:/usr/local/Qt-5.3.1/bin' >> ~/.bash_profile
```