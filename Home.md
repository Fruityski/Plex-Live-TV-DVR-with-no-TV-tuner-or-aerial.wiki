## Overview
I am assuming you have a plex media server installed and setup with **plex pass** if you want DVR.
 
1) Download [Tellytv](https://github.com/tellytv/telly/releases/tag/1.1.0.6)
![](https://raw.githubusercontent.com/wiki/tellytv/telly/images/windows/windows-00b.png)
2) Download [FFMpeg] Binaries (https://www.gyan.dev/ffmpeg/builds/ffmpeg-tools.zip) 
3) Source your m3u8 file, I use the one for NZ Freeview provided by [Matt Huisman](https://www.matthuisman.nz/)
Check out his website [here](https://www.matthuisman.nz/) and m3u8 files [here](http://i.mjh.nz/)
He also provides XML EPG files for channels which we will need later.

Although I personally use as I find it works much better. 
https://nzxmltv.github.io/xmltv/guide.xml 
***
## Installation: 
Now you have the required files you can start. 
### FFMpeg
1) Extract and paste FFMpeg to the root directory of your C Drive, then rename the folder ffmpeg
2) From Windows **run** ```sysdm.cpl``` 
3) Click **Advanced** > **Environment Variables**,
You will then need to edit the **Path** under System variables or your user profile and create a directory link to FFMpeg. 

```Example: C:\FFmpeg\bin``` note Tellytv recommends that FFMpeg is installed on the root directory of your C Drive. 

Now you can test that its installed correctly! 
4) From command prompt print ```ffmpeg -codecs```
If you get a list of codecs you have successfully installed FFMpeg. 

***

## tellytv
1) From the root directory of your Tellytv.exe create a text file called telly.config.toml
With the contents below: 
Note ensure that this file is called ```telly.config.toml``` and not ```telly.config.toml.txt```
I recommend that you use something like [Notepad++](https://notepad-plus-plus.org/downloads/) to do so. 

**telly.config.toml**
```telly.config.toml
##### telly.config.toml ####

[Discovery]                                    
  Device-Auth = "telly123"                     
  Device-ID = 12345678                         
  Device-UUID = ""
  Device-Firmware-Name = "hdhomeruntc_atsc"
  Device-Firmware-Version = "20150826"
  Device-Friendly-Name = "telly"
  Device-Manufacturer = "Silicondust"
  Device-Model-Number = "HDTC-2US"
  SSDP = true

[IPTV]
  Streams = 3
  Starting-Channel = 1
  XMLTV-Channels = true

### FFMpeg is enabled ### 
  FFMpeg = true             

[Log]
  Level = "warn"
  Requests = false

[Web]
  Base-Address = "127.0.0.1:6077"
  Listen-Address = "0.0.0.0:6077"

[[Source]]
  Name = ""
  Provider = "Custom"
### IPTV M3U File - Example for New Zealand Freeview ###
  M3U = "http://i.mjh.nz/nz/raw-tv.m3u8"

  Filter = ""
  FilterKey = ""
  FilterRaw = false
  Sort = ""
```
***
## Installation from Plex. 
Now to add everything to plex.
1) Telly has a wonderful guide on how to install telly on Plex [here](https://github.com/tellytv/telly/wiki/Adding-Telly-to-Plex)

2) However, I recommend for New Zealand Freeview that you add https://nzxmltv.github.io/xmltv/guide.xml when you are presented with XMLTV Guide step from the DVR Setup. 
***

### Extras - Optional

Running tellytv silently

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
Alternatively, [here](https://github.com/tellytv/telly/wiki/Running-Telly%3A-Windows-Service) are the instructions to run telly as a service. 

Cheers, and Enjoy. 