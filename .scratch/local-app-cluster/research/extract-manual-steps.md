# Two-application-node lab steps from the Gongniu Windchill 11.0 M030 cluster manuals

Question: which steps in the readable Gongniu Windchill 11.0 M030 cluster manuals belong in a lab with two application nodes, and which must be skipped?

Scope kept: application nodes, the shared directory, the file vault, and an index both nodes actually use. Scope skipped: visualization workers, F5, a third application node, performance tuning, and production cutover.

Passwords that appear on command lines in the manuals are omitted here.

## Sources

Readable procedure used, newest first:

| File | Why it is in this note |
| --- | --- |
| `10-正式切换\00-项目交付资料-正式\04 集群搭建配置手册\04-2公牛_Windchill 11.0测试系统集群配置指导手册_V3.docx` | Newest cluster procedure. Core properties: revision 34, modified 2022-04-29. Same steps as V5, plus one external-access row in §1.3. |
| `10-正式切换\02-操作手册\02-公牛_Windchill 11.0系统集群配置指导手册_V5.docx` | Starting manual. Core properties: revision 32, modified 2022-04-28. In-document change history stops at V3, 2022/04/27, 沈建勇. SHA-256 matches `10-正式切换\02-操作手册\02-公牛_Windchill 11.0系统集群配置指导手册_测试环境.docx`, so that copy is not a second procedure. |
| `08-集群操作说明\公牛_Windchill 11.0系统集群配置指导手册_V2.docx` | Older (revision 27, modified 2022-04-12). Used only where it is more specific: §2.7 writes the shared directory onto each application node. |
| `10-正式切换\02-操作手册\公牛_Windchill 11.0系统集群配置指导手册_V4.docx` | Same bytes as `...\02-操作手册\公牛_Windchill 11.0系统集群配置指导手册_V3.docx` (revision 31). Older than V5: no clone chapters, and `wt.cache.master.slaveHosts` has host names only. Not used for the keep list. |

Section numbers below are the V5 / 04-2 numbers unless the citation says V2.

Every readable cluster manual builds **three** application nodes (`plmtra1`, `plmtra2`, `plmtra3`). None of them publishes a two-node command. The keep list is the plmtra1 and plmtra2 portion of that procedure. Where a kept command also names `plmtra3` or `10.20.129.5`, that token is the third application node and is the part to leave out.

## Lab names the manuals actually use

From V5 and 04-2 §1.3. 04-2 is the newer file; its table matches V5 and adds rows 17–18.

| Role | Name in the manual | Address | Two-node lab |
| --- | --- | --- | --- |
| Database | `P-PLM-DB-TEST`, hosts alias `plmtradb` / `plmtradb.gongniu.cn` | `10.20.129.11` | Keep the hosts entry. The database server is not an application node. |
| Application node 1 | `plmtra1.gongniu.cn` | `10.20.129.3` | Keep |
| Application node 2 | `plmtra2.gongniu.cn` | `10.20.129.4` | Keep |
| Application node 3 | `Plmtra3.gongniu.cn` | `10.20.129.5` | Skip |
| File vault | `plmnas.gongniu.cn` | `10.20.129.9` | Keep |
| Access name | `plmtra.gongniu.cn` | 04-2 §1.3 also lists external IP `10.10.6.18` (rows 17–18, item 外部访问) | Keep the name on each application node's hosts file (`127.0.0.1 plmtra.gongniu.cn`, §2.1.1). Skip `10.10.6.18`; it is the external access address, in the same role as the F5 name in §2.9. |
| Visualization | `plmwvs1/2/3.gongniu.cn` | `10.20.129.6`–`.8` | Skip |

Install path assumed in §1.3: `D:\ptc\Windchill_11.0\Windchill`. Vault location assumed in the same section: `\\10.20.129.9\d$\vaults`.

## Steps to keep

### Prepare the two application nodes

