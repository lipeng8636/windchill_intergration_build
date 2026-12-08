# Rehost 手工笔记（2026-12-03）

这次实验里，Rehost 工具本身在两台机器上都跑完了。主节点改完后能打开原来那条零件。克隆节点的工具也是 `BUILD SUCCESSFUL`，但方法服务器没有因此单独起来。后面的 503、`access denied`、LDAP 53 都是工具跑完之后的事。

口令不要写进这份笔记。数据库口令用 `C:\ptc\Windchill_11.0\Windchill\db\db.properties` 里的 `wt.pom.dbPassword`。目录口令用已有 `conf\rehost.properties` 里的 `target.ldap.password`。Windchill 页面用自己的账号 `wcadmin`，不要用 Windows 的 Administrator。

工具目录（两台都是）：

`C:\ptc\Windchill_11.0\Windchill\MED-61225-CD-110_M030`

Windchill 目录：

`C:\ptc\Windchill_11.0\Windchill`

不要手改 `wt.properties` 里的域名来代替 Rehost。集群项后面用 `xconfmanager` 改 `site.xconf`，再执行 `-p`。

## 1. 主节点 plm1

虚拟机：`F:\Gongniu_Windchill11M030_CPS02`。做这次改名时地址还是 `192.168.234.129`。后来改到仅主机网，地址变成 `192.168.64.11`。库一直留在这台机器上。

改名前先确认：

- Oracle 监听在 `plmdev.gongniu.cn:1521`，实例和服务名都是 `wind`，用户 `windchill11`。
- `wt.rmi.server.hostname` 还是 `plmdev.gongniu.cn`。

### 1.1 停服务，改 hosts

停 Windchill 和索引。HTTP Server 和 WindchillDS 留着，工具还要连目录。

```bat
cd /d C:\ptc\Windchill_11.0\Windchill\bin
windchill.exe stop
```

`C:\Windows\System32\drivers\etc\hosts` 里，把原来指向别处的 `plmdev.gongniu.cn` 改到这台机器。当时写的是：

```text
192.168.234.129 plmdev.gongniu.cn plm1.gongniu.cn plm1
```

改到仅主机网之后，主节点这一行应是：

```text
192.168.64.11 plmdev.gongniu.cn plm1.gongniu.cn plm1
```

`plmdev.gongniu.cn` 必须继续指向这台机器。Rehost 不改实例名，监听还挂在这个名字上。

### 1.2 写 `conf\rehost-plm1.properties`

不要覆盖原来的 `conf\rehost.properties`。新建一份。`test.prop.values.only` 先写成 `true` 做检查，确认日志里的源和目标名字对，再改成 `false` 正式跑。

```properties
rehost.useCase=rename
rehost.keystore.clear=false
rehost.log.passwords=false
test.prop.values.only=false
target.wt.home=C:\ptc\Windchill_11.0\Windchill
target.java.home=C:\ptc\Windchill_11.0\Java
target.db.vendor=oracle
target.db.username=windchill11
target.db.password=<db.properties 里的 wt.pom.dbPassword>
target.db.hostname=plmdev.gongniu.cn
target.db.port=1521
target.db.serviceName=wind
target.directory.ldap=C:\ptc\Windchill_11.0\WindchillDS
target.ldap.username=cn=Manager
target.ldap.password=<原 rehost.properties 里的 target.ldap.password>
target.ldap.baseDn=cn=configuration,cn=Windchill_11.0,o=ptc
target.ldap.hostname=plm1.gongniu.cn
target.ldap.port=389
source.local.domain=plmdev.gongniu.cn
target.httpserver.port=80
target.httpserver.ssl.port=443
source.directory.windchill=C:\ptc\Windchill_11.0\Windchill
target.directory.windchill=C:\ptc\Windchill_11.0\Windchill
target.directory.httpserver=C:\ptc\Windchill_11.0\HTTPServer
source.wc.hostname=plmdev.gongniu.cn
target.wc.hostname=plm1.gongniu.cn
target.fv.required=false
cluster.slave.rehost=false
```

