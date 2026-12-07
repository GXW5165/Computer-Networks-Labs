# 实验 05 · IP 路由器转发

结合路由表和 ARP 完成跨网段转发，使用随附拓扑检查不同网段之间的可达性。

## 转发决策如何落到出口

数据包目的地址等于入接口地址时，代码检查是否为 ICMP Echo 请求。对于需要转发的包，先检查 TTL，再递减 TTL、重算首部校验和，按最长前缀匹配查路由。若路由指定网关，ARP 解析下一跳网关；直连路由则解析最终目的 IP。[IPv4 转发流程](ip.c)

## 结果与讨论

成功的跨网段 ping 同时依赖去程和回程。TTL 耗尽时应产生 ICMP Time Exceeded，找不到路由时应产生网络不可达消息。排查时先确定命中哪条路由和哪个出口，再看下一跳能否完成地址解析。

此前已在 Ubuntu 中编译通过。以下拓扑现象是按实现给出的验收预期，本轮未重新采集抓包或拓扑运行记录。

## 构建与验证

在 Linux 实验环境中，从本目录执行 `make` 构建 `router`。实现入口见 [源码](ip.c) 和 [Makefile](Makefile)。

拓扑文件包括 [router_topo1.py](router_topo1.py)、[router_topo2.py](router_topo2.py)。运行拓扑需要 Mininet。

## 拓扑与观察方法

router_topo1.py 用一台路由器连接三个网段。在 Mininet 中运行 `r1 ./router &`，然后用 `h1 ping -c 3 h2` 测试跨网段转发。router_topo2.py 增加第二台路由器，需要在 r1、r2 分别启动 router；两端默认网关和中间网段路由由拓扑脚本设置。
