# 02: 主节点经 Rehost 后以 plm1 打开已有数据

**What to build:** 主节点按 Rehost 工具改名之后，用 `plm1` 打开改名之前就能打开的那条数据。数据库仍留在主节点上。

**Blocked by:** 01 主节点可以登录并记下现状

**Status:** ready-for-agent

- [x] 改名使用 Rehost 工具，主节点先做，没有用手改域名代替
- [x] 改完后能用 `plm1` 打开改名之前的那条已有数据
- [x] 数据库仍然在主节点上

## Record

2026-12-03 在主节点上用已有的 Rehost 工具执行 `rehost.bat conf\rehost-plm1.properties`。`cluster.slave.rehost=false`。结果 `BUILD SUCCESSFUL`，用时 35 秒。备份在 `C:\ptc\Windchill_11.0\Windchill\MED-61225-CD-110_M030\backups\rename_20261203_1409`。没有用手改 `wt.properties` 里的域名来代替这个工具。

- `wt.rmi.server.hostname` 和 `java.rmi.server.hostname` 现在是 `plm1.gongniu.cn`。目录是 `ldap://plm1.gongniu.cn:389`。
- 这台机器的 hosts 是 `192.168.234.129 plmdev.gongniu.cn plm1.gongniu.cn plm1`。
- 数据库还在这台机器上。`db.properties` 里 `wt.pom.jdbc.host=plmdev.gongniu.cn`，`wt.pom.serviceName=plmdev.gongniu.cn:1521:wind`，`wt.pom.jdbc.service=wind`。监听地址仍是 `plmdev.gongniu.cn:1521`。实例名没有改。
- 重启后，`http://plm1.gongniu.cn/Windchill/servlet/WindchillGW/wt.httpgw.HTTPServer/ping` 返回 `HTTPServer Ping Succeeded`。
- 用 `wcadmin` 请求 `http://plm1.gongniu.cn/Windchill/app/`，返回 200，基地址是 `http://plm1.gongniu.cn/Windchill/`。同一主机名上的 `ptc1/tcomp/infoPage?oid=OR:wt.part.WTPart:2598457` 返回 `12200148, 总装图, A.1 (Design)`。浏览器里对应的地址是 `http://plm1.gongniu.cn/Windchill/app/#ptc1/tcomp/infoPage?oid=OR:wt.part.WTPart:2598457`。`#` 后面的一段不会发给服务器。
- 这一页能起来，是因为 `CtConstant.SEVER_HOST_LOCAL` 已改成 `plm1.gongniu.cn`，编译后的 class 放到了 `codebase\ext\gongniu\newUI\common`。这是 MyBatis 认机器名用的，不是用来代替 Rehost 的。MyBatis 仍读 `db-local.properties`，库地址仍是 `plmdev.gongniu.cn:1521:wind`。
- `wt.index.solrHost` 仍是 `plmdev.gongniu.cn`。这个名字在同一台机器的 hosts 里，索引主机没有改成 `plm1`。