主节点必须是 `cluster.slave.rehost=false`。数据库主机保持 `plmdev.gongniu.cn`，不要改成 `plm1`。

### 1.3 执行

在工具目录开命令行：

```bat
cd /d C:\ptc\Windchill_11.0\Windchill\MED-61225-CD-110_M030
rehost.bat conf\rehost-plm1.properties
```

2026-12-03 14:09 的结果是 `BUILD SUCCESSFUL`，用时 35 秒。备份在：

`C:\ptc\Windchill_11.0\Windchill\MED-61225-CD-110_M030\backups\rename_20261203_1409`

跑完后 `wt.properties` 里应是：

- `wt.rmi.server.hostname=plm1.gongniu.cn`
- `java.rmi.server.hostname=plm1.gongniu.cn`
- `wt.federation.ie.ldapServer=ldap://plm1.gongniu.cn:389`

`db.properties` 仍是 `wt.pom.jdbc.host=plmdev.gongniu.cn`，`wt.pom.serviceName=plmdev.gongniu.cn:1521:wind`。`wt.index.solrHost` 当时仍是 `plmdev.gongniu.cn`，因为 hosts 里这个名字还指向本机，索引能连上。

日志在 `C:\ptc\Windchill_11.0\Windchill\buildlogs\`，文件名类似 `003x-rehost.log`。以最后一行 `BUILD SUCCESSFUL` 为准。

### 1.4 报错：工具成功，页面 404，`maxActive can't not set zero`

现象：

- `http://plm1.gongniu.cn/Windchill/servlet/WindchillGW/wt.httpgw.HTTPServer/ping` 返回 404。
- 方法服务器进程在，`/Windchill/app/` 也是 404。
- `MethodServer-*.log` 里真正让应用起不来的是：

```text
java.lang.IllegalArgumentException: maxActive can't not set zero
```

前面的 `Couldn't connect to host, port: localhost, 25` 是发邮件失败，不是这次起不来的原因。

原因：`CtDataSourceProperty` 读 `wt.rmi.server.hostname`，再按 `CtConstant` 里的机器名选 `db-local.properties`、`db-dev.properties`、`db-test.properties` 或 `db-prod.properties`。改名前主机名是 `plmdev.gongniu.cn`，命中 `SEVER_HOST_LOCAL`，用的是 `db-local.properties`，里面 `maxActive=20`。改名后主机名变成 `plm1.gongniu.cn`，四个常量都不中，`suffix` 是空的，去加载不存在的 `db-.properties`。`maxActive` 停在 0，Druid 拒绝创建数据源，Spring 起不来，Tomcat 没有部署 `/Windchill/app/`。

处理：

1. 改源码 `E:\code\src\ext\gongniu\newUI\common\CtConstant.java`。`SEVER_HOST_LOCAL` 改成 `plm1.gongniu.cn`。测试、开发、生产那三行不要动。
2. 四个 `db-*.properties` 的 `dbUrl` 继续写 `jdbc:oracle:thin:@plmdev.gongniu.cn:1521:wind`。不要改实例名。`db-prod.properties` 指向另一台库，不要动。
3. 用 Windchill 自带的 Java 编译，把 `CtConstant.class` 放到虚拟机：

```bat
C:\ptc\Windchill_11.0\Java\bin\javac.exe -encoding UTF-8 -d C:\Windows\Temp\ct-build E:\code\src\ext\gongniu\newUI\common\CtConstant.java
```

class 复制到：

`C:\ptc\Windchill_11.0\Windchill\codebase\ext\gongniu\newUI\common\`

4. 重启 Windchill：

```bat
cd /d C:\ptc\Windchill_11.0\Windchill\bin
windchill.exe stop
windchill.exe start
```

验证：

- ping 正文含 `HTTPServer Ping Succeeded`。
- `http://plm1.gongniu.cn/Windchill/app/` 返回 200，基地址是 `http://plm1.gongniu.cn/Windchill/`。
- 零件页 `http://plm1.gongniu.cn/Windchill/app/#ptc1/tcomp/infoPage?oid=OR:wt.part.WTPart:2598457` 能看到 `12200148, 总装图, A.1 (Design)`。`#` 后面那段不会发给服务器，用来核对的是外壳页和零件接口各自的返回。

