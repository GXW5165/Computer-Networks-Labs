# 实验 04 · TCP NewReno 拥塞控制

在实验三基础上实现 NewReno。实际发送窗口取拥塞窗口和接收方通告窗口的较小值。新 ACK 驱动慢启动或拥塞避免，三个重复 ACK 触发快速重传与恢复，超时后回退。通过记录拥塞窗口随时间的变化检查各阶段。

## 从确认号解释窗口的变化

文件收发提供持续负载。发送端同时受接收方通告窗口与本地拥塞窗口限制，实际窗口取两者较小值。新 ACK 推进已确认边界：慢启动阶段增长较快，进入拥塞避免后增速降低。三个重复 ACK 触发快速重传与恢复；发生重传超时时，代码将拥塞窗口退回一个 MSS。[ACK 处理](tcp_in.c) · [超时处理](tcp_timer.c)

## 结果与讨论

验收有两个独立观察量：文件逐字节相等检验传输正确性，窗口随 ACK 和超时的变化检验控制策略。即使文件最终相等，也不能单凭这一点确认 NewReno 行为。本目录说明给出代码中的预期变化，没有附上本轮实测窗口曲线。

此前已在 Ubuntu 中编译通过。以下拓扑现象是按实现给出的验收预期，本轮未重新采集抓包或拓扑运行记录。

## 构建与验证

在 Linux 实验环境中，从本目录执行 `make` 构建 `tcp_stack`。实现入口见 [源码](tcp_in.c) 和 [Makefile](Makefile)。

拓扑文件包括 [tcp_topo.py](tcp_topo.py)、[tcp_topo_loss.py](tcp_topo_loss.py)。运行拓扑需要 Mininet。

## 文件传输核对

在本实验目录构建后，运行 `bash create_randfile.sh` 创建 client-input.dat。启动双主机拓扑 `sudo python3 tcp_topo.py` 后，在 Mininet 提示符内按以下顺序运行。

```text
h1 ./tcp_stack server 9000 &
h2 ./tcp_stack client 10.0.0.1 9000
```

等服务端完成写入，再从实验目录运行 `cmp client-input.dat server-output.dat`。退出码 0 表示逐字节一致。
