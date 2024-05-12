## Introduction

Caller inquired about using only 2 of her 3 monitors for Remote Desktop instead. 

## mstc

Came across a forum post regarding mstc which is remote desktop connection GUI that most know it as.
 
`mstsc.exe /? `
This will list the help menu

![image](https://github.com/protege987/Random-Notes/assets/16273220/fb879bb4-ac74-44c1-916a-354f33148a85)

`mstsc.exe /l`

This will list all the monitors

![image](https://github.com/protege987/Random-Notes/assets/16273220/5d8416a6-7f55-4532-9aa5-a07d8efeec65)

This shows the monitor IDs 

Now we know the IDs we can change the following settings on the RDP by either right the file > edit or use mstsc /edit file

use `multimon:i:1` - Telling to use multiple monitors
`selectedmonitors:s:0,1` - selecting which monitors to use

Now save file and launch. This works for me but there was an issue of having to move mouse to the right
to get to the left screen. I think this may have been an issue of which monitors I selected and specifying which monitor on
multimon setting.

## source

* https://superuser.com/questions/472346/remote-desktop-use-two-out-of-four-monitors
* https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/mstsc
* https://learn.microsoft.com/en-us/windows/win32/gdi/enumeration-and-display-control