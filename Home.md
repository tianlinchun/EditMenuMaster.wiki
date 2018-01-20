# 编辑菜单

## 编辑菜单是啥？
> 编辑菜单是显示的上下文菜单，用于提供可以在诸如文本视图或图像中的单词之类的选择上执行的命令。编辑菜单是复制，剪切和粘贴操作的一个组成部分，可以显示（复制，剪切，粘贴，选择和全选）命令。

还是不知道？？？看下图，眼熟！

![编辑菜单](http://wiki.jikexueyuan.com/project/ios-9-human-computer-interface-guidelines/images/217.png)


### 您必须自己管理该视图中对象的选择。

1. 选择符合用户操作习惯来呼出编辑菜单，如用户通过做出特定的触摸手势（例如，双击）来选择视图中的对象。
1. [包含的操作要符合当前场景](https://developer.apple.com/library/content/documentation/StringsTextFonts/Conceptual/TextAndWebiPhoneOS/UsingCopy,Cut,andPasteOperations/UsingCopy,Cut,andPasteOperations.html#//apple_ref/doc/uid/TP40009542-CH11)，如，对与文本的选择或拷贝翻译等，对与输入框的粘贴等。
1. 弹出的位置要合理，避免遮盖用户界面中的重要信息，并且自己记录管理选择状态。

当你确定用户请求了编辑菜单（可能是进行选择的操作）时，应完成以下步骤以显示菜单：

1. 调用获取全局菜单控制器实例UIMenuController的sharedMenuController类方法。
1. 计算选择的边界并用所得的矩形调用setTargetRect:inView:方法。编辑菜单显示在矩形的上方或下方，取决于选择距离屏幕的顶部或底部多近。
1. 调用setMenuVisible:animated:方法（使用YES这两个参数）来为选择上方或下方的编辑菜单的显示设置动画。