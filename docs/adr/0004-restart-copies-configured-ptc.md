# 这次重启手工改名并拷贝配置后的 PTC

主节点这次改名已改由 ADR 0005 用 Rehost 完成。下面这段是当时放弃 Rehost 的记录。

主节点已恢复到快照「最新开发快照」，克隆节点是从这个快照新克隆的 `COPY_Windchill11M030CPS02`。这次不使用 Rehost。克隆节点的 Windows 名手工改为 `plm2`。主节点先完成集群配置并 ping 成功，再把它的 `C:\ptc` 拷到克隆节点。目录按公牛手册做同步：两套都保留，不重装，只在主节点执行 `dsreplication`。

被放弃的做法是再跑 Rehost，以及因为 instance key 相同就按灵翼文档重装克隆节点的目录。
