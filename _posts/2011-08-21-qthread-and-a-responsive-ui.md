---
layout: post
cover: false
title:  上传几个 G 的场景，界面不能卡：QThread 的用法
date:   2011-08-21 22:15:00
tags: machine
subclass: 'post tag-machine'
categories: 'hetao'
chinese: true
---

客户端第一个能跑的版本出来之后，测试的同事提了一个最直观的问题：点"提交"之后，整个窗口就卡住了，标题栏显示"未响应"，要等好几分钟才恢复。

原因很简单：提交任务时要扫描场景用到的文件、计算文件差分、再把文件上传上去，这些全都在界面线程里执行。界面线程忙着算和传，就没空处理窗口消息，自然就"未响应"了。解决办法当然是放到后台线程里做，但 Qt 的线程用法我一开始就理解错了，记录一下。

#### 第一个版本：继承 QThread

网上和书上最常见的写法是继承 `QThread`，重写 `run()`：

```cpp
class UploadThread : public QThread {
    Q_OBJECT
public:
    void setTask(const QString& taskId) { taskId_ = taskId; }
protected:
    void run() {
        // 扫描、差分、上传……
    }
private:
    QString taskId_;
};
```

`run()` 里的代码确实跑在新线程里，这一版确实不卡了。问题出在后来，我给 `UploadThread` 加了一个槽函数 `cancel()`，想在用户点"取消"的时候调用它，结果发现这个槽是在**界面线程**里执行的。

这里的关键是：**`QThread` 对象本身并不"属于"它管理的那个新线程**。它是在界面线程里创建的，所以它的槽也在界面线程里执行；只有 `run()` 里面的代码才在新线程里跑。Qt Labs 博客上有一篇文章专门讲这个，标题就叫 "You're doing it wrong"，说的就是大家都把 `QThread` 当成了"线程本身"，而它其实只是一个"管理线程的对象"。

#### 改进的写法：worker 对象 + moveToThread

推荐的做法是：把真正干活的逻辑写在一个普通的 `QObject` 子类里，再把这个对象"移动"到新线程中。

```cpp
class UploadWorker : public QObject {
    Q_OBJECT
public Q_SLOTS:
    void upload(const QString& taskId, const QStringList& files);
Q_SIGNALS:
    void progress(const QString& taskId, int percent);
    void finished(const QString& taskId, bool ok);
};
```

在主窗口里：

```cpp
QThread* thread = new QThread(this);
UploadWorker* worker = new UploadWorker;   // 注意：不能有 parent
worker->moveToThread(thread);

connect(thread, SIGNAL(finished()), worker, SLOT(deleteLater()));
connect(this, SIGNAL(startUpload(QString, QStringList)),
        worker, SLOT(upload(QString, QStringList)));
connect(worker, SIGNAL(progress(QString, int)),
        this, SLOT(onUploadProgress(QString, int)));
connect(worker, SIGNAL(finished(QString, bool)),
        this, SLOT(onUploadFinished(QString, bool)));

thread->start();
```

`moveToThread` 之后，`worker` 的槽函数都会在新线程里执行。主窗口发出 `startUpload` 信号，因为发送方和接收方在不同线程，Qt 会自动使用**队列连接**（queued connection）：把这次调用打包成一个事件，放进新线程的事件循环里去执行。反过来，`worker` 发出的 `progress` 信号也会排队回到界面线程处理，所以在 `onUploadProgress` 里更新进度条是安全的。

这样写有几个好处：

- 线程之间只通过信号槽通信，不用自己加锁；
- `worker` 就是一个普通对象，可以单独测试；
- 一个线程可以放多个 worker，也可以随时换。

#### 几个要注意的地方

**1. 不要在工作线程里操作界面控件。**

Qt 的界面控件只能在界面线程里使用。我曾经图省事，在 `worker` 里直接调用了一个 `QLabel` 的 `setText()`，偶尔能用，偶尔直接崩溃。正确的做法是发信号，让界面线程自己去改。

**2. 跨线程传递自定义类型，要先注册。**

队列连接需要把参数复制一份放进事件里，Qt 必须知道这个类型怎么复制。传 `QString`、`int` 没问题，但要传我们自己的 `TaskInfo`，就得先注册：

```cpp
Q_DECLARE_METATYPE(TaskInfo)   // 头文件里
qRegisterMetaType<TaskInfo>("TaskInfo");   // 程序启动时
```

不注册的话，运行时控制台会输出 `QObject::connect: Cannot queue arguments of type 'TaskInfo'`，然后信号就悄悄地不起作用了。

**3. 进度信号别发得太频繁。**

上传时我一开始每发送一个数据块就发一次 `progress` 信号，一秒钟几百次，界面线程光处理这些事件就忙不过来，反而又卡了。改成百分比变化时才发，就好了。

**4. 取消要用标志位，不能靠槽函数。**

`upload()` 执行期间，这个线程一直在循环里干活，事件循环转不起来，所以发给 `worker` 的 `cancel()` 槽要等上传完了才会执行，等于没用。我们的做法是用一个原子变量做标志位，由界面线程直接设置，`worker` 在循环里定期检查：

```cpp
class UploadWorker : public QObject {
    ...
public:
    void requestCancel() { cancelled_ = 1; }   // 界面线程直接调用
private:
    QAtomicInt cancelled_;
};

// upload() 的循环里
while (hasMoreChunks()) {
    if (cancelled_) {
        break;
    }
    sendNextChunk();
}
```

**5. 退出程序时要等线程结束。**

关闭窗口时，先通知 worker 停止，然后：

```cpp
thread->quit();
thread->wait();
```

否则线程还在跑、对象却已经析构了，程序退出时会崩溃。

#### 小结

- `QThread` 是管理线程的对象，不是线程本身，它自己的槽在创建它的线程里执行；
- 推荐用 worker 对象 + `moveToThread`，线程之间用信号槽通信；
- 界面控件只在界面线程里操作；
- 自定义类型跨线程要注册；
- 取消用原子标志位，退出时 `quit()` + `wait()`。

改完之后，提交任务时界面可以照常操作，进度条也能实时走起来了。测试的同事说，这才像个正常的程序。
