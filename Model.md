# Model

## Public Functions
### Model(QObject * parent = 0)
构造一个模型，其父亲为 `parent`。

### bool addChildMesh(Mesh* mesh)

为 Model 添加一个 Mesh 孩子。

若添加失败或 Model 中已经存在当前`mesh`，返回false；成功则返回 true。

### bool addChildModel(Model* model)

为 Model 添加一个 Model 孩子。

若添加失败或 Model 中已经存在当前`model`，返回false；成功则返回 true。

### bool removeChildMesh(Mesh* mesh)

在 Model 中删除一个 Mesh 孩子。

若该`mesh`在 Model 中不存在，返回false；删除成功则返回 true。

### bool removeChildModel(Model* model)

在 Model 中删除一个 Model 孩子。

若该`model`在 Model 中不存在，返回false；删除成功则返回 true。

### void translate(QVector3D delta)

改变 Model 的局部坐标位置，偏移量为`delta`。

### void rotate(QQuaternion rotation)

将 Model 进行旋转变换，旋转量为 `rotation`，其使用四元数的形式。

### void rotate(QVector3D rotation)

将 Model 进行旋转变换，旋转量为 `rotation`，其使用欧拉数的形式。

### void scale(QVector3D scaling)

将 Model 进行缩放变换，缩放比例为 `scaling`。

### void dumpObjectInfo(int level = 0)

将 Model 自身的相关属性输出到控制台。

### void dumpObjectTree(int level = 0)

将 Model 自身以及其孩子（如果存在）的相关属性输出到控制台。

### QVector3D centerOfMass() const

计算 Model 的质心。

### float mass() const

返回 Model 的总面积。

其计算方法类似 Mesh 中的方法，且会计算所有子 Model 和 mesh 的面积。

### bool visible() const

返回 Model 的可见性。

### QVector3D localPosition() const

返回 Model 的局部位置坐标。

### QVector3D globalPosition() const

返回 Model 的全局位置坐标。

### QVector3D localRotation() const

返回 Model 的局部旋转角。

### QVector3D localScaling() const

返回 Model 的局部缩放比。

### QMatrix4x4 localModelMatrix() const

返回 Model 的局部模型矩阵。

### QMatrix4x4 globalModelMatrix() const

返回 Model 的全局模型矩阵。

### const QVector<Mesh*> & childMeshes() const

返回 Model 的子 Mesh。

### const QVector<Model*> & childModels() const

返回 Model 的子Model。


## Public Slots
### void resetTransformation()

重置 Model 的所有几何变换。

### void resetChildrenTransformation()

重置所有 Model 的孩子的变换。

### void setVisible(bool visible)

设置 Model 的可见性。

### void setPosition(QVector3D position)

设置 Model 的局部位置。

### void setRotation(QQuaternion rotation)

设置 Model 的旋转角，其使用四元数的形式。

### void setRotation(QVector3D rotation)

设置 Model 的旋转角，其使用欧拉角的形式。

### void setScaling(QVector3D scaling)

设置 Model 的缩放比。

## Signals
### void visibleChanged(bool visible)

当 Model 的可见性发生变化时，会发出该信号。

### void positionChanged(QVector3D position)

当 Model 的局部位置发生变化时，会发出该信号。

### void rotationChanged(QVector3D rotation)

当 Model 的旋转角发生变化时，会发出该信号。

### void scalingChanged(QVector3D scaling)

当 Model 的缩放比发生变化时，会发出该信号。

### void childMeshAdded(Mesh* mesh)

当 Model 有子Mesh被添加时，会发出该信号。

### void childMeshRemoved(Mesh* mesh)

当 Model 有子Mesh被移除时，会发出该信号。

### void childModelAdded(Model* model)

当 Model 有子Model被添加时，会发出该信号。

### void childModelRemoved(Model* model)


当 Model 有子Mesh被移除时，会发出该信号。
