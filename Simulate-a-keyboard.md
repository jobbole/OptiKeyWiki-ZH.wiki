模拟键盘
======
OptiKey 除了在 “对话（Conversation）” 模式下有些特殊外，其原理就是模拟按键键入（比方说，键入什么就输出什么，和你用外置键盘时一样），键盘键入模拟的过程是这样的：

1.  注视你想开始输入的应用，比如你想键入字母到微软的 Word，又或者在 Gmail 里写封邮件。你也可以用鼠标选中应用程序，将其激话到前台，或者用 OptiKey 模拟鼠标选中（详情请参看 ['模拟鼠标'](https://github.com/jobbole/OptiKeyWiki-ZH/blob/master/%E6%A8%A1%E6%8B%9F%E9%BC%A0%E6%A0%87.md)）。

2. 通过选中 OptiKey 中的按键来键入字母和单词。当你选取对应的按键，它会同时出现在提示框（scratchpad）和你选中的应用中。利用回删键（BackOne）和清空键（BackMany）可以删除错误（详情请参看 ['Type your first word'](https://github.com/jobbole/OptiKeyWiki-ZH/blob/master/Type%20your%20first%20word.md)）。

![Simulating a physical keyboard to type into Microsoft Word](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Typing_Into_Word.png)

键盘最后一行为 “修饰（modifier）” 按键，例如 Shift，Ctrl，Win 和 Alt 等。

![Shift key](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Key_Shift_Up.png)
![Ctrl key](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Key_Ctrl_Up.png)
![Win key](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Key_Win_Up.png)
![Alt key](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Key_Alt_Up.png)

这些按键的效果和外置键盘上的完全一样，同样能和其他按键一起按下构成组合键。在选取其中某个键后，在恢复到未选取（UP）状态以前，它会遍历（cycles）三个状态；未选取（UP），选取（DOWN），和锁住（LOCKED DOWN）。例如，Shift  键处理过程如下：

![Shift key](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Key_Shift_Up.png)
 ⇨
![Shift key](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Key_Shift_Down.png)
 ⇨
![Shift key](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Key_Shift_Locked_Down.png)
 ⇨
![Shift key](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Key_Shift_Up.png)
etc...

这就使得同时按下或者锁住某些键变得容量。例如，选取 Ctrl 键按下，接着按下 “P” 键来发送 “打印（Print）” 命令到当应用用。除非是在锁住（LOCKED DOWN）状态，否则选取 “P” 键以后 Ctrl 键会自动松开。

如果在其他应用键入时却发生了一些意想不到的问题，先检查 “修饰（modifier）” 键是否按下，这会影响实际输入的按键选取。

注意，当改变键入位置时（比如说，当你开始写新邮件，或者切换到其他应用），最好清理提示框（scratchpad）（通过选取清理（Clear）键）：

![Clear key](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Key_Clear_Up.png)

---

**外置键盘**

“物理” 键盘包含 “其他” 标准键盘上的按键，例如说，功能按键（function keys）（F1-F12，PG UP，PG DN，INSERT，等等）

1. 选取 “菜单（Menu）” 键：
    ![Menu key](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Key_Menu_Up.png)

2.  选取 “物理（Physical）” 键：
    ![Menu keyboard with numbers](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Keyboard_Menu_Numbered.png)

“物理” 键盘如下：

![Physical keyboard](https://github.com/JuliusSweetland/OptiKey/blob/gh-pages/images/Keyboard_Physical.png)