- §1.5. Back up the whole PTC directory and the database. Rename the original single-node machine to `plmtra1.gongniu.cn`. Prepare two application servers, node 1 and node 2. The same section tells the reader to prepare a third application server and three visualization servers; those sentences are skips.
- §1.5 also says to set the access alias with the Rehost tool, and then says production keeps `plm.gongniu.cn` and does not rehost. See Skips for that production sentence. The Rehost procedure itself is not in this manual.
- §1.6. Leave the firewall off on `plmtra1` until §2.1 is done, then open the ports listed there. Keep the application ports (HTTP `81`, LDAP `389` / `636` / `8989`, WindchillDS `1689` and `5444`, Info*Engine, JDBC `1521`, method server and server manager, Solr `8085`, servlet `8006` and `8010-8018`, and the other non-worker ports in that list). Skip `WVS Worker Agent：5600`; that port is for visualization workers. The manual points at 《公牛_Windchill_11.0端口开放清单》. The file `10-正式切换\公牛端口执行.txt` has header `18 1B 03 1A` and was not opened, so this in-manual list is the readable port list.

### Node 1 (`plmtra1`)

- §2.1.1 hosts file. Keep:

  - `127.0.0.1   plmtra.gongniu.cn`
  - `10.20.129.11   plmtradb plmtradb.gongniu.cn`
  - `10.20.129.3    plmtra1 plmtra1.gongniu.cn`
  - `10.20.129.4   plmtra2 plmtra2.gongniu.cn`

  The same section's lines for `plmwvs*` / `proeworker*` and for `plmtra3` are skips. §2.4.1 repeats this file on node 2; trim it the same way.
- §2.1.2 index. Keep. Both nodes use one index on node 1; node 2 does not start its own index (see §2.4.5 below).

  - `xconfmanager -s wt.index.solrHost=plmtra1.gongniu.cn -t codebase/wt.properties -p`
  - `xconfmanager -s wt.auth.trustedHosts=plmtra1.gongniu.cn -t codebase/wt.properties -p`
  - In `<WT-HOME>/Solr/SolrServer/config`, set `Wt.index.server.solrHost=plmtra1.gongniu.cn` in `solrserver.properties` (the manual spells the filename `solrserver.propertiesr`). The "位置如下图" line is a figure; the directory sentence above is the only path in the text.

  §1.4.4 "Search Index索引架构" is a heading with no body text. There is no step that puts the Solr data directory on a share both nodes mount. The shared part is this host setting, which node 2 inherits when it is cloned or when `D:\ptc` is copied.
- §2.1.3 cluster parameters, in a Windchill shell. Keep all four commands. The manual's `slaveHosts` value includes the third node; leave out `plmtra3.gongniu.cn` and `10.20.129.5`.

  Newest text (V5 §2.1.3 and 04-2 §2.1.3), with the two spaces the file uses between the name list and each address:

  `xconfmanager -s wt.cache.master.slaveHosts=plmtra1.gongniu.cn,plmtra2.gongniu.cn,plmtra3.gongniu.cn  10.20.129.3  10.20.129.4  10.20.129.5 -t codebase/wt.properties -p`

  V2 §2.1.3 and the revision-31 V4 file stop at the three host names and do not add the addresses. V5 / 04-2 are the newer text.

  Also keep, unchanged, because they name only node 1:

  - `xconfmanager -s java.rmi.server.hostname=plmtra1.gongniu.cn -t codebase/wt.properties -p`
  - `xconfmanager -s wt.federation.ie.ldapServer=ldap\://plmtra1.gongniu.cn\:389 -t codebase/wt.properties -p`
  - `xconfmanager -s ie.ldap.serverHostName=plmtra1.gongniu.cn -t codebase/WEB-INF/ieStructProperties.txt -p`

  §2.1.5 later replaces `wt.federation.ie.ldapServer` with a failover list. Follow the manual order: §2.1.3 first, then §2.1.5.
