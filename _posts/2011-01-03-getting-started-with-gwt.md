---
layout: post
cover: false
title:  GWT 入门：用 Java 写网页界面
date:   2011-01-03 21:30:00
tags: machine
subclass: 'post tag-machine'
categories: 'hetao'
chinese: true
---

新年第一篇。去年 10 月入职以来，我手上主要的活儿就是管理界面——用户用来管理渲染节点、查看任务状态的那个网页。它是用 **GWT**（Google Web Toolkit）写的。这三个月一边改一边学，现在总算对它有了一个比较完整的认识，整理一下，也给自己打个基础。

#### GWT 是什么

一句话：**用 Java 写网页前端，再由 GWT 编译成 JavaScript**。

一开始我很难理解这件事。网页前端不就是 HTML + JavaScript 吗？为什么要绕一圈用 Java？后来想明白了几点：

- 我们公司后端（调度程序）本来就是 Java，前后端用同一种语言，很多数据类可以直接共用；
- Java 有静态类型，写错了编译期就能发现，不像 JavaScript 要跑起来才知道；
- 可以直接用 Eclipse 写代码、跳转、断点调试，对我们这种不太熟悉前端的人比较友好；
- 不同浏览器（尤其是 IE6/7 和 Firefox）之间的兼容问题，GWT 编译器帮你处理掉了大部分。

代价是：编译比较慢，而且写出来的"Java"并不是完整的 Java，后面会说。

#### 一个 GWT 项目长什么样

我们的项目结构大致是这样（包名做了简化）：

```
src/com/example/nodemanager/
    NodeManager.gwt.xml      // 模块定义
    client/                  // 会被编译成 JavaScript 的代码
        NodeManager.java     // 入口
    server/                  // 跑在服务器上的 Java 代码
war/
    NodeManager.html         // 宿主页面
    WEB-INF/web.xml
```

**模块文件** `NodeManager.gwt.xml` 告诉 GWT 这个模块依赖什么、入口类是哪个：

```xml
<module rename-to="nodemanager">
  <inherits name="com.google.gwt.user.User"/>
  <entry-point class="com.example.nodemanager.client.NodeManager"/>
</module>
```

**宿主页面** 就是一个普通的 HTML，里面引入编译出来的 `nodemanager.nocache.js`，再留几个空的 `div` 给 GWT 往里放东西。

**入口类** 实现 `EntryPoint` 接口，`onModuleLoad()` 相当于前端的 `main` 函数：

```java
public class NodeManager implements EntryPoint {

    public void onModuleLoad() {
        final FlexTable table = new FlexTable();
        table.setText(0, 0, "节点名");
        table.setText(0, 1, "状态");
        table.setText(0, 2, "当前任务");

        Button refresh = new Button("刷新");
        refresh.addClickHandler(new ClickHandler() {
            public void onClick(ClickEvent event) {
                // 向服务器请求最新的节点列表，下一篇细说
            }
        });

        RootPanel.get("nodeList").add(refresh);
        RootPanel.get("nodeList").add(table);
    }
}
```

写法和 Swing 很像：创建控件、加事件监听、放进容器。`RootPanel.get("nodeList")` 拿到的就是宿主页面里 `id="nodeList"` 的那个 `div`。

#### 开发模式和编译

GWT 有两种跑法：

- **开发模式（Development Mode）**：不编译成 JavaScript，浏览器装一个 GWT 插件，Java 代码直接在 JVM 里跑，改完代码刷新浏览器就能看到效果，还能在 Eclipse 里打断点。平时开发基本都用这个。
- **编译**：真正发布时才把 Java 编译成 JavaScript。GWT 会为每种浏览器（还有每种语言）各生成一份，叫 permutation，所以编译一次要好几分钟。

我刚开始不知道开发模式，每改一点就完整编译一次，一下午大半时间在等编译……被同事看到后才学会。

#### 踩过的几个坑

**1. client 包里不是完整的 Java。**

`client` 包下的代码最终要变成 JavaScript，所以只能用 GWT 模拟过的一部分 JDK 类。我第一次就在界面代码里用了 `String.format()` 来拼显示文字，开发模式下好好的，一编译就报错——GWT 不支持它。同理，`java.io`、反射、多线程这些在 client 里都用不了。

**2. 分清哪些代码跑在浏览器、哪些跑在服务器。**

`client` 包跑在浏览器里，`server` 包跑在服务器上。两边写的都是 Java，很容易混。比如想在界面上直接读一个配置文件，在 client 里是做不到的，必须通过请求让服务器去读。

**3. 界面上的数据都是"异步"来的。**

页面不能直接调用后端的方法拿数据，只能发请求、等回调。这一点刚开始最不习惯，下一篇专门写。

#### 小结

这三个月对 GWT 的理解，大概就是三句话：

1. 它是"用 Java 写，编译成 JavaScript"；
2. 代码要分清 client 和 server，client 里只能用部分 JDK；
3. 平时用开发模式调试，发布时再编译。

下一篇记一下 GWT 里前端和后端是怎么通信的，也就是 GWT RPC。
