---
layout: post
cover: false
title:  Java 集合与多线程：读调度程序时补的课
date:   2011-01-12 22:20:00
tags: machine
subclass: 'post tag-machine'
categories: 'hetao'
chinese: true
---

调度程序要做的事情，说简单也简单：维护一个任务队列和一份节点列表，看哪个节点空闲，就把任务派过去；同时不断接收节点汇报的状态。但真读进去，发现它几乎全是**集合**和**多线程**。这两块我都只在书上见过，这几天边读边补课，整理一下。

#### 常用的几个集合

调度程序里用得最多的是这几个：

| 类 | 特点 | 调度程序里的用途 |
|---|---|---|
| `ArrayList` | 数组实现，按下标访问快 | 一次查询返回的节点列表 |
| `LinkedList` | 链表实现，头尾增删快 | 早期的任务队列 |
| `HashMap` | 按 key 查找，O(1) | 节点名 → 节点信息 |
| `HashSet` | 不重复的集合 | 正在运行的任务 ID |

用 C++ 来对照：`ArrayList` ≈ `std::vector`，`LinkedList` ≈ `std::list`，`HashMap` 大致相当于 `std::map`，只不过是哈希实现，不排序。

Java 的集合里只能放对象，不能放 `int`，所以会看到 `List<Integer>`，`int` 会被自动装箱成 `Integer`（上一篇说的 `==` 坑就和这个有关）。

#### 第一个坑：一边遍历一边删除

调度程序里有一段逻辑：遍历节点列表，把长时间没有心跳的节点删掉。我照着写了一个测试，结果直接抛 `ConcurrentModificationException`：

```java
for (Node node : nodes) {
    if (node.isTimeout()) {
        nodes.remove(node);    // 抛异常
    }
}
```

增强 for 循环底层用的是迭代器，在遍历过程中直接改集合，迭代器会发现集合被改过，就抛异常。正确的写法是用迭代器自己的 `remove()`：

```java
Iterator<Node> it = nodes.iterator();
while (it.hasNext()) {
    Node node = it.next();
    if (node.isTimeout()) {
        it.remove();
    }
}
```

这和 C++ 里 `vector` 一边遍历一边 `erase` 导致迭代器失效是一个道理，只是 Java 会直接报错，C++ 可能悄悄出错。

#### 第二个坑：多个线程共享一个 HashMap

调度程序里至少有这几类线程同时在跑：

- 接收节点心跳、更新节点状态的线程；
- 从任务队列里取任务、派发给节点的线程；
- 处理管理界面请求的线程（就是我写的 GWT RPC 那边过来的）。

它们都会读写"节点名 → 节点信息"这张表。`HashMap` 不是线程安全的，多个线程同时写，轻则数据错乱，重则在扩容时死循环（据说出过 CPU 100% 的问题）。

解决办法有两种：

```java
// 1. 用 synchronized 包一层
Map<String, Node> nodes = Collections.synchronizedMap(new HashMap<String, Node>());

// 2. 用 java.util.concurrent 里的并发集合
Map<String, Node> nodes = new ConcurrentHashMap<String, Node>();
```

我们代码里用的是第二种。`ConcurrentHashMap` 内部分段加锁，读写并发性能比整体加一把锁好很多。

需要注意的是，即便用了并发集合，**"先判断再操作"这种组合动作依然不是原子的**：

```java
if (!nodes.containsKey(name)) {
    nodes.put(name, node);       // 两个线程可能都走到这里
}
```

应该用它提供的原子方法：

```java
nodes.putIfAbsent(name, node);
```

#### 任务队列：BlockingQueue

早期的任务队列是一个 `LinkedList` 加 `synchronized`、`wait()`、`notify()` 自己实现的，读起来很费劲。后来改成了 `BlockingQueue`：

```java
BlockingQueue<RenderTask> queue = new LinkedBlockingQueue<RenderTask>();

// 提交任务的一方
queue.put(task);

// 派发任务的线程
while (running) {
    RenderTask task = queue.take();   // 队列空的时候会阻塞等待
    dispatch(task);
}
```

`take()` 在队列为空时自动阻塞，有新任务进来就被唤醒。经典的生产者-消费者模型，不用自己写一行 `wait/notify`。

#### 线程池：ExecutorService

给节点发命令、处理汇报这些零碎的工作，代码里没有每次 `new Thread()`，而是放进线程池：

```java
ExecutorService pool = Executors.newFixedThreadPool(8);
pool.submit(new Runnable() {
    public void run() {
        sendCommand(node, command);
    }
});
```

线程创建和销毁是有开销的，节点一多，每次开新线程很快就扛不住。线程池可以控制同时在跑的线程数量，也方便在程序退出时统一 `shutdown()`。

#### 小结

- 集合：`ArrayList`、`LinkedList`、`HashMap`、`HashSet` 先用熟；
- 遍历时删除要用 `Iterator.remove()`；
- 多线程共享的集合用 `ConcurrentHashMap` 这类并发集合，组合操作用原子方法；
- 任务队列用 `BlockingQueue`，后台工作用线程池。

`java.util.concurrent` 这个包比想象的要大，这次只是用到什么学什么，以后还要系统地看一看。另外读调度程序时一直在想：节点那边的 C++ 程序收到这些命令之后是怎么处理的？接下来也该回头补补 C++ 了。
