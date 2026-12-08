# 03: 克隆节点用配置完成后的 PTC 完成 ping

**What to build:** 主节点 ping 成功之后，把它已配置完成的 PTC 安装树拷到克隆节点。克隆节点以 `plm2` 启动到自己的 ping 成功，入口也能 ping 成功。

**Blocked by:** 01 主节点 ping 成功，主缓存只在主节点；02 克隆节点以 plm2 出现在仅主机网络上

**Status:** ready-for-agent

- [ ] 拷贝发生在主节点 ping 成功之后
- [ ] 克隆节点的节点名是 `plm2.gongniu.cn`
- [ ] 克隆节点自己的 ping 正文是 `HTTPServer Ping Succeeded`
- [ ] 入口 `http://plmuat.gongniu.cn/Windchill/servlet/WindchillGW/wt.httpgw.HTTPServer/ping` 的正文是 `HTTPServer Ping Succeeded`
