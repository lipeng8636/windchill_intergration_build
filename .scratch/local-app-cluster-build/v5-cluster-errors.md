# 按 V5 集群手册目录整理的实验报错

手册：`E:\workspace\plm\09-系统改造\06-系统集群\10-正式切换\02-操作手册\02-公牛_Windchill 11.0系统集群配置指导手册_V5.docx`。目录用的是这份手册抽出的章节。实验室只有两台应用节点，手册里的 `plmtra3` 整章不做。

名字对照：

| 手册 | 实验室 |
| --- | --- |
| 访问名 `plmtra.gongniu.cn` | `plmuat.gongniu.cn` |
| 节点一 `plmtra1.gongniu.cn` | `plm1.gongniu.cn` |
| 节点二 `plmtra2.gongniu.cn` | `plm2.gongniu.cn` |
| 节点三 `plmtra3.gongniu.cn` | 没有这台 |
| 安装目录 `D:\ptc\Windchill_11.0` | `C:\ptc\Windchill_11.0` |

主节点恢复后的地址是仅主机网 `192.168.64.128`（DHCP）。手册里的 `10.20.129.3` 不要写进 hosts。口令不记在这里。

下面只写这次实验里已经出现过的报错。某一节这次没碰到，就写「这次没有报错」。

## 1 文档说明

### 1.1 文档目的

这次没有报错。

### 1.2 读者范围

这次没有报错。

### 1.3 场景说明

手册用原来的单机主机名当访问名。实验室第一次 Rehost 把访问名写成了 `plm1.gongniu.cn`，节点名和访问名叠在一起。重做时访问名改为 `plmuat.gongniu.cn`。`wt.rmi.server.hostname` 用访问名，`java.rmi.server.hostname` 才用本机节点名。

### 1.4 高可用集群架构

#### 1.4.1 PLM 集群架构

这次没有报错。架构图没有改。

#### 1.4.2 可视化架构

这次不做可视化工人。没有报错。

#### 1.4.3 LDAP 故障转移架构

见 2.1.5 和 2.6。把 `plm2` 直接写进 `wt.federation.ie.ldapServer` 会变成未认证的第二段 LDAP，方法服务器以 LDAP 53 退出。

#### 1.4.4 Search Index 索引架构

见 2.1.2。索引仍留在主节点，主机名要从 `plmdev.gongniu.cn` 改成 `plm1.gongniu.cn`。

### 1.5 高可用配置准备

这一节包含把单机改名、以及用 Rehost 设置访问名。实验里的 Rehost 报错记在这里。

**计算机名改成 PLM1 之后，`ping plm1.gongniu.cn` 先出现 `fe80::` 或 `::1`。** Windows 把和计算机名相同的名字优先解析成 IPv6。目录和 Rehost 会连到这个链路本地地址。检查用 `ping -4`。跑 Rehost 或 `dsreplication` 前在当前窗口加 `set OPENDS_JAVA_ARGS=-Djava.net.preferIPv4Stack=true`（Rehost 用 `JAVA_TOOL_OPTIONS=-Djava.net.preferIPv4Stack=true`）。只加这一句不够，hosts 里的 IPv4 也必须是当前网卡地址。

**hosts 仍写着旧地址 `192.168.234.129`，网卡已经是 `192.168.64.128`。** `ping plm1.gongniu.cn` 报找不到主机。`ipconfig /flushdns` 不会改掉错误的 hosts 行。把 `plm1.gongniu.cn` 改成 `ipconfig` 里的实际 IPv4。

**第一次 Rehost 的目标名写成 `plm1.gongniu.cn`。** 工具把 `wt.rmi.server.hostname` 和 `java.rmi.server.hostname` 都写成节点名。访问名应是 `plmuat.gongniu.cn`。已从原始虚拟机重做，目标名用 `plmuat.gongniu.cn`。Rehost 成功后还要把 `java.rmi.server.hostname` 单独改回 `plm1.gongniu.cn`，工具不会只改其中一个。