后来为克隆节点又加了 `SEVER_HOST_NODE2=plm2.gongniu.cn`，在 `CtDataSourceProperty` 里同样走 `suffix=local`。两台都部署了这份 class 之后，这一条才算补上。只改主节点时，克隆节点还会再撞上同一个 404。

`/Windchill/app/` 对 Windows 账号返回 401 是正常的。页面登录用 `wcadmin`。

## 2. 克隆节点 plm2

虚拟机：`D:\vm_gn\Gongniu_Windchill11M030_CPS02 的克隆.vmx`，地址 `192.168.64.12`。等主节点 Rehost 完成、两台已经在仅主机网上同时开机之后再做。不要在 `192.168.64.11` 上再跑一遍。

克隆节点不要启动自己的 Oracle。`OracleServiceWIND` 保持停止。库在主节点。

### 2.1 hosts

先备份 `hosts`。克隆节点写成：

```text
192.168.64.11 plmdev.gongniu.cn plm1.gongniu.cn plm1
192.168.64.12 plm2.gongniu.cn plm2
172.16.1.52 plmcwvs.gongniu.cn proeworker proeworker_1 proeworker_2 officeWorker1 officeWorker2
172.16.1.10 plm.gongniu.cn
```

然后：

```bat
ipconfig /flushdns
```

用下面的命令确认 `plmdev.gongniu.cn` 只解析到 `192.168.64.11`，不能出现 `fe80::`，也不能是 `192.168.64.12`：

```bat
ping plmdev.gongniu.cn
```

主节点上补一行，让它能找到克隆节点：

```text
192.168.64.12 plm2.gongniu.cn plm2
```

### 2.2 写 `conf\rehost-plm2.properties`

以主节点那份为底，只改这些项：

- `source.wc.hostname`：先看这台克隆盘上的 `wt.rmi.server.hostname`。这张盘没跑过主节点那次 Rehost，所以是 `plmdev.gongniu.cn`，不是 `plm1.gongniu.cn`。
- `target.wc.hostname=plm2.gongniu.cn`
- `target.ldap.hostname=plm2.gongniu.cn`
- `target.db.hostname` 仍是 `plmdev.gongniu.cn`
- `cluster.slave.rehost=true`

不要覆盖主节点上的 `rehost-plm1.properties`。

停克隆节点的 Windchill 和索引，HTTP 和 WindchillDS 留着。然后：

```bat
cd /d C:\ptc\Windchill_11.0\Windchill\MED-61225-CD-110_M030
rehost.bat conf\rehost-plm2.properties
```

先把 `test.prop.values.only=true` 跑一遍。日志里应看到 `target.wc.hostname=plm2.gongniu.cn`、`target.db.hostname=plmdev.gongniu.cn`、模块 `InfoEngine,Database,Apache`。这一遍 15:29 是成功的，它不落盘。再把 `test.prop.values.only=false`，正式跑。

正式成功的日志是 `RehostUtility_-1-0_1533.log` / `0038-rehost.log`，最后一行 `BUILD SUCCESSFUL`。跑完后：

- `java.rmi.server.hostname=plm2.gongniu.cn`
- `wt.rmi.server.hostname=plm2.gongniu.cn`
- `wt.federation.ie.ldapServer=ldap://plm2.gongniu.cn:389`

工具会把本机配置里的命名服务写成 `cn.gongniu.plm2.namingService`。目录数据不会跟着变成 `plm2`。见下面第 4 节。

### 2.3 报错：`The Network Adapter could not establish the connection`

正式跑第一次（约 15:31，`0036-rehost.log`）在 `rehost.xml:103` 的 `DBValidator` 失败：

