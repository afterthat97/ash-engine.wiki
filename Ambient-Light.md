# AmbientLight
## Public Functions
### AmbientLight(QVector3D color = QVector3D(1, 1, 1), QObject* parent = 0)

构造一个环境光源，其父亲为 `parent`。

为了保证场景的树状结构正常工作，你应该为其指定一个 `Scene` 类型的父亲。

### virtual void dumpObjectInfo(int level = 0) = 0

将 AmbientLight 自身的相关属性输出到控制台。

### virtual void dumpObjectTree(int level = 0) = 0

将 AmbientLight 自身以及其孩子（如果存在）的相关属性输出到控制台。
