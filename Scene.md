# Scene

## Public Functions
### Scene()

构造一个场景。

### bool setCamera(Camera* camera)

为 Scene 设置一个摄像机。

若该`camera`为空或已被添加过，则返回false；添加成功则返回true。

### bool addGridline(Gridline* gridline)

为 Scene 添加网格线。

若该`gridline`为空或已被添加过，则返回false；添加成功则返回true。

### bool addLight(AbstractLight* light)

为 Scene 添加光源。

若该`light`为空或已被添加过，则返回false；添加成功则返回true。

### bool addModel(Model* model)

为 Scene 添加模型。

若该`model`为空或已被添加过，则返回false；添加成功则返回true。

### bool removeGridline(Gridline* gridline)

为 Scene 移除网格线。

若该`gridline`为不存在，则返回false；移除成功则返回true。

### bool removeLight(AbstractLight* light)

为 Scene 移除指定光源。

若该`light`为不存在，则返回false；移除成功则返回true。

### bool removeModel(Model* model)

为 Scene 移除指定模型。

若该`model`为不存在，则返回false；移除成功则返回true。

### void dumpObjectInfo(int level = 0)

将 Scene 自身的相关属性输出到控制台。

### void dumpObjectTree(int level = 0
将 Scene 自身以及其孩子（如果存在）的相关属性输出到控制台。

### Camera* camera() const

构造一个摄像机。

### const QVector<Gridline*>& gridlines() const

构造一个网格线。

### const QVector<AbstractLight*>& lights() const

构造一个光源。

### const QVector<Model*>& models() const

构造一个模型。

## Signals
### void cameraChanged(Camera* camera)

当 Scene 的摄像机发生变化时，会发出该信号。

### void gridlineAdded(Gridline* gridline)

当 Scene 添加网格线时，会发出该信号。

### void gridlineRemoved(Gridline* gridline)

当 Scene 移除网格线时，会发出该信号。

### void lightAdded(AbstractLight* light)

当 Scene 添加光源时，会发出该信号。

### void lightRemoved(AbstractLight* light)

当 Scene 移除光源时，会发出该信号。

### void modelAdded(Model* model)

当 Scene 添加模型时，会发出该信号。

### void modelRemoved(Model* model)

当 Scene 移除模型时，会发出该信号。
