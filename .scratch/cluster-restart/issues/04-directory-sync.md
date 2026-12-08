# 04: 目录从主节点同步到克隆节点

**What to build:** 两台应用节点都能 ping 之后，按公牛手册把目录从主节点同步到克隆节点。两套目录都保留，不重装。同步只在主节点执行，初次填充的源是主节点。

**Blocked by:** 03 克隆节点用配置完成后的 PTC 完成 ping

**Status:** ready-for-agent

- [ ] 两套目录服务都在运行
- [ ] 同步只在主节点执行，克隆节点的目录没有重装
- [ ] 初次填充的源是主节点
- [ ] 克隆节点的目录里能搜到 `ptcServiceName=cn.gongniu.plm1.namingService`
