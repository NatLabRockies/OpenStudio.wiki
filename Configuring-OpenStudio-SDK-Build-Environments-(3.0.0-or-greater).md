> [Wiki](Home) ▸ **Configuring OpenStudio Build Environments**

*Note* For instructions on building previous 2.X branches, please see [[Configuring OpenStudio Build Environments]].  This documnetaion refers to versions >= 3.0.0 and is much easier to use.  To build OpenStudio, most developers need only follow the [OpenStudio Core](#openstudio-core) instructions, this process will download all necessary dependencies.  Only developers needing to build OpenStudio dependencies need worry about the advanced [OpenStudio Dependencies](#openstudio-dependencies) instructions.

# Contents
- [Windows](#windows)
- [Linux](#linux)
- [Mac](#mac)

# OpenStudio SDK

This is the fastest, most reliable method of getting a working OpenStudio build.  These instructions assume that you have successfully [cloned the OpenStudio repository](Using-OpenStudio-with-Git-and-GitHub#cloning-the-repository-to-your-local-computer) already. For these instructions we will refer to the root of the OpenStudio checkout as `.`.  Suggested build directory names are `.\build` or `.\core-build`, these names are ignored by git.*

## Dependencies

### Conan

We are now using [conan](https://conan.io/) (version 1.28 or newer) to manage build dependencies. To install conan you need to install python (install version 3 or greater) and `pip install conan` or `sudo pip install conan`, and make sure that your python bin dir is in your path. After that the rest of it should be automatic.

### QT IFW 
If you want to create binary packages you'll also need to download QT IFW and then add the bin directory to your PATH. 

* Windows: [QtIFW](https://download.qt.io/official_releases/qt-installer-framework/3.2.2/QtInstallerFramework-win-x86.exe)
* Linux: [QtIFW](https://download.qt.io/official_releases/qt-installer-framework/3.2.2/QtInstallerFramework-linux-x64.run)
* Mac: [QtIFW](https://download.qt.io/official_releases/qt-installer-framework/3.2.2/QtInstallerFramework-mac-x64.dmg)


## Windows

Install [Visual Studio 2017](https://docs.microsoft.com/en-us/visualstudio/releasenotes/vs2017-relnotes) Professional or Community (free for open source development) - or better yet install [Visual Studio 2019](https://docs.microsoft.com/en-us/visualstudio/releases/2019/release-notes) but make sure to install also 2017 build tools -, [CMake 3.15 or greater](https://cmake.org/download/), and [msysGit](http://msysgit.github.io/).  

Below is an example config for Visual Studio 2017 that will build everything. You can turn ON/OFF settings that you do not need. 

`$ cmake -G "Visual Studio 15 2017 Win64" -DBUILD_CSHARP_BINDINGS=ON -DBUILD_RADIANCE=OFF -DBUILD_DOCUMENTATION=ON -DBUILD_TESTING=ON -DBUILD_PACKAGE=ON -DCMAKE_BUILD_TYPE=Release -DCPACK_BINARY_DEB=OFF -DCPACK_BINARY_IFW=ON -DCPACK_BINARY_NSIS=OFF -DCPACK_BINARY_RPM=OFF -DCPACK_BINARY_STGZ=OFF -DCPACK_BINARY_TBZ2=OFF -DCPACK_BINARY_TGZ=ON -DCPACK_BINARY_TXZ=OFF -DCPACK_BINARY_TZ=OFF ../`

Once the configure step completes, you can build your target.  

e.g. 
This builds the above with selected configure options and also uses QT IFW to build the binary installer.  

`$cmake --build . --config Release --target PACKAGE `

This builds just the openstudio target (skips the binary installer) 

`$ cmake --build . --config Release --target openstudio`


## Linux

#### Ubuntu Bionic 18.04 (primary version of Linux supported).  To install build dependencies:

```shell
sudo apt install build-essential git cmake-curses-gui cmake-gui libssl-dev libxt-dev \
    libncurses5-dev libgl1-mesa-dev autoconf libexpat1-dev libpng-dev libfreetype6-dev \
    libdbus-glib-1-dev libglib2.0-dev libfontconfig1-dev libxi-dev libxrender-dev \
    libgeographic-dev libicu-dev chrpath bison libffi-dev libgdbm-dev libqdbm-dev \
    libreadline-dev libyaml-dev libharfbuzz-dev libgmp-dev patchelf python-pip
```
    
#### Ubuntu 16.04 (not recommended) 
On Ubuntu Xenial 16.04, add a PPA that supports GCC-7 and configure to use GCC 7

```shell
sudo add-apt-repository ppa:ubuntu-toolchain-r/test
sudo apt update
sudo apt install gcc-7 g++-7
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-5 60 --slave /usr/bin/g++ g++ /usr/bin/g++-5
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-7 40 --slave /usr/bin/g++ g++ /usr/bin/g++-7
sudo update-alternatives --config gcc
g++ -v
# => 7.3.0
```

Update HarfBuzz

```shell
sudo apt remove libharfbuzz-dev
sudo apt-add-repository ppa:jonathonf/texlive
sudo apt update
sudo apt install libharfbuzz-dev
```

Install other dependencies

    sudo apt install libnssn3 libxtst6

----

Install CMake

```shell
CMAKE_VERSION=3.15.0 # Update with latest by checking https://cmake.org/download/
wget https://github.com/Kitware/CMake/releases/download/v$CMAKE_VERSION/cmake-$CMAKE_VERSION.tar.gz
tar xfz cmake-$CMAKE_VERSION.tar.gz
cd cmake-$CMAKE_VERSION
./configure
make -j$(nproc)
sudo make install
```
    
Not required but to install Ruby 2.5:

```shell
sudo apt-add-repository ppa:brightbox/ruby-ng
sudo apt-get update
sudo apt-get install ruby2.5 ruby2.5-dev
```

Then you can clone the repository and run cmake setup. 

e.g. That builds all and create a binary .deb installer package

`$ git clone https://github.com/NREL/OpenStudio`  
`$ cd OpenStudio`  
`$ mkdir build`  
`$ cd build `  
`$ cmake -DBUILD_TESTING=ON -DBUILD_PACKAGE=ON -DCMAKE_BUILD_TYPE=Release -DCPACK_BINARY_DEB=ON -DCPACK_BINARY_IFW=OFF -DCPACK_BINARY_NSIS=OFF -DCPACK_BINARY_RPM=OFF -DCPACK_BINARY_STGZ=OFF -DCPACK_BINARY_TBZ2=OFF -DCPACK_BINARY_TGZ=ON -DCPACK_BINARY_TXZ=OFF -DCPACK_BINARY_TZ=OFF ../`  
`$ make -j <num_of_cores> package `  


## Mac
Install Xcode and [CMake](https://cmake.org/download/).

Clone the OpenStudio repository, launch the CMake GUI, and select the source and build directories.  Configure build options and press generate.  Certain configuration options may require installation of additional dependencies, these are documented below. After generating, change directories into the build directory and run `make -j$(nproc)`.

`$ git clone https://github.com/NREL/OpenStudio`  
`$ cd OpenStudio`  
`$ mkdir build`  
`$ cd build `  
`$ cmake -DCMAKE_OSX_DEPLOYMENT_TARGET=10.12 -DBUILD_TESTING=ON -DBUILD_PACKAGE=ON -DCMAKE_BUILD_TYPE=Release -DCPACK_BINARY_DEB=OFF -DCPACK_BINARY_IFW=ON -DCPACK_BINARY_NSIS=OFF -DCPACK_BINARY_RPM=OFF -DCPACK_BINARY_STGZ=OFF -DCPACK_BINARY_TBZ2=OFF -DCPACK_BINARY_TGZ=ON -DCPACK_BINARY_TXZ=OFF -DCPACK_BINARY_TZ=OFF ../`  
`$ make -j <num_of_cores> package`  


### Building C# Bindings (Windows only)
*NEEDS UPDATE:*
Ensure that you have the [.NET Framework 3.5 SP1](http://www.microsoft.com/en-us/download/details.aspx?id=22) installed


### Building Documentation

#### Windows
Install [Doxygen v1.8.8](http://ftp.stack.nl/pub/users/dimitri/doxygen-1.8.8-setup.exe)

(The searchengine feature in >=1.8.9 is broken)

Install [Graphviz v2.38](http://www.graphviz.org/pub/graphviz/stable/windows/graphviz-2.38.msi)

#### Mac
Download [Doxygen v1.8.8](http://ftp.stack.nl/pub/users/dimitri/Doxygen-1.8.8.dmg) and drag it to Applications

(The searchengine feature in >=1.8.9 is broken)

Install [Graphviz v2.36.0](http://www.graphviz.org/pub/graphviz/stable/macos/mountainlion/graphviz-2.36.0.pkg)


---

# OpenStudio Dependencies

Most developers do not have to worry about building OpenStudio dependencies, the correct dependencies will be downloaded as needed when building the [OpenStudio Core](#openstudio-core) project.  Only developers needing to update the version of OpenStudio dependencies or provide dependency builds for new platforms need to read this section.  After new OpenStudio dependencies are built they are uploaded to Amazon S3 and the `./CMakeLists.txt` file is updated to reference the new packages.

*Note that you will want to select `./meta` as the source directory.  Suggested build directory names are `build` or `super-build`, these names are ignored by git.*

Clone the repository, launch the CMake GUI, and select the source and build directories.  Configure build options and press generate.  Certain configuration options may require installation of additional dependencies, these are documented below.  After generating, open OpenStudioMeta.sln in the build directory with Visual Studio and choose Build Solution.  

### Build OpenStudio Gems

* Update the gems referenced in `\dependencies\ruby\Gemfile`.  
* Build the openstudio-gems target in the OpenStudioMeta.sln.
* Copy the openstudio-gems-YYYYMMDD.tar.gz file to S3:openstudio-resources/dependencies/. 
* Find the MD5 Hash (OSX: `md5 openstudio-gems-YYYYMMDD.tar.gz`, Windows: `md5sum openstudio-gems-YYYYMMDD.tar.gz`)
* Update filename and MD5 hash in openstudiocore/CMakeLists.txt

