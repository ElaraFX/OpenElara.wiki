windows10 64x

http://rendease.com/#download  
http://download.qt.io/archive/qt/5.5/5.5.0/single/qt-everywhere-opensource-src-5.5.0.zip
http://download.qt.io/archive/vsaddin/qt-vs-addin-1.2.5.exe
http://downloads.activestate.com/ActivePython/releases/3.5.3.3505/ActivePython-3.5.3.3505-win64-x64-402859.exe

qt-everywhere-opensource-src-5.5.0\qtbase\mkspecs\common\msvc-desktop.conf

修改第31 到 33处的三个MD到MT

QMAKE_CFLAGS_RELEASE = -O2 -MT

QMAKE_CFLAGS_RELEASE_WITH_DEBUGINFO += -O2 -MT -Zi

QMAKE_CFLAGS_DEBUG = -Zi -MTd

使用VS2010提供的命令行工具 "Visual Studio x64 Win64 命令提示(2010)"  

configure -confirm-license -opensource -platform win32-msvc2010 -debug-and-release -static -prefix "D:\qt-static" -qt-sql-sqlite -qt-sql-odbc -plugin-sql-sqlite -plugin-sql-odbc -qt-zlib -qt-libpng -qt-libjpeg -opengl desktop -qt-freetype -no-qml-debug -no-angle -nomake tests -nomake examples -skip qtwebkit

nmake

一个小时左右

nmake install

6分钟左右
