# 01: 主节点可以登录并记下现状

**What to build:** 能登录主节点并打开一条已有数据，同时知道它现在的计算机名、数据库位置、文件仓库路径和目录地址。这一张不改配置。

**Blocked by:** None (can start immediately)

**Status:** ready-for-agent

- [x] 能登录主节点并打开一条已有数据
- [x] 记下现在的计算机名、数据库位置、文件仓库路径、目录地址，以及它现在是不是单节点
- [x] 没有修改主节点上的配置

## Record

2026-12-03 用主节点的 Windows 账号登录。没有改 `wt.properties`、`db.properties`、`site.xconf` 或 hosts。当时 Windchill 没有在服务，HTTP Server ping 是 503。用现有的 `C:\ptc\Windchill_11.0\Windchill\bin\windchill.exe start` 把它启动。启动后 ping 返回 `HTTPServer Ping Succeeded`。

- 计算机名 `PLMDEV`。系统是 Windows Server 2012 R2 Datacenter。现在的地址是 `192.168.234.129`。
- Windchill 在 `C:\ptc\Windchill_11.0\Windchill`。属性里的访问名是 `http://plmdev.gongniu.cn/Windchill`，端口 80。`java.rmi.server.hostname` 和 `wt.rmi.server.hostname` 都是 `plmdev.gongniu.cn`。
- hosts 里 `plmdev.gongniu.cn` 仍指向 `192.168.226.128`。同一文件里还有 `172.16.1.52` 的可视化名字和 `172.16.1.10 plm.gongniu.cn`。
- 数据库是 Oracle 11.2.0.3。监听 `plmdev.gongniu.cn:1521`，服务名和实例名都是 `wind`，监听程序在跑，实例状态 READY。Oracle 主目录 `D:\app\Administrator\product\11.2.0\dbhome_1`。配置里的数据库用户是 `windchill11`。`WINDCHILL11` 里有 34858 条零件主数据。`WCADMIN` 里也能看到同名的零件表和仓库挂载表，连接用的是 `windchill11`。
- 文件仓库挂载在 `D:\vaults\defaultsystemrootfolder` 下的 `defaultsystemrootfolder_Folder_1`、`_Folder_2`、`_Folder_3`、`_Folder_7`，以及 `D:\vaults\defaultuploadrootfolder` 下的 `defaultuploadrootfolder_Folder_1`、`_Folder_2`。
- 目录是 `ldap://plmdev.gongniu.cn:389`，基项 `cn=configuration,cn=Windchill_11.0,o=ptc`。适配器是 `cn.gongniu.Ldap` 和 `cn.gongniu.EnterpriseLdap`。PTC Windchill Directory Server 在运行。
- 现在是单节点。`wt.db.dbCluster=false`，没有 `wt.cache.master.slaveHosts`，也没有 `wt.cache.master.hostname`。
- 从 `windchill11` 读到一条已有零件：编号 `12200148`，名称 `总装图`，版本 `A.1`。
- 用 Windchill 账号 `wcadmin` 打开 `http://plmdev.gongniu.cn/Windchill/app/#ptc1/tcomp/infoPage?oid=OR:wt.part.WTPart:2598457`，页面返回 `12200148, 总装图, A.1 (Design)`。
