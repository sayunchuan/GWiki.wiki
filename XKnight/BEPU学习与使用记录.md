> 所有的BEPU集中讨论于1.0版本，具体可参考它的[Github地址](https://github.com/bepu/bepuphysics1)，项目后续也会在这个基础上替换为定点数版本

## Space

`Space`是BEPU的核心模拟器类，可以看作是物理世界的入口与管理器。

#### ISpaceObject.Tag

Tag是一个Object类型，按照官方设计，Tag是用来存储用户相关的数据的。

在官方给出的Charactor类中，Tag直接用来存储唯一id相关数据。

**为了扩展，便于我们更贴近Unity的使用习惯，我们要给ISpaceObject扩展一个Layer的属性，类型为Int32。**

