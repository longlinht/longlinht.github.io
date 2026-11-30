---
layout: post
cover: false
title:  C++ 中的 const：哪里该加，为什么要加
date:   2011-01-14 22:00:00
tags: machine
subclass: 'post tag-machine'
categories: 'hetao'
chinese: true
---

读了一阵子 Java 之后，再回头去看节点程序的 C++ 代码，第一个感觉是：**`const` 真多**。参数里有、成员函数后面有、指针前后都有。Java 里几乎不用考虑这些（`final` 用得也不多），C++ 里却到处都是。查了些资料，把 `const` 的几种用法整理一下。

#### 1. const 变量

最简单的用法，代替 `#define` 定义常量：

```cpp
const int kMaxRetry = 3;
const char* const kLogFile = "/var/log/render_agent.log";
```

和 `#define` 比，`const` 常量有类型、有作用域，调试时也能看到名字。

#### 2. const 和指针：从右往左读

这是最容易绕晕的地方。记住一个办法：**从变量名开始，从右往左读**。

```cpp
const char* p1;        // p1 是指针，指向 const char   -> 不能通过 p1 改内容
char const* p2;        // 和上面完全一样
char* const p3 = buf;  // p3 是 const 指针，指向 char  -> p3 不能再指向别处
const char* const p4 = buf;  // 两个都不能改
```

简单说：`const` 在 `*` 左边，修饰的是指向的东西；在 `*` 右边，修饰的是指针本身。

#### 3. const 引用参数

节点程序里大量函数是这样声明的：

```cpp
void SendStatus(const std::string& nodeName, const TaskInfo& task);
```

为什么不直接传 `std::string`？因为传值会拷贝一份，`TaskInfo` 这种大对象拷贝代价不小。传引用避免拷贝，再加上 `const` 告诉调用者"我不会改你的东西"。

规则大概是：

- `int`、`double`、指针这种小类型，直接传值；
- 类对象，只读的话传 `const&`；
- 需要在函数里修改并带回去的，传非 const 引用或指针。

另外，`const&` 参数还能接收临时对象：

```cpp
SendStatus("render-01", task);   // "render-01" 会构造一个临时 std::string
```

如果参数是 `std::string&`（没有 const），这行就编译不过，因为非 const 引用不能绑定到临时对象上。

#### 4. const 成员函数

```cpp
class TaskInfo {
public:
    int GetProgress() const { return progress_; }
    void SetProgress(int p) { progress_ = p; }
private:
    int progress_;
};
```

函数后面的 `const` 表示"这个函数不会修改对象的成员"。它的实际作用在于：**const 对象只能调用 const 成员函数**。

```cpp
void Report(const TaskInfo& task) {
    int p = task.GetProgress();   // OK
    task.SetProgress(100);        // 编译错误
}
```

我一开始写了个 getter 忘了加 `const`，结果在一个接收 `const TaskInfo&` 的函数里调不了，编译器报了一大串错误，看了半天才明白。所以**不修改成员的函数，一律加 `const`**。这叫"const 正确性"，一旦有一处不加，就会像传染一样逼得调用它的地方也没法用 const。

#### 5. mutable

有时候一个函数逻辑上是只读的，但内部需要改一点东西，比如缓存、计数、互斥锁：

```cpp
class NodeStatus {
public:
    std::string ToString() const {
        if (!cacheValid_) {
            cache_ = BuildString();   // 修改了成员
            cacheValid_ = true;
        }
        return cache_;
    }
private:
    mutable std::string cache_;
    mutable bool cacheValid_;
};
```

被 `mutable` 修饰的成员，在 const 成员函数里也可以修改。不过要克制，只用在确实不影响对象"外在状态"的地方。

#### 6. 按 const 重载

同一个函数可以有 const 和非 const 两个版本，最常见的是 `operator[]`：

```cpp
class TaskList {
public:
    Task& operator[](size_t i) { return tasks_[i]; }
    const Task& operator[](size_t i) const { return tasks_[i]; }
private:
    std::vector<Task> tasks_;
};
```

const 对象调用时走第二个，返回 const 引用，就不会被外面改掉。`std::vector` 自己也是这么做的。

#### 关于 const_cast

C++ 提供了 `const_cast` 去掉 const，但能不用就不用。修改一个本来就定义为 const 的对象，是未定义行为。我们代码里唯一见到的用法是调用一个老的 C 接口，参数没写 const 但其实不会修改内容。类型转换准备之后单独写一篇。

#### 小结

- 指针和 const：从右往左读；
- 只读的对象参数，用 `const&`；
- 不修改成员的函数，加 `const`；
- `mutable` 和 `const_cast` 少用。

Java 里没人逼你考虑这些，C++ 里 `const` 却是把"这个东西能不能改"写进类型里，让编译器帮你检查。刚开始觉得啰嗦，读多了反而觉得，看一个函数的签名就能知道很多信息。
