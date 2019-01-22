# PointLight
## Public Functions
###  PointLight(QVector3D color = QVector3D(1, 1, 1), QVector3D position = QVector3D(0, 0, 0), QObject* parent = 0)

构造一个点光源，其父亲为 `parent`。

为了保证场景的树状结构正常工作，你应该为其指定一个 `Scene` 类型的父亲。

### void translate(QVector3D delta)

将 PointLight 进行平移变换，偏移量是 `delta`。

### virtual void dumpObjectInfo(int level = 0) = 0

将 PointLight 的相关属性输出到控制台。

### virtual void dumpObjectTree(int level = 0) = 0

将  PointLight 自身以及其孩子（如果存在）的相关属性输出到控制台。

### QVector3D position() const;

返回 PointLight 的位置。

### bool enableAttenuation() const;

返回 PointLight 是否开启衰减。

### QVector3D attenuationArguments() const;

返回 PointLight 的衰减参数。

### float attenuationQuadratic() const;

返回 PointLight 的二次衰减参数。

### float attenuationLinear() const;

返回 PointLight 的一次衰减参数。

### float attenuationConstant() const;

返回 PointLight 的常数衰减参数。

## Public Slots
### void setPosition(QVector3D position);

设置 PointLight 的位置。

### void setEnableAttenuation(bool enabled);

设置 PointLight 是否开启衰减。

### void setAttenuationArguments(QVector3D value);

设置 PointLight 的衰减参数。

### void setAttenuationQuadratic(float value);

设置 PointLight 的二次衰减参数。

### void setAttenuationLinear(float value);

设置 PointLight 的一次衰减参数。

### void setAttenuationConstant(float value);

设置 PointLight 的常数衰减参数。

## Signals
### void positionChanged(QVector3D position);

当 PointLight 的位置发生变化时，会发出该信号。

### void enableAttenuationChanged(bool enabled);

当 PointLight 的衰减开启情况发生变化时，会发出该信号。

### void attenuationArgumentsChanged(QVector3D value);

当 PointLight 的衰减参数发生变化时，会发出该信号。

### void attenuationQuadraticChanged(float value);

当 PointLight 的二次衰减参数发生变化时，会发出该信号。

### void attenuationLinearChanged(float value);

当 PointLight 的一次衰减参数发生变化时，会发出该信号。

### void attenuationConstantChanged(float value);

当 PointLight 的常数衰减参数发生变化时，会发出该信号。
