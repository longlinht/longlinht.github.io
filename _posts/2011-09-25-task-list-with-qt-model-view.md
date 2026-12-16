---
layout: post
cover: false
title:  用 Qt 的 Model/View 做任务列表
date:   2011-09-25 21:50:00
tags: machine
subclass: 'post tag-machine'
categories: 'hetao'
chinese: true
---

客户端的主界面上最重要的是一张任务列表：用户提交过的每一个渲染任务占一行，显示任务名、场景文件、状态（上传中、排队中、正在渲染、渲染完成、失败）、进度和提交时间。状态和进度要随时从服务器刷新，用户还要能按状态筛选、按时间排序。

这张表我前后写了两版，第二版改用了 Qt 的 Model/View，记录一下。

#### 第一版：QTableWidget

一开始用的是最简单的 `QTableWidget`，每个格子是一个 `QTableWidgetItem`，刷新状态时找到对应的行和列，直接改格子里的文字。

任务少的时候没什么问题。用户的任务一多，几百行，每次刷新都要遍历表格找行，界面明显变卡；而且排序、筛选之后行号就变了，"哪一行对应哪个任务"变得很难维护，代码越写越乱。

根本问题在于：**数据和显示混在了一起**。任务的真实数据（ID、状态、进度）存在界面控件里，每次都要从控件里读出来、再写回去。

#### 第二版：自己写一个 Model

Qt 的 Model/View 把这两件事分开了：

- **Model**：持有数据，告诉视图"有几行几列、每个格子显示什么"；
- **View**：只负责显示，需要什么数据就问 Model 要。

我们继承 `QAbstractTableModel`：

```cpp
class TaskModel : public QAbstractTableModel {
    Q_OBJECT
public:
    enum Column { NameCol, SceneCol, StatusCol, ProgressCol, TimeCol, ColumnCount };

    int rowCount(const QModelIndex& parent = QModelIndex()) const {
        return parent.isValid() ? 0 : tasks_.size();
    }

    int columnCount(const QModelIndex& parent = QModelIndex()) const {
        return parent.isValid() ? 0 : ColumnCount;
    }

    QVariant data(const QModelIndex& index, int role = Qt::DisplayRole) const;
    QVariant headerData(int section, Qt::Orientation orientation,
                        int role = Qt::DisplayRole) const;

    void addTask(const TaskInfo& task);
    void updateTask(const QString& taskId, TaskStatus status, int progress);

private:
    QList<TaskInfo> tasks_;
    QHash<QString, int> rowOfTask_;   // 任务 ID -> 行号
};
```

`data()` 根据行、列和 role 返回要显示的内容：

```cpp
QVariant TaskModel::data(const QModelIndex& index, int role) const {
    if (!index.isValid()) {
        return QVariant();
    }
    const TaskInfo& t = tasks_.at(index.row());

    if (role == Qt::DisplayRole) {
        switch (index.column()) {
        case NameCol:     return t.name;
        case SceneCol:    return t.sceneFile;
        case StatusCol:   return statusText(t.status);
        case ProgressCol: return t.progress;
        case TimeCol:     return t.submitTime.toString("yyyy-MM-dd hh:mm");
        }
    } else if (role == Qt::ForegroundRole && index.column() == StatusCol) {
        if (t.status == TaskFailed) {
            return QColor(Qt::red);
        }
    }
    return QVariant();
}
```

`role` 是 Model/View 里一个很重要的概念：同一个格子，视图会用不同的 role 来问"显示什么文字"、"用什么颜色"、"放什么图标"、"鼠标悬停时提示什么"，Model 按需回答。

#### 数据变了，要通知视图

Model 里的数据改了，视图是不知道的，必须由 Model 发信号通知。这里我犯过两个错：

**更新时忘了发 `dataChanged`。** 进度在 Model 里已经更新了，界面上却不动，要把鼠标移过去才刷新。

```cpp
void TaskModel::updateTask(const QString& taskId, TaskStatus status, int progress) {
    int row = rowOfTask_.value(taskId, -1);
    if (row < 0) {
        return;
    }
    tasks_[row].status = status;
    tasks_[row].progress = progress;
    Q_EMIT dataChanged(index(row, StatusCol), index(row, ProgressCol));
}
```

**增加行时没有用 begin/end 包起来。** 直接往 `tasks_` 里加数据，视图的行数没变，偶尔还会崩溃。增加、删除行必须这样写：

```cpp
void TaskModel::addTask(const TaskInfo& task) {
    int row = tasks_.size();
    beginInsertRows(QModelIndex(), row, row);
    tasks_.append(task);
    rowOfTask_.insert(task.id, row);
    endInsertRows();
}
```

有了 `rowOfTask_` 这个哈希表，刷新几百个任务的状态时不用再遍历，直接找到行号。

#### 筛选和排序：QSortFilterProxyModel

按状态筛选、按时间排序，不需要改自己的 Model，在 Model 和 View 之间加一层代理就行：

```cpp
TaskModel* model = new TaskModel(this);
QSortFilterProxyModel* proxy = new QSortFilterProxyModel(this);
proxy->setSourceModel(model);
proxy->setFilterKeyColumn(TaskModel::StatusCol);
proxy->setDynamicSortFilter(true);   // 数据变化后自动重新排序、筛选

QTableView* view = new QTableView(this);
view->setModel(proxy);
view->setSortingEnabled(true);
```

需要注意的是，视图上拿到的 `QModelIndex` 是**代理的**，不是我们 Model 的。比如双击一行打开任务详情时：

```cpp
void MainWindow::onTaskDoubleClicked(const QModelIndex& proxyIndex) {
    QModelIndex source = proxy_->mapToSource(proxyIndex);
    const TaskInfo& task = model_->taskAt(source.row());
    ...
}
```

我第一次没有 `mapToSource`，排序之后双击打开的总是别的任务，查了好久。

#### 进度列显示成进度条：Delegate

进度列只显示一个数字不太直观，想画成进度条。Model/View 里负责"怎么画一个格子"的是 Delegate：

```cpp
class ProgressDelegate : public QStyledItemDelegate {
public:
    explicit ProgressDelegate(QObject* parent = 0) : QStyledItemDelegate(parent) {}

    void paint(QPainter* painter, const QStyleOptionViewItem& option,
               const QModelIndex& index) const {
        QStyleOptionProgressBar bar;
        bar.rect = option.rect.adjusted(2, 2, -2, -2);
        bar.minimum = 0;
        bar.maximum = 100;
        bar.progress = index.data().toInt();
        bar.text = QString::number(bar.progress) + "%";
        bar.textVisible = true;
        QApplication::style()->drawControl(QStyle::CE_ProgressBar, &bar, painter);
    }
};

view->setItemDelegateForColumn(TaskModel::ProgressCol, new ProgressDelegate(view));
```

这里没有真的往表格里放几百个 `QProgressBar` 控件，只是借用系统的样式把进度条"画"出来，所以再多行也不会慢。

#### 小结

- 数据量一大、需要排序筛选，就别用 `QTableWidget` 了，改用 Model/View；
- 自己的 Model 继承 `QAbstractTableModel`，实现 `rowCount`、`columnCount`、`data`、`headerData`；
- 数据变了要发 `dataChanged`，增删行要用 `beginInsertRows`/`endInsertRows` 之类包起来；
- 筛选排序交给 `QSortFilterProxyModel`，注意 `mapToSource`；
- 自定义显示用 Delegate 去画，而不是往格子里塞控件。

改完之后，任务列表的代码比第一版少了不少，几百个任务实时刷新也很流畅。现在回头看，第一版的问题不在 Qt，而在我没有把"数据"和"显示"分开。