**Rehost 日志 `BUILD SUCCESSFUL`，页面仍是 404，日志里是 `maxActive can't not set zero`。** `CtDataSourceProperty` 按 `wt.rmi.server.hostname` 在 `CtConstant` 里选 `db-local.properties`。`plm1.gongniu.cn` 和后来的 `plmuat.gongniu.cn` 都不在常量里，就去加载不存在的 `db-.properties`，`maxActive` 停在 0。前面的 `localhost:25` 发信失败不是这次起不来的原因。处理是给本机主机名补上 `suffix=local` 的常量，用 `C:\ptc\Windchill_11.0\Java\bin\javac.exe` 编译，class 放到 `codebase\ext\gongniu\newUI\common\`。`db-prod.properties` 不要动。数据库实例名保持 `wind`。

**`/Windchill/app/` 用 Windows 账号打开是 401。** 页面登录用 `wcadmin`。

**Rehost 没有改数据库主机名。** 第一次做完后 `wt.pom.jdbc.host` 仍是 `plmdev.gongniu.cn`。后来手工把监听和 `db.properties` 改成 `plm1.gongniu.cn:1521:wind`。`sqlplus / as sysdba` 里的 `ALTER SYSTEM REGISTER` 只是让实例重新向监听注册，不改主机名，也不改 SID。

### 1.6 防火墙开启及端口开放

这次没有报错。管理端口用的是 `5444`，不是 OpenDJ 默认的 `4444`。

## 2 Windchill 高可用集群配置

### 2.1 在 plmtra1 节点系统上配置

主节点是当前这台恢复后的虚拟机，Windows 计算机名 `PLM1`。

#### 2.1.1 plmtra1 节点 host 文件设置

见 1.5 的 IPv6 和旧 IP。实验室这两行是：

```text
127.0.0.1 plmuat.gongniu.cn
192.168.64.128 plm1.gongniu.cn plm1
```

`192.168.64.128` 以当时的 `ipconfig` 为准。`plm2` 的地址等克隆机开机后再加。不要写 `plm3`，不要写 `172.16.1.10`。

#### 2.1.2 Plmtra1 节点索引配置

**`xconfmanager -s wt.index.server.solrHost=plm1.gongniu.cn config\solrserver.properties -p` 报 `Extra unrecognized arguments`。** 目标文件不是位置参数，要加 `-t`。在 `C:\ptc\Windchill_11.0\Solr_Server\SolrServer` 下执行：

```bat
bin\xconfmanager.bat -s wt.index.server.solrHost=plm1.gongniu.cn -t config\solrserver.properties -p
```

从 Windchill 目录改的是另一个属性：

```bat
bin\xconfmanager.bat -s wt.index.solrHost=plm1.gongniu.cn -t codebase/wt.properties -p
```

命令里的横线必须是半角 `-`。从手册贴出来时容易变成 `–`，`xconfmanager` 会把它当成多余参数。Rehost 之后 `wt.index.solrHost` 仍可能是 `plmdev.gongniu.cn`，要改成 `plm1.gongniu.cn`。

`xconfmanager -u` 在这台 11.0 上不接受。用 `-s`、`-t`，再 `-p`。

#### 2.1.3 Plmtra1 节点集群基本参数配置

**从手册贴出的 `wt.cache.master.slaveHosts` 丢了空格，并且带了 `plm3` 和 `172.16.1.10`、`172.16.1.11`、`172.16.1.12`。** 值里有空格必须加引号。实验室是：

```bat
bin\xconfmanager.bat -s "wt.cache.master.slaveHosts=plm1.gongniu.cn plm2.gongniu.cn 192.168.64.128" -t codebase/wt.properties -p
```

`plm2` 的 IP 等克隆机的 `ipconfig` 出来后再补。上一轮克隆实验里这个值用了逗号、又没写 IP，方法服务器注册时 `ServerManagerImpl.checkAccess` 报 `access denied`。

另外三条按手册改成实验室的名字：

```bat
bin\xconfmanager.bat -s java.rmi.server.hostname=plm1.gongniu.cn -t codebase/wt.properties -p
bin\xconfmanager.bat -s wt.auth.trustedHosts=plm1.gongniu.cn -t codebase/wt.properties -p
bin\xconfmanager.bat -s ie.ldap.serverHostName=plm1.gongniu.cn -t codebase/WEB-INF/ieStructProperties.txt -p
```

`wt.auth.trustedHosts=plm1.gongniu.cn` 在这一节指的是应用节点，不是可视化工人。

#### 2.1.4 Plmtra1 节点 HTTP Server 配置

手册命令里有 `plm3.gongniu.cn`。实验室去掉第三台，在 `C:\ptc\Windchill_11.0\HTTPServer` 执行：

```bat
ant -f webAppConfig.xml addAuthProvider -DappName=Windchill -DproviderName=AdministrativeLdap -DldapUrl="ldap://plm1.gongniu.cn:389 plm2.gongniu.cn:389/ou=people,cn=AdministrativeLdap,cn=Windchill_11.0,o=ptc" -DbindDn="cn=Manager" -DbindPwd=manager
ant -f webAppConfig.xml addAuthProvider -DappName=Windchill -DproviderName=EnterpriseLdap -DldapUrl="ldap://plm1.gongniu.cn:389 plm2.gongniu.cn:389/ou=people,cn=EnterpriseLdap,cn=Windchill_11.0,o=ptc" -DbindDn="cn=Manager" -DbindPwd=manager
ant -f webAppConfig.xml regenWebAppConf
```

`-DbindPwd=manager` 是手册里的示例。`cn=Manager` 的口令如果不是这个词，两条都要换成目录里实际的口令。`plm2` 的目录还没起来时，先不要加 `plm2.gongniu.cn:389`。

#### 2.1.5 Plmtra1 节点 LDAP 配置

**`wt.federation.ie.ldapServer` 写成 `ldap://plm1.gongniu.cn:389 ldap://plm2.gongniu.cn:389` 之后，方法服务器退出，LDAP 53，`connection has not been authenticated`。** `codebase\WEB-INF\ie.properties` 的 `seeAlso` 第二段是没有账号的 `ldap://plm2.gongniu.cn`。处理是联邦 LDAP 只留 `ldap://plm1.gongniu.cn:389`。`plm2` 只放在 2.1.4 的 Apache `ldapUrl` 里。`ie.ldap.serverHostName.1` 和 `ie.ldap.serverPort.1` 如果已经写进 `site.xconf`，删掉后再 `xconfmanager -p`。

