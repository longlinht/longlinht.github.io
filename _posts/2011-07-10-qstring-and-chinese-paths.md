---
layout: post
cover: false
title:  QString 与中文路径：在 Qt、Boost 和 Windows API 之间传字符串
date:   2011-07-10 22:00:00
tags: machine
subclass: 'post tag-machine'
categories: 'hetao'
chinese: true
---

客户端要处理的是用户电脑上的场景文件，而国内用户的路径里有中文实在太常见了：

```
D:\项目\某小区样板间\客厅_最终版.max
```

上一篇说过，我们的客户端界面用 Qt，核心层用标准 C++ 和 Boost，有些地方还要直接调 Windows API。一个文件路径要在这几者之间传来传去，只要有一个环节转换错了，中文就变成问号或者乱码，文件自然也就打不开了。这几个星期在这上面花了不少时间，总结一下。

#### 先搞清楚各自用的是什么编码

| 谁 | 字符串类型 | 编码 |
|---|---|---|
| Qt | `QString` | UTF-16 |
| Windows 宽字符 API（`CreateFileW` 等） | `wchar_t*` | UTF-16 |
| Windows 窄字符 API（`CreateFileA` 等） | `char*` | 系统当前代码页，简体中文系统上是 GBK |
| `std::string` | `char` | 它本身不管编码，看你往里放的是什么 |
| `std::wstring` | `wchar_t` | Windows 上是 UTF-16 |

结论很明显：**在 Windows 上，路径一律用宽字符（UTF-16）传递**，`QString` 和 `std::wstring` 之间是同一种编码，转换不会丢东西。

#### 第一个错误：toStdString()

我最开始是这么把路径交给核心层的：

```cpp
std::string path = fileName.toStdString();   // 中文变成了 ???
```

Qt 4 的 `toStdString()` 内部用的是 `toAscii()`，默认按 Latin-1 转换，中文字符根本表示不了，直接变成问号。

正确的做法是转成宽字符串：

```cpp
std::wstring path = fileName.toStdWString();
```

或者直接拿到 UTF-16 的指针，交给 Windows 宽字符 API：

```cpp
HANDLE h = CreateFileW(reinterpret_cast<const wchar_t*>(fileName.utf16()), ...);
```

#### 和 Boost.Filesystem 打交道

核心层里文件操作用的是 Boost.Filesystem。Boost 1.46 开始默认使用 v3 版本，它的 `path` 在 Windows 上内部就是用 `wchar_t` 存储的，所以只要用 `std::wstring` 构造，中文路径完全没问题：

```cpp
boost::filesystem::path scene(fileName.toStdWString());
if (boost::filesystem::exists(scene)) {
    boost::uintmax_t size = boost::filesystem::file_size(scene);
    ...
}
```

反过来，把 Boost 的路径交回给界面显示：

```cpp
QString display = QString::fromStdWString(scene.wstring());
```

**要避免的是 `scene.string()`**：它会把路径转成系统代码页的窄字符串，在中文系统上恰好能用，换到一台英文系统的机器上就出问题。

#### 一个链接错误：wchar_t 的设置

第一次用 `toStdWString()` 时，链接报了找不到这个函数的错误。原因是 VS 工程里有一个选项"将 wchar_t 视为内置类型"（`/Zc:wchar_t`），Qt 库编译时的设置和我们工程的设置不一致，导致函数签名对不上。把两边改成一致就好了。如果碰到 `toStdWString`、`fromStdWString` 链接失败，先查这个。

#### 只能用窄字符的地方：toLocal8Bit()

有些第三方库只提供 `char*` 的接口，内部调用的是 Windows 的 A 版 API。这种情况只能转成系统代码页：

```cpp
QByteArray local = fileName.toLocal8Bit();
someLibOpen(local.constData());
```

在简体中文系统上会转成 GBK，常用中文没问题。但如果路径里有当前代码页表示不了的字符（比如日文、繁体里的个别字），一样会出错。所以我们的原则是：**能用宽字符接口的，绝不用窄字符接口**，实在没办法的第三方库，就在文档里注明这个限制。

#### 另一个坑：源代码里的中文

除了用户的路径，界面上我们自己写的中文提示也出过乱码：

```cpp
label->setText("正在上传");   // 显示乱码
```

VS 保存源文件默认用的是 GBK，而 Qt 4 把 `const char*` 转成 `QString` 时默认按 Latin-1 解读，于是就乱了。几种解决办法：

```cpp
// 1. 明确告诉 Qt 这是本地编码
label->setText(QString::fromLocal8Bit("正在上传"));

// 2. 在 main 里设置一次，之后 tr() 都按 GBK 解读
QTextCodec::setCodecForTr(QTextCodec::codecForName("GBK"));
label->setText(tr("正在上传"));
```

我们最后选的做法是：**源代码里只写英文，所有界面文字都包在 `tr()` 里，中文放到 Qt Linguist 的翻译文件中**。一开始觉得麻烦，但源代码里不再有中文，也就不用再关心源文件的编码，以后要出英文版也只是多一个翻译文件的事。

#### 小结

- 在 Windows 上，路径全程用 UTF-16：`QString` ↔ `std::wstring` ↔ Windows 宽字符 API ↔ Boost.Filesystem v3；
- 不要用 `toStdString()` 和 `path::string()` 处理路径；
- 只能用窄字符的接口，用 `toLocal8Bit()`，并清楚它的局限；
- 界面文字用 `tr()` 加翻译文件，源代码里不写中文。

现在测试时我都会专门建一个带中文、带空格、路径很深的目录来放场景文件，很多问题一下子就暴露出来了。
