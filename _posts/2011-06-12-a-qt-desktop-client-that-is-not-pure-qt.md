---
layout: post
cover: false
title:  开始做云渲染客户端：一个"不纯"的 Qt 程序
date:   2011-06-12 21:30:00
tags: machine
subclass: 'post tag-machine'
categories: 'hetao'
chinese: true
---

好久没更新博客了。上半年一直在补 C++ 和 Qt 的基础，最近终于有了一个可以真正用上的项目：公司开始做**云渲染客户端**。

#### 为什么要做一个客户端

这一年公司在考虑把渲染从自建的渲染农场搬到云上。渲染农场是在机房里摆一排机器，用户的任务交过来，我们的集群管理软件负责调度；搬到云上之后，用户不需要关心任务在哪台机器上跑，只需要把任务交上来、等着拿结果。

这样就需要在用户的电脑上有一个程序，帮用户把"一个 3ds Max 或 Maya 的场景"变成"一个可以在云端渲染的任务"。这就是我们要做的客户端，它主要跑在 Windows 桌面上，要做的事情大致有：

- 用户登录自己的云渲染账户；
- 收集用户要渲染的场景文件，以及场景用到的贴图、材质等文件；
- 对任务做预处理，整理成云端能直接渲染的格式；
- 把任务和文件上传到云端和客户端之间的数据中心；
- 显示任务状态：排队中、正在渲染、渲染完成……
- 渲染完成后，直接在客户端里把结果下载回来。

一个场景动辄几百个文件、几个 G，同一个场景改一点又要重新提交，所以客户端很大一部分工作其实是**管理文件**：哪些文件已经传过了、哪些改过了、结果文件放在哪里。说它是一个带界面的文件管理系统也不为过。

#### 技术选型：界面用 Qt，其他用 C++ 库

客户端没有直接用 Win32 API 或 MFC 来写界面，而是用了 **Qt**。原因大概有几个：

- Qt 写界面比 MFC 省事得多，布局、信号槽、样式都很方便；
- 团队里已经有人熟悉 Qt，我上半年也正好在学；
- 以后如果要出 Mac 版，Qt 是跨平台的。

但它并不是一个"纯 Qt"程序。除了界面，还用到了：

- **Boost**：文件系统操作、线程、一些常用的工具类；
- **文件差分**相关的库：计算两个版本文件的差异，只上传改动的部分；
- **上传下载**相关的库：大文件的分块传输、断点续传。

这些库都是标准 C++ 写的，和 Qt 没有关系。所以我们在结构上分了两层：

```
界面层（Qt）：窗口、任务列表、设置、登录……
    |
核心层（标准 C++ + Boost + 第三方库）：任务打包、文件差分、上传下载……
```

核心层尽量不依赖 Qt，两层之间在边界上做类型转换。这样核心层的代码可以单独写测试，以后也方便复用。

#### 开发环境

- Windows XP / Windows 7；
- Visual Studio 2008，装了 Qt 的 Visual Studio Add-in；
- Qt 4.7；
- Boost 1.46。

工程文件用 qmake 的 `.pro` 维护，再用 `qmake -tp vc` 生成 VS 的工程文件。这样增删文件只改 `.pro`，不用在 VS 里点来点去。

#### 第一个坑：Boost 和 Qt 的 signals 关键字冲突

刚把 Boost 引进来，编译就报了一大堆莫名其妙的语法错误，位置都在 Boost 的头文件里。查了半天才知道：Qt 为了让我们能写 `signals:`、`slots:`、`emit`，把它们定义成了宏，而 Boost.Signals 的代码里正好有名为 `signals` 的命名空间，被 Qt 的宏一替换，就全乱了。

解决办法是在 `.pro` 里加上：

```
CONFIG += no_keywords
```

这样 Qt 就不再定义这几个小写的宏，我们自己的代码改用大写的版本：

```cpp
class TaskPanel : public QWidget {
    Q_OBJECT
public:
    explicit TaskPanel(QWidget* parent = 0);

Q_SIGNALS:
    void taskSubmitted(const QString& taskId);

private Q_SLOTS:
    void onSubmitClicked();
};

// 发信号
Q_EMIT taskSubmitted(id);
```

写起来稍微丑一点，但一劳永逸。

#### 第二个坑：加了 Q_OBJECT 之后链接报错

给一个类加上 `Q_OBJECT` 宏之后，链接时报：

```
error LNK2001: unresolved external symbol "public: virtual struct QMetaObject const * __thiscall TaskPanel::metaObject(void)const"
```

原因是带 `Q_OBJECT` 的类需要 moc（Qt 的元对象编译器）生成一个 `moc_xxx.cpp`，而 VS 工程是之前生成的，不知道这个文件需要 moc。重新跑一次 qmake 生成工程文件就好了。以后凡是新加或去掉 `Q_OBJECT`，都要记得重新跑 qmake。

#### 接下来

客户端刚刚起步，第一步是把界面框架和核心层的接口定下来。这个项目接下来应该会做很长一段时间，碰到的问题我会陆续记在这里，下一篇想先写一个已经让我头疼了好几天的问题：**中文路径**。
