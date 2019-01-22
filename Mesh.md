# Mesh

## Public Types

### MeshType

```
enum MeshType { Triangle, Line, Point };
```

描述了 Mesh 的类型。`Triangle` 指常见的由三角形组成的 Mesh，`Line` 指由线段组成的 Mesh，`Point` 指由点组成的 Mesh（即点云）。

在使用 OpenGL 绘制时，`MeshType` 决定了  `glDrawElements` 函数的第一个参数是 `GL_TRIANGLES`，`GL_LINES` 还是 `GL_POINTS`。

## Public Functions

### Mesh(MeshType meshType = Triangle, QObject * parent = 0)

构造一个三角形 Mesh，其父亲为 `parent`。

为了保证场景的树状结构正常工作，你应该为其指定一个 `Model` 类型的父亲。

### void translate(QVector3D delta)

将 Mesh 进行平移变换，偏移量是 `delta`。

### void rotate(QQuaternion rotation)

将 Mesh 进行旋转变换，旋转量为 `rotation`，其使用四元数的形式。

### void rotate(QVector3D rotation)

将 Mesh 进行旋转变换，旋转量为 `rotation`，其使用欧拉角的形式。

### void scale(QVector3D scaling)

将 Mesh 进行缩放变换，缩放比例为 `scaling`。

### void dumpObjectInfo(int level = 0)

将 Mesh 自身的相关属性输出到控制台。

### void dumpObjectTree(int level = 0)

将 Mesh 自身以及其孩子（如果存在）的相关属性输出到控制台。

注意 Mesh 的孩子是其材质（`Material`），而不是另一个 Mesh。

### QVector3D centerOfMass() const

计算 Mesh 的质心。

注意对于三角形 Mesh 而言，质心的计算是基于**面积**而不是**体积**的，Mesh 被当做空心面皮处理。

### float mass() const

返回 Mesh 的总面积。

对于点云 Mesh 而言，则返回点个数；对于线段组成的 Mesh，则返回所有线段的长度和。

### bool visible() const

返回 Mesh 的可见性。

### MeshType meshType() const

返回 Mesh 的类型。

### QVector3D localPosition() const

返回 Mesh 的局部坐标。

如果该 Mesh 没有父亲，其局部坐标等同于世界坐标。

### QVector3D globalPosition() const

返回 Mesh 的世界坐标。

### QVector3D localRotation() const

返回 Mesh 的局部旋转角。

### QVector3D localScaling() const

返回 Mesh 的局部缩放比。

### QMatrix4x4 localModelMatrix() const

返回 Mesh 的局部空间中的模型矩阵。

### QMatrix4x4 globalModelMatrix() const

返回 Mesh 在世界坐标空间中的模型矩阵。

### const QVector<Vertex> & vertices() const

返回 Mesh 中的顶点信息。

### const QVector<uint32_t> & indices() const

返回 Mesh 中的索引信息。

### Material* material() const

返回 Mesh 的材质信息。

## Public Slots

### void resetTransformation()

相对于 Mesh 的局部空间重置其所有变换。

### void setVisible(bool visible)

设置 Mesh 的可见性。

### void setMeshType(MeshType meshType)

设置 Mesh 的类型（`Triangle`, `Line`或`Point`）。

### void setPosition(QVector3D position)

设置 Mesh 的局部位置坐标。

### void setRotation(QQuaternion rotation)

设置 Mesh 的旋转角，其使用四元数的形式。

### void setRotation(QVector3D rotation)

设置 Mesh 的旋转角，其使用欧拉角的形式。

### void setScaling(QVector3D scaling)

设置 Mesh 的缩放比。

### void setGeometry(const QVector<Vertex>& vertices, const QVector<uint32_t>& indices)

设置 Mesh 的几何信息（即顶点和索引）。

### void setMaterial(Material *newMaterial)

设置 Mesh 的材质信息。

## Signals

### void visibleChanged(bool visible);

当 Mesh 的可见性发生变化时，会发出该信号。

### void meshTypeChanged(MeshType meshType);

当 Mesh 的类型发生变化时，会发出该信号。

### void positionChanged(QVector3D position);

当 Mesh 的局部位置发生变化时，会发出该信号。

### void rotationChanged(QVector3D rotation);

当 Mesh 的旋转角发生变化时，会发出该信号。

### void scalingChanged(QVector3D scaling);

当 Mesh 的缩放比发生变化时，会发出该信号。

### void geometryChanged(const QVector<Vertex>& vertices, const QVector<uint32_t>& indices);

当 Mesh 的几何信息（顶点和索引）发生变化时，会发出该信号。

### void materialChanged(Material* material);

当 Mesh 的材质发生变化时，会发出该信号。
