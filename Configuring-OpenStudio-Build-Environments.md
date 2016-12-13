> [Wiki](Home) ▸ **Configuring OpenStudio Build Environments**

Note that build instructions have changed as of OpenStudio 1.9.0. For instructions on building the 1.14.X Long Term Support branch please see [[(v1.14.X-LTS)-Configuring-OpenStudio-Build-Environments]].  The new build system is much easier to get started with.  To build OpenStudio, most developers need only follow the [OpenStudio Core](#openstudio-core) instructions, this process will download all necessary dependencies.  Only developers needing to build OpenStudio dependencies need worry about the advanced [OpenStudio Dependencies](#openstudio-dependencies) instructions.

## Contents
**Recommended**: [Building OpenStudio Core](#openstudio-core)
- [Windows](#windows)
- [Linux](#linux)
- [Mac](#mac)

**Advanced**: [Building OpenStudio Dependencies](#openstudio-dependencies)
- [Windows Configuration](#windows-configuration)
    * [Prerequisites](#prerequisites)
    * [Windows 7/8.1, Visual Studio 2013](#windows-781-visual-studio-2013)
- [Linux Configuration](#linux-configuration)
    * [Ubuntu 14.04 (x64)](#ubuntu-1404-x64)
- [Mac Configuration](#mac-configuration)
    * [Prerequisites](#prerequisites-1)
    * [OS X 10.9/10.10](#os-x-1091010)

# OpenStudio Core
This is the fastest, most reliable method of getting a working OpenStudio build.  These instructions assume that you have successfully [cloned the OpenStudio repository](Using-OpenStudio-with-Git-and-GitHub#cloning-the-repository-to-your-local-computer) already.

*Note that you will want to select `\openstudio\openstudiocore` as the source directory.  Suggested build directory names are `build` or `core-build`, these names are ignored by git.*

### Windows
Install Visual Studio 2013, [Visual Studio 2013 Update 5](http://go.microsoft.com/fwlink/?LinkId=510314), [CMake v3.3.0](http://www.cmake.org/files/v3.3/cmake-3.3.0-win32-x86.exe), and [msysGit](http://msysgit.github.io/).

Clone the repository, create a build directory, and launch CMake:

[[/images/Configuring-OpenStudio-Build-Environments/cmake.windows.png]]

#### For Building Documentation
Install [Doxygen v1.8.8](http://ftp.stack.nl/pub/users/dimitri/doxygen-1.8.8-setup.exe)

(The searchengine feature in >=1.8.9 is broken)

Install [Graphviz v2.38](http://www.graphviz.org/pub/graphviz/stable/windows/graphviz-2.38.msi)

#### For Building C# Bindings
Ensure that you have the [.NET Framework 3.5 SP1](http://www.microsoft.com/en-us/download/details.aspx?id=22) installed

#### For Building Installer Packages
Install [NSIS v3.0b1](http://prdownloads.sourceforge.net/nsis/nsis-3.0b1-setup.exe?download)

### Linux
    sudo apt-get install dpkg-dev git cmake-curses-gui libssl-dev libxt-dev

Clone the repository, create a build directory, and launch CMake:

[[/images/Configuring-OpenStudio-Build-Environments/cmake.linux.png]]

### Mac
Install Xcode and [CMake](http://www.cmake.org/files/v3.0/cmake-3.0.1-Darwin64-universal.dmg).

Clone the repository, create a build directory, and launch CMake:

[[/images/Configuring-OpenStudio-Build-Environments/cmake.mac.png]]

#### For Building Installer Packages
> Download the Auxiliary Tools for Xcode - Late July 2012 from https://developer.apple.com/downloads/ then drag PackageMaker.app to `/Applications/`

#### For Building Documentation
Download [Doxygen v1.8.8](http://ftp.stack.nl/pub/users/dimitri/Doxygen-1.8.8.dmg) and drag it to Applications

(The searchengine feature in >=1.8.9 is broken)

Install [Graphviz v2.36.0](http://www.graphviz.org/pub/graphviz/stable/macos/mountainlion/graphviz-2.36.0.pkg)

---

# OpenStudio Dependencies

Most developers do not have to worry about building OpenStudio dependencies, the correct dependencies will be downloaded as needed when building the [OpenStudio Core](#openstudio-core) project.  Only developers needing to update the version of OpenStudio dependencies or provide dependency builds for new platforms need to read this section.

*Note that you will want to select `\openstudio` as the source directory.  Suggested build directory names are `build` or `super-build`, these names are ignored by git.*

## Windows Configuration

### Prerequisites
Install [msysGit](http://msysgit.github.io/)

Install [CMake v3.3.0](http://www.cmake.org/files/v3.3/cmake-3.3.0-win32-x86.exe)

### Windows 7/8.1, Visual Studio 2013

Install Visual Studio 2013, as well as [Visual Studio 2013 Update 5](http://go.microsoft.com/fwlink/?LinkId=510314)

## Linux Configuration

### Ubuntu 14.04 (x64)
Build Dependencies:
```bash
sudo apt-get install dpkg-dev git qt5-default libqt5webkit5-dev libboost1.55-all-dev ruby2.0 ruby2.0-dev libssl-dev libxt-dev doxygen graphviz
```

Build CMake 3:
```bash
sudo apt-get install libncurses5-dev
wget http://www.cmake.org/files/v3.3/cmake-3.3.0.tar.gz
tar -xzf cmake-3.3.0.tar.gz
cd cmake-3.3.0
./configure
make -j2
sudo make install
```

For much faster builds, compile with Clang:
```bash
sudo su
wget -O - http://llvm.org/apt/llvm-snapshot.gpg.key|apt-key add -
apt-add-repository 'deb http://llvm.org/apt/trusty/ llvm-toolchain-trusty-3.6 main'
apt-get install clang-3.6
exit
echo 'export CC=/usr/bin/clang-3.6' >> ~/.bashrc
echo 'export CXX=/usr/bin/clang++-3.6' >> ~/.bashrc
```

## Mac Configuration

### Prerequisites
Install [CMake v3.0.1](http://www.cmake.org/files/v3.0/cmake-3.0.1-Darwin64-universal.dmg) with the option of creating symbolic links in /usr/bin.  CMake v3.1.1 and later may cause the build/packaging to fail on mac.

Install Xcode from the App Store

Modify `~/.bash_profile` to help give CMake defaults for the build options

```bash
echo 'export MACOSX_DEPLOYMENT_TARGET=10.9' >> ~/.bash_profile
echo 'export SDKROOT=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.10.sdk' >> ~/.bash_profile
```

### OS X 10.9/10.10
