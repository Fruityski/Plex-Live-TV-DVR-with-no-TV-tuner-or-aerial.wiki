Create two files in the directory of **tellytv**
1) Create a bat file called ```starttelly.bat``` with the contents bellow be sure to update the location of telly.exe
```
@echo off
cd C:\Program Files (x86)\Telly
telly.exe
```

2) Create a VBS file in the directory of tellytv called ```tellyrun.vbs``` and include the contents bellow. 
```
Set oShell = CreateObject ("Wscript.Shell") 
Dim strArgs
strArgs = "cmd /c starttelly.bat"
oShell.Run strArgs, 0, false
```

3) Create a shortcut of the ```tellyrun.vbs``` then **run** the command ```shell:startup``` and paste the shortcut file in the Startup directory 
```
Location Example C:\Users\Administrator\AppData\Roaming\Microsoft\Windows\Start Menu\Programs\Startup
```