# 实验 03 · TCP 文件传输

在实验二协议栈上完成文件传输，核对接收文件与发送文件的内容。

## 怎样把长文件送过字节流

客户端以二进制模式打开输入，每次最多读取 TCP_MSS 字节，再按实际读取长度交给协议栈。服务端使用 2048 字节缓冲区，按每次读取的实际长度写入输出。两端的块大小可以不同，因为文件正确性取决于字节顺序和总量。[文件收发循环](tcp_apps.c)

## 结果与讨论

应在服务端完成写入后比较文件。长度不同提示应先定位提前结束或遗漏写入；长度相同仍需比较内容。普通拓扑与带丢包的拓扑可使用同一输入，分别观察基础传输结果和链路条件变化后的结果。

此前已在 Ubuntu 中编译通过。以下拓扑现象是按实现给出的验收预期，本轮未重新采集抓包或拓扑运行记录。

## 构建与验证

在 Linux 实验环境中，从本目录执行 `make` 构建 `tcp_stack`。实现入口见 [源码](tcp_apps.c) 和 [Makefile](Makefile)。

拓扑文件包括 [tcp_topo.py](tcp_topo.py)、[tcp_topo_loss.py](tcp_topo_loss.py)。运行拓扑需要 Mininet。

## 文件传输核对

在本实验目录构建后，运行 `bash create_randfile.sh` 创建 client-input.dat。启动双主机拓扑 `sudo python3 tcp_topo.py` 后，在 Mininet 提示符内按以下顺序运行。

```text
h1 ./tcp_stack server 9000 &
h2 ./tcp_stack client 10.0.0.1 9000
```

等服务端完成写入，再从实验目录运行 `cmp client-input.dat server-output.dat`。退出码 0 表示逐字节一致。
