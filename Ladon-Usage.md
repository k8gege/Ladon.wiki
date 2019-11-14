### K8Ladon5.5 20191109
## Ladon使用非常简单
虽然Ladon功能丰富多样,但使用却非常简单,任何人都能轻易上手<br>
只需两个参数就可用90%的功能,一个模块就相当于用一个新工具<br>

### 0x000 运行环境
Ladon.exe可在Windows命令行下使用，支持Cobalt Strike插件化使用<br>

### 0x001 直接运行
直接运行默认扫描当前机器所处C段,5.4版本已取消,需ip.txt/url.txt/host.txt/domain.txt等<br>
命令: Ladon<br>

### 0x002 指定IP/IP段/URL/主机名/域名
命令: Ladon IP 或 Ladon URL 或 Ladon IP/24 <br>
例子: Ladon 192.168.1.8/24 或 Ladon http://192.168.1.8<br>
例子: Ladon baidu.com SubDomain<br>

### 0x003 指定模块
加载内置模块注意区分大小写<br>
命令: Ladon 扫描参数<br>
例子: Ladon MS17010<br>
命令: Ladon IP/URL/IP段 扫描参数<br>
例子: Ladon 192.168.1.8/24 MS17010  或 Ladon http://192.168.1.8 MS17010<br>

### 0x004 nocheck参数
Ladon默认扫描通过ICMP探测存活IP,再加载模块,大部份内网代理工具并不支持ICMP协议。<br>
或目标大量机器存在防火墙或禁Ping，这种情况下需要Ladon功能扫描内网则需加nocheck<br>
命令: Ladon nocheck<br>
命令: Ladon nocheck 扫描参数<br>
例子: Ladon nocheck MS17010<br>
命令: Ladon nocheck IP/URL/IP段 扫描参数<br>
例子: Ladon nocheck 192.168.1.8/24 MS17010<br>

