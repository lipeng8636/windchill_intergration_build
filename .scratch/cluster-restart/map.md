## Destination

主节点从快照「最新开发快照」配到入口 `plmuat.gongniu.cn` 的 ping 返回 `HTTPServer Ping Succeeded`，主缓存只在主节点。克隆节点手工改名为 `plm2`，拷入配置完成后的 `C:\ptc`，再按公牛手册完成目录同步。

## Notes

领域词见 `GLOSSARY.md`。两台节点见 `docs/adr/0001-local-lab-is-two-application-nodes.md`，入口见 `docs/adr/0002-entry-is-nginx-on-the-physical-pc.md`。主节点改名见 `docs/adr/0005-primary-rehost-to-plm1.md`。ADR 0004 里「这次不用 Rehost」已不再用于主节点。

已经定下的做法：

- 主节点虚拟机是 `F:\Gongniu_Windchill11M030_CPS02`，当前快照是「最新开发快照」。克隆节点是 `D:\vm_gn\Gongniu_Windchill11M030_CPS02 的克隆.vmx`，显示名 `COPY_Windchill11M030CPS02`，由该快照新克隆，上面没有旧副本的 Rehost 结果。
- 两台网卡都是仅主机模式。地址目前都是 `00:0C:29:66:EA:AC`。克隆节点先换一块新网卡地址，再和主节点同时开机。主节点 `192.168.64.11`，克隆节点 `192.168.64.12`。
- 克隆节点的 Windows 名手工改为 `plm2`。主节点的 Windows 名保持快照里的原样。
- 主节点先做集群配置。`wt.rmi.server.hostname=plmuat.gongniu.cn`，`java.rmi.server.hostname=plm1.gongniu.cn`，`wt.cache.master.hostname=plm1.gongniu.cn`。`wt.cache.master.slaveHosts` 含 `plm1.gongniu.cn`、`plm2.gongniu.cn` 和两台 IP。命名服务保持 `cn.gongniu.plm1.namingService`。`wt.federation.ie.ldapServer` 先只留 `ldap://plm1.gongniu.cn:389`。
- 主节点 ping 返回 `HTTPServer Ping Succeeded` 之后，再把主节点的 `C:\ptc` 手工拷到克隆节点。拷的是配置完成后的目录，不是现在这份快照。
- 拷完后把克隆节点的 `java.rmi.server.hostname` 改成 `plm2.gongniu.cn`。然后启动克隆节点，直到它自己的 ping 也成功。
- 目录有两套，主节点一套，克隆节点一套，数据不进 Oracle。同步按公牛手册：不重装。两套目录服务都开着，只在主节点的 `C:\ptc\Windchill_11.0\WindchillDS\server\bat` 执行一次 `dsreplication enable`（`plm1.gongniu.cn` 对 `plm2.gongniu.cn`，端口 `5444`，基准 `o=ptc`，`--noSchemaReplication`），再执行 `dsreplication initialize-all`，源是 `plm1.gongniu.cn`。口令用实验室现有目录管理员。克隆节点上能搜到 `ptcServiceName=cn.gongniu.plm1.namingService` 即完成。

## Decisions so far

## Not yet specified

## Out of scope

- 用 Rehost 改这次的节点名。见 `docs/adr/0004-restart-copies-configured-ptc.md`。
- 按灵翼文档因为 instance key 相同而重装克隆节点的目录。这次按公牛手册直接同步。
- 文件仓库、可视化、第三个应用节点、性能调优、生产切换。
- 把目录数据写入 Oracle。库仍然只有主节点那一份。
