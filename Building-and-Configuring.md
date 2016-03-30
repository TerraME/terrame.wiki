# How to build TerraME

This small tutorial is a guide that describes the steps to build and configure TerraME from its source code. In all the platforms, TerraME depends on the external packages and libraries listed bellow, that should be installed separately:

* cmake (http://www.cmake.org)
* Lua 5.2 (http://www.lua.org)
* TerraLib 4.2 (http://www.terralib.org)
* MySQL 5.0 or greater (http://www.mysql.com)
* LibJpeg (http://libjpeg.sourceforge.net)
* Qwt 6.1 (http://qwt.sourceforge.net)
* QT 5.3 (http://qt-project.org/qt5)
* Protocol Buffers Library (https://developers.google.com/protocol-buffers/)
* QtLua 2.0 (Customized version Found in dependencies directory, in TerraME workspace)
* QtLua-Extras (https://github.com/gqueiroz/qtluae)

***

<a name='Mac-Environment'/>
## Mac OSX environment

### Download

Download TerraLib from git. If you are using Sourcetree, go to `Sourcetree`, `Preferences`, `Git`, and then check _Disable SSL certificate validation (note: potentially insecure)_ to allow downloading TerraLib.

Download TerraLib from the following Git repository:

```
https://tester:terralibdpi@git.dpi.inpe.br/terralib5
```

For more information, visit [[here|http://www.dpi.inpe.br/terralib5/wiki/doku.php?id=wiki:documentation:devguide:cloning]].

### Install dependencies

To build TerraME in Mac OSX environment, first, you must install Xcode (found in AppStore) and the Xcode command-line tools (https://developer.apple.com/downloads/index.action?=command%20line%20tools).

Download the TerraLib dependencies using the following command:

```
wget --user=terralib5 --password=newterralib5 http://www.dpi.inpe.br/terralib5-devel/3rdparty-src/terralib-3rdparty-macosx-el-capitan.tar.gz
```

Copy `githubdir/terralib5/install/install-3rdparty-macosx-el-capitan.sh` to the directory where the targz file above was downloaded. Run this script to install all dependencies:

```
./install-3rdparty-macosx-el-capitan.sh
```



<a name='Linux-Environment'/>
## Linux (Ubuntu) environment

This tutorial was developed using Ubuntu 14.04. Different linux distributions may have some different procedures or different names for the packages of the dependencies. To build TerraME in Linux environment, most of the dependencies can be found in the repository, and installed through apt-get, used in this tutorial, or similar, depending on the Linux distribution being used. In this tutorial, we will use the libraries found repository whenever possible.

1. Download cmake 3.2 or greater, available in http://www.cmake.org/download/, build and install it. The instructions for building and install cmake can be found in the file `<cmake_directory>/README.txt`;
2. Install Lua language and libraries (packages _liblua5.2-0_, _liblua5.2-dev_ and _lua5.2_) through the command:
`sudo apt-get install liblua5.2-0 liblua5.2-dev lua5.2`;
3. Build and install TerraLib 4.2 through the following steps:
 
  3.1. Create a directory to compile TerraLib and download its src and build directories inside it from svn repository through the following commands: 
   ```shell
   > svn co https://svn.dpi.inpe.br/terralib/tags/v-4-2-0/src
   > svn co https://svn.dpi.inpe.br/terralib/tags/v-4-2-0/build
   ```
  3.2. Install the _zlib_ library (package _zlib1g_) through the command `sudo apt-get install zlib1g`;

  3.3. In the file `build/cmake/common/FindZLIB.cmake`, replace the line: 
   ```cmake
       SET( ZLIB LIBRARY NAMES zlibclient zlibclient_r )
   ```
   by
   ```cmake
       SET( ZLIB LIBRARY NAMES z )
   ```
  3.4. Install the _libjpeg_ library (package _libjpeg8_) through the command `sudo apt-get install libjpeg8`;

  3.5. Install the _libtiff_ library (package _libtiff5_) through the command `sudo apt-get install libtiff5`;

  3.6. Install the _libgeotiff_ library (package _libgeotiff-dev_) through the command `sudo apt-get install libgeotiff-dev`;

  3.7. Install the _libgdal_ library (package _libgdal-dev_) through the command `sudo apt-get install libgdal-dev`;

  3.8. Install _mysql_ database (packages _mysql-common_, _libmysqlclient-dev_ and _libmysqlclient18_) through the commands `sudo apt-get install mysql-common`, `sudo apt-get install libmysqlclieng-dev` and `sudo apt-get install libmysqlclient18`;

  3.9. In the file `build/cmake/CMakeLists.txt`, replace the following line
   ```cmake
   OPTION (BUILD_TERRAVIEW "Build also terraView?" ON )
   ```
   by
   ```cmake
   OPTION (BUILD_TERRAVIEW "Build also terraView?" OFF )
   ```
  3.10. In the file `build/cmake/tlib_projs/terralib/CMakeLists.txt`, replace the following lines: 
   ```cmake
   OPTION (TE_DXF_ENABLED "Add dxf support?" ON)
   ```
   by
   ```cmake
   OPTION (TE_DXF_ENABLED "Add dxf support?" OFF)
   ```
   and
   ```cmake
   OPTION (TE_SPL_ENABLED "Add spl support?" ON)
   ```
   by
   ```cmake
   OPTION (TE_SPL_ENABLED "Add spl support?" OFF)
   ```
   and
   ```cmake
   OPTION (TE_QT3_DRIVERS_ENABLED "Add qt3 drivers support?" ON)
   ```
   by
   ```cmake
   OPTION (TE_QT3_DRIVERS_ENABLED "Add qt3 drivers support?" OFF)
   ```
   and
   ```cmake
   OPTION (TE_QWT3_DRIVERS_ENABLED "Add qwt-qt3 drivers support?" ON)
   ```
   by
   ```cmake
   OPTION (TE_QWT3_DRIVERS_ENABLED "Add qwt-qt3 drivers support?" OFF)
   ```
  3.11. In the file `/src/terralib/kernel/yyTemporal.cpp`, add the following line after all the includes: 
   ```c++
   #include <unistd.h>
   ```
  3.12. In the file `/src/terralib/kernel/TeConnectionPool.cpp`, add the following line after all the includes: 
   ```c++
   #include <unistd.h>
   ```
  3.13. Generate the builder for building TerraLib. The default builder generated by cmake is "Unix Makefile", but you can chose another builder through the option -G. In this tutorial, we will use the default option. Thus, to generate the Makefile, execute the command `cmake -DCMAKE_BUILD_TYPE:STRING="Release" <path_to_TerraLib_cmake_sources>`.

  3.14. Build TerraLib using `make`. If you want to compile it in parallel, to make it fastar, use the command `make -j k`, where k is the number of cores to be used in the compilation. If k is not passed, it will use all the cores available.

  3.15. After TerraLib was successfully built, install it through the command `sudo make install`.

4. Install Qt5 (packages _qt5-default_, _libqt5core5a_, _libqt5gui5_, _libqt5network5_, _libqt5designer5_, _libqt5designercomponents5_, _libqt5widgets5_, _libqt5svg5-dev_ and _qttools5-dev_) through the following command: `sudo apt-get install qt5-default libqt5core5a libqt5gui5 libqt5network5 libqt5designer5 libqt5designercomponents5 libqt5widgets5 libqt5svg5-dev qttools5-dev`;

5. Download qwt 6.1.2, available in http://sourceforge.net/projects/qwt/files/qwt/6.1.2/, build and install it. The instructions for building and install qwt 6.1.2 can be found in the file qwt-6.1.2/doc/html/qwtinstall.html, and in the web page http://qwt.sourceforge.net/qwtinstall.html;

    5.1. When you compile TerraME, if it can not find qwt, verify the directories where TerraME is searching it in the file `/terrame_project/build/cmake/Find/Findqwt-qt5.cmake`. If qwt is installed in another directory in your computer, add the paths to the file and TerraME will find qwt successfully. 

6. Install Protocol buffers (packages _libprotobuf-dev_, _libprotoc-dev_ and _protobuf-compiler_) through the following command: `sudo apt-get install libprotobuf-dev libprotoc-dev protobuf-compiler`;

7. Install mysql (packages _mysql-client-5.6_, _mysql-server-5.6_ and _libmysqlclient-dev_) through the following command: `sudo apt-get install mysql-client-5.6 mysql-server-5.6 libmysqlclient-dev`

8. The customized QtLua needed by TerraME can be found in TerraME workspace, in the directory terrame/dependencies/libqtlua-2.0. To build and install it, follow the steps below: 

    8.1. Set the cmake variable CMAKE_BUILD_TYPE to 'Release' and CMAKE_INSTALL_PREFIX to the path where you want to install the QtLua Library. It can be done through the CMake User Interface or through the command line, when you run the cmake. The cmake sources (CMakeLists.txt) of QtLua can be found in the directory root directory libqtlua-2.0/. Thus, the command to set these variables and run cmake through the command line is: `cmake -DCMAKE_BUILD_TYPE:STRING="Release" -DCMAKE_INSTALL_PREFIX:PATH="<path_to_install_destination>" <path_to_qtluae_cmake_sources>`;

    8.2. Build QtLua library using `make`. If you want to compile it in parallel, to make it fastar, use the command `make -j k`, where k is the number of cores to be used in the compilation. If k is not passed, it will use all the cores available;

    8.3. Install QtLua library through the command `sudo make install`.

9. The QtLua-extras library can be found in the github repository https://github.com/gqueiroz/qtluae. Download it, build and install through the following steps:

    9.1. Set the cmake variable CMAKE_BUILD_TYPE to 'Release' and CMAKE_INSTALL_PREFIX to the path where you want to install QtLua-extras. It can be done through the CMake User Interface or through the command line, when you run the cmake. The cmake sources (CMakeLists.txt) of QtLua-extras can be found in the directory qtluae/build/cmake. Thus, the command to set these variables and run cmake through the command line is: `cmake -DCMAKE_BUILD_TYPE:STRING="Release" -DCMAKE_INSTALL_PREFIX:PATH="<path_to_install_destination>" <path_to_qtluae_cmake_sources>`;

    9.2. Build QtLua-extras using `make`. If you want to compile it in parallel, to make it fastar, use the command `make -j k`, where k is the number of cores to be used in the compilation. If k is not passed, it will use all the cores available;

    9.3. Install QtLua-extras through the command `sudo make install`.

10. After the installation of all the dependencies, you must generate the builder for building TerraME through cmake and then build it. Follow the steps bellow:
    
    10.1. Generate the builder for building TerraME. The default builder generated by cmake is "Unix Makefile", but you can chose another builder through the option -G. In this tutorial, we will use the default option. Thus, to generate the Makefile, execute the command `cmake -DCMAKE_BUILD_TYPE:STRING="Release" <path_to_TerraME_cmake_sources>`.
    
    10.2. Build TerraME using `make`. If you want to compile it in parallel, to make it fastar, use the command `make -j k`, where k is the number of cores to be used in the compilation. If k is not passed, it will use all the cores available.

11. After TerraME is successfully built, you must set some environment variables needed to run it. Open the file `~/.bashrc` and add set the environment variables through addition of the following code in the end of the file:

   ``` shell
       # Environment Variables needed by TerraME
       TME_PATH=<path_to_TerraME_bin_directory>
       PATH=$PATH:$TME_PATH
       LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<path_to_qwt_library>:<path_to_QtLua_library>:<path_to_QtLua-extras_directory>
       export TME_PATH PATH LD_LIBRARY_PATH
   ```
   The TME_PATH variable is used by TerraME to find it's Lua sources. The variable PATH is used by the system to find the TerraME executable, when it is called from any other directory or program. The variable DYLD_LIBRARY_PATH is used by the system to find any library that is not installed in the system's default directory. Thus, if you install any other dependence in a directory that is not the system's default, you must add its path to this variable. After the addition of the environment variables, you must reload the file `~/.bashrc`. There are two ways for doing that: closing Terminal and opening it again or executing the command `source ~/.bashrc`.

After these steps, if the building and configuration processes were sucessful, TerraME must execute without problems in the command line. To ensure that it is running fine, execute the tests through the command `terrame -test`. If there is no fails in the test, TerraME is working fine. If any of the tests fails, please report it to the development team. 