- §2.1.4 HTTP Server. Keep the edit to `<HTTPServer>\conf\app-Windchill-AuthProvider.xml`, then `ant -f webAppConfig.xml regenAllWebApps` from the HTTPServer directory, then restart Apache, WindchillDS, and Windchill. The manual's two `ldapUrl` values each list `plmtra1.gongniu.cn:389`, `plmtra2.gongniu.cn:389`, and `plmtra3.gongniu.cn:389` before the `ou=people` DN (AdministrativeLdap and EnterpriseLdap under `cn=Windchill_11.0,o=ptc`). Leave out the `plmtra3` host.
- §2.1.5 LDAP failover, Windchill shell. Keep the `.1` pair for node 2:

  - `ie.ldap.serverHostName.1=plmtra2.gongniu.cn`
  - `ie.ldap.serverPort.1=389`

  Skip the `.2` pair (`plmtra3.gongniu.cn` / `389`). The `wt.federation.ie.ldapServer` value in this section lists three `ldap://` URLs (the manual has a space after `ldap://`). Leave out the `plmtra3` URL.
- §2.1.6 Info*Engine. Keep the provider-URL edit on `com.gongniu.EnterpriseLdap` and `com.gongniu.Ldap`: `ldap://plmtra1.gongniu.cn ldap://plmtra2.gongniu.cn`, leaving out `ldap://plmtra3.gongniu.cn`. The edits to `cn.gongniu.plmtra.servlet` and `cn.gongniu.plmtra.Windchill` are "修改内容如下" / "如下图" with no text. See Gaps.
- §2.1.7 shared directory. Keep. This is the directory both application nodes are told to use. V2 is more specific about repeating it per node: V2 §2.7 "群集可视化共享目录设置" has §2.7.1 on plmtra1 and §2.7.2 on plmtra2 (skip V2 §2.7.3, which is the same block on plmtra3). V5 folds the same properties into §2.1.7 on plmtra1 only, before the clone, so a cloned node 2 already has them. On each node that does not get them by clone, add to `WT_HOME\site.xconf` and run `xconfmanager -p`:

  - `publish.tempdir` = `\\plmnas.gongniu.cn\d$\wvs\pubtemp` → `codebase/WEB-INF/conf/wvs.properties`
  - `publish.tempuploaddir` = `\\plmnas.gongniu.cn\d$\wvs\uploadtemp` → the same file

  The path is under `wvs`, and the V5 section title is "可视化临时存储配置". It is still the shared directory on the application nodes, not a worker install. Worker installs are skipped separately.
- §2.1.11 start node 1. Keep: `windchill stop`; delete `D:\ptc\Windchill_11.0\Windchill\tomcat\instances\*.*` and `D:\ptc\Windchill_11.0\Windchill\tasks\codebase\com\infoengine\compiledTasks\file\*.*`; HTTP service binary `D:\ptc\Windchill_11.0\HTTPServer\bin\httpd.exe` (manual says it is already a service); WindchillDS `D:\ptc\Windchill_11.0\WindchillDS\server\bat\start-ds.bat` (already a service); start `D:\ptc\Windchill_11.0\Solr_Server\SolrServer\bin\Index_Search_Server.bat`; start the KBE index service; `windchill start`. The KBE line has no path. See Gaps.
- §2.1.10 "site.xconf文件配置内容" says the file is shown, and the body has no property text beyond the earlier sections. Do not invent the rest of that exhibit.

### Clone and configure node 2

