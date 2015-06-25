# How to build TerraME

This small tutorial is a guide that describes the steps to build and configure TerraME from its source code. In all the platforms, TerraME depends on the external packages and libraries listed bellow, that should be installed separately:

* cmake (http://www.cmake.org)
* Lua 5.2 (http://www.lua.org)
* TerraLib 4.2 (http://www.terralib.org)
* MySQL 5.0 or greater (http://www.mysql.com)
* LibJpeg (http://libjpeg.sourceforge.net)
* Qwt 6.1 (http://qwt.sourceforge.net)
* QT 5.3 (http://qt-project.org/qt5)
* RandomLib (http://randomlib.sourceforge.net)
* Protocol Buffers Library (https://developers.google.com/protocol-buffers/)
* QtLua 2.0 (Customized version Found in dependencies folder, in TerraME workspace)
* QtLua-Extras (https://github.com/gqueiroz/qtluae)

***

<a name='Mac-Environment'/>
## Mac OSX environment

To build TerraME in Mac OSX environment, first, you must install Xcode (found in AppStore) and the Xcode command-line tools (https://developer.apple.com/downloads/index.action?=command%20line%20tools). Most of the dependencies can be found in the MacPorts (https://www.macports.org) repository, thus you can install them by this way (and we strongly encourage it), or you can download and build them manually. In this tutorial, we will use the libraries found in MacPorts repository whenever possible.

Thus, the steps to build TerraME on Mac OSX are: 

1. Install Xcode;
2. Install Xcode command line tools;
3. Install MacPorts;
4. Through the following command, install cmake tool: `sudo port install cmake`
5. Through the following command, install Lua language and libraries:
`sudo port install lua`;
6. Build and install TerraLib 4.2. If you prefer, the compiled binaries of TerraLib for Mac OSX 10.9 or greater can be found in (https://drive.google.com/file/d/0B_6-KQGSEgMVR3ZSV2NkQUhGd1k/view?usp=sharing). Just copy the contents of the folder 'include' to '/usr/local/include' and the contents of the folder 'lib' to the folder '/usr/local/lib'.
7. Through the following command, install mysql: `sudo port install mysql55+server`;
8. Through the following command, install libJpeg: `sudo port install jpeg`;
9. Through the following command, install Qt5: `sudo port install qt5-mac`;
10. Download qwt 6.1, available in http://sourceforge.net/projects/qwt/files/qwt/, build and install it. The instructions for building and install qwt 6.1 can be found in the file qwt-6.1.x/doc/html/qwtinstall.html, and in the web page http://qwt.sourceforge.net/qwtinstall.html;
11. Download RandomLib, available in http://sourceforge.net/projects/randomlib/files/distrib/, build and install it. The instructions for building and install RandomLib can be found in the web page http://randomlib.sourceforge.net/html/install.html;
12. Through the following command, install Protocol buffers library and compiler: `sudo port install protobuf-cpp`;
13. The customized QtLua needed by TerraME can be found in TerraME workspace, in the folder terrame/dependencies/libqtlua-2.0. To build and install it, follow the steps below: 

    13.1. Set the cmake variable CMAKE_BUILD_TYPE to 'Release' and CMAKE_INSTALL_PREFIX to the path where you want to install the QtLua Library. It can be done through the CMake User Interface or through the command line, when you run the cmake. The cmake sources (CMakeLists.txt) of QtLua can be found in the folder root folder libqtlua-2.0/. Thus, the command to set these variables and run cmake through the command line is: `cmake -DCMAKE_BUILD_TYPE:STRING="Release" -DCMAKE_INSTALL_PREFIX:PATH="<path_to_install_destination>" <path_to_qtluae_cmake_sources>`;

    13.2. Build QtLua library using `make`. If you want to compile it in parallel, to make it fastar, use the command `make -j k`, where k is the number of cores to be used in the compilation. If k is not passed, it will use all the cores available;

    13.3. Install QtLua library through the command `make install`.

14. The QtLua-extras library can be found in the github repository https://github.com/gqueiroz/qtluae. Download it, build and install through the following steps:

    14.1. Set the cmake variable CMAKE_BUILD_TYPE to 'Release' and CMAKE_INSTALL_PREFIX to the path where you want to install QtLua-extras. It can be done through the CMake User Interface or through the command line, when you run the cmake. The cmake sources (CMakeLists.txt) of QtLua-extras can be found in the folder qtluae/build/cmake. Thus, the command to set these variables and run cmake through the command line is: `cmake -DCMAKE_BUILD_TYPE:STRING="Release" -DCMAKE_INSTALL_PREFIX:PATH="<path_to_install_destination>" <path_to_qtluae_cmake_sources>`;

    14.2. Build QtLua-extras using `make`. If you want to compile it in parallel, to make it fastar, use the command `make -j k`, where k is the number of cores to be used in the compilation. If k is not passed, it will use all the cores available;

    14.3. Install QtLua-extras through the command `make install`.

    14.3. Create the folder where Lua searches for libraries: `mkdir -p /opt/local/lib/lua/5.2`

    14.4. Create a symbolic link for libqtluae `ln -s /usr/local/lib/libqtluae.dylib /opt/local/lib/lua/5.2/qtluae.so`

15. After the installation of all the dependencies, you must generate the builder for building TerraME through cmake and then build it. Follow the steps bellow:
    
    15.1. Generate the builder for building TerraME. The default builder generated by cmake is "Unix Makefile", but you can chose another builder through the option -G. In this tutorial, we will use the default option. Thus, to generate the Makefile, execute the command `cmake -DCMAKE_BUILD_TYPE:STRING="Release" <path_to_TerraME_cmake_sources>`.
    
    15.2. Build TerraME using `make`. If you want to compile it in parallel, to make it fastar, use the command `make -j k`, where k is the number of cores to be used in the compilation. If k is not passed, it will use all the cores available.
16. After TerraME is successfully built, you must set some environment variables needed to run TerraME. Open the file `~/.profile` (if it does not exist, create it) and add set the environment variables through the addition of the following code in the end of the file:

   ``` shell
       # Environment Variables needed by TerraME
       TME_PATH=<path_to_TerraME_bin_folder>
       PATH=$PATH:$TME_PATH
       DYLD_FRAMEWORK_PATH=$DYLD_FRAMEWORK_PATH:<path_to_qwt_library>
       DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:<path_to_QtLua_library>:<path_to_QtLua-extras_folder>
       export TME_PATH PATH DYLD_FRAMEWORK_PATH DYLD_LIBRARY_PATH
   ```
   The TME_PATH variable is used by TerraME to find it's Lua sources. The variable PATH is used by the system to find the TerraME executable, when it is called from any other folder or program. The variable DYLD_FRAMEWORK_PATH is used by the system to found qwt framework and others frameworks and link it with TerraME when executing it. Thus, if Qt or any other framework used by TerraME is installed in a folder that is not the system default, you must add its path to this variable. The variable DYLD_LIBRARY_PATH is used by the system to find any library that is not installed in the system's default folder. Thus, if you install any other dependence in a folder that is not the system's default, you must add its path to this variable. After the addition of the environment variables, you must reload the file `~/.profile`. There are two ways for doing that: closing Terminal and opening it again or executing the command `source ~/.profile`.

After these steps, if the building and configuration processes were sucessful, TerraME must execute without problems in the command line. To ensure that it is running fine, execute the tests through the command `terrame -test`. If there is no fails in the test, TerraME is working fine. If any of the tests fails, please report it to the development team. 

<a name='InstallerMac'/>
### Building installer package

Currently, TerraME installer for Mac OSX is built through the use of cpack and PackageMaker. CPack is automatically installed with cmake. PackageMaker needs the "auxiliary tools for Xcode", which you can download by opening XCode, and selecting the menu "XCode > Open Developer Tool > More Developer Tools...". Its important to know that PackageMaker was discontinued after XCode 4.2. Thus you will need an older version of the auxiliary tools. After the download, open the .dmg file and drag "PackageMaker.app" to the application folder. 
To generate TerraME installer, you should follow the steps bellow:

1. Through cpack, create the install tree through the following command: `cpack <path_to_TerraME_cmake_sources>`. This command will create a directory with the same structure that will be installed in the user's system, in `terrame/build/cmake/_CPack_Packages/Mac-OSX/PackageMaker/TerraME-2.0-Mac-OSX/usr/local/`. It will create a .dmg file with an installer of TerraME too, but this installer is not correct, needing to fix some features of the libraries, in order to make the installer self-contained. 

2. To make TerraME installer self-contained, you need to correct the path where TerraME search for its dependencies. It is done through `install_name_tools` command to TerraME executable and to each dependence of it. To make it easier, the shell script `set_install_names_MAC.sh` was created. Probably the paths in the script must be updated before the execution. 

3. After execution of cpack, open a project in PackageMaker and add the folder `terrame/build/cmake/_CPack_Packages/Mac-OSX/PackageMaker/TerraME-2.0-Mac-OSX/usr/local/terrame` to the project. This project already contain all TerraME files. Add as "PostInstall script" the shell script `setenv_install_MAC.sh`. This script will set the environment variables in the user's Environment.

4. Build the package.

In different machines, there may be some differences in the libraries, thus some adjusts will be needed. To make this process better, some improvements are needed in the cpack script (CMakeLists.txt) to execute through it the processes that currently are executed through shell scripts. Thus, only cpack command will be needed. 

***

<a name='Linux-Environment'/>
## Linux (Ubuntu) environment

This tutorial was developed using Ubuntu 14.04. Different linux distributions may have some different procedures or different names for the packages of the dependencies. To build TerraME in Linux environment, most of the dependencies can be found in the repository, and installed through apt-get, used in this tutorial, or similar, depending on the Linux distribution being used. In this tutorial, we will use the libraries found repository whenever possible.

1. Download cmake 3.2 or greater, available in http://www.cmake.org/download/, build and install it. The instructions for building and install cmake can be found in the file `<cmake_directory>/README.txt`;
2. Install Lua language and libraries (packages _liblua5.2-0_, _liblua5.2-dev_ and _lua5.2_) through the command:
`sudo apt-get install liblua5.2-0 liblua5.2-dev lua5.2`;
3. Build and install TerraLib 4.2 through the following steps:
 
  3.1. Create a directory to compile TerraLib and download its src and build folders inside it from svn repository through the following commands: 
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

6. Download RandomLib, available in http://sourceforge.net/projects/randomlib/files/distrib/, build and install it. The instructions for building and install RandomLib can be found in the web page http://randomlib.sourceforge.net/html/install.html;

7. Install Protocol buffers (packages _libprotobuf-dev_, _libprotoc-dev_ and _protobuf-compiler_) through the following command: `sudo apt-get install libprotobuf-dev libprotoc-dev protobuf-compiler`;

8. Install mysql (packages _mysql-client-5.6_, _mysql-server-5.6_ and _libmysqlclient-dev_) through the following command: `sudo apt-get install mysql-client-5.6 mysql-server-5.6 libmysqlclient-dev`

9. The customized QtLua needed by TerraME can be found in TerraME workspace, in the folder terrame/dependencies/libqtlua-2.0. To build and install it, follow the steps below: 

    9.1. Set the cmake variable CMAKE_BUILD_TYPE to 'Release' and CMAKE_INSTALL_PREFIX to the path where you want to install the QtLua Library. It can be done through the CMake User Interface or through the command line, when you run the cmake. The cmake sources (CMakeLists.txt) of QtLua can be found in the folder root folder libqtlua-2.0/. Thus, the command to set these variables and run cmake through the command line is: `cmake -DCMAKE_BUILD_TYPE:STRING="Release" -DCMAKE_INSTALL_PREFIX:PATH="<path_to_install_destination>" <path_to_qtluae_cmake_sources>`;

    9.2. Build QtLua library using `make`. If you want to compile it in parallel, to make it fastar, use the command `make -j k`, where k is the number of cores to be used in the compilation. If k is not passed, it will use all the cores available;

    9.3. Install QtLua library through the command `sudo make install`.

10. The QtLua-extras library can be found in the github repository https://github.com/gqueiroz/qtluae. Download it, build and install through the following steps:

    10.1. Set the cmake variable CMAKE_BUILD_TYPE to 'Release' and CMAKE_INSTALL_PREFIX to the path where you want to install QtLua-extras. It can be done through the CMake User Interface or through the command line, when you run the cmake. The cmake sources (CMakeLists.txt) of QtLua-extras can be found in the folder qtluae/build/cmake. Thus, the command to set these variables and run cmake through the command line is: `cmake -DCMAKE_BUILD_TYPE:STRING="Release" -DCMAKE_INSTALL_PREFIX:PATH="<path_to_install_destination>" <path_to_qtluae_cmake_sources>`;

    10.2. Build QtLua-extras using `make`. If you want to compile it in parallel, to make it fastar, use the command `make -j k`, where k is the number of cores to be used in the compilation. If k is not passed, it will use all the cores available;

    10.3. Install QtLua-extras through the command `sudo make install`.

11. After the installation of all the dependencies, you must generate the builder for building TerraME through cmake and then build it. Follow the steps bellow:
    
    11.1. Generate the builder for building TerraME. The default builder generated by cmake is "Unix Makefile", but you can chose another builder through the option -G. In this tutorial, we will use the default option. Thus, to generate the Makefile, execute the command `cmake -DCMAKE_BUILD_TYPE:STRING="Release" <path_to_TerraME_cmake_sources>`.
    
    11.2. Build TerraME using `make`. If you want to compile it in parallel, to make it fastar, use the command `make -j k`, where k is the number of cores to be used in the compilation. If k is not passed, it will use all the cores available.

12. After TerraME is successfully built, you must set some environment variables needed to run it. Open the file `~/.bashrc` and add set the environment variables through addition of the following code in the end of the file:

   ``` shell
       # Environment Variables needed by TerraME
       TME_PATH=<path_to_TerraME_bin_folder>
       PATH=$PATH:$TME_PATH
       LD_LIBRARY_PATH=$LD_LIBRARY_PATH:<path_to_qwt_library>:<path_to_QtLua_library>:<path_to_QtLua-extras_folder>
       export TME_PATH PATH LD_LIBRARY_PATH
   ```
   The TME_PATH variable is used by TerraME to find it's Lua sources. The variable PATH is used by the system to find the TerraME executable, when it is called from any other folder or program. The variable DYLD_LIBRARY_PATH is used by the system to find any library that is not installed in the system's default folder. Thus, if you install any other dependence in a folder that is not the system's default, you must add its path to this variable. After the addition of the environment variables, you must reload the file `~/.bashrc`. There are two ways for doing that: closing Terminal and opening it again or executing the command `source ~/.bashrc`.

After these steps, if the building and configuration processes were sucessful, TerraME must execute without problems in the command line. To ensure that it is running fine, execute the tests through the command `terrame -test`. If there is no fails in the test, TerraME is working fine. If any of the tests fails, please report it to the development team. 