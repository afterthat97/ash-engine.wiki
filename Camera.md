# Camera

## Public Functions

### Camera(QObject* parent = 0)

构造一个Camera，其父亲为`parent`。

### void moveForward(float shift)

将 Camera 向前移动，偏移量为`shift`。

当`shift`为负数时，则代表向反方向移动。

### void moveRight(float shift)

将 Camera 向右移动，偏移量为`shift`。

### void moveUp(float shift)

将 Camera 向上移动，偏移量为`shift`。

### void turnLeft(float angle)

将 Camera 向左旋转，旋转角为`angle`。

当`angle`为负数时，则代表向反方向旋转。

### void lookUp(float angle)

将 Camera 仰起，旋转角为`angle`。

当`angle`为负数时，则代表将摄像机俯下。

### void dumpObjectInfo(int level = 0)

将 Camera 自身的相关属性输出到控制台。

### void dumpObjectTree(int level = 0)

将 Camera 自身以及其孩子（如果存在）的相关属性输出到控制台。

### QVector3D position() const

 返回 Camera 的位置信息。

### QVector3D direction() const

返回 Camera 的朝向信息。

### float movingSpeed() const

返回 Camera 的移动速度。

### float fieldOfView() const

返回 Camera 的视野大小。

### float aspectRatio() const

返回 Camera 的宽高比。

### float nearPlane() const

返回 Camera 的近平面信息。

### float farPlane() const

返回 Camera 的远平面信息。

### QMatrix4x4 projectionMatrix() const

返回 Camera 的投影矩阵。

### QMatrix4x4 viewMatrix() const

返回 Camera 的观察矩阵。

## Public Slots
### void reset()

重置 Camera 所有属性信息。

### void setMovingSpeed(float movingSpeed)

设置 Camera 的移动速度。

### void setFieldOfView(float fieldOfView)

设置 Camera 的视野大小。

### void setAspectRatio(float aspectRatio)

设置 Camera 的宽高比。

### void setNearPlane(float nearPlane)

设置 Camera 的近平面。

### void setFarPlane(float farPlane)

设置 Camera 的远平面。

### void setPosition(QVector3D position)

设置 Camera 的位置。

### void setDirection(QVector3D direction)

设置 Camera 的朝向。

## Signals

### void movingSpeedChanged(float movingSpeed)

当 Camera 的移动速度发生变化时，会发出该信号。

### void fieldOfViewChanged(float fieldOfView)

当 Camera 的是视野大小变化时，会发出该信号。

### void aspectRatioChanged(float aspectRatio)

当 Camera 的宽高比发生变化时，会发出该信号。

### void nearPlaneChanged(float nearPlane)

当 Camera 的近平面发生变化时，会发出该信号。

### void farPlaneChanged(float farPlane)

当 Camera 的远平面发生变化时，会发出该信号。

### void positionChanged(QVector3D position)

当 Camera 的位置发生变化时，会发出该信号。

### void directionChanged(QVector3D direction)

当 Camera 的方向发生变化时，会发出该信号。
