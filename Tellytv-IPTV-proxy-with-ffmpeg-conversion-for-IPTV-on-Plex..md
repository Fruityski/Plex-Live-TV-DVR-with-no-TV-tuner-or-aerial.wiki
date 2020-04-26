## Overview
I am assuming you have a plex media server installed and setup. 
1) Download [Tellytv](https://github.com/tellytv/telly/releases/tag/1.1.0.6)
![](https://raw.githubusercontent.com/wiki/tellytv/telly/images/windows/windows-00b.png)
## tellytv
tellytv config
```##### telly.config.toml
[Discovery]                                    
  Device-Auth = "telly123"                     
  Device-ID = 987654321                         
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
### FFMpeg is enabled   
  FFMpeg = true             

[Log]
  Level = "warn"
  Requests = false

[Web]
  Base-Address = "127.0.0.1:6077"
  Listen-Address = "0.0.0.0:6077"

[[Source]]
  Name = "FreeviewNZ"
  Provider = "Custom"
### IPTV M3U File
  M3U = "http://i.mjh.nz/nz/raw-tv.m3u8"

  Filter = ""
  FilterKey = ""
  FilterRaw = false
  Sort = ""```

### ffmpeg