```text
java.sql.SQLRecoverableException: IO 错误: The Network Adapter could not establish the connection
Caused by: java.net.ConnectException: Connection refused: connect
plmdev.gongniu.cn/fe80:0:0:0:6052:b0c4:7cce:536c%12 1521
```

原因有两层：

1. `plmdev.gongniu.cn` 被解析到克隆节点自己，而且 Java 先用了链路本地地址 `fe80::`。本机 1521 没有监听，所以 `Connection refused`。
2. 克隆节点按设计不启动自己的库。监听在主节点 `192.168.64.11:1521`。

处理：

1. 按 2.1 重写 hosts，让 `plmdev.gongniu.cn` 只对应 `192.168.64.11`。文件用 ANSI/ASCII 保存，不要留一条把 `plmdev` 指回 `192.168.64.12` 的旧行。
2. `ipconfig /flushdns`。
3. 再解析一次。结果里只能有 `192.168.64.11`。还有 `fe80::` 就不要跑工具。
4. 在克隆节点上确认主节点端口通：

```bat
ping 192.168.64.11
```

主节点上 `lsnrctl status` 应显示监听在 `plmdev.gongniu.cn:1521`。克隆节点的 `OracleServiceWIND` 保持停止。

只设 `JAVA_TOOL_OPTIONS=-Djava.net.preferIPv4Stack=true` 不够。这次是 hosts 改成纯 IPv4、并且 `plmdev` 指向 `.11` 之后，下一次才 `BUILD SUCCESSFUL`。

失败的那次没有改完配置。可以从同一份 properties 再跑。已经 `BUILD SUCCESSFUL` 的不要为了这个错误再跑一遍。

### 2.4 报错：`ldapsearch` 返回 `Result Code: 49 (Invalid Credentials)`

命令打在克隆节点：

```bat
cd /d C:\ptc\Windchill_11.0\WindchillDS\server\bat
ldapsearch.bat -h 127.0.0.1 -p 389 -D "cn=Manager" -w <口令> -b "cn=configuration,cn=Windchill_11.0,o=ptc" -s sub "(cn=*namingService*)" dn java.naming.provider.url
```

49 表示绑定口令错了，还没开始查条目。不要用占位符，也不要假设口令就是 `manager`。打开 `conf\rehost-plm2.properties`，用 `target.ldap.password=` 后面的值。WindchillDS 必须在运行。绑定成功后这条命令不再打印 `Invalid Credentials`。

第二次用 `-w manager` 时命令直接回到提示符、没有 49，只说明这个口令被接受了，或者过滤条件没有打出条目。要看的是 `dn:` 和 `java.naming.provider.url`。没有这些行，就是目录里没有 `plm2` 那一支。

## 3. 报错：Rehost 成功，方法服务器仍然起不来

克隆节点 `0038-rehost.log` 已经是 `BUILD SUCCESSFUL`。配置要找 `cn.gongniu.plm2.namingService`，地址要 `ldap://plm2.gongniu.cn:389`。

目录里查出来的还是克隆时的旧数据：`dc=plmdev`，`ptcServiceName=cn.gongniu.plmdev.namingService`，没有 `plm2` 这一支。`cluster.slave.rehost=true` 改的是本机 Windchill 配置，不会把目录条目改名。配置里的名字和目录里的名字对不上，方法服务器起不来。

这不是再跑一次 Rehost 能补上的。后面改集群时，命名服务保持目录里真实存在的 `cn.gongniu.plm1.namingService`，不要改成一个目录里没有的 `cn.gongniu.plm2.namingService` 或 `cn.gongniu.plmuat.namingService`。

## 4. 按集群手册续做时遇到的报错

主节点单独用 `plm1` 打开零件之后，又按集群手册改过两台的 hosts、`site.xconf` 和缓存。下面每条都是改完 Rehost 之后新出现的，按这个顺序对。

### 4.1 副本打开 `http://plm2.gongniu.cn/Windchill/app/` 是 503

