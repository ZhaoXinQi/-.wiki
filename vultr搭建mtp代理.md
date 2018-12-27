## 原创:逗比 [地址链接](https://doubmirror.cf/939koj07-2.html)
## vultrd搭建mtp代理
系统要求
CentOS 7 / Debian 7+ / Ubuntu 14.04 +

推荐 Debian 7/8 x64，这个是我一直使用的系统，我的脚本在这个系统上面出错率最低。

执行下面代码并运行脚本
`wget -N --no-check-certificate https://raw.githubusercontent.com/ToyoDAdoubiBackup/doubi/master/mtproxy.sh && chmod +x mtproxy.sh && bash mtproxy.sh`
运行后会出现操作菜单,根据菜单提示即可完成
进入下载脚本的目录并运行脚本
`./mtproxy.sh`

### 其他操作
**启动**：`/etc/init.d/mtproxy start`

**停止**：`/etc/init.d/mtproxy stop`

**重启**：`/etc/init.d/mtproxy restart`

**查看状态**：`/etc/init.d/mtproxy status`

**安装目录**：`/usr/local/mtproxy`

**配置文件**：`/usr/local/mtproxy/mtproxy.conf`

**日志文件**：`/usr/local/mtproxy/mtproxy.log`

