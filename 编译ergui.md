
# ergui 依赖库  

1. Elara SDK (渲染核心库)  
http://rendease.com/#download 

2. Qt 5.5.0 源代码  
需要静态编译， 这样在不同的系统上不会起冲突   
http://download.qt.io/archive/qt/5.5/5.5.0/single/qt-everywhere-opensource-src-5.5.0.zip

3. Qt For VS插件  
用VS编译Qt  
http://download.qt.io/archive/vsaddin/qt-vs-addin-1.2.5.exe  

4. Python  
编译Qt需要依赖Python  
http://downloads.activestate.com/ActivePython/releases/3.5.3.3505/ActivePython-3.5.3.3505-win64-x64-402859.exe  

# 静态编译Qt
1. 安装ActivePython 3.5.3  

2. 修改配置文件  
qt-everywhere-opensource-src-5.5.0\qtbase\mkspecs\common\msvc-desktop.conf  
修改第(**31行到33行**)的三个MD到MT  
```
QMAKE_CFLAGS_RELEASE = -O2 -MT
QMAKE_CFLAGS_RELEASE_WITH_DEBUGINFO += -O2 -MT -Zi
QMAKE_CFLAGS_DEBUG = -Zi -MTd
```  

3. 配置编译Qt选项  
使用VS2010提供的命令行工具 "Visual Studio x64 Win64 命令提示(2010)"  
修改下面命令行里的"D:\qt-static"为自己Qt静态库想放的位置
```
configure -confirm-license -opensource -platform win32-msvc2010 -debug-and-release -static -prefix "D:\qt-static" -qt-sql-sqlite -qt-sql-odbc -plugin-sql-sqlite -plugin-sql-odbc -qt-zlib -qt-libpng -qt-libjpeg -opengl desktop -qt-freetype -no-qml-debug -no-angle -nomake tests -nomake examples -skip qtwebkit
```  

4. 编译Qt(一个小时左右)  
```
nmake  
```  

5. 安装Qt静态库到"D:\qt-static"(6分钟左右)  
```
nmake install  
```

# 编译ergui  

1. 安装VS Addin  

2. 设置Qt环境  
VS Menu => Qt5 => Qt Options => Qt Versions => Add ("D:\qt-static"目录)  

3. 打开ergui工程  
VS Menu => Qt5 => Open Qt Project File => "E:\T\OpenElara\ergui\ergui.pro"  
确认VS Menu => Qt5 => Qt Project Setting => Properties => Version = "qt-static"(设置Qt环境里起的名字)  

4. 添加依赖库  
C/C++ => 常规 => 附加包含目录 = E:\T\Elara_SDK_1_9_18\include  
链接器 => 输入 => 附加依赖项 = E:\T\Elara_SDK_1_9_18\lib\liber.lib  

5. 编译

# 编译erconsole  

1. 打开erconsole工程  
VS Menu => Qt5 => Open Qt Project File => "E:\T\OpenElara\erconsole\erconsole.pro"  

2. 添加依赖库  
C/C++ => 常规 => 附加包含目录 = E:\T\Elara_SDK_1_9_18\include  
链接器 => 输入 => 附加依赖项 = E:\T\Elara_SDK_1_9_18\lib\liber.lib  

# ergui 文件列表  
shaders  (Elara SDK/shaders里)  
1_High.preset  (OpenElara/ergui里)  
2_Normal.preset  (OpenElara/ergui里)  
3_Fast.preset  (OpenElara/ergui里)  
erconsole.exe  (OpenElara/erconsole/release里)  
ergui.exe  (OpenElara/ergui/release里)  
liber.dll  (Elara SDK/bin里)  
liber_shader.dll  (Elara SDK/bin里)  

