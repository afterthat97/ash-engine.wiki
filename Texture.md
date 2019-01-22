# Texture
## Public Types
### Texture Types
```
enum TextureType {Diffuse , Specular,  Bump}
```

描述了Texture 的类型。`Diffuse`为漫反射纹理, `Specular`为镜面反射纹理,  `Bump`为法线纹理。

## Public Functions
### Texture(TextureType textureType = Diffuse)

构造一个类型为漫反射纹理（`Diffuse`）的Texture。

### void loadFromFile(QString filePath)

从文件中读取纹理，路径为`fliePath`.

### void saveToFile()

把纹理保存至文件。

### void dumpObjectInfo(int level = 0)

将 Texture 自身的相关属性输出到控制台。

### void dumpObjectTree(int level = 0)
 将 Texture 自身以及其孩子（如果存在）的相关属性输出到控制台。

### bool enabled() const

返回 Texture 的可见性。

### TextureType textureType() const

返回 Texture 的种类。

### QString filePath() const

返回 Texture 的文件路径。

### const QImage & image() const

返回 Texture 的图片表示。

## Public Slots
### void setEnabled(bool enabled)

设置 Texture 的可见性。

### void setTextureType(TextureType textureType)

设置 Texture 的种类。

## Signals
### void enabledChanged(bool enabled)

当 Texture 的可见性发生变化时，会发出该信号。

### void textureTypeChanged(TextureType textureType)

当 Texture 的种类发生变化时，会发出该信号。

### void filePathChanged(const QString& filePath)

当 Texture 的文件路径发生变化时，会发出该信号。

### void imageChanged(const QImage& image)

当 Texture 的图片表示发生变化时，会发出该信号。
