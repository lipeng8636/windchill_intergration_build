# 02: 克隆节点以 plm2 出现在仅主机网络上

**What to build:** 克隆节点换一块新网卡地址后再开机，以 `plm2` 出现在仅主机网络上。Windchill 不启动，也不拷贝主节点的 PTC 安装树。

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [ ] 克隆节点的网卡地址与主节点不同，两台可以同时开机
- [ ] 克隆节点的 Windows 名是 `plm2`
- [ ] 克隆节点的地址是 `192.168.64.12`，物理电脑和主节点都能 ping 通
- [ ] 克隆节点上的 Windchill 未启动
- [ ] 主节点的 PTC 安装树还没有拷到克隆节点
- [ ] 主节点的 Windows 名保持快照里的原样