#### 2.1.6 Plmtra1 节点 Info*Engine 配置

手册正文写 `com.gongniu.*`。这次 Rehost 把前缀改成了 `cn.gongniu`。特性管理器里看到的是 `cn.gongniu.plmuat.namingService`、`cn.gongniu.plmuat.rpc`、`cn.gongniu.plmuat.servlet`，适配器是 `cn.gongniu.EnterpriseLdap` 和 `cn.gongniu.Ldap`。

两个适配器的提供者 URL 按图改成节点名，基准仍是 `dc=plmuat`，图上没有端口，也不加 `plm3`：

```text
ldap://plm1.gongniu.cn/dc=plmuat,dc=gongniu,dc=cn,cn=configuration,cn=Windchill_11.0,o=ptc
ldap://plm2.gongniu.cn/dc=plmuat,dc=gongniu,dc=cn,cn=configuration,cn=Windchill_11.0,o=ptc
```

`plm2` 的目录没起来之前，第二条先不要写。

#### 2.1.7 plmtra1 节点可视化临时存储配置

这次没有改共享临时目录，没有报错。

#### 2.1.8 plmtra1 节点 WVS 可视化后台配置

这次不做。没有报错。

#### 2.1.9 plmtra1 节点自动删除已完成可视化条目配置

这次不做。没有报错。

#### 2.1.10 plmtra1 节点 site.xconf 文件配置内容

只改 `site.xconf` 不会进入正在用的配置。必须再执行 `bin\xconfmanager.bat -p`，然后看 `codebase\wt.properties`。`xconfmanager -u` 不可用，见 2.1.2。

#### 2.1.11 启动 plmtra1 节点 Windchill 服务

**`Port already in use: 5002`。** 方法服务器已经退出，Server Manager 仍占着 5002。用 `netstat -ano | findstr :5002` 找到进程，确认是 Windchill 的 Java 再结束。不要结束 WindchillDS，不要结束 Oracle。

启动前清空 `C:\ptc\Windchill_11.0\Windchill\tomcat\instances` 和 Info*Engine 的 `compiledTasks`。手册写的是 `D:\ptc\...`，这台机器是 `C:\ptc\...`。

#### 2.1.12 验证 plmtra1 阶段 Windchill 启动服务

验证地址用访问名：

`http://plmuat.gongniu.cn/Windchill/servlet/WindchillGW/wt.httpgw.HTTPServer/ping`

正文应有 `HTTPServer Ping Succeeded`。404 或应用起不来时先看 1.5 的 `maxActive can't not set zero`，不要先去改 Nginx。

### 2.2 克隆 Plmtra1 节点到 plmtra2 节点

上一轮克隆盘上做过一次 Rehost，目标名误写成 `plm2.gongniu.cn`。那张盘后来不用了。当前主节点是恢复后的原始虚拟机。下面两条是那次克隆上的报错，下一轮克隆还会碰到。

**Rehost 的 `DBValidator` 报 `The Network Adapter could not establish the connection`，地址是 `plmdev.gongniu.cn` 的 `fe80::`。** 克隆机把 `plmdev` 解析成了自己，本机 Oracle 又没有监听。库在主节点。hosts 里 `plmdev.gongniu.cn` 只能指向主节点的 IPv4，然后 `ipconfig /flushdns`。只设 `preferIPv4Stack` 不够。

