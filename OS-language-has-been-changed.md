操作系统语言被修改
======

*操作系统语言被修改*

使用 OptiKey 后，操作系统的语言可能会被修订，比如，你的系统原来使用为英式键盘布局（English UK），可能会被改为法语键盘。为什么发生这个情况呢，其实并不是 OptiKey 修改了操作系统的语言，而是由于 Windows 8/8.1/10 (其他版本也可能存在) 的系统语言切换快捷键为 SHIFT+ALT 或者日是 WIN+空格，而在 OptiKey 开启后，常需要自动输入 SHIFT 键，这个时候如果再使用 ALT+M 打开管理控制台，那就会触发系统的 SHIFT+ALT 快捷链切换操作系统语言。

系统的这个快捷键配置是默认设置的，可以通过以下步骤进行关闭：

1. 打开控制面板
2. 单击 “区域和语言(Clock, Language, and Region)”
3. 单击 “语言(Language)”
4. 单击 “高级设置(Advanced Settings)”
5. 单击 “更换语言栏热键(Change language bar host keys)”
6. 在 “操作(Actions)” 和 “键序列(Key sequences)” 的列表中，选择相关操作，然后单击 “更改键序列(Change Key Sequence)”，将 “切换输入语言(Switch Input Language)” 和 “切换键盘布局(Switch Keyboard Layout)” 都设为 “无(Not Assigned)” 状态。


[更多设置](http://superuser.com/questions/698037/can-i-disable-the-altshift-shortcut-to-change-language-in-windows-8-1)