- §2.2. Keep. Stop all services on plmtra1, then clone the plmtra1 server to plmtra2.
- §2.4.2. If node 2 is that clone, the manual says to skip the PTC copy. If node 2 is an empty machine, copy `D:\ptc` from plmtra1 to `D:\` on plmtra2, copy the Windchill PSI `psi_iir_index.xml` to the same path (the path is "文件位置如下", a figure), and copy the Start Menu Windchill entries. `psi_iir_index.xml` is the installer record, not the Solr index in §2.1.2.
- §2.4.3. Keep the only command in this section: `xconfmanager -s java.rmi.server.hostname=plmtra2.gongniu.cn -t codebase/wt.properties -p`.
- §2.4.4. Same situation as §2.1.10: the node 2 `site.xconf` exhibit has no extracted text.
- §2.4.5. Keep the node 2 start, and keep its difference from §2.1.11: stop Windchill, delete the same Tomcat and Info*Engine caches, start HTTP and WindchillDS, `windchill start`. This section does not start `Index_Search_Server.bat` or the KBE index. That is the manual's evidence that the index service runs on node 1 and node 2 uses it.
- §2.4.1. Hosts file, trimmed as in §2.1.1.

### LDAP replica between the two application nodes

§2.6. The manual says to run the commands on plmtra1 only, not on plmtra2 or plmtra3. Working directory: `D:/ptc/Windchill_11.0/WindchillDS/server/bat`.

Keep `dsreplication enable` for `--host1 plmtra1.gongniu.cn --port1 5444 --bindDN1 cn=manager` and `--host2 plmtra2.gongniu.cn --port2 5444 --bindDN2 cn=manager`, with `--adminUID admin`, `--noSchemaReplication --baseDN o=ptc --trustAll --no-prompt`. Then keep `dsreplication initialize-all --hostname plmtra1.gongniu.cn --port 5444 --adminUID admin --baseDN o=ptc --trustAll --no-prompt`.

Skip the second `dsreplication enable`, whose `--host2` is `plmtra3.gongniu.cn`.

The manual also passes bind and admin passwords on these commands. Those values are left out of this note.

### File vault both nodes use

§2.7. Vault data is on `plmnas.gongniu.cn` (`10.20.129.9`). Keep §2.7.1. Change the three root folders to:

1. `\\plmnas.gongniu.cn\d$\vaults`
2. `\\plmnas.gongniu.cn\d$\vaults\defaultsystemrootfolder`
3. `\\plmnas.gongniu.cn\d$\vaults\defaultuploadrootfolder`

§2.7.2. Keep the vault-host work for the two application nodes: delete the old host `plmtra.gongniu.cn`; stop the application nodes; start them; confirm the host records were generated; if `plmtra2.gongniu.cn` was not generated, create it; run 菜单栏—工具—验证 on `plmtra1.gongniu.cn` and `plmtra2.gongniu.cn`; the install status to confirm is 【有效】. The manual's sentences that create, restart, or validate `plmtra3` are the third node and are skips. The start sentence in the manual is "启动plmtra1、plmtra2、plmtra1三个节点" (plmtra1 named twice). The stop sentence lists plmtra3, plmtra2, and plmtra1.

## Steps to skip

### Third application node

Skip every section whose subject is plmtra3, and the plmtra3 token inside the kept commands above.

- §1.3 row AP3, and the §1.5 sentence that prepares 集群节点3.
- §2.3 "克隆Plmtra1节点到plmtra3节点" (stop plmtra1, clone to plmtra3).
- §2.5 "Plmtra3节点系统配置" through §2.5.6 (hosts, PTC copy, `java.rmi.server.hostname=plmtra3.gongniu.cn`, site.xconf exhibit, start, verify).
- §2.6 `dsreplication enable` with `--host2 plmtra3.gongniu.cn`.
- §2.7.2 create and 验证 for `plmtra3.gongniu.cn`.
- V2 §2.7.3, the shared-directory block on plmtra3. The plmtra1 and plmtra2 blocks of that section stay.

### Visualization workers

Skip worker machines, worker software, and worker shares. The application-node shared directory in §2.1.7 / V2 §2.7 stays.

- V5 / 04-2 §1.3 rows WVS1–WVS3, §1.4.2 "可视化架构", the §1.5 sentences that prepare three visualization servers, the `plmwvs*` / `proeworker*` hosts lines in §2.1.1 and §2.4.1, and §1.6 port `WVS Worker Agent：5600`.
- §2.1.8 "WVS可视化后台配置" (publish queues, `BackgroundWVS`, `wvs.queueGroup`). This is worker-queue setup on the application node, not the shared directory.
- §2.1.9 "自动删除已完成可视化条目配置".
- §2.8 "可视化服务器配置", which only says to follow 《可视化安装及配置手册》.
- Visualization manuals, entire documents. Newest readable ones:
  - `10-正式切换\02-操作手册\03-公牛_Windchill 11.0系统可视化集群配置指导手册_V4.docx` (chapters 2–4 install plmwvs1/2/3, Creo, Office, AEM; chapters 5–6 are `agent.ini` and worker checks on plmtra1/2/3).
  - `10-正式切换\00-项目交付资料-正式\04 集群搭建配置手册\04-7公牛_Windchill 11.0生产系统可视化集群配置指导手册_V1.docx` (same shape, hosts `plmwvspro1/2/3`, `Plm1/2/3`).
  - `...\04-3公牛_Windchill 11.0测试系统可视化集群配置指导手册_V2.docx`. Its "网络盘映射" sections map a share **from** `plmwvs1`, `plmwvs2`, and `plmwvs3` onto each application node ("如下图所示"; no path text). That is a worker-machine share, not `\\plmnas.gongniu.cn\d$\vaults` and not the publish-temp UNC. Skip it.
- `06-系统架构方案\Windchill服务器集群架构.pdf` is a diagram PDF with no text layer, so it was not used for steps. See Gaps.

### F5

- V5 / 04-2 §2.9 "负载均衡配置". It hands `10.20.129.3/4/5` and the ping URL `http://plmtra.gongniu.cn:81/Windchill/servlet/WindchillGW/wt.httpgw.HTTPServer/ping` to the balancer, expects `HTTPServer Ping Succeeded`, and says "具体负载均衡器F5的配置由公牛IT负责搭建配置".
- §3 "验证高可用集群Windchill系统". The only check in the text is a client browser to `plmtra.gongniu.cn/Windchill`, which is the name §2.9 gives the balancer.
- 04-2 §1.3 external address `10.10.6.18` for `plmtra.gongniu.cn`.
- `10-正式切换\00-项目交付资料-正式\04 集群搭建配置手册\PLM应用在F5上的配置.docx`, chapters 1–3: Monitors, Pools, Virtual Servers.