当时副本上的库地址仍是 `plmdev.gongniu.cn`，而这台机器解析不到主节点。hosts 加上 `192.168.64.11 plmdev.gongniu.cn` 之后，这一条过去了。503 只说明 HTTP Server 后面的方法服务器没起来，要继续看方法服务器日志，不能只重启 Apache。

同一台克隆机上用 `plm1` 的配置能起来，是因为它连的是主节点的库和主节点那套已改好的名字。换成 `plm2` 的注册名之后，才会碰到下面的 `access denied`。

### 4.2 `Unable to register server` / `access denied`

日志：

```text
wt.util.WTRemoteException: Unable to register server; nested exception is:
java.lang.SecurityException: access denied
at wt.manager.ServerManagerImpl.checkAccess
```

适用的文章是 Windchill 10.0 到 11.0 的这篇：方法服务器向 Server Manager 注册时，主机名和受信任主机对不上。

这次实验里具体是三件事叠在一起：

1. `wt.rmi.server.hostname` 写成了另一台机器的 `plm1.gongniu.cn`。副本会把“站点自己”认成主节点。
2. 计算机名就是 `plm2` 时，本机解析 `plm2.gongniu.cn` 会先落到 `fe80::6052:b0c4:7cce:536c`。注册带上去的不是配置里的主机名。
3. `wt.cache.master.slaveHosts` 用了逗号，而且没有 `192.168.64.11` 和 `192.168.64.12`。Server Manager 对地址做 `checkAccess` 时，表里没有这个地址，就拒绝。

正式环境副本三的写法是：

- 共享名 `plm.gongniu.cn` 在每台 hosts 里都是 `127.0.0.1`。`wt.rmi.server.hostname` 用这个共享名。
- `java.rmi.server.hostname` 只用本机节点名。副本二写 `plm2.gongniu.cn`，主节点写 `plm1.gongniu.cn`。
- 节点名在 hosts 里写真实地址，不要写 `127.0.0.1`，也不要只剩一条 IPv6。
- `wt.auth.trustedHosts` 只写 `plm1.gongniu.cn`。
- `wt.cache.master.slaveHosts` 用空格隔开，主机名和地址都写上。

实验室没有 F5。共享名用了 `plmuat.gongniu.cn`，由物理机 Nginx 代替入口。两台虚拟机都写：

```text
127.0.0.1 plmuat.gongniu.cn
192.168.64.11 plm1 plm1.gongniu.cn plmdev plmdev.gongniu.cn
192.168.64.12 plm2 plm2.gongniu.cn
```

物理机也要有 `127.0.0.1 plmuat.gongniu.cn`，浏览器才会进本机 Nginx。主节点上原来的 `172.16.1.10 plm.gongniu.cn` 要去掉，避免共享名被送到正式环境。

`site.xconf` 里对应：

- `wt.rmi.server.hostname=plmuat.gongniu.cn`
- 主节点 `java.rmi.server.hostname=plm1.gongniu.cn`
- 副本 `java.rmi.server.hostname=plm2.gongniu.cn`
- `wt.auth.trustedHosts=plm1.gongniu.cn`
- `wt.cache.master.slaveHosts=plm1.gongniu.cn plm2.gongniu.cn 192.168.64.11 192.168.64.12`

只改 `site.xconf` 不会进正在用的配置。必须在 Windchill 目录执行：

```bat
cd /d C:\ptc\Windchill_11.0\Windchill
bin\xconfmanager.bat -p
```

然后看 `codebase\wt.properties`。`wt.rmi.server.hostname` 仍是 `plm1.gongniu.cn` 就说明没传播成功。运行中的进程读的是 `wt.properties`。

清缓存再启动。两个目录都清空：

- `C:\ptc\Windchill_11.0\Windchill\tomcat\instances`
- Info*Engine 的 `compiledTasks`

先启动主节点。ping 出现 `HTTPServer Ping Succeeded` 之后再启动副本。

`xconfmanager -u` 在这台 11.0 上不接受。要用 `-s` 加 `-t`，或者直接改 `site.xconf` 再 `-p`。

### 4.3 LDAP 53：`connection has not been authenticated`

