---
layout: post
cover: false
title:  从 C++ 到 Java：几个需要转过来的弯
date:   2011-01-09 22:10:00
tags: machine
subclass: 'post tag-machine'
categories: 'hetao'
chinese: true
---

写了三个月 GWT，其实一直在写 Java，只不过是"被编译成 JavaScript 的 Java"。最近开始认真读调度程序的代码，那是真正跑在 JVM 上的 Java。大学里学的主要是 C/C++，Java 只是选修过，所以读的时候总是不自觉地拿 C++ 去套，结果好几次理解错。把这几个"弯"记一下。

#### 1. Java 里的"引用"更像 C++ 的指针

Java 里除了 `int`、`long`、`boolean` 这些基本类型，其他变量存的都是对象的引用。但这个"引用"和 C++ 的引用 `&` 不一样，它更像一个**不能做指针运算的指针**：可以是 `null`，可以重新指向别的对象。

```java
Node a = new Node("render-01");
Node b = a;           // b 和 a 指向同一个对象，并没有拷贝
b.setName("render-02");
System.out.println(a.getName());   // render-02
```

在 C++ 里 `Node b = a;` 会调用拷贝构造函数，得到一个新对象；在 Java 里只是多了一个指向同一对象的变量。

#### 2. 参数传递永远是"传值"

既然对象都是引用，我一开始以为 Java 是"传引用"。其实不是，Java 只有传值——传的是**引用的值**（也就是指针的拷贝）。所以：

```java
void swap(Node x, Node y) {
    Node tmp = x;
    x = y;
    y = tmp;     // 只交换了函数内部的两个局部变量
}
```

调用完 `swap(a, b)`，外面的 `a`、`b` 完全不变。但如果在函数里调用 `x.setName(...)`，外面是能看到变化的，因为改的是同一个对象。用 C++ 的话说，相当于参数是 `Node*`，而不是 `Node*&`。

#### 3. `==` 和 `equals()`

C++ 里比较两个 `std::string` 用 `==` 就行。Java 里 `==` 比较的是**两个引用是不是指向同一个对象**，比较内容要用 `equals()`：

```java
String s1 = new String("idle");
String s2 = new String("idle");
s1 == s2;          // false
s1.equals(s2);     // true
```

更坑的是下面这个，调度程序里正好有用 `Integer` 当任务 ID 的地方：

```java
Integer a = 100, b = 100;
a == b;            // true
Integer c = 1000, d = 1000;
c == d;            // false
```

因为 Java 会缓存 -128 到 127 的 `Integer` 对象，小数字恰好是同一个对象，大数字就不是了。测试时 ID 都很小一切正常，到了线上 ID 变大就出问题。**比较对象一律用 `equals()`**。

#### 4. 没有析构函数，资源要自己在 finally 里释放

C++ 里我们习惯用析构函数释放资源（RAII），对象离开作用域就自动关文件、释放锁。Java 有垃圾回收，内存不用管了，但**垃圾回收什么时候发生是不确定的**，`finalize()` 也不保证会被调用。所以文件、Socket、数据库连接这些资源，必须手动关：

```java
FileInputStream in = null;
try {
    in = new FileInputStream(configPath);
    // 读配置
} finally {
    if (in != null) {
        try {
            in.close();
        } catch (IOException e) {
            // 记录日志
        }
    }
}
```

写起来比 C++ 啰嗦不少，但读调度程序时发现，凡是和节点通信的 Socket 都是这么处理的，漏了就会出现连接泄漏。

#### 5. 受检异常

C++ 的异常可以抛也可以不管。Java 有"受检异常"（checked exception），比如 `IOException`，要么 `catch`，要么在方法签名里 `throws` 声明，否则编译不过。

一开始觉得很烦，后来觉得也有好处：一看方法签名就知道它可能出什么错。不过也见过项目里有人图省事写成这样：

```java
try {
    ...
} catch (Exception e) {
}
```

异常被悄悄吞掉，出了问题什么日志都没有。同事说这是最不应该写的代码之一，我也记住了。

#### 6. 一个文件一个公共类，没有头文件

Java 没有头文件，没有 `#include`，也就没有前向声明、头文件保护这些事。一个 `.java` 文件只能有一个 `public` 类，类名和文件名一致，包名和目录结构一致。刚从 C++ 过来，觉得清爽了很多。

#### 小结

用一句话概括：**Java 的对象变量是"受保护的指针"，内存不用管了，但资源要自己管**。把这几个弯转过来之后，再读调度程序的代码顺畅多了。下一篇记一下读调度程序时碰到的另一块：集合和多线程。
