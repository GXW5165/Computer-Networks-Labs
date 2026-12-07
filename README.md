# 计算机网络

| 实验 | 主题与运行入口 |
| --- | --- |
| 01 | [Socket 与 HTTP/HTTPS 服务](labs/lab-01-socket-programming/README.md) |
| 02 | [TCP Echo 通信](labs/lab-02-tcp-echo/README.md) |
| 03 | [TCP 文件传输](labs/lab-03-tcp-file-transfer/README.md) |
| 04 | [TCP NewReno 拥塞控制](labs/lab-04-tcp-congestion-control/README.md) |
| 05 | [IP 路由器转发](labs/lab-05-router-forwarding/README.md) |
| 06 | [高效 IP 路由查找](labs/lab-06-ip-route-lookup/README.md) |
| 07 | [mOSPF 动态路由](labs/lab-07-mospf/README.md) |
| 08 | [广播网络](labs/lab-08-broadcast-network/README.md) |
| 09 | [以太网交换机转发](labs/lab-09-switch-forwarding/README.md) |

实验 02、03、04 依次扩展 TCP 协议栈，分别保留本阶段实现。课程环境使用 Linux、GCC、Make 和 Mininet。

## 实验之间的关系

- **01 · 应用层。** 客户端发来 HTTP 请求，服务端解析请求并返回资源；HTTPS 在应用数据与套接字之间加入 TLS。
- **02–04 · 传输层。** Echo 检查一次连接能否双向传递字节。文件传输用输入和输出的逐字节比较检查长数据流。拥塞控制沿用文件传输场景，观察 ACK 与丢包怎样改变发送窗口。
- **05–07 · 网络层。** 实验 05 处理一个包如何根据已有路由表转发；06 单独比较两种最长前缀匹配实现；07 研究多台路由器如何通过链路状态信息建立路由。
- **08–09 · 数据链路层。** 两个实验共用三主机拓扑，分别实现广播与 MAC 地址学习。观察同一对主机通信时，第三个端口收到哪些帧，可以比较两种转发行为。

拓扑实验使用 Linux 与 Mininet。实验 06 仅需 GCC、Make 和随附数据，可独立比较正确性与查询耗时。
