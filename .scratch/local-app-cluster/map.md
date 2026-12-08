## Destination

一份写在本仓库里的本地应用集群规格。规格写完、该做的决定都落下，这张地图就结束。创建虚拟机和安装 Windchill 不在这张地图里。

## Notes

领域词见 `GLOSSARY.md`。范围见 `docs/adr/0001-local-lab-is-two-application-nodes.md`，入口见 `docs/adr/0002-entry-is-nginx-on-the-physical-pc.md`。

已经定下的摆法：

- 主节点是 `F:\Gongniu_Windchill11M030_CPS02`，显示名 `Gongniu_Windchill11M030_CPS02`。克隆节点是 `D:\vm_gn`，显示名 `Copy_Windchill11M030_CPS02`。两台都是 VMware Workstation 虚拟机，Windows Server 2012 这一代，各 4 个 vCPU。内存分别是主节点 14264 MB（约 13.9GB）、克隆节点 6208 MB（约 6.1GB）。
- 数据库留在主节点虚拟机上。两台的文件仓库都指向 `plm1`，不用 `plmnas`。克隆节点通过 VMware 仅主机网络去用。不桥接，不加第三台机器。目录在克隆时已经有一份，Rehost 之后做 LDAP目录同步，来源是主节点。
- 入口是物理电脑上的 Nginx。目标名字是主节点 `plm1`、克隆节点 `plm2`、入口 `plmdev`。这三个名字用 Rehost 工具改，不手改。克隆节点还要换新的网卡地址。
- 完成线只停 Windchill 服务。主节点虚拟机保持开机。
- 参考资料在 `E:\workspace\plm\09-系统改造\06-系统集群`。加密文件跳过。规格里不写生产环境的口令。
- 后续会话先读这张地图、词汇表和上面两份架构决定。

## Decisions so far

- [入口名和克隆节点计算机名用哪几个字符串](issues/05-choose-names.md): 入口 `plmdev`，主节点 `plm1`，克隆节点 `plm2`。
- [从集群手册抽出两节点实验要保留的步骤](issues/02-extract-manual-steps.md): 保留两台应用节点的配置、主节点上的一套索引，以及手册里的目录复制和共享仓库；跳过第三节点、可视化、F5、性能调优和生产切换。详情在 [extract-manual-steps.md](research/extract-manual-steps.md)。
- [系统改名使用 Rehost 工具](../../../docs/adr/0003-rename-uses-rehost-utility.md): 访问名和节点名按 Rehost 手册改。主节点先做，克隆节点后做。
- [LDAP目录同步](issues/06-directory-replica.md): 不再拷贝目录文件。两台改名完成后，从 `plm1` 持续同步到 `plm2`。
- [文件仓库指向 plm1](issues/07-vault-share.md): 两台的文件仓库都指向 `plm1`，不用手册里的 `plmnas`。目录路径和共享权限还没定。

## Not yet specified

- 打开已有数据时，主节点上那套单独的索引服务算不算必须。手册只说它在主节点启动，克隆节点不启动第二套。
- 许可证跟着克隆走之后要不要改。
- 规格章节按保留下来的手册步骤来收，但截图里的 `site.xconf` 和主节点现状还没齐。

## Out of scope

- 可视化操作机集群。生产资料里有，两台虚拟机装不下，完成线也不要求发布可视化。
- F5，以及曾经考虑过的 Windows 网络负载均衡。入口已经改成物理电脑上的 Nginx。
- 第三个应用节点、性能调优、生产切换。实验环境改名仍然使用 Rehost 工具，这不算生产切换。
- 桥接到办公网。两台虚拟机现在的网卡地址相同，挂上去会抢身份。
- 关掉主节点虚拟机的电源后仍能打开数据。库和文件仓库会一起停。
- 把数据库或文件仓库搬到第三台机器。
