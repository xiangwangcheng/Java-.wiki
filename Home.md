使用Eclipse的远程调试工具：

1. 在远程服务器以debug模式启动程序：
java -Xdebug -Xrunjdwp:transport=dt_socket,server=y,address=8000 -jar remoting-debug.jar

2.Debug As ... -> Debug configurations ... 中，双击 Remote Java Application，如：