**`cluster.slave.rehost=true` 跑成功后，本机配置变成 `cn.gongniu.plm2.namingService`，目录里仍是克隆来的旧条目。** 这个开关不改目录数据。方法服务器要的名字在目录里不存在，就起不来。不要为了补这个名字再跑一遍 Rehost。

**`ldapsearch` 返回 `Result Code: 49`。** 绑定口令错了，还没有开始查条目。用 Rehost 配置里 `target.ldap.password` 的值，不要猜 `manager`。

### 2.3 克隆 Plmtra1 节点到 plmtra3 节点

实验室没有第三台。这一章跳过。

### 2.4 Plmtra2 节点系统配置

#### 2.4.1 Plmtra2 节点 host 文件配置

和 2.1.1 同一份名字。节点二的计算机名如果是 `PLM2`，`ping plm2.gongniu.cn` 也会先出 `fe80::`。注册 Server Manager 时带上去的就是这个地址，接着出现 2.4.3 的 `access denied`。

#### 2.4.2 拷贝 plmtra1 节点 PTC 目录

克隆整机时这一步手册允许跳过。这次没有单独的拷贝报错。

#### 2.4.3 Plmtra2 节点集群基本参数配置

这一节只改本机：

```bat
bin\xconfmanager.bat -s java.rmi.server.hostname=plm2.gongniu.cn -t codebase/wt.properties -p
```

**`Unable to register server`，里面是 `access denied`（`ServerManagerImpl.checkAccess`）。** 三件事叠在一起：`wt.rmi.server.hostname` 写成了另一台的 `plm1.gongniu.cn`；`plm2.gongniu.cn` 解析到 `fe80::`；`slaveHosts` 用逗号且没有两台的 IP。`wt.rmi.server.hostname` 必须仍是 `plmuat.gongniu.cn`。

#### 2.4.4 Plmtra2 节点 site.xconf 文件配置内容

和 2.1.10 一样，改完要 `xconfmanager -p`。

#### 2.4.5 启动 plmtra2 节点 Windchill 服务

**`http://plm2.gongniu.cn/Windchill/app/` 返回 503。** HTTP Server 后面的方法服务器没起来。当时 `plmdev.gongniu.cn` 在克隆机上解析不到主节点的库。hosts 指向主节点 IPv4 之后，503 过去，接着才是 2.4.3 的 `access denied`。不要只重启 Apache。

这一节不要在节点二上再启动一套 Solr。索引在主节点，见 2.1.2。

#### 2.4.6 验证 plmtra1 阶段 Windchill 启动服务

手册标题写成了验证 plmtra1，正文是节点二的验证。这次节点二还没重新配完，没有新的验证结果。

### 2.5 Plmtra3 节点系统配置

没有第三台。2.5.1 到 2.5.6 都跳过。

### 2.6 LDAP 复制同步

只在主节点的 `C:\ptc\Windchill_11.0\WindchillDS\server\bat` 执行。手册命令里的 `plmtra3` 那一条不做。正式机操作手册里没有这一步，是因为正式环境复制早就配好了，不是漏了。

**`dsreplication enable` 和 `initialize-all` 报 `Error reading data from server plm1.gongniu.cn:5444`，以及同样的 `plm2` 一行。详情是 `There is an error with the certificate presented by the server` / `simple bind failed`。** `--trustAll` 已经加上。端口是通的。

管理证书在 `config\admin-keystore`，别名 `admin-cert`。实验室这台 `CN=localhost`，创建日期 2017-09-21。正式机副本也是 `CN=localhost`，创建日期 2017-12-04，序列号不同，说明正式环境也没有把证书改成节点名。不要为了这条报错重签证书。

证书没有备用名称（SAN）。用 `plm1.gongniu.cn` 去连 `5444` 时，名字和 `CN=localhost` 对不上。改用 `--hostname localhost` 之后，证书这层过去了，说明问题出在连接用的名字，不是密钥库损坏。

同一窗口里指定 Windchill 自带的 Java 8，并关掉这层主机名核对：

```bat
set OPENDJ_JAVA_BIN=C:\ptc\Windchill_11.0\Java\bin\java.exe
set OPENDJ_JAVA_ARGS=-Djava.net.preferIPv4Stack=true -Dcom.sun.jndi.ldap.object.disableEndpointIdentification=true
set OPENDS_JAVA_ARGS=%OPENDJ_JAVA_ARGS%
```

`C:\ptc\Windchill_11.0\Java\java.exe` 是 17.0.18。`Java\bin\java.exe` 才是 1.8.0_202。控制面板连 `0.0.0.0:5444` 时弹出的 `No subject alternative names present` 是同一张证书：面板用 Java 的目录接口，把「没有备用名称」直接写出来了。`dsreplication` 只写成 `simple bind failed`。

