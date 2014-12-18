# How to build TerraME

This small tutorial is a guide that describes the steps to build and configure TerraME from its source code. In all the platforms, TerraME depends on the external packages and libraries listed bellow, that should be installed separately:

* lua 5.2 (http://www.lua.org)
* TerraLib 4.2 (http://www.terralib.org)
* MySQL 5.0 or greater (http://www.mysql.com)
* libJpeg (http://libjpeg.sourceforge.net)
* Qwt 5.1.1 (http://qwt.sourceforge.net)
* QT 5.3 (http://qt-project.org/qt5)
* RandomLib (http://randomlib.sourceforge.net)
* Protocol Buffers Library (https://developers.google.com/protocol-buffers/)
* QtLua 2.0 (Customized version Found in dependencies folder, in TerraME workspace)
* QtLua-Extras (https://github.com/gqueiroz/qtluae)

<a name='Mac-Environment'/>
## Mac OSX environment

To build TerraME in Mac OSX environment, first, you must install the Xcode software (found in AppStore) and the Xcode command-line tools (https://developer.apple.com/downloads/index.action?=command%20line%20tools). Most of the dependencies can be found in the MacPorts (https://www.macports.org) repository, thus you can install them by this way (and we strongly encourage it), or you can download and build them manually. In this tutorial, we will use the libraries found in MacPorts repository whenever possible.

Thus, the steps to build TerraME on Mac OSX are: 

1. Install Xcode;
2. Install Xcode command line tools;
3. Install MacPorts;
4. Through the following command, install Lua language and libraries:
`sudo port install lua`;
5. Build and install TerraLib 4.2. If you prefer, the compiled binaries of TerraLib for Mac OSX 10.9 or greater can be found in (https://drive.google.com/open?id=0B_6-KQGSEgMVenhpVFA3S2ZWNVk&authuser=0). Just copy the contents of the folder 'include' to '/usr/local/include' and the contents of the folder 'lib' to the folder '/usr/local/lib'.
6. Through the following command, install mysql: `sudo port install mysql56+server`;
7. Through the following command, install libJpeg: `sudo port install jpeg`;
8. Through the following command, install Qt5: `sudo port install qt5-mac`;
9. Download qwt 6.1.1, available in http://sourceforge.net/projects/qwt/files/qwt/6.1.1/, build and install it. The instructions for building qwt 6.1.1 can be found in the file qwt-6.1.1/doc/html/qwtinstall.html, and in the web page http://qwt.sourceforge.net/qwtinstall.html;
10. Download RandomLib, available in http://sourceforge.net/projects/randomlib/files/distrib/, build and install it. The instructions for building RandomLib can be in the web page http://randomlib.sourceforge.net/html/install.html;
11. Through the following command, install Protocol buffers library and compiler: `sudo port install protobuf-cpp`;
12. The customized QtLua needed by TerraME can be found in TerraME workspace, in the folder terrame/dependencies/libqtlua-2.0. To build and install it, follow the steps above: 

    12.1. Set the cmake variable CMAKE_BUILD_TYPE to 'Release' and CMAKE_INSTALL_PREFIX to the path where you want to install the QtLua Library. It can be done through the CMake User Interface or through the command line, when you run the cmake. The cmake sources (CMakeLists.txt) of QtLua can be found in the folder root folder libqtlua-2.0/. Thus, the command to set these variables and run cmake through the command line is: `cmake -DCMAKE_BUILD_TYPE:STRING="Release" -DCMAKE_INSTALL_PREFIX:PATH="<path_to_install_destination>" <path_to_qtluae_cmake_sources>`;

    12.2. Build QtLua library using `make`;

    12.3. Install QtLua library through the command `make install`.

13. The QtLua-extras library can be found in the github repository https://github.com/gqueiroz/qtluae. Download it, build and install through the following steps:

    13.1. Set the cmake variable CMAKE_BUILD_TYPE to 'Release' and CMAKE_INSTALL_PREFIX to the path where you want to install QtLua-extras. It can be done through the CMake User Interface or through the command line, when you run the cmake. The cmake sources (CMakeLists.txt) of QtLua-extras can be found in the folder qtluae/build/cmake. Thus, the command to set these variables and run cmake through the command line is: `cmake -DCMAKE_BUILD_TYPE:STRING="Release" -DCMAKE_INSTALL_PREFIX:PATH="<path_to_install_destination>" <path_to_qtluae_cmake_sources>`;

    13.2. Build QtLua-extras using `make`;

    13.3. Install QtLua-extras through the command `make install`.

14. After the installation of all the dependencies, you must generate the builder for building TerraME through cmake and then build it. Follow the steps bellow:
    
    14.1. Generate the builder for building TerraME. The default builder is "Unix Makefile", but you can chose another builder through the option -G. In this tutorial, we will use the default option. Thus, to generate the Makefile, execute the command `cmake <path_to_TerraME_cmake_sources>`.
    
    14.2. Build TerraME using `make`.
15. After TerraME is successfully built, you must set some environment variables needed to run TerraME. Open the file "~/.profile" (if it does not exist, create it) and add set the environment variables through the following code:

``` shell
    TME_PATH=<path_to_TerraME_bin_folder>
    PATH=$PATH:$TME_PATH
    DYLD_FRAMEWORK_PATH=$DYLD_FRAMEWORK_PATH:<path_to_qwt_library>
    DYLD_LIBRARY_PATH=$DYLD_LIBRARY_PATH:<path_to_QtLua_library>:<path_to_QtLua-extras_folder>
    export TME_PATH PATH DYLD_FRAMEWORK_PATH DYLD_LIBRARY_PATH
```
The TME_PATH variable is used by TerraME to find it's Lua sources. The variable PATH is used by the system to find the TerraME executable, when it is called from any other folder or program. The variable DYLD_FRAMEWORK_PATH is used by the system to found qwt framework and others frameworks and link it with TerraME when executing it. Thus, if Qt or any other framework used by TerraME is installed in a folder that is not the system default, you must add its path to this variable. The variable DYLD_LIBRARY_PATH is used by the system to find any library that is not installed in the system's default folder. Thus, if you install any other dependence in a folder that is not the system's default, you must add its path to this variable.  

After these steps, if the building and configuration processes were sucessful, TerraME must execute without problems in the command line.