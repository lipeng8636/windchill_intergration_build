# 主节点用 Rehost 改到 plm1

主节点从快照「最新开发快照」用 Rehost 把访问名从 `plmdev.gongniu.cn` 改成 `plm1.gongniu.cn`。`wt.rmi.server.hostname` 和 `java.rmi.server.hostname` 都变成 `plm1.gongniu.cn`。Windows 计算机名和 Oracle 的监听主机名、JDBC 主机名由手工改成 `plm1`，不放进这次工具执行。实例和服务名保持 `wind`。入口 `plmuat.gongniu.cn` 等主节点用 `plm1` ping 成功后再加。

被放弃的做法是继续手改 `wt.properties` 里的域名，以及在 Rehost 里把数据库主机名改成 `plm1`。