**`--hostname localhost` 通过证书检查后，报 `error code 49 - Invalid Credentials`。** 手册里的 `--adminPassword admin` 不是这台目录 `5444` 的口令。`config\admin-keystore.pin` 是密钥库口令，不是这个管理用户的口令。

**`config\admin-backend.ldif` 里没有 `cn=admin` 这一条，所以没有 `userPassword` 可改。** 目录停掉之后，在文件末尾补上 `cn=admin,cn=Administrators,cn=admin data`，口令按手册设成 `admin`。服务开着时改这个文件，停机时会被旧内容盖掉。`EncodePassword` 直接用 `java -cp` 调用时会先要 `--configFile`，接着把当前目录 `bat` 当成安装目录去找 `bat\config\buildinfo`。这个文件实际在 `server\config`。后来没有再用这个工具，口令是写进 ldif 的 `{SSHA}` 哈希。

补上用户并重启后，`dsreplication status --hostname localhost` 不再报 49，改为 `Error reading registration information` / `TopologyCacheException`。这是还没有建立复制关系，`status` 读不到拓扑。这一条可以忽略，接着做 `enable`。`enable` 要等克隆机的 WindchillDS 已经启动，并且那边的 `5444` 管理用户也是 `admin`。

`cn=Manager` 在 `389` 上的口令是另一个账号。`dsreplication` 的 `--bindPassword` 用它，`--adminPassword` 用 `5444` 的 `admin`。

### 2.7 电子仓库配置

#### 2.7.1 电子仓库根文件夹更改

这次还没改根文件夹，没有报错。

文件服务器管理里有「电子仓库配置」和「电子仓库配置 [新]」。这是 Windchill 11.0 留下的新旧两个页面，读写同一套站点、电子仓库和文件夹，不是配出了两套仓库。手册画面是旧页面时，点不带 [新] 的那个。

#### 2.7.2 新建集群节点主机

这次还没做。没有报错。

### 2.8 可视化服务器配置

这次不做。没有报错。

### 2.9 负载均衡配置

手册这一节交给 F5。实验室不做 F5，入口改在物理机的 Nginx 上。程序在 `C:\nginx\nginx-1.31.10`，配置文件是 `conf\nginx.conf`。物理机 hosts 写 `127.0.0.1 plmuat.gongniu.cn`，浏览器才会进这台 Nginx。

`http` 里和 Windchill 有关的是这一段。上游是两台虚拟机的 80 端口，`ip_hash` 让同一客户端固定到同一节点。`192.168.64.128` 是主节点，`192.168.64.129` 是克隆节点；地址以两台机器当时的 `ipconfig` 为准。

```nginx
upstream windchill_nodes {
    ip_hash;
    server 192.168.64.128:80 max_fails=3 fail_timeout=30s;
    server 192.168.64.129:80 max_fails=3 fail_timeout=30s;
}

server {
    listen       80;
    server_name  plmuat.gongniu.cn;

    location = /ready {
        default_type text/plain;
        return 200 "plmuat entry ok\n";
    }

    client_max_body_size 2048m;
    proxy_connect_timeout 60s;
    proxy_send_timeout 600s;
    proxy_read_timeout 600s;

    location / {
        proxy_pass http://windchill_nodes;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Connection "";
        proxy_redirect http://192.168.64.128/ http://plmuat.gongniu.cn/;
        proxy_redirect http://192.168.64.129/ http://plmuat.gongniu.cn/;
        proxy_redirect http://plm1.gongniu.cn/ http://plmuat.gongniu.cn/;
        proxy_redirect http://plm2.gongniu.cn/ http://plmuat.gongniu.cn/;
    }
}
```

改完后在 `C:\nginx\nginx-1.31.10` 执行 `nginx -t`，通过再 `nginx -s reload`。先打开 `http://plmuat.gongniu.cn/ready`，正文应是 `plmuat entry ok`。这一句不转发到 Windchill，只说明 Nginx 和访问名已经接上。

克隆机还不能按 `plm2.gongniu.cn` ping 通之前，不要把日常入口切到这里。单节点验证仍直接打开主节点上的 `http://plmuat.gongniu.cn/Windchill`，那时访问名在虚拟机 hosts 里是 `127.0.0.1`。

## 3 验证高可用集群 Windchill 系统

两台都起来之后，用访问名打开 `http://plmuat.gongniu.cn/Windchill`。现在只验证过主节点 Rehost 之后的 ping 和零件页。节点二和目录复制还没做完，这一章还没有集群验证结果。
