# GridLine

## Public Functions

### Gridline(QObject* parent = 0)

构造一个网格线，其父亲为 `parent`。

为了保证场景的树状结构正常工作，你应该为其指定一个 `Scene` 类型的父亲。

### void dumpObjectInfo(int level = 0)

将 GridLine 自身的相关属性输出到控制台。

### void dumpObjectTree(int level = 0)

将 Mesh 自身以及其孩子（如果存在）的相关属性输出到控制台。

### QPair<float, float> yRange() const

返回 GridLine 在y轴上的范围。

### QPair<float, float> zRange() const

返回 GridLine 在z轴上的范围。

### float xStride() const

返回 GridLine 在x轴上的步幅。

### float yStride() const

返回 GridLine 在y轴上的步幅。

### float zStride() const

返回 GridLine 在z轴上的步幅。

### QVector3D color() const

返回 GridLine 的颜色。

## Public Slots

### void reset()

重置所有 GridLine 的变换。

### void setXRange(float start, float end)

设置 GridLine 在x轴上的范围。

### void setYRange(float start, float end)

设置 GridLine 在y轴上的范围。

### void setZRange(float start, float end)

设置 GridLine 在z轴上的范围。

### void setXStride(float xStride)

设置 GridLine 在x轴上的步幅。

### void setYStride(float yStride)

设置 GridLine 在y轴上的步幅。

### void setZStride(float zStride)

设置 GridLine 在z轴上的步幅。

### void setStride(float xStride, float yStride, float zStride)

同时设置 GridLine 在x，y，z轴上的步幅。

### void setXArguments(QVector3D xargs)

同时设置 GridLine 在x轴上的范围和步幅。

`xargs`中第一第二个元素为范围大小，第三个元素为步幅。

### void setYArguments(QVector3D yargs)

同时设置 GridLine 在Y轴上的范围和步幅。

### void setZArguments(QVector3D zargs)

同时设置 GridLine 在z轴上的范围和步幅。

### void setColor(QVector3D color)

设置 GridLine 的颜色。

## Signals

### void xRangeChanged(float start, float end)

当 GridLine 的x轴范围发生变化时，会发出该信号。

### void yRangeChanged(float start, float end)

当 GridLine 的y轴范围发生变化时，会发出该信号。

### void zRangeChanged(float start, float end)

当 GridLine 的z轴范围发生变化时，会发出该信号。

### void xStrideChanged(float xStride)

当 GridLine 的x轴步幅发生变化时，会发出该信号。

### void yStrideChanged(float yStride)

当 GridLine 的y轴步幅发生变化时，会发出该信号。

### void zStrideChanged(float zStride)

当 GridLine 的z轴步幅发生变化时，会发出该信号。

### void strideChanged(float xStride, float yStride, float zStride)

当 GridLine 的所有轴的步幅都发生变化时，会发出该信号。

### void xArgumentsChanged(QVector3D xargs)

当 GridLine 的x轴步幅或范围发生变化时，会发出该信号。

### void yArgumentsChanged(QVector3D yargs)

当 GridLine 的y轴步幅或范围发生变化时，会发出该信号。

### void zArgumentsChanged(QVector3D zargs)

当 GridLine 的z轴步幅或范围发生变化时，会发出该信号。

### void colorChanged(QVector3D color)

当 GridLine 的颜色发生变化时，会发出该信号。
