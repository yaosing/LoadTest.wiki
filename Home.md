# 压测相关问题
## 如何测试带宽
* 使用iperf3测试机器之间的带宽[iperf3](https://iperf.fr/iperf-doc.php#3doc)<br>
iPerf3是一个用于主动测量IP网络上最大可达带宽的工具。它支持调优与定时、缓冲区和协议(TCP、UDP、SCTP与IPv4和IPv6)相关的各种参数。对于每个测试，它都报告带宽、损耗和其他参数。这是一个新的实现，它不与原始iPerf共享任何代码，而且也不向后兼容。iPerf最初是由NLANR/DAST开发的。iPerf3主要由ESnet /劳伦斯伯克利国家实验室开发。它是在一个包含三个条款的BSD许可下发布的。
* 使用方法<br>
[iperf使用方法](http://man.linuxde.net/iperf)
[iperf3使用方法](https://blog.csdn.net/jinguangliu/article/details/82468482)
* 带宽和什么因素有关，带宽的值为网路上的带宽的最小值（路由器，各个网卡） <br>
 1. 路由器
 2. 网卡<br>
查看linux网卡命令<br>
1、先使用ifconfig命令，查看当前所需ip对应的网卡名；<br>
2、命令：ethtool eno1（网卡名），此命令需采用root账号才能查看；<br>
* linux实时查看带宽使用nload命令<br>
安装nload<br>
`sudo apt-get install nload`<br>
运行nload,通过左右方向键来选择网卡进行监控<br>
`nload`<br>
## 压测工具
* [ab](https://httpd.apache.org/docs/2.4/programs/ab.html)<br>
mac默认自带ab<br>
[ab使用简单例子](https://yq.aliyun.com/articles/35251)
* [Jmeter](http://jmeter.apache.org/usermanual/get-started.html)<br>
[简单例子](https://www.ibm.com/developerworks/cn/java/l-jmeter/)
* 测试过程中jmeter显示cant assign ip address问题<br>
原因:端口都已经分配出去了, time_wait连接过多[tcpTimeWait](https://stackoverflow.com/questions/337115/setting-time-wait-tcp)<br>
解决办法：[mac解决办法](https://blog.csdn.net/ys5773477/article/details/73614220)<br>
[ubuntu解决办法](https://www.cnblogs.com/mungerz/p/10393279.html)<br>
[windows解决办法](https://www.cnblogs.com/pgf622/p/9109521.html)

## 监控工具
* jConsole
* [阿里Arthas](https://alibaba.github.io/arthas/)
* htop

   