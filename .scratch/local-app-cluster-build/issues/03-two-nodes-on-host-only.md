# 03: 两台应用节点在仅主机网络上以不同身份同时开机

**What to build:** 主节点和克隆节点同时开机，使用仅主机网络，网卡地址不同，并且能互相访问。

**Blocked by:** 01 主节点可以登录并记下现状

**Status:** ready-for-agent

- [x] 两台应用节点同时在运行
- [x] 两台的网卡地址不同
- [x] 两台都在仅主机网络上，没有桥接到办公网
- [x] 从一台能访问另一台

## Record

2026-12-03 两台虚拟机都从 NAT 改到 VMware 仅主机网 `VMnet1`。`ethernet0.connectionType` 都是 `hostonly`，没有桥接。物理机上 `VMnet1` 的地址是 `192.168.64.1/24`。

- 主节点 `F:\Gongniu_Windchill11M030_CPS02\Gongniu_Windchill11M030_CPS02.vmx` 在运行。网卡 `00:0c:29:66:ea:ac`，地址 `192.168.64.11/24`。hosts 里 `plmdev.gongniu.cn`、`plm1.gongniu.cn`、`plm1` 指向这个地址。
- 克隆节点 `D:\vm_gn\Gongniu_Windchill11M030_CPS02 的克隆.vmx` 在运行。网卡 `00:0c:29:5c:5e:5f`，地址 `192.168.64.12/24`。
- 两台 Windows 计算机名都还是 `PLMDEV`。这张票区分的是网卡地址。
- 主节点 ping `192.168.64.12`，2 发 2 收。克隆节点 ping `192.168.64.11`，2 发 2 收。
- 这两个地址在 `VMnet1` 的 DHCP 范围 `192.168.64.128`–`192.168.64.254` 之外，写成了固定地址。默认网关已去掉，不再走原来的 NAT 网关 `192.168.234.2`。
