Welcome to the ZLMediaKit wiki!

1、获取代码
请不要使用github 下载zip包的方式下载源码，务必使用git克隆ZLMediaKit的代码，因为ZLMediaKit依赖于第三方代码，zip包不会下载第三方依赖源码，你可以这样操作：

#国内用户推荐从同步镜像网站gitee下载 
git clone --depth 1 https://gitee.com/xia-chu/ZLMediaKit
cd ZLMediaKit
#千万不要忘记执行这句命令
git submodule update --init
2、强烈推荐
如果你是位新手，强烈建议使用ubuntu16或更新版本编译ZLMediaKit，macOS是次选推荐平台，最不推荐的是centos6.*或windows平台。

zlmediakit已上架vcpkg，便捷安装请参考[vcpkg安装zlmediakit](https://github.com/ZLMediaKit/ZLMediaKit/wiki/vcpkg%E6%96%B9%E5%BC%8F%E5%AE%89%E8%A3%85zlmediakit)

3、编译器
3.1、编译器版本要求
ZLMediaKit采用了C++11的语法和库，要求编译器支持完整的C++11标准，亦即：

linux上要求gcc 版本 >= 4.8(4.7应该也能支持)
macOS上clang >= ???（我也不知道，估计大部分不会遇到这个问题）
windows 上visual stuido >= 2015(vs2013某些版本也能编译通过，如果怕麻烦建议直接vs2017)
3.2、安装编译器
如果你是debian系操作系统(包括ubuntu系用户)，一般自带的gcc版本够新，你可以这样安装gcc编译器：

sudo apt-get install build-essential
如果你是centos7或以上用户，你可以这样安装gcc编译器：

sudo yum -y install gcc
sudo yum -y install gcc-c++
如果你是centos6.*用户，你可以这样安装gcc编译器：

sudo yum install centos-release-scl -y
sudo yum install devtoolset-4-toolchain -y
#切换到高版本gcc
scl enable devtoolset-4 bash
如果你是macOS用户，你直接安装xcode即可。

如果你是windows用户，推荐安装vs2017或以上。

4、cmake
ZLMediaKit采用cmake来构建项目，通过cmake才能生成Makefile(或Xcode/VS工程)，所以必须先安装cmake才能完成后续步骤。

如果你是debian系操作系统(包括ubuntu系用户)，一般自带的cmake版本够新，你可以这样安装cmake

sudo apt-get install cmake
如果你是centos7或以上用户，你也许可以这样安装cmake:

sudo yum -y install cmake
如果你是centos6.*用户，那么你需要下载新版本的cmake源码然后编译安装cmake

wget https://github.com/Kitware/CMake/releases/download/v3.17.0-rc3/cmake-3.17.0-rc3.tar.gz
tar -xvf cmake-3.17.0-rc3.tar.gz
cd cmake-3.17.0-rc3
./configure
make -j4
sudo make install
如果你是macOS用户，你可以这样安装cmake:

brew install cmake
如果你是windows用户，并且vs版本为2017及以上，你不用单独安装cmake，否则你需要安装cmake-gui:

#安装win64版本cmake
https://github.com/Kitware/CMake/releases/download/v3.17.0-rc3/cmake-3.17.0-rc3-win64-x64.zip

#安装win32版本cmake
https://github.com/Kitware/CMake/releases/download/v3.17.0-rc3/cmake-3.17.0-rc3-win32-x86.zip
5、依赖库
5.1、依赖库列表
ZLMediaKit可选依赖一些第三方库，这些库都不是必选的；在构建ZLMediaKit时，cmake能查找系统路径中的这些库，并根据安装情况选择是否开启相关特性，你可以选择安装这些依赖并启用相关特性：

openssl

flash player在播放rtmp时，采用的是复杂握手模式，如果不安装该库，flash player将播放不了zlmediakit 提供的rtmp url.

同时ZLMediaKit的https/rtsps/webrtc相关功能需要使用openssl才能开启。

ffmpeg

zlmediakit可以通过fork ffmpeg进程的方式实现多种协议的拉流，编译时不需要安装FFmpeg。

sdl、avcodec、avutil

这3个库供ZLMediaKit的test_player测试程序使用，你通常不需要安装这3个库。

5.2、安装依赖库
Debian系(包括ubuntu）系统下安装依赖的方法：

#除了openssl,其他其实都可以不安装
sudo apt-get install libssl-dev
sudo apt-get install libsdl-dev
sudo apt-get install libavcodec-dev
sudo apt-get install libavutil-dev
sudo apt-get install ffmpeg
centos6.*的用户可以参考该[文章](https://blog.51cto.com/mengix/2452395)

macOS/ce