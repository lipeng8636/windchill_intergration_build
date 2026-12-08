Type: research
Status: open

## Question

Windchill 的访问名和节点名已经决定走 Rehost 工具，不在这张票里手改。这张票只回答 Windows 计算机身份和网卡地址。


这台已经克隆好的 VMware 虚拟机，在和主节点同时开机之前，怎样换成一套新的 Windows 身份？

克隆节点在 `D:\vm_gn`，显示名 `Copy_Windchill11M030_CPS02`。它的 vmx 里网卡地址和主节点相同，BIOS UUID 是空的，网络现在是 NAT。实验网络将改成 VMware 仅主机。需要查清：改计算机名和网卡地址是否够用，还是必须做系统封装；VMware 对这种全量克隆推荐哪一步先做。结论要来自 VMware 或微软的原始文档，并说明对 Windchill 这种已安装软件的克隆有什么后果。
