Type: task
Status: open
Blocked by: 01

## Question

在主节点虚拟机里，按《Windchill 11.0系统Rehost更改域名配置指导手册》和 PTC Windchill Rehosting Utility 11.0 M030-CPS01，把系统名改成目标名字。

目标：主节点 `plm1`，克隆节点 `plm2`，入口 `plmdev`。主节点先做，`cluster.slave.rehost=false`。克隆节点等主节点完成后再做，`cluster.slave.rehost=true`。

手册里的顺序是：先改数据库连接名并确认恢复环境能访问，再停 Windchill 和索引，保留 HTTP 与 WindchillDS，改 hosts，填写 `projects.properties` 和 `rehost.properties`，然后执行工具。不要手改 `wt.properties` 里的域名来代替。

现有域名和安装路径还没从主节点读出来，所以这张票先不能执行。
