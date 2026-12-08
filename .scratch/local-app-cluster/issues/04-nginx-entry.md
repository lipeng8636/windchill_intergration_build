Type: research
Status: open

## Question

物理电脑上的 Nginx 要把一个入口分到两台 Windchill 11.0 HTTP Server 时，会话保持和请求头必须怎么配，停掉其中一台 Windchill 服务后另一台才会接着服务？

入口不在虚拟机里。两台虚拟机用仅主机网络。完成线是停服务，不是关主节点的电源。结论要来自 Nginx 和 PTC Windchill 的原始文档，不要用生产环境的 F5 手册代替。
