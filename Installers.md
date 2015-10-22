# Mac

* Untar tar.gz of the previous version
* Copy the new `terrame` executable to `terrame/bin`
* In the directory `terrame/bin` run:
```sh
install_name_tool -change /usr/local/lib/libterralib.dylib @executable_path/../lib/libterralib.dylib terrame
install_name_tool -change /opt/local/lib/libjpeg.9.dylib @executable_path/../lib/libjpeg.9.dylib terrame 
install_name_tool -change qwt.framework/Versions/6/qwt @executable_path/../lib/qwt terrame
install_name_tool -change /opt/local/lib/liblua.dylib @executable_path/../lib/liblua.dylib terrame
install_name_tool -change /opt/local/lib/libprotobuf.8.dylib @executable_path/../lib/libprotobuf.8.dylib terrame
install_name_tool -change /usr/lib/libc++.1.dylib @executable_path/../lib/libc++.1.dylib terrame
install_name_tool -change /usr/lib/libSystem.B.dylib @executable_path/../lib/libSystem.B.dylib terrame
install_name_tool -change /opt/local/Library/Frameworks/QtNetwork.framework/Versions/5/QtNetwork /usr/local/opt/qt5/lib/QtNetwork.framework/QtNetwork terrame
install_name_tool -change /opt/local/Library/Frameworks/QtCore.framework/Versions/5/QtCore /usr/local/opt/qt5/lib/QtCore.framework/QtCore terrame
install_name_tool -change /opt/local/Library/Frameworks/QtGui.framework/Versions/5/QtGui /usr/local/opt/qt5/lib/QtGui.framework/QtGui terrame
install_name_tool -change /opt/local/Library/Frameworks/QtWidgets.framework/Versions/5/QtWidgets /usr/local/opt/qt5/lib/QtWidgets.framework/QtWidgets terrame
```
* Copy the content of `src/lua` folder to `terrame/bin/lua`
* Copy `src/base` folder to `terrame/bin/packages`
* Remove `terrame/bin/packages/base/snapshots/*`
* Copy `src/luadoc` folder to `terrame/bin/packages`
* Copy `libqtluae.0.1.dylib` to `terrame/bin`
* Update link `qtluae.so` to `libqtluae.0.1.dylib` in `terrame/bin`
* Tar again with the new version name.