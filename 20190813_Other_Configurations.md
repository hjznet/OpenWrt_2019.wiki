# Aim
After doing those basic configurations, we need do something further more.
## Configuration Files
Web interface
Log in the system using LuCI and manage packages via WebUI. 
Navigate to LuCI → System → Software.
Click Update lists button to fetch a list of available packages.
Fill in Filter field and click Find package button to search for a specific package.
Switch to Available packages tab to show and install/remove the packages.
### Reference
None.
### Notes
Additionally, some useful instructions will help a lot when we are waiting for configuring or downloading.  
`screen -ls` shows all the process.  
`screen -rx $PROCESS_NUM` can make the process going on.  
The details of usage of screen can be found in manual pages, and the basic function of this instruction is to do workings in the background.  
## Modify
### Failure
The hardware can't match the configuration files we download from the official website.  
`ipconfig`(in WIN) `ifconfig`(in CentOS) show the address of your machine.  
Alert the operation system from CentOS to Windows 10, open 192.168.10.1/ in browser, and update the hardware.  
Failed.
## Weather Searching Function Attachment
### Search
Search weather openwrt on github.com/ or baidu.com/ or somewhere else.  
If there are too much outputs aren't match your prospect, you can use advanced search for more details.  
> <tr><td width="33%"><%:本地天气%></td><td > <iframe width="800" scrolling="no" height="120" frameborder="0" allowtransparency="true" src="//i.tianqi.com/index.php?c=code&id=19&icon=3&py=chengdu&temp=1&num=5&site=12"></iframe></td></tr>  

And when you find the usable result, make it usable in your codes.