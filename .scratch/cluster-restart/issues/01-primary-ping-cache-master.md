# 01: 主节点 ping 成功，主缓存只在主节点

**What to build:** 克隆节点保持关机。主节点单独完成集群配置后，从物理电脑能 ping 通它，主缓存只在主节点。

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] 克隆节点保持关机
- [ ] 从物理电脑解析 `plm1.gongniu.cn` 访问 ping，正文是 `HTTPServer Ping Succeeded`
- [ ] 主缓存只在主节点
- [ ] 命名服务仍是 `cn.gongniu.plm1.namingService`
- [ ] 目录连接只指向主节点这一套
