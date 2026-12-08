# 系统改名使用 Rehost 工具

实验环境里的访问名和节点名，按《Windchill 11.0系统Rehost更改域名配置指导手册》和 PTC Windchill Rehosting Utility 11.0 M030-CPS01 修改。不手改 `wt.properties` 里的域名来代替这个工具。

主节点先做，`cluster.slave.rehost=false`。克隆节点后做，`cluster.slave.rehost=true`。生产上线、保留 `plm.gongniu.cn` 不做 rehost 的那句，仍然不在这次实验里。