`xconfmanager -p` 之后，两台 `wt.properties` 里 `wt.rmi.server.hostname` 已经是 `plmuat.gongniu.cn`，`slaveHosts` 也带上了两个地址。主节点方法服务器仍退出。

`codebase\WEB-INF\ie.properties` 的 `seeAlso` 变成两段：

```text
ldap://<已认证>@plm1.gongniu.cn/... ldap://plm2.gongniu.cn
```

第二段没有用户名和口令。WindchillDS 拒绝未认证连接，错误是 LDAP 53。同时按共享名生成的目录服务是 `cn.gongniu.plmuat.namingService`，属性里写的仍是 `cn.gongniu.plm1.namingService`，两边又对不上。

处理：两台的 `site.xconf` 里删掉

- `ie.ldap.serverHostName.1`（值 `plm2.gongniu.cn`）
- `ie.ldap.serverPort.1`（值 `389`）

`wt.federation.ie.ldapServer` 只留主节点：

```xml
<Property name="wt.federation.ie.ldapServer" overridable="true"
          targetFile="codebase/wt.properties"
          value="ldap://plm1.gongniu.cn:389"/>
```

再执行 `bin\xconfmanager.bat -p`。`seeAlso` 只能剩下带认证的 `plm1.gongniu.cn`，后面不能再有 `ldap://plm2.gongniu.cn`。

不要把手册 2.1.5 最后那条再执行一遍：

```bat
wt.federation.ie.ldapServer=ldap://plm1.gongniu.cn:389 ldap://plm2.gongniu.cn:389
```

这条已经造成过 LDAP 53。plm2 作为备用目录时，写在 Apache 的 `ldapUrl` 里，不写进 `wt.federation.ie.ldapServer`。

手册 2.1.4 当时还没做。`HTTPServer\conf\app-Windchill-AuthProvider.xml` 里两条 `ldapUrl` 都只有 `plm1`。要加备用目录时改成：

```xml
<ldapUrl>ldap://plm1.gongniu.cn:389 plm2.gongniu.cn:389/ou=people,cn=AdministrativeLdap,cn=Windchill_11.0,o=ptc</ldapUrl>
<ldapUrl>ldap://plm1.gongniu.cn:389 plm2.gongniu.cn:389/ou=people,cn=EnterpriseLdap,cn=Windchill_11.0,o=ptc</ldapUrl>
```

然后：

```bat
cd /d C:\ptc\Windchill_11.0\HTTPServer
ant -f webAppConfig.xml regenAllWebApps
```

重启顺序是 Apache，然后 WindchillDS，然后 Windchill。这一步放在主节点已经能 ping 通之后。

### 4.4 `Port already in use: 5002`

LDAP 53 把方法服务器打退出去之后，Server Manager 还占着 5002，下一次启动报端口已被占用，没有留下可用进程。

处理：查出占用 5002 的 Windchill Java 并结束它。不要结束 WindchillDS，不要结束 Oracle。确认 5002 空出来再 `windchill.exe start`。

```bat
netstat -ano | findstr :5002
```

`tasklist /fi "PID eq <上一步的进程号>"` 确认是 Windchill 的 Java，再 `taskkill /PID <进程号> /F`。

## 5. 重做时的停止点

工具成功的标志只有日志最后一行 `BUILD SUCCESSFUL`，外加 `wt.properties` 里的主机名。

主节点到此可以停：ping 成功，并且 `plm1` 能打开 `12200148`。数据库主机仍是 `plmdev.gongniu.cn`。

克隆节点到此可以停：`rehost-plm2` 的日志成功，本机 Oracle 没有启动，`plmdev.gongniu.cn` 解析到 `192.168.64.11`。目录里没有 `plm2` 条目是预期结果，不要为了补这个名字再跑一遍 Rehost。

接着做集群时，先只让主节点起来。`seeAlso` 还带未认证的 `ldap://plm2.gongniu.cn`，或者 ping 不是 `HTTPServer Ping Succeeded`，就不要启动副本。
