### FtpSniffer FTP密码嗅探
支持两种写法: FtpSniffer/SnifferFtp <br>
Example: Ladon FtpSniffer 192.168.1.8(本机某个IP相当于指定网卡)<br>
![FtpSniffer](https://k8gege.org/k8img/Ladon/exe/FtpSniffer.PNG)

### HttpSniffer HTTP密码嗅探
支持两种写法: HttpSniffer/SnifferHTTP<br>
Example: Ladon HttpSniffer 192.168.1.8(本机某个IP相当于指定网卡)<br>
![HttpSniffer](https://k8gege.org/k8img/Ladon/exe/HttpSniffer.PNG)

### Sniffer 网络嗅探
基于Socket RAW嗅探，无需安装Winpcap，但需管理员权限<br>
主要用于发现内网存活机器或嗅探管理员登陆FTP或WEB站点密码<br>
后续可能会添加其它功能可能另外写个专门用于嗅探的工具<br>

PS: 目前网上大部嗅探工具都是基于Winpcap抓包，某些机器针对其做限制，会提示找不到网卡无法嗅探。<br>
重点是不少程序不是GUI就是只能在Linux下用，如果你用py的SCAPY(需winpcap)来实现发现程序高达48M<br>
当然也可用于发现恶意木马上线地址(如Cobal strike默认一分钟才发包的netstat不一定看得到)<br>

Example: Ladon HttpSniffer 192.168.1.8(本机某个IP相当于指定网卡)<br>
![Sniffer](https://k8gege.org/k8img/Ladon/exe/Sniffer.PNG)
