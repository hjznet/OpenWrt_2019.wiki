# Aim
Configure OpenWrt
## Download
### Reference
https://github.com/coolsnowwolf/lede  
https://openwrt.org/  
https://github.com/openwrt/openwrt  
The first is where we download via git. If you are settling in China and you forked it to gitee.com, the speed of downloading would be higher.  
The second one is the offical website, we can find configuration files on it.  
The third on just likes the mirrors site of other websites, you can find openwrt-2019/2018/2015/... on it.  
### Notes
The configuration you must follow the instructions on the second website.  
`git clone https://github.com/coolsnowwolf/lede`  
`./scripts/feeds update -a `  
`./scripts/feeds install -a`  
Check up if you succeeded doing the later 2 operations.  
`make menuconfig`
Automatically doing the configurations now.  
`make -j1 V=s | tee download.mini.log`
Make the file, and can edit.
## Configuration
### Reference
The official website in the former part.  
### Notes
`Make kernel menuconfig`  
We can find reference on page https://blog.csdn.net/hpr1992/article/details/41048693