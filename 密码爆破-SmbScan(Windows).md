### 23.SmbScan Windows密码爆破(Wmi被拒绝时可尝试,记录错误日志)
Example: Ladon 192.168.1.8/24 SmbScan<br>
此模块暂不支持CS(CS下可使用IpcScan代替)<br>
IpcScan和SmbScan的区别只是前者调用系统命令(由于无法获取错误日志加上调用外部命令所以速度慢)<br>
后者可获取错误日志，比方说无法解析或不可连，我就不再爆破下去，速度当然快了，再者可记录错误日志<br>
爆破结果告诉你哪些机器不可连接，这样你就知道不是密码不对，而是目标不给你通过该方式连<br>

![](https://k8gege.github.io/k8img/Ladon/exe/SmbScan.gif)