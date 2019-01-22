# AbstractLightLight
## Public Functions
### AbstractLight(QVector3D color = QVector3D(1, 1, 1), QObject* parent = 0)

构造一个抽象光源，其父亲为 `parent`。

为了保证场景的树状结构正常工作，你应该为其指定一个 `Scene` 类型的父亲。

### virtual void dumpObjectInfo(int level = 0) = 0

将 AbstractLight 自身的相关属性输出到控制台。

### virtual void dumpObjectTree(int level = 0) = 0

将 AbstractLight 自身以及其孩子（如果存在）的相关属性输出到控制台。

### QVector3D color()

返回 AbstractLight 的颜色。

### bool enabled()

返回 AbstractLight 的可见性。

### float intensity()

返回 AbstractLight 的光强。

## Public Slots
### void setColor(QVector3D color)

设置 AbstractLight 的颜色。

### void setEnabled(bool enabled)

设置 AbstractLight 的可见性。

### void setIntensity(float intensity)

设置 AbstractLight 的光强。

## Signals
### void colorChanged(QVector3D color)

当 AbstractLight 的颜色发生变化时，会发出该信号。

### void enabledChanged(bool enabled)

当 AbstractLight 的可见性发生变化时，会发出该信号。

### void intensityChanged(float intensity)

当 AbstractLight 的光强发生变化时，会发出该信号。
