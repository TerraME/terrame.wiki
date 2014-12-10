# How to compile TerraME

This small tutorial is a guide that describes the steps to compile and configure TerraME from its source code. In all the systems, TerraME depends on the external packages and libraries listed bellow, that should be installed separately:

* lua 5.2 (www.lua.org)
* TerraLib 4.2 (www.terralib.org)
* MySQL 5.0 or greater
* libJpeg
* Qwt 5.1.1 (http://qwt.sourceforge.net)
* QT 5.3
* RandomLib (
* Protocol Buffers Library
* QtLua 2.0 (Customized version Found in dependencies folder, in TerraME workspace)
* QtLua-Extras (https://github.com/gqueiroz/qtluae)

<a name='Mac-Environment'/>
## Mac OSX environment

To compile TerraME in Mac OSX environment, first, you must install the Xcode software (found in AppStore) and the Xcode command-line tools (https://developer.apple.com/downloads/index.action?=command%20line%20tools). Most of the dependencies can be found in the MacPorts (https://www.macports.org) repository, thus you can install them by this way (and we strongly encourage this), or you can download and compile them manually. In this tutorial, we will use the libraries found in MacPorts repository whenever possible.

Thus, the steps to compile TerraME on Mac OSX are: 

1. Install Xcode;
2. Install Xcode command line tools;
3. Install MacPorts;
4. Through the following command, install Lua language and libraries:
`sudo port install lua`
5. Compile and install TerraLib 4.2. If you prefer, a compiled TerraLib can be found in **(Put the address here)**. Just copy the contents of the folder 'include' to '/usr/local/include' and the contents of the folder 'lib' to the folder '/usr/local/lib';
6. Through the following command, install mysql: `sudo port install mysql56+server`
7. Through the following command, install libJpeg: `sudo port install jpeg`
8. Through the following command, install Qt5: `sudo port install qt5-mac`
9. Download qwt 6.1.1, available at http://sourceforge.net/projects/qwt/files/qwt/6.1.1/, compile and install it. The instructions for compiling qwt 6.1.1 can be found in the file qwt-6.1.1/doc/html/qwtinstall.html, and in the web page http://qwt.sourceforge.net/qwtinstall.html.
10. .....