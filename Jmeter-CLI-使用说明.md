# CLI MODE 命令行模式
**对于压测，必须在命令行模式执行脚本进行测试**
## 相关命令参数
* -n 声明使用命令行模式
* -t 测试脚本的名字 如：mydir/mytest.jmx
* -l 记录测试结果的文件名 如mydir/log.jtl
* -j jmeter运行日志文件名 如：mydir/test.log
* -r Run the test in the servers specified by the JMeter property "remote_hosts"
* -R [list of remote servers] Run the test in the specified remote servers
* -g [path to CSV file] generate report dashboard only
* -e generate report dashboard after load test
* -o output folder where to generate the report dashboard after load test. Folder must not exist or be empty

1. [Jmeter Report DashBoard](http://jmeter.apache.org/usermanual/generating-dashboard.html)
2. [JTL](https://cwiki.apache.org/confluence/display/JMETER/JtlFiles)

## The script also lets you specify the optional firewall/proxy server information:
* -H [proxy server hostname or ip address]
* -P [proxy server port] 

## 例子
```
jmeter -n -t my_test.jmx -l log.jtl -H my.proxy.server -P 8000
```
