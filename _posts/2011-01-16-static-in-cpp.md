---
layout: post
cover: false
title:  C++ 中的 static：一个关键字，几种意思
date:   2011-01-16 21:40:00
tags: machine
subclass: 'post tag-machine'
categories: 'hetao'
chinese: true
---

上一篇写了 `const`，这篇写另一个在节点程序里到处出现的关键字：`static`。Java 里的 `static` 意思比较单一，就是"属于类而不属于对象"。C++ 里的 `static` 却在不同位置有不同的意思，我一开始经常搞混。整理一下，大致有四种用法。

#### 1. 函数内的 static 局部变量：只初始化一次

```cpp
int NextTaskId() {
    static int id = 0;
    return ++id;
}
```

`id` 存在静态存储区，而不是栈上。它只在第一次执行到这一行时初始化一次，函数返回后也不会销毁，下次调用接着用上次的值。

注意：现在的 C++ 标准（C++03）没有规定多个线程同时第一次进入这个函数时会怎样，节点程序里有多线程，所以这种写法要小心，必要时自己加锁。

#### 2. 文件里的 static 全局变量/函数：只在本文件可见

```cpp
// agent_utils.cpp
static int g_retryCount = 0;

static bool IsValidPath(const std::string& path) {
    ...
}
```

这里的 `static` 和"存储在哪"无关，而是**链接属性**：这个变量/函数只在当前 `.cpp` 文件里可见，别的文件看不到，也不会和别的文件里同名的东西冲突。

项目大了之后，不同文件里各写一个叫 `IsValidPath` 的辅助函数很常见，如果不加 `static`，链接时就会报"重复定义"。

C++ 里更推荐用**匿名命名空间**达到同样的效果：

```cpp
namespace {
    int g_retryCount = 0;
    bool IsValidPath(const std::string& path) { ... }
}
```

#### 3. 类的 static 数据成员：所有对象共享一份

```cpp
// task.h
class Task {
public:
    Task() { ++count_; }
    ~Task() { --count_; }
    static int Count() { return count_; }
private:
    static int count_;
};

// task.cpp
int Task::count_ = 0;
```

`count_` 属于整个类，所有 `Task` 对象共用一份。这一点和 Java 是一样的。

但有个 Java 里没有的坑：**类里面只是声明，还必须在某一个 `.cpp` 里定义一次**。我第一次写的时候漏了 `task.cpp` 里那一行，编译没问题，链接时报：

```
undefined reference to `Task::count_'
```

看了半天才明白。另外，定义要放在 `.cpp` 里，不能放在头文件里，否则头文件被多个文件包含，又会变成重复定义。（`static const int` 这种整型常量可以在类内直接给初值，算是例外。）

#### 4. 类的 static 成员函数：没有 this

上面的 `Task::Count()` 就是 static 成员函数。它不属于任何对象，所以：

- 调用时不需要对象：`Task::Count()`；
- 函数里没有 `this` 指针，不能访问非 static 成员。

一个常见用途是做线程函数的入口。创建线程的 C 接口（比如 `pthread_create`）只接受普通函数指针，不能直接传成员函数，节点程序里的写法是：

```cpp
class Worker {
public:
    void Start() {
        pthread_create(&tid_, NULL, &Worker::ThreadEntry, this);
    }
private:
    static void* ThreadEntry(void* arg) {
        Worker* self = static_cast<Worker*>(arg);
        self->Run();
        return NULL;
    }
    void Run();
    pthread_t tid_;
};
```

static 成员函数可以当普通函数指针用，再把 `this` 作为参数传进去，在里面转回对象指针，调用真正的成员函数。第一次看到这种写法时觉得很绕，理解之后觉得很巧妙。

#### 顺便：静态初始化顺序问题

不同 `.cpp` 文件里的全局对象（包括 static 对象），谁先初始化是不确定的。如果一个全局对象的构造函数用到了另一个文件里的全局对象，就可能用到一个还没构造好的东西。常见的解决办法是把它放进函数里，变成第 1 种用法的 static 局部变量，第一次用到时才初始化。这其实也是单例模式的一种常见写法，以后单独写。

#### 小结

| 位置 | 含义 |
|---|---|
| 函数内的局部变量 | 静态存储，只初始化一次 |
| 文件作用域的变量/函数 | 内部链接，只在本文件可见 |
| 类的数据成员 | 所有对象共享，需在 .cpp 中定义 |
| 类的成员函数 | 不依赖对象，没有 this |

一个关键字承担了"存储期"和"链接属性"两类完全不同的意思，难怪容易搞混。分清楚之后，再看节点程序里那些 `static`，基本都能对上号了。