### 0x005 参数加载DLL(C#)
参数加载自定义模块,仅限C#编译的DLL，其它语言需使用对应名称<br>
命令: Ladon any.dll<br>
命令: Ladon nocheck any.dll<br>
命令: Ladon IP/URL/IP段 any.dll<br>
例子: Ladon s2rce.dll<br>
例子: Ladon nocheck s2rce.dll<br>
例子: Ladon IP/URL/IP段 s2rced.dll<br>
参考: [C#端口扫描DLL源码](https://github.com/k8gege/K8Cscan/wiki/C%23%E6%8F%92%E4%BB%B6DLL%E6%BA%90%E7%A0%81-%E6%89%B9%E9%87%8F%E7%AB%AF%E5%8F%A3%E6%89%AB%E6%8F%8F)<br>

### 0x006 参数加载EXE(C#)
参数加载自定义模块,仅限C#编译的EXE,其它语言使用scan.exe名称<br>
命令: Ladon any.exe<br>
命令: Ladon nocheck any.exe<br>
命令: Ladon IP/URL/IP段 any.exe<br>
例子: Ladon s2rce.exe<br>
例子: Ladon nocheck s2rce.exe<br>
例子: Ladon IP/URL/IP段 s2rced.exe<br>
参考: [C#Base64加密解密EXE源码](https://github.com/k8gege/K8Cscan/wiki/C%23%E6%8F%92%E4%BB%B6EXE%E6%BA%90%E7%A0%81-%E6%89%B9%E9%87%8FBase64)

### 0x007 调用任意EXE
将任意语言编写的EXE改名为scan.exe放置于根目录,程序特点仅需一个参数，请参考例子源码<br>
然后运行Ladon便自动将IP或URL传入scan.exe，通过多进程方式调用scan.exe进行批量操作<br>
优点可加载任意语言编写的POC，缺点效率低，部分程序不支持多线程方式调用将会导致崩溃<br>
例子:[C#/VC/PYTHON编译的EXE无需配置加载](https://github.com/k8gege/K8Cscan/tree/master/Example/EXE)

### 0x008 调用其它DLL
调用同Scan.exe,运行Ladon即可，编写DLL请参考对应例子源码<br>
Delphi编写的DLL名称descan.dll<br>
VC 6.0编写的DLL名称vcscan.dll<br>
C# NET编写的DLL名称LadonPoc.dll,内存加载效率高，可改成任意名称通过参数加载<br>
例子: https://github.com/k8gege/K8Cscan/tree/master/Example

### 0x009 调用PowerShell
调用同Scan.exe,运行Ladon即可,编写脚本请参考对应例子源码<br>
PowerShell脚本名称psscan.ps1,运行Ladon后内存加载PS脚本，但效率还是比C#低<br>
例子: [PowerShell插件Base64加密解密源码](https://github.com/k8gege/K8Cscan/wiki/PowerShell%E6%8F%92%E4%BB%B6-%E6%89%B9%E9%87%8FBase64)

### 0x010 调用任意程序命令(多参数)
对于系统命令或一些非开源工具,需要批量调用时可配置Ladon.ini文件<br>
根目录创建Ladon.ini文件，仅需两个参数exe和arg,即可实现插件功能。<br>
Ladon.ini<br>
[Ladon]<br>
exe=cmd.exe<br>
arg=/c ping $ip$<br>

例子: [批量Windows上控](https://github.com/k8gege/K8Cscan/wiki/Ladon.ini%E4%BE%8B%E5%AD%90-%E6%89%B9%E9%87%8FWin%E4%B8%8A%E6%8E%A7)<br>
例子: [批量Linux上控](https://github.com/k8gege/K8Cscan/wiki/Ladon.ini%E4%BE%8B%E5%AD%90-%E6%89%B9%E9%87%8FSSH%E4%B8%8A%E6%8E%A7)

### 0x011 密码爆破模块
Ladon目录下需含有user.txt和pass.txt，否则无法进行密码爆破<br>
相关模块可能还需调用的第三方DLL，否则无法进行密码爆破<br>
例子: [MSSQL密码爆破](https://github.com/k8gege/K8Cscan/wiki/%E5%AF%86%E7%A0%81%E7%88%86%E7%A0%B4-MSSQL%E6%95%B0%E6%8D%AE%E5%BA%93)<br>
例子: [SSH密码爆破](https://github.com/k8gege/K8Cscan/wiki/%E5%AF%86%E7%A0%81%E7%88%86%E7%A0%B4-SSHscan(Linux))<br>
例子: [IPC密码爆破](https://github.com/k8gege/K8Cscan/wiki/%E5%AF%86%E7%A0%81%E7%88%86%E7%A0%B4-IpLadon(Windows))<br>
例子: [Oracle密码爆破](https://github.com/k8gege/K8Cscan/wiki/%E5%AF%86%E7%A0%81%E7%88%86%E7%A0%B4-Oracle%E6%95%B0%E6%8D%AE%E5%BA%93)<br>
例子: [FTP密码爆破](https://github.com/k8gege/K8Cscan/wiki/%E5%AF%86%E7%A0%81%E7%88%86%E7%A0%B4-FTP%E6%96%87%E4%BB%B6%E6%9C%8D%E5%8A%A1%E5%99%A8)<br>


### 0x012 Cobalt Strike
CS下Ladon与exe用法一致，以下链接包含全部功能演示<br>
https://github.com/k8gege/K8Cscan/wiki/5.Cobalt-Strike<br>

### 0x013 Exp生成器
Ladon Web Exp生成器包含4种提交方法Get/Post/Put/Delete,支持15个Http协议参数。<br>
用户无需编程能力，填写HTTP参数即可生成Web漏洞POC，快速扩展Ladon扫描能力。<br>
使用教程: [https://github.com/k8gege/K8Cscan/wiki/7.Exploit-Generator](https://github.com/k8gege/K8Cscan/wiki/7.Exploit-Generator)<br>
例子: [ActiveMQ GetShell Exploit](https://github.com/k8gege/K8Cscan/wiki/%E6%BC%8F%E6%B4%9E%E5%88%A9%E7%94%A8-CVE-2016-3088-ActiveMQ-GetShell-Exploit)

### 0x014 查看帮助
命令: Ladon help 或Ladon /? 或 Ladon --help 或Ladon -help<br><br>
Ladon 5.5<br>
By K8gege<br>
Usage:<br>
Ladon<br>
Ladon IP<br>
Ladon IP ScanType<br>
Ladon noping<br>
Ladon noping ip<br>
Ladon noping IP ScanType<br>
<br>
IP: [ip ip/24 ip/26 ip/8]<br>
ScanType:(Discover/Crack/Encode/Exploit)<br>
[OnlineIP OnlinePC OsScan PortScan CiscoScan]<br>
[WebScan SameWeb UrlScan WhatCMS WebDir SubDomain HostIP DomainIP]<br>
[MS17010 WeblogicPoc WeblogicExp PhpStudyPoc TomcatPoc Struts2Poc TomcatExp Acti<br>
vemqPoc]<br>
[FtpScan WmiScan IpcScan SmbScan VncScan]<br>
[MysqlScan MssqlScan OracleScan SshScan WeblogicScan RarScan]<br>
[EnumMSSQL EnumShare]<br>
[EnHex DeHex EnBase64 DeBase64]<br>
Txt load order<br>
ip24.txt > ip16.txt > ip.txt > url.txt > domain.txt > host.txt > str.txt<br>
Moudle load order<br>
netscan.dll > netscan.exe > psscan.ps1 > vcscan.dll > descan.dll > Ladon.ini<br>
Example: Ladon 192.168.1.8/24 OnlinePC<br>
Example: Ladon 192.168.1.8/24 *.ini<br>
Example: Ladon 192.168.1.8/24 *.ps1<br>
Example: Ladon 192.168.1.8/24 *.dll(c#)<br>
Example: Ladon 192.168.1.8/24 *.exe(c#)
<br>
### 为什么说Ladon使用非常简单?
虽然Ladon功能丰富多样,但使用却非常简单,任何人都能轻易上手<br>
调用不同模块,只需改模块名即可,不像很多工具刻意搞一堆参数<br>
如IP参数前面非要加个-h或-host,IP文件-f，URL参数非要-u等<br>
而Ladon不一样，判断用户输入参数是IP还是URL，使用不再烦琐<br>
只需两个参数就可用90%的功能,一个模块就相当于用一个新工具<br>
举个例子:<br>
用法一<br>
1.Ladon -h 192.168.1.8 -poc MS17010<br>
2.Ladon -h 192.168.1.8 -ck FtpCrack<br>
3.Ladon -u http://192.168.1.8 -exp S2RCE<br>
4.Ladon -f uxl.txt -exp S2RCE<br>
5.Ladon -d test.com -out Host2IP<br>
用法二<br>
6.Ladon 192.168.1.8 MS17010<br>
7.Ladon 192.168.1.8 FtpCrack<br>
8.Ladon http://192.168.1.8 S2RCE<br>
9.Ladon S2RCE (当前目录url.txt)<br>
10.Ladon test.com Host2IP<br>

你觉得是一简单还是二简单？很明显一需要知道一些单词缩写或全名<br>
有人写工具用整个单词有的缩写，不统一，用户不记得就得查看帮助<br>
比方说光IP就很多写法-i -ip -s -server -host -h，写工具的都统一了吗<br>
当功能模块非常多的时候，1234的写法看上去复杂显得作者非常牛B<br>
但是工具功能很多的时候，用户使用时往往只会记得常用的参数语法<br>
因此导致用户忽略工具的其它功能，使用其它独立工具(还未必最好用)<br>
比如WVS上的Http抓包发包功能，很多人估计都没用过，只用过扫描<br>
Ladon吸取以前写工具装逼的教训，让大家只要会一个功能就全都会<br>