### Performance tuning

Skip these manuals. They are tuning, including a repeat of the visualization queues:

- `...\04-8公牛_Windchill 11.0生产系统集群性能优化指导手册V2.0-沈建勇.docx`. Chapter 2 is performance tuning on plm1, plm2, and plm3: WVS background, queue type and entries, delete completed visualization entries, WCA cache, performance parameters.
- `10-正式切换\02-操作手册\公牛_Windchill 11.0系统集群性能优化指导手册V1.0.docx` and `...\04-4公牛_Windchill 11.0测试系统集群性能优化指导手册V1.0.docx`. Same chapter list, on plmtra1/2/3.

`10-正式切换\02-操作手册\05-wca.docx` has header `18 1B 03 1A` and was not opened. WCA cache steps that are visible sit in the performance manuals above and stay skipped.

### Production cutover

- V5 / 04-2 §1.5 sentence "生产环境保持plm.gongniu.cn,无需rehost域名。"
- `...\04-1公牛_Windchill 11.0系统Rehost域名更改配置指导手册_V1.docx` (prepare the tool, database connection name, hosts, `projects.properties`, `rehost.properties`, execute, Windchill parameters, restart, verify). The cluster manual only cross-references it.
- `07-系统环境准备\RehostingUtility_M030-CPS01\readme.txt` is the PTC utility readme, not a Gongniu lab procedure. It was not used to add steps.
- `10-正式切换\公牛集群记录.txt` is a cutover command list with production names (`plm1/2/3`, `172.16.1.10`–`.12`, Solr host `serv-plm1.gongniu.cn`, share `\\plmnas1.gongniu.cn\d$\wvs\...`). It still has three application nodes, so it is not a two-node lab procedure. Its item 8 uses the same two property names as §2.1.7 (`publish.tempdir`, `publish.tempuploaddir`) and says to set them on each node. The visualization `sc delete` / `SC create` "GS Worker Daemon" lines in that file are worker steps. Passwords on its commands are not copied here.
- `10-正式切换\公牛临时记录.txt` is one `xcopy` of a vault folder. It does not say both application nodes mount that path. It is not a lab cluster step.
- `11-上线支持\上线通知.txt` has header `18 1B 03 1A` and was not opened.

