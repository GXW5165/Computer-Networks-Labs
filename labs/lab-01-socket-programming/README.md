# 实验 01 · Socket 与 HTTP/HTTPS 服务

通过套接字接收客户端请求并返回网页。编译需要 OpenSSL，网页与实验配置从当前目录读取。

## 一次网页请求经过哪两个服务

程序分别监听 80 和 443 端口。明文服务返回 301，并将请求路径带到实验地址的 HTTPS URL。客户端随后建立 TLS 连接。加密端只接受 GET，按路径打开文件，再根据 Range 请求头决定发送完整内容还是指定字节区间。[请求解析与文件发送](https-server.c)

## 结果与讨论

用同一个已有文件比较完整 GET 和局部 GET：前者应得到 200，后者应得到 206，响应体应等于原文件的对应片段。缺失资源应返回 404，无法满足的范围应返回 416。这样可以分别检查资源定位、状态码和响应体边界。重定向目标在源码中固定为 10.0.0.1，解释结果时需要使用配套拓扑。

此前已在 Ubuntu 中编译通过。以下拓扑现象是按实现给出的验收预期，本轮未重新采集抓包或拓扑运行记录。

## 构建与验证

在 Linux 实验环境中，从本目录执行 `make` 构建 `http-server`。实现入口见 [源码](https-server.c) 和 [Makefile](Makefile)。

拓扑文件包括 [topo.py](topo.py)。运行拓扑需要 Mininet。

## 本地 HTTPS 证书

服务器从当前目录下的 keys/cnlab.cert 与 keys/cnlab.prikey 加载证书和密钥。首次克隆后，在本实验目录生成仅供本地实验使用的自签名证书。若已有配套文件可直接使用。

```sh
mkdir -p keys
test -e keys/cnlab.prikey || openssl req -x509 -newkey rsa:2048 -nodes -days 30 -subj /CN=localhost -keyout keys/cnlab.prikey -out keys/cnlab.cert
```
