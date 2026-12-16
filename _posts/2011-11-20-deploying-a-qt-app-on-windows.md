---
layout: post
cover: false
title:  在我的电脑上能跑：Qt 程序在 Windows 上的发布
date:   2011-11-20 21:40:00
tags: machine
subclass: 'post tag-machine'
categories: 'hetao'
chinese: true
---

客户端要准备给第一批用户试用了。在开发机上一切正常，把编译好的 exe 拷到一台干净的测试机上，双击——直接弹框报错。接下来几天几乎都在处理"在我的电脑上能跑，在别人的电脑上不能跑"的问题。整理一下，以后打包时照着检查。

#### 先用 Dependency Walker 看缺什么

第一个工具是 **Dependency Walker**（depends.exe）。把 exe 拖进去，它会列出程序依赖的所有 DLL，找不到的会标红。比一个个去猜要快得多。

#### 1. Qt 的 DLL

最容易想到的一类。我们用到了 Qt 的几个模块，就要带上对应的 DLL，放在 exe 旁边：

```
RenderClient.exe
QtCore4.dll
QtGui4.dll
QtNetwork4.dll
```

注意要拷 **Release 版** 的 DLL。Debug 版的文件名后面多一个 `d`（比如 `QtCored4.dll`），我第一次就把 Release 的 exe 和 Debug 的 DLL 混在一起拷了，结果还是提示找不到 DLL。

#### 2. Qt 的插件：图片显示不出来

DLL 拷齐了，程序能启动了，但任务详情里渲染结果的缩略图全是空白。开发机上明明好好的。

原因是 Qt 对 JPG、GIF 等图片格式的支持是以**插件**形式提供的，不在 `QtGui4.dll` 里。PNG 是内置的，所以界面上的图标都正常；渲染结果大多是 JPG，就显示不出来了。插件需要放在 exe 旁边的特定目录里：

```
RenderClient.exe
imageformats/
    qjpeg4.dll
    qgif4.dll
    qico4.dll
```

目录名必须是 `imageformats`，Qt 会在程序所在目录下按这个名字去找。如果想把插件放到别的位置，可以在 exe 旁边放一个 `qt.conf` 指定路径，或者在代码里调用 `QCoreApplication::addLibraryPath()`。

这个问题最隐蔽：程序不报错、不崩溃，只是图片不显示，而且在装了 Qt 的开发机上永远发现不了。

#### 3. VC 运行时：应用程序配置不正确

在一台 Windows XP 的测试机上，双击后弹出的是：

> 由于应用程序配置不正确，应用程序未能启动。重新安装应用程序可能会纠正这个问题。

这句话几乎没有任何有用的信息。查了一圈才知道是缺 VS2008 的 C++ 运行时（`msvcr90.dll`、`msvcp90.dll`）。VS2008 的运行时用的是 Windows 的 Side-by-Side 机制，不是把 DLL 拷到 exe 旁边那么简单，要配合 manifest 文件才能被正确加载。

解决办法有两种：

- 在安装程序里带上微软的 `vcredist_x86.exe`，安装时一起装上；
- 把 `Microsoft.VC90.CRT` 整个目录（里面有三个 DLL 和一个 manifest）拷到 exe 旁边，作为私有程序集。

我们最后选了第一种，比较省心。另外还要注意：**Qt 库、Boost 库和我们自己的程序，必须用同一个版本的 VS 编译**，否则会出现多个版本的运行时混在一起，问题更难查。

#### 4. Boost：尽量静态链接

Boost 大部分是纯头文件的，不需要带任何文件。但我们用到的 Filesystem、Thread 这几个是需要编译的库。Boost 在 VS 下会根据编译选项自动选择要链接的库，比如：

```
libboost_filesystem-vc90-mt-1_46.lib
```

前缀 `lib` 表示静态库。我们选择静态链接 Boost，这样就不用再额外带 Boost 的 DLL。要注意 `mt`、`gd`（调试版）这些后缀要和工程的运行时设置一致，否则会链接到错误的版本。

#### 5. 在干净的机器上测试

最后也是最重要的一条：**一定要在没有装过开发环境的干净系统上测试**。开发机上装了 Qt、装了 VS，环境变量 PATH 里有各种目录，缺什么都能自动找到，永远测不出问题。

我们现在准备了两台虚拟机，一台 Windows XP、一台 Windows 7，都是刚装好系统的状态，并做了快照。每次打包后先恢复快照，再安装测试。

#### 打包前的检查清单

- [ ] exe 是 Release 版；
- [ ] Qt 的 DLL 是 Release 版，模块齐全；
- [ ] `imageformats` 等插件目录已带上；
- [ ] VC 运行时已经包含在安装程序里；
- [ ] Boost 静态链接，没有额外依赖；
- [ ] 用 Dependency Walker 检查过一遍；
- [ ] 在干净的 XP 和 Win7 虚拟机上安装并运行过。

#### 小结

写代码只是做出一个程序的一部分，能在用户的电脑上顺利装上、跑起来，又是另一件事。这次也让我对 Windows 上 DLL 的加载方式、运行时库这些平时不太关心的东西有了一些了解。第一批用户试用的版本总算发出去了，接下来就看反馈了。
