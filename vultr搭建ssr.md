
## 原创:逗比  [原创链接](https://doubmirror.cf/z2a4lk3l.html)
我只是做一个记录,防止丢失在网络找不到

## 部署完vps服务器
这是2.0的脚本<br>
  ` wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubiBackup/doubi/master/ssr.sh && chmod +x ssr.sh && bash ssr.sh `
执行完脚本就按照提示往下执行就可以完成<br>
运行脚本<br>
	`bash ssr.sh` <br>
完(这只是一个简单的记录)

### 问题
搭建完成后vps能够ping通,也能连上XShell,但是ssr连不上有可能是端口没有打开<br>
解决办法:<br>
	`firewall-cmd --zone=public --add-port=2333/tcp --permanent`<br>
	`firewall-cmd --reload`<br>
按顺序执行这两条,然后重启一下ssr.就可以连接了