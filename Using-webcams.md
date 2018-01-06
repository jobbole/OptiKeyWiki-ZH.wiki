使用摄像头
======

OptiKey 可以用鼠标或者眼动仪（推荐）来控制，也可以使用摄像头来控制。当前已有不少免费的应用支持使用摄像头跟踪头部运动，并将这些运动转换成屏幕上光标的移动。OptiKey 支持通过光标移动控制，这就意味着可以利用摄像头捕捉头部运动来控制 OptiKey。该方法与使用眼动仪的体验非常不同，不过效率很高。

以下这些应用都应支持 OptiKey：

* [Enable Viacam](http://eviacam.sourceforge.net/index.php) —— 免费且开源
* [Camera Mouse](http://www.cameramouse.org/) —— 免费
* [Open Gazer](http://www.inference.phy.cam.ac.uk/opengazer/) —— 免费且开源


*你也可以尝试其他能有效控制鼠标位置的方案（硬件或软件），例如[Quha Zono](http://www.quha.com/products-2/zono/)，不过这类的硬件解决方案会很贵。*

1. 不管你所选择的是哪个应用来通过摄像头控制光标位置，比如‘Enable Viacam’，启动它，完成配置，确保它可以轻松可靠地移动鼠标。

2. 如果你修改了 OptiKey 的输入设备（如眼动仪），那么重新设置 OptiKey 使用鼠标光标位置输入

3. 打开 OptiKey 的管理控制台（在 OptiKey 界面，按下键盘上的‘ALT’和‘M’），然后选择 “指向和选择（Pointing & Selecting）” 选项。

4. 修改 “来源（Source）” （在“指向（Pointing）”下）为 “鼠标位置（Mouse Position）”

5. 暂时保持 “按键选择来源（Key selection source）” 和 “点选择来源（Point selection source）” 的设置为 “固定（Fixation）”。

6. 适当[调慢 OptiKey](https://github.com/jobbole/OptiKeyWiki-ZH/wiki/Speed-up-&-slow-down)

7. 点击 “OK” 保存修改。OptiKey 可能需要重启，修改会被自动保存。

8. 当 OptiKey 重启后，即可响应鼠标光标的位置，试试移动你的头部（或任何摄像头应用在跟踪的部位）。将光标位置固定在一个键上，用定位（“停留（dwell）”） 来完成选择。

**注意：**从现在开始，每次运行OptiKey，它会尝试使用鼠标光标位置直到你修改指向源为其他设置。