## Index, shared directory, and vault in one place

| Item | What both application nodes share | Where the manual says so | Lab |
| --- | --- | --- | --- |
| Solr / KBE index | One index service on plmtra1. `wt.index.solrHost` and `Wt.index.server.solrHost` are `plmtra1.gongniu.cn`. Node 1 starts `Index_Search_Server.bat` and KBE. Node 2's start section does not. No shared index directory is written down. | V5 §2.1.2, §2.1.11, §2.4.5. §1.4.4 has no text. | Keep the node-1 index. Do not start a second Solr. |
| Shared directory | `\\plmnas.gongniu.cn\d$\wvs\pubtemp` and `\\plmnas.gongniu.cn\d$\wvs\uploadtemp`, properties `publish.tempdir` and `publish.tempuploaddir`. | V5 §2.1.7 on plmtra1 before clone. V2 §2.7.1 and §2.7.2 repeat the same UNC on plmtra1 and plmtra2. | Keep on both application nodes. |
| File vault | The three root folders under `\\plmnas.gongniu.cn\d$\vaults`, and a vault host record per application node. | V5 §1.3 and §2.7. | Keep for plmtra1 and plmtra2. |
| PTC directory | Same path `D:\ptc` on each node. Clone, or copy. The manual says the paths must match. It does not tell the nodes to run from one network install. | V5 §2.2, §2.4.2. | Keep for node 2. It is a per-node copy, not an extra share. |

## Gaps the manuals do not answer

- No readable manual is a two-node procedure. Dropping `plmtra3` is a cut of the three-node text, not a command sequence the manuals wrote for two nodes.
- §2.1.6 does not include the text of the `cn.gongniu.plmtra.servlet` or `cn.gongniu.plmtra.Windchill` edits.
- §2.1.10 and §2.4.4 do not include the `site.xconf` exhibit, so any property that exists only in that figure is unknown.
- §2.1.12 and §2.4.6 are verification headings. §2.4.6 is even titled "验证plmtra1阶段" on the plmtra2 chapter. Neither heading has steps in the text.
- §2.4.2 does not give the filesystem path of `psi_iir_index.xml`.
- §2.1.11 says to start the KBE index service and does not give a path, a host, or a data directory.
- §1.4.1, §1.4.2, §1.4.3, and §1.4.4 are architecture headings with no body text. `Windchill服务器集群架构.pdf` has no text layer, so the diagrams were not read.
- These files start with `18 1B 03 1A` and were not opened. They include the hands-on lab notes that might have been more specific than V5: `04-自己操作说明\PLM虚拟环境集群配置操作步骤_20211115.docx`, `PLM虚拟环境集群配置操作步骤-20220215.docx`, `PLM虚拟环境集群配置操作步骤-20220217.docx`, `PLM虚拟环境集群配置操作步骤-20220221.docx`, and `07-系统环境准备\PLM虚拟环境集群配置操作步骤-20220331.docx`. Also unread for the same reason: `04-6公牛_Windchill 11.0生产系统集群配置指导手册_V1.docx`, `08-集群操作说明\02-ftp设置.docx`, `08-集群操作说明\03-windchill修改-集群架构修改.docx`, the two `智慧设计-集群架构修改.docx` files, `10-正式切换\公牛端口执行.txt`, and the patch / `同一身份接口` / `上线通知` files with that header.
- `冯威.txt` is readable and is a generic Windchill 10.2 note (`Windchill_10.2`, `master.ptc.com`). It is not the Gongniu 11.0 M030 procedure and was not used for the keep list.

`10-正式切换\公牛集群记录.txt` uses Solr host `serv-plm1.gongniu.cn` and `trustedHosts` `plm1.gongniu.cn`, which V5 does not. The production cluster manual that would explain that name is the encrypted 04-6 file. Those production names stay out of the lab keep list.
