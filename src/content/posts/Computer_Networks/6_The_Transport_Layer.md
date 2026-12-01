---
title: The Transport Layer
published: 2026-11-30
description: 传输层服务、UDP、RTP 与 RTCP、TCP 服务模型与首部、连接管理，以及滑动窗口与双向传输例题
tags: [计算机网络]
category: 笔记
draft: false
---

## The **Transport Layer（传输层）**

**Transport Layer** 为不同主机上的应用进程提供端到端通信。网络层把分组送到目的主机，**Transport Layer** 再利用端口号把数据交给相应的应用。

### End-to-End Service

端到端通信由两端主机上的传输实体完成。中间路由器主要负责网络层转发；应用看到的是两端之间的逻辑通信。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215124915.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

传输服务分为两类：

- **Connection-Oriented（面向连接）**：先建立连接，再传输数据，最后释放连接。
- **Connectionless（无连接）**：直接发送数据报，无需预先建立连接。

IP 可能丢包、损坏、重复或打乱分组顺序。**Transport Layer** 可以在端系统中加入确认、重传、排序等机制，为应用提供更可靠的服务。对使用虚电路的底层网络，还可以重新建立中断的网络连接，询问对端哪些数据已经到达，再从未完成的位置继续传输。

**Transmission Control Protocol（传输控制协议，TCP）** 提供可靠、按序的字节流，并进行 **Flow Control（流量控制）** 和 **Congestion Control（拥塞控制）**。**User Datagram Protocol（用户数据报协议，UDP）** 提供较轻量的数据报服务，保留应用对发送时机和恢复策略的控制。

### Encapsulation and **Demultiplexing（分用）**

数据向下经过协议栈时，每层加入自己的控制信息；接收端按相反顺序解析。

- **Transport Layer**：**TCP** 报文段、**UDP** 数据报，统称 **Transport Protocol Data Unit（传输协议数据单元，TPDU）**。
- 网络层：分组或 IP 数据报。
- 数据链路层：帧。
- 物理层：比特。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215203206.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

**Multiplexing（复用） 与 Demultiplexing**：多个应用共享网络层，接收端依据端口号把数据交给不同应用。可以把 IP 地址理解为公司的总机号，端口号理解为部门分机号。

## **UDP**

**User Datagram Protocol** 提供 **Connectionless** 的数据报传输。一个数据报保留自身边界；协议本身不提供确认、重传、**Flow Control** 和 **Congestion Control**。

**UDP** 的主要工作是：

1. 通过端口号完成应用之间的 **Demultiplexing**。
2. 使用 **Checksum（校验和）** 检测传输错误。
3. 把数据报交给 IP 发送。

常见应用包括 DNS、**Simple Service Discovery Protocol（简单服务发现协议，SSDP）**，以及承载实时音视频的 **Real-time Transport Protocol（实时传输协议，RTP）**。

### **UDP** Header

**UDP** 首部固定为 **8 B**，由四个 16 bit 字段组成。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215217834.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

- **源端口**：标识发送端应用。需要回复时，可以将它作为回复报文的目的端口。
- **目的端口**：标识接收端应用。
- **长度**：**UDP** 首部与数据的总字节数。
- **Checksum**：校验 **Pseudoheader（伪首部）**、**UDP** 首部和数据。

在 IPv4 中，**UDP** **Checksum** 可以不使用，此时该字段为 0。

### **UDP** Length

$$
L_{\mathrm{UDP}}=8+L_{\mathrm{data}}
$$

因此，空负载 **UDP** 数据报的长度为 **8 B**。

长度字段为 16 bit，共有 $2^{16}=65536$ 种取值，从 0 开始编号，所以最大可表示值为：

$$
2^{16}-1=65535
$$

**65536 是取值的数量，65535 是最大的取值。**

实际长度还受 IP 数据报的上限约束。

#### Example: Maximum **UDP** Payload

**IPv4 首部不含选项，求 UDP 数据报和应用数据的最大长度。**

<details>
<summary>展开解答</summary>

IPv4 的总长度字段为 16 bit，最大总长度为 65535 B。固定 IPv4 首部占 20 B，所以：

$$
L_{\mathrm{UDP,max}}=65535-20=65515\ \mathrm{B}
$$

再扣除 **UDP** 的 8 B 首部：

$$
\boxed{L_{\mathrm{data,max}}=65535-20-8=65507\ \mathrm{B}}
$$

三个长度分别为：

- IP 数据报：65535 B。
- **UDP** 数据报：65515 B。
- **UDP** 应用数据：65507 B。

若 IPv4 首部含选项，还需扣除选项长度。

</details>

### **UDP** **Checksum**

校验覆盖的内容是：

$$
\text{IPv4 伪首部}+\text{UDP 首部}+\text{UDP 数据}
$$

**Checksum 可以发现错误；数据恢复需要额外的确认、重传等机制。**

#### IPv4 **Pseudoheader**

**Pseudoheader** 共 **12 B**：

- 源 IP 地址：32 bit。
- 目的 IP 地址：32 bit。
- 全 0 字段：8 bit。
- 协议号：8 bit，**UDP** 为 $17=\mathtt{0x11}$。
- **UDP** 长度：16 bit，包含 **UDP** 首部和数据。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215223725.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

**Pseudoheader** 只参与校验计算，**不作为额外的 12 B 随 UDP 数据报发送**。收发两端根据 IP 地址、协议号和 **UDP** 长度构造相同内容。

把 IP 地址纳入校验，可以帮助发现数据报被送往错误主机、或被交给错误上层协议的情况。这也使 **Transport Layer** 校验依赖了部分网络层信息。

#### **One's Complement Arithmetic（反码加法）**

计算单位是 **16 bit，即 2 B**。**One's Complement Arithmetic** 的特点是：**最高位溢出的进位要加回最低位**。

发送端的计算过程：

1. 将 **UDP** 首部中的 **Checksum** 字段置 0。
2. 按顺序连接 **Pseudoheader**、**UDP** 首部和数据。
3. 如果总字节数为奇数，在末尾临时补一个 0 字节，凑成完整的 16 bit 字。
4. 对所有 16 bit 字做 **One's Complement Arithmetic**。
5. 对最终的 16 bit 和逐位取反，得到 **Checksum**。

补入的 0 只用于计算，不发送，也不计入 **UDP** Length。

#### Example: **Checksum** Addition

**用三个 16 bit 字 $\mathtt{1234}$、$\mathtt{ABCD}$、$\mathtt{F000}$ 演示 One's Complement Arithmetic。以下数值均为十六进制。**

<details>
<summary>展开计算</summary>

先求普通和：

$$
\mathtt{1234}+\mathtt{ABCD}=\mathtt{BE01}
$$

$$
\mathtt{BE01}+\mathtt{F000}=\mathtt{1AE01}
$$

结果超过 16 bit，把最高位的进位 1 加回低 16 bit：

$$
\mathtt{AE01}+\mathtt{0001}=\mathtt{AE02}
$$

逐位取反：

$$
\boxed{\mathrm{Checksum}=\mathtt{51FD}}
$$

接收端把 **Checksum** 一起相加：

$$
\mathtt{AE02}+\mathtt{51FD}=\mathtt{FFFF}
$$

因此，**包含 Checksum 的反码和应为全 1**；若再取反，结果为全 0。

例如，奇数字节的数据 `41 42 43` 在计算时组成 `4142`、`4300` 两个 16 bit 字，实际仍只发送原来的三个字节。

</details>

**UDP** 在 IPv4 中用 `0000` 表示“未启用校验”。如果正常计算出来的 **Checksum** 值恰好为 `0000`，发送时写成 `FFFF`，以区分这两种情况。

### Example: **SSDP** in Wireshark

**Simple Service Discovery Protocol** 用于发现即插即用设备，使用 **UDP** 端口 **1900**，常用 IPv4 组播地址为 **239.255.255.250**。

它的报文形式类似 HTTP：

- `M-SEARCH`：搜索设备或服务。
- `NOTIFY`：发布设备或服务的通知。

本例是一条 `M-SEARCH * HTTP/1.1` 报文：

$$
\texttt{10.162.54.132:65334}
\longrightarrow
\texttt{239.255.255.250:1900}
$$

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215232622.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215305724.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

**从抓包中读出端口、各层长度，并定位相应的原始字节。**

<details>
<summary>展开抓包解析</summary>

**1. UDP 首部**

原始字节为：

```text
FF 36  07 6C  00 B6  B7 E4
```

按四个 16 bit 字段解析：

- `FF 36`：源端口 $65334$。
- `07 6C`：目的端口 $1900$。
- `00 B6`：**UDP** Length $=182$ B。
- `B7 E4`：**UDP** **Checksum** $=\mathtt{0xB7E4}$。

应用数据长度为：

$$
182-8=\boxed{174\ \mathrm{B}}
$$

**2. IPv4 首部**

首字节 `45` 表示 IPv4，首部长度为 $5\times4=20$ B。

- Total Length：$202$ B，即 $20+182$。
- TTL：$1$。
- Protocol：$17$，原始字节为 `11`，表示 **UDP**。
- 源地址 `0A A2 36 84`：`10.162.54.132`。
- 目的地址 `EF FF FF FA`：`239.255.255.250`。

TTL 与 Protocol 是相邻的两个字节；本例的 `01 11` 分别表示 TTL 为 1、上层协议为 **UDP**。

**3. 抓包长度**

图中显示的帧长为 216 B：

$$
216=14+20+8+174
$$

分别对应图中捕获的链路层首部、IPv4 首部、**UDP** 首部和应用数据。这里没有计入未捕获的以太网 FCS。

**4. 字节序**

网络采用大端字节序，高位字节在前。例如：

$$
\mathtt{07\,6C}=7\times256+108=1900
$$

图中的校验状态为 `unverified`，表示本次抓包未验证 **Checksum**，不能据此判定校验失败。

</details>

## **RTP** and **Real-time Transport Control Protocol（实时传输控制协议，RTCP）**

### Real-Time Transport

实时音视频既需要传输数据，也需要接收端在合适的时刻播放数据。网络延迟会变化，收到数据的时刻和应该播放数据的时刻通常不同。

**Real-time Transport Protocol** 在媒体数据上添加序号、时间戳、负载类型和来源标识。它常由应用或应用库实现，使用 **UDP** 承载，可以用于单播或组播。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215326008.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

**RTP** 可以将多路实时媒体来源 **Multiplexing** 到传输中，通过来源标识区分。基础 **RTP** 不提供逐包确认，也不保证按时到达；序号可以帮助接收端发现丢包和恢复顺序。

对实时数据，晚到的数据可能已经失去播放价值。例如：

- 视频丢失一帧时，可以跳过这一帧。
- 音频缺少采样时，可以利用相邻采样值插值，减轻听觉上的突变。

### **RTP** Header

固定首部为 **12 B，即三个 32 bit 字**。之后可跟 CSRC 列表和扩展首部。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215352945.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

| 字段 | 位数 | 含义 |
|---|---:|---|
| Version | 2 | 版本号，当前基本格式为 2 |
| P | 1 | 尾部是否有填充；最后一个字节给出填充字节数，包括该字节自身 |
| X | 1 | 是否存在扩展首部 |
| CC | 4 | CSRC 的个数，范围 0–15 |
| M | 1 | 标记位，含义由具体媒体格式规定 |
| Payload Type | 7 | 标识负载格式，用于确定编码与时钟频率等参数 |
| **Sequence Number（序列号）** | 16 | 每发一个 **RTP** 包加 1，用于检测丢包和排序 |
| Timestamp | 32 | 负载中第一个采样的媒体时间 |
| SSRC | 32 | 同步源标识，用于区分来源流 |
| CSRC | 每项 32 | 混合后的数据中，各贡献源的标识 |

如果没有扩展首部：

$$
L_{\mathrm{header}}=12+4\times CC
$$

P 位仅表示存在填充；填充的具体需要由封装、加密等条件决定。

#### **Sequence Number** and Timestamp

**序号回答“这是第几个包”，时间戳回答“这些媒体数据对应什么播放时刻”。**

- 序号按包递增，帮助发现缺包、重复和乱序。
- 时间戳按媒体采样时钟递增，反映采样间隔。
- 一个包可以包含多个采样，因此时间戳通常一次增加多个时钟单位。
- 同一视频帧拆成多个包时，这些包可以有不同序号、相同时间戳。

接收端需要先把时间戳差除以媒体时钟频率，才能换算成秒：

$$
\Delta t=\frac{\Delta\mathrm{Timestamp}}{f_{\mathrm{clock}}}
$$

**RTP** 时间戳不直接表示数据包到达时间，也不直接给出北京时间之类的墙上时钟时间。

#### Example: Audio Mixing

**将 A、B、C 三人的语音混合为一条音频流，SSRC 与 CSRC 分别表示什么？**

<details>
<summary>展开解答</summary>

混音器生成新的媒体流：

- **SSRC** 标识混音器输出的这条流。
- **CSRC** 列出 A、B、C 三个贡献源。
- **CC = 3**，说明有三个 CSRC。

不含扩展时，首部长度为：

$$
12+3\times4=\boxed{24\ \mathrm{B}}
$$

</details>

### **RTCP**

**Real-time Transport Control Protocol** 为 **RTP** 会话提供控制信息，不承载媒体采样。主要作用有三个：

1. **质量反馈**：报告接收情况，如丢包、**Jitter（抖动）** 等，供发送端或应用调整传输。
2. **同步**：建立 **RTP** 媒体时间与共同时间基准的联系，便于同步音频和视频。
3. **成员信息**：携带来源标识等信息，支持参与者识别和会话管理。

反馈不等于逐包可靠交付。媒体如何恢复、是否重传，由使用的媒体机制决定。

### Example: Playout with Buffering

**Jitter** 是网络传输时延的变化。即使发送端等间隔发包，接收端的到达间隔也可能忽长忽短。

接收端可以先缓存一小段媒体数据，再按媒体时间稳定播放。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215400684.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

**图中有 8 个包，为什么延后起播能让前面几个包平稳播放，第 8 个包却仍然造成间隙？**

<details>
<summary>按三条时间线解释</summary>

**1. 发送时间线**

数据包 1–8 按固定间隔发出，媒体本身具有连续的时间顺序。

**2. 到达时间线**

不同包经历的网络时延不同。例如，1 号包在 $t=0$ 发出、$t=1$ 到达；2 号包在 $t=1$ 发出、$t=3$ 到达。到达间隔已经偏离发送间隔。

**3. 播放时间线**

接收端到 $t=10$ 才开始播放。此时 1–6 号包已在缓冲区中，之后可以依次按固定间隔播放。

7 号包也在自己的播放时刻之前到达，因此没有打断播放。8 号包错过了原定播放时刻，图中出现间隙。应用可以跳过它，也可以暂停等待，但等待会增加播放延迟。

**起播等待越长，通常能吸收越大的 Jitter，同时也会增加端到端延迟。**

</details>

若第 $i$ 个包的媒体时间为 $s_i$、到达时间为 $a_i$，可以把计划播放时刻写成：

$$
p_i=p_0+(s_i-s_0)
$$

其中 $p_0$ 是选定的起播时刻。只有 $a_i\le p_i$，该包才能赶上播放。

应用通过比较 **RTP** 时间戳间隔与实际到达间隔来估计 **Jitter**，再调整起播等待和缓冲大小。

## **TCP** Service Model

**Transmission Control Protocol** 在 IP 之上提供可靠、按序、无重复交付的字节流服务。它使用连接保存双方的序号、窗口等状态，适应不同链路的带宽、时延与分组大小。

**TCP** 连接是 **Full-Duplex（全双工）、Point-to-Point（点到点）** 的：两个方向都可以传输数据，双方拥有独立的序号空间。**TCP** 不提供广播或组播连接。

### **Sockets（套接字）** and Connections

**Socket** 是应用使用传输服务的通信端点。网络中的一个 **TCP** 端点由下列地址标识：

$$
(\mathrm{IP\ address},\mathrm{port})
$$

一条 **TCP** 连接由两端的 IP 地址与端口号确定。若把协议也列入标识，就是五元组：

$$
(\mathrm{protocol},\mathrm{source\ IP},\mathrm{source\ port},
\mathrm{destination\ IP},\mathrm{destination\ port})
$$

例如：

```text
(TCP, 10.162.54.132, 51460, 120.253.255.98, 443)
```

服务器可以用同一个监听端口接收多个客户端连接。各连接通过完整的端点组合区分。

在应用接口中：

- 客户端调用 `connect()`，由操作系统执行连接建立过程。
- 服务器监听连接；`accept()` 返回一个已连接的 **Socket**，并可取得对端地址。
- 原来的监听 **Socket** 继续接受后续连接。

### Common Ports

端口号为 16 bit。服务器通常使用约定的服务端口，客户端为连接选择临时端口。

| 端口 | 协议 | 用途 |
|---:|---|---|
| 20、21 | FTP | 主动模式的数据连接、控制连接 |
| 22 | SSH | 安全远程登录 |
| 25 | SMTP | 邮件传输 |
| 80 | HTTP | Web 服务 |
| 110 | POP3 | 邮件访问 |
| 143 | IMAP | 邮件访问与同步 |
| 443 | HTTPS | 使用 TLS 的 HTTP |
| 554 | RTSP | 流媒体会话控制 |
| 631 | IPP | 网络打印 |

### Byte Stream

**TCP** 按字节编号，接收端按序读取字节。**应用每次写入的边界，不会自动保留到接收端。**

#### Example: Four 512-Byte Writes

**发送进程连续四次写入，每次 512 B，接收进程会读到几次？**

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215411486.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>展开解答</summary>

总数据量为：

$$
4\times512=2048\ \mathrm{B}
$$

接收进程可能读到：

- 四次，每次 512 B。
- 两次，每次 1024 B。
- 一次，2048 B。
- 其他分块组合。

字节内容和顺序保持一致，读写调用的次数与边界可以不同。

应用若需要区分消息，可以在每条消息前加入长度字段。接收端先读取长度，再累计读取相应字节数，恢复完整消息。

</details>

**TCP** 可能立即发送应用交来的数据，也可能先缓存、合并后发送。应用消息、**TCP** 报文段和一次读取之间没有固定的一一对应关系。

### Segments, **Maximum Segment Size（最大报文段大小，MSS）**, and **Maximum Transmission Unit（最大传输单元，MTU）**

一个 **TCP** 报文段由以下部分组成：

$$
\text{20 B 固定首部}+\text{可选字段}+\text{数据}
$$

控制报文可以没有数据。

**Maximum Transmission Unit** 限制链路可承载的 IP 数据报大小，包含 IP 首部。**Maximum Segment Size** 表示 **TCP** 数据部分的大小，不包含 **TCP** 和 IP 首部。

在 IPv4 与 **TCP** 均使用固定首部时：

$$
\mathrm{MSS}=\mathrm{MTU}-20-20
$$

例如 **MTU** 为 1500 B 时，常见 **MSS** 为：

$$
1500-20-20=1460\ \mathrm{B}
$$

如果实际报文携带 IP 或 **TCP** 选项，数据还要为这些额外首部留出空间。

#### Example: Path **MTU** Discovery

**发送端先尝试发送 1400 B 的 IP 数据报，沿途先后收到 “Try 1200” 和 “Try 900” 的反馈。最后应使用多大的报文？**

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215430180.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>展开解答</summary>

路径 **MTU** 由路径中最小的链路 **MTU** 决定。

发送端根据反馈，先把 IP 数据报减到 1200 B，再减到 900 B。按图示结果，路径 **MTU** 为 900 B。

当 IPv4 和 **TCP** 首部均为 20 B 时，单个 **TCP** 报文段可承载的数据为：

$$
900-20-20=\boxed{860\ \mathrm{B}}
$$

若只考虑 IPv4 格式给出的理论上限，则：

$$
L_{\mathrm{TCP,max}}=65535-20=65515\ \mathrm{B}
$$

$$
L_{\mathrm{TCP\ data,max}}=65535-20-20=65495\ \mathrm{B}
$$

实际发送通常还会受路径 **MTU** 和对端 **MSS** 限制。

</details>

## **TCP** Header

**TCP** 固定首部为 **20 B**，加上选项后最多为 **60 B**。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215441551.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

### Ports and **Sequence Numbers**

源端口、目的端口各 **16 bit**，用于确定通信两端的应用端点。

**Sequence Number（SEQ）** 和 **Acknowledgment Number（确认号，ACK）** 各 **32 bit**：

- **SEQ** 表示本报文段在本方向序号空间中的起点；携带普通数据时，就是第一个数据字节的编号。
- ACK 表示接收端**下一个期望按序收到的序号**。
- 两个方向分别编号。A 的 **SEQ** 对应 B 发回的 ACK；B 的 **SEQ** 对应 A 发回的 ACK。

**TCP** 使用 **Cumulative Acknowledgment（累计确认）**。`ACK = k` 表示 $k$ 之前的字节已经连续收到。

#### Example: **Cumulative Acknowledgment**

**已连续收到字节 0–199，应该回复什么 ACK？如果后续数据乱序到达，ACK 如何变化？**

<details>
<summary>展开解答</summary>

收到 0–199 后，下一个期望字节为 200，因此：

$$
\boxed{\mathrm{ACK}=200}
$$

再考虑另一个接收状态：0–2047 已连续收到，2048–3071 缺失，而 3072–4095 先到了。

此时 ACK 仍为：

$$
\boxed{\mathrm{ACK}=2048}
$$

**Cumulative Acknowledgment** 只能推进到第一个缺口。接收端可以缓存后面的数据；若启用了 **Selective Acknowledgment（选择确认，SACK）**，还可以额外报告已经收到的区间。

当 2048–3071 补齐时，0–4095 已经连续收到，ACK 可以一次跳到：

$$
\boxed{\mathrm{ACK}=4096}
$$

</details>

**TCP** 按字节跟踪确认状态，所以重传时可以重新划分报文段边界，不必保持最初的分段方式。

### **Sequence Number** Accounting

计算序号时，只需要记住：

- 每个数据字节占用一个序号。
- SYN 占用一个序号。
- FIN 占用一个序号。
- 纯 ACK 不占用序号。

因此，对于包含 $L$ 字节数据的报文段：

$$
\mathrm{next\ SEQ}
=
\mathrm{SEQ}+L+\mathbf{1}_{\mathrm{SYN}}+\mathbf{1}_{\mathrm{FIN}}
\pmod{2^{32}}
$$

例如，一个 `SEQ = 1000`、数据长度为 200 B 的普通报文段，占用字节 1000–1199，下一段数据从 1200 开始。首部长度不参与这项计算。

### Header Length

首部长度字段又称 **Data Offset（数据偏移）**，占 **4 bit**，单位是 **32 bit 字，即 4 B**。

$$
L_{\mathrm{TCP\ header}}=4\times\mathrm{Data\ Offset}
$$

- 最小值为 5：$5\times4=20$ B。
- 最大值为 15：$15\times4=60$ B。
- 选项和填充最多为 $60-20=40$ B。

例如，**Data Offset** 为 8，表示 **TCP** 首部共 32 B，其中选项和填充共 12 B。

首部长度字段后是保留位。在这里使用的八标志位格式中，保留部分为 4 bit，通常置 0。

### Control Flags

八个控制标志位依次为 **CWR、ECE、URG、ACK、PSH、RST、SYN、FIN**，每个占 1 bit，可以组合使用。

#### ACK and SYN

**ACK = 1** 表示 **Acknowledgment Number** 字段有效；ACK = 0 时，接收端忽略该字段。ACK 标志与 **Acknowledgment Number** 是两个字段：前者表示是否携带确认，后者给出确认到哪里。

**SYN = 1** 用于同步 **Initial Sequence Number（初始序号，ISN）**，建立连接。

普通 **Three-Way Handshake（三次握手）** 中：

- `SYN = 1, ACK = 0`：发起连接请求。
- `SYN = 1, ACK = 1`：同步本端序号，同时确认对端的 SYN。
- `SYN = 0, ACK = 1`：第三次确认，或后续的数据与确认报文。

#### FIN and RST

**FIN = 1** 表示发送方在这个方向上没有更多数据。FIN 排在此前的数据之后，单独占用一个序号，必须得到确认。

**TCP** 支持半关闭：一端结束发送后，仍可接收另一端的数据。

**RST = 1** 用于中止、重置连接，也可用于拒绝连接请求。正常释放使用 FIN；RST 表示连接被立即终止。

#### PSH and URG

**PSH = 1** 表示推送请求，提示接收端尽快把已收到的数据交给应用，减少等待后续数据造成的延迟。PSH 不提供应用消息的长度或边界。

**URG = 1** 表示 16 bit 的 **Urgent Pointer（紧急指针）** 有效。**Urgent Pointer** 给出相对于当前 **SEQ** 的偏移，标识字节流中紧急数据的结束边界。

##### Example: **Urgent Pointer**

**SEQ = 1000，Urgent Pointer = 10，如何解释？**

<details>
<summary>展开解答</summary>

紧急数据结束边界为：

$$
1000+10=\boxed{1010}
$$

按 **TCP** 的定义，1010 指向紧急数据之后的第一个字节。如果这段紧急数据从 1000 开始，则包含 1000–1009 共 10 B。

指针作用于 **TCP** 字节流的序号空间，不能把它当成“从整个 **TCP** 报文开头向后数 10 B”。首部只标记结束边界，紧急数据起点由应用协议确定。

</details>

#### ECE and CWR

这两个标志配合 **Explicit Congestion Notification（显式拥塞通知，ECN）** 使用：

1. 网络设备对遇到拥塞的 IP 分组作 **ECN** 标记。
2. 接收端通过 **ECE** 把拥塞信息反馈给发送端。
3. 发送端降低发送强度，再通过 **CWR** 表示已作出响应。
4. 接收端收到对应 CWR 后，可以结束该轮持续的拥塞回显。

**ECN** 反映网络中的拥塞；接收端缓冲空间由 **Receive Window（接收窗口）** 表示。

### **Receive Window**

**窗口字段（Window）** 占 16 bit，通告本端当前允许对端发送多少字节。未使用窗口扩大时，单位为字节。

如果报文中 `ACK = a`、`Window = w`，**Receive Window** 的序号范围为：

$$
[a,a+w)
$$

即从 $a$ 到 $a+w-1$。

**例：ACK = 10，Window = 10，允许的字节范围是 10–19。**

ACK 与窗口反映两件事：

- ACK：哪些数据已经连续收到。
- Window：从当前确认位置开始，还能接收多少数据。

窗口为 0 时，ACK 仍然有效，只是接收端暂时没有空间接收新的普通数据。

### **TCP** **Checksum**

**TCP** 的 16 bit **Checksum** 必须使用。计算方式与 **UDP** 相同，覆盖：

$$
\text{IPv4 伪首部}+\text{TCP 首部}+\text{TCP 数据}
$$

两点区别：

- **Pseudoheader** 的协议号为 **6**。
- **Pseudoheader** 中的长度为 **TCP 首部与数据的总长度**。

**TCP** 首部自身没有总长度字段。在本章的 IPv4 报文中：

$$
L_{\mathrm{TCP}}=L_{\mathrm{IP,total}}-L_{\mathrm{IP,header}}
$$

$$
L_{\mathrm{data}}=L_{\mathrm{TCP}}-L_{\mathrm{TCP,header}}
$$

### **TCP** Options

选项与填充合计最多 **40 B**。**TCP** 首部总长度必须是 4 B 的整数倍，必要时加入填充。

#### **Maximum Segment Size**

**MSS** 选项在带 SYN 的报文中通告本端能够接受的数据大小。**双方分别通告各自的接收上限，两个方向可以不同。**

发送端结合对方 **MSS**、路径 **MTU** 和实际首部长度决定分段大小。

在 IPv4 下，如果握手时没有收到 **MSS** 选项，默认按 **536 B** 处理：

$$
536+20_{\mathrm{TCP}}+20_{\mathrm{IP}}=576\ \mathrm{B}
$$

#### Window Scale

窗口扩大选项在建立连接时确定一个移位量 $s$，后续把 16 bit 的窗口字段扩大为：

$$
W_{\mathrm{actual}}=W_{\mathrm{field}}\times2^s
$$

这适用于带宽高、往返时延大的路径，例如卫星链路。要持续发送，窗口需要足够大，才能容纳一个往返时间内仍未确认的数据。

**SYN 与 SYN-ACK 自身的窗口字段不做扩大。** 双方分别通告自己使用的移位量。

#### Timestamps

时间戳选项包含发送端的时间戳，以及对方时间戳的回显。主要作用：

- 测量往返时间，供重传超时估计使用。
- 识别过旧的重复报文，辅助处理 32 bit 序号回绕。

时间戳提供额外的时间依据，**TCP** 的序号字段仍保持 32 bit。

#### **Selective Acknowledgment**

**Selective Acknowledgment** 在累计 ACK 之外报告已收到的数据区间。

例如，2048–3071 缺失而 3072–4095 已收到时：

- 累计 ACK 仍为 2048。
- **SACK** 可报告区间 $[3072,4096)$ 已收到。

发送端据此识别缺失部分，减少重复传输已到达的数据。握手中的 `SACK Permitted` 表示支持该机制，之后的 **SACK** 选项才携带具体区间。


## **TCP** Connection Management

### **Three-Way Handshake**

**Three-Way Handshake** 需要完成三件事：**交换 Initial Sequence Number、确认对方的 Initial Sequence Number、交换连接参数。**

设客户端选择的 **Initial Sequence Number** 为 $x$，服务器选择的 **Initial Sequence Number** 为 $y$。以下先按三个报文都不携带应用数据计算。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215457089.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

**第一次：客户端发送 SYN。**

$$
\mathrm{SYN}=1,\quad \mathrm{ACK\ Flag}=0,\quad \mathrm{SEQ}=x
$$

客户端发出自己的 **Initial Sequence Number**，进入 `SYN_SENT`，等待服务器回复。

此时客户端尚未收到服务器的 SYN，还没有对服务器序号空间的确认信息，所以 ACK Flag 为 0。首部中的 **Acknowledgment Number** 字段仍然存在，只是当前无效。

**第二次：服务器发送 SYN-ACK。**

$$
\mathrm{SYN}=1,\quad \mathrm{ACK\ Flag}=1,\quad
\mathrm{SEQ}=y,\quad \mathrm{ACK}=x+1
$$

服务器用 $x+1$ 确认客户端的 SYN，同时发送自己的 **Initial Sequence Number** $y$，进入 `SYN_RCVD`。

这里 $x$ 与 $y$ 属于两个独立的序号空间，数值无需相邻或相等。

**第三次：客户端发送 ACK。**

$$
\mathrm{SYN}=0,\quad \mathrm{ACK\ Flag}=1,\quad
\mathrm{SEQ}=x+1,\quad \mathrm{ACK}=y+1
$$

客户端确认服务器的 SYN，进入 `ESTABLISHED`。服务器收到这个有效确认后，也进入 `ESTABLISHED`。

握手结束后：

- 客户端第一个数据字节从 $x+1$ 开始。
- 服务器第一个数据字节从 $y+1$ 开始。
- 第三个报文若为纯 ACK，不再消耗序号。

第三次握手可以与第一段应用数据合并。假设携带 $L$ B 数据，它仍需设置 ACK Flag 并确认 $y+1$，发送后客户端的下一序号变为 $x+1+L$。SYN 也可以携带数据；上面的基础计算采用 SYN 无负载的情形。

### Why Three Messages?

关键是让服务器确认：**客户端已经收到本次连接中服务器选定的 Initial Sequence Number。**

第二次握手发出后，服务器只知道自己收到了客户端的 SYN，尚不知道 SYN-ACK 是否到达客户端。第三次握手携带的 $y+1$，提供了对服务器本次 SYN 的确认。

#### Example: A Delayed SYN

**一个旧连接请求在网络中滞留，等原连接结束后才到达服务器。如果仅用两次握手，会发生什么？**

<details>
<summary>展开分析</summary>

1. 服务器收到迟到的旧 SYN，把它当成新请求，返回 SYN-ACK。
2. 如果发出 SYN-ACK 就进入已建立状态，服务器可能误建一条客户端当前并未请求的连接。
3. 使用 **Three-Way Handshake** 时，服务器暂留在 `SYN_RCVD`，等待客户端确认它新选择的 **Initial Sequence Number**。
4. 客户端没有对应的连接请求，就不会完成这次有效确认；服务器不会据此进入 `ESTABLISHED`。

第三次握手可以搭载数据，但这个确认仍需到达服务器。

</details>

握手中的 **MSS**、**Receive Window** 等信息由两端分别通告；窗口扩大、**SACK** 等能力也在此时确定。重传超时主要由本端测量和计算。

### **Initial Sequence Numbers**

序号字段为 32 bit，取值从 0 到 $2^{32}-1$，按模 $2^{32}$ 回绕。**Initial Sequence Number** 需要帮助区分前后不同的连接，避免迟到的旧报文落入新连接的有效序号范围。

一种安全 **ISN** 生成思路是：

$$
\mathrm{ISN}=
\left[
C(t)+H(\mathrm{local\ IP},\mathrm{local\ port},
\mathrm{remote\ IP},\mathrm{remote\ port},K)
\right]\bmod2^{32}
$$

其中，$C(t)$ 随时间变化，$K$ 是本地秘密。连接四元组与秘密共同影响结果，减少外部预测 **Initial Sequence Number** 的机会。

#### Example: Sequence Space and Window Size

**复习：若链路层序号字段为 3 bit，Go-Back-N（回退 N 帧，GBN） 和 Selective Repeat（选择重传，SR） 的窗口最多可以多大？**

<details>
<summary>展开解答</summary>

3 bit 一共有 $2^3=8$ 个序号。

- **Stop-and-Wait Protocol（停等协议）**：使用 1 bit，在 0、1 之间交替，区分当前帧和上一帧的重复。
- **Go-Back-N**：**Receive Window** 为 1，**Send Window（发送窗口）** 最大为 $2^3-1=7$。
- **Selective Repeat**：若收发窗口相等，窗口最大为 $2^{3-1}=4$。

窗口受序号空间限制，是为了在序号回绕后仍能区分旧帧与新帧。**TCP** 还需要处理较大的字节序号空间、报文生命周期和新旧连接之间的关系。

</details>

### Example: SYN and SYN-ACK in Wireshark

本次连接的两个端点为：

$$
\texttt{10.162.54.132:51460}
\quad\text{与}\quad
\texttt{120.253.255.98:443}
$$

抓包中，98 号报文为 SYN，108 号为 SYN-ACK，109 号为第三次握手 ACK。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215504286.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215540421.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

**比较两个报文的首部长度、原始序号、Acknowledgment Number、窗口和选项，并求第三次握手的 SEQ 与 ACK。**

<details>
<summary>展开抓包解析</summary>

**1. 对照关键字段**

| 字段 | SYN | SYN-ACK |
|---|---:|---:|
| 源端口 → 目的端口 | 51460 → 443 | 443 → 51460 |
| 原始 **SEQ** | 2287064463 | 3433525230 |
| 原始 ACK | 0，字段无效 | 2287064464 |
| 相对 **SEQ** | 0 | 0 |
| 相对 ACK | 无有效确认 | 1 |
| **TCP** 首部长度 | 32 B | 32 B |
| 标志 | `0x002`，SYN | `0x012`，SYN + ACK |
| **Receive Window** | 64240 B | 65535 B |
| **TCP** 数据长度 | 0 B | 0 B |

服务器 **Acknowledgment Number** 恰好为：

$$
2287064463+1=\boxed{2287064464}
$$

客户端 SYN 虽然没有应用数据，仍占用一个序号。

**2. 相对序号**

Wireshark 把每个方向的 **Initial Sequence Number** 显示为相对值 0，便于观察传输过程：

$$
\mathrm{relative\ SEQ}
=
(\mathrm{raw\ SEQ}-\mathrm{ISN})\bmod2^{32}
$$

因此，界面中的 `SEQ = 0` 不代表网络上传输的原始序号字段全为 0。两个方向各减去自己的 **ISN**。

**3. 首部长度与选项**

**Data Offset** 为 8：

$$
L_{\mathrm{TCP\ header}}=8\times4=32\ \mathrm{B}
$$

$$
L_{\mathrm{options+padding}}=32-20=\boxed{12\ \mathrm{B}}
$$

两个报文都包含 **MSS**、窗口扩大、**SACK** Permitted 等选项：

- **MSS**：1460 B。
- 窗口扩大移位量：8，对应倍率 $2^8=256$。
- **SACK** Permitted：允许后续使用 **Selective Acknowledgment**。
- NOP：用于对齐或排列选项。

客户端原始选项字节为：

```text
02 04 05 B4  01  03 03 08  01 01  04 02
```

其中 `02 04 05 B4` 是 **MSS** 选项，`05 B4` 等于 1460；`03 03 08` 是窗口扩大选项，移位量为 8；`04 02` 表示 **SACK** Permitted。

SYN 与 SYN-ACK 的窗口不乘 256，所以当前窗口仍分别为 64240 B 与 65535 B。

报文列表中第三次握手的窗口显示为 131328 B，此时已经应用扩大倍率，可以反推原始窗口字段为 $131328/256=513$。

**4. 原始字节定位**

- 源端口 `C9 04`：51460。
- 目的端口 `01 BB`：443。
- SYN 中的 `80 02`：高 4 bit 为 8，表示 32 B 首部；标志部分为 SYN。
- SYN-ACK 中的 `80 12`：首部同样为 32 B，标志为 SYN + ACK。

客户端 IPv4 首部中相邻的 `80 06` 分别表示 TTL = 128、协议号 = 6。转发经过 $k$ 个路由器后，TTL 变为 $128-k$，到 0 时该分组被丢弃。

**5. 第三次握手**

客户端确认服务器的 SYN：

$$
\mathrm{SEQ}=2287064464
$$

$$
\mathrm{ACK}=3433525230+1=\boxed{3433525231}
$$

相对显示为：

$$
\boxed{\mathrm{SEQ}=1,\quad \mathrm{ACK}=1}
$$

109 号报文就是这个纯 ACK。随后客户端发送的数据仍从相对序号 1 开始。

**6. 长度核对**

SYN 和 SYN-ACK 的抓包长度均为 66 B：

$$
66=14_{\mathrm{link}}+20_{\mathrm{IP}}+32_{\mathrm{TCP}}
$$

第三次握手没有 **TCP** 选项和应用数据，长度为：

$$
54=14+20+20
$$

</details>

### SYN Flood and SYN Cookies

服务器收到 SYN 并返回 SYN-ACK 后，通常要暂存尚未完成握手的连接状态，例如双方序号和协商信息。

**SYN Flood** 通过大量发送 SYN、却不完成第三次握手，持续占用这些半连接资源，使正常连接难以建立。

**SYN Cookies** 的思路是把可验证的信息编码进服务器的 **Initial Sequence Number**，在握手完成前少保存或不保存每个请求的状态：

1. 收到 SYN 后，结合连接四元组、时间和本地秘密等信息生成 Cookie。
2. 把 Cookie 作为 SYN-ACK 的 **SEQ** 发出，暂不分配完整的连接状态。
3. 若客户端返回有效 ACK，取出 $\mathrm{ACK}-1$ 得到它确认的 Cookie。
4. 服务器重新计算并验证；通过后，再建立连接状态。

这样，大量没有后续 ACK 的请求不会长期占用完整连接记录。

前面的安全 **ISN** 公式描述了序号的生成思路；Cookie 还需要支持无状态验证，并编码或恢复握手所需的信息。

### The Two-Army Problem

两支蓝军分驻两侧，单独作战都会失败，联合进攻才能获胜。双方计划在晚上 8 点同时行动，只能派信使穿越敌军区域，而信使可能被截获。

**问题：通过有限次消息与确认，能否保证双方都确信对方会行动？**

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215611414.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>展开分析</summary>

1. A 发出“晚上 8 点进攻”，但不知道 B 是否收到。
2. B 返回确认，但不知道这个确认是否送到 A。
3. A 再确认这个确认，新的最后一条消息又可能丢失。

只要最后一条消息可能丢失，发送它的一方就无法确定对方是否收到。增加有限次确认，仍然会留下一个可能丢失的“最后确认”。

**TCP** 通过确认、重传和定时等待处理连接释放，并在等待达到上限后结束状态。这样的机制给出了可执行的释放过程，无法消除任意丢包条件下的全部通信不确定性。

</details>

### **Four-Way Handshake（四次挥手）**

**TCP** 的两个发送方向分别关闭。**FIN 表示本端发送完毕，ACK 表示对已收到内容的确认。**

收到对方 FIN 后，本端可能还有数据要发送，所以对 FIN 的确认与本端 FIN 常常分开发送，由此形成 **Four-Way Handshake**。

#### Example: Closing at **SEQ** 5000 and 7000

**A 先关闭发送方向。开始时，A 的下一发送序号为 5000，B 为 7000。释放期间双方不再发送应用数据，求四个报文的 SEQ、ACK 和状态变化。**

<details>
<summary>展开解答</summary>

| 步骤 | 方向 | 标志 | **SEQ** | ACK |
|---|---|---|---:|---:|
| 1 | A → B | FIN、ACK | 5000 | 7000 |
| 2 | B → A | ACK | 7000 | 5001 |
| 3 | B → A | FIN、ACK | 7000 | 5001 |
| 4 | A → B | ACK | 5001 | 7001 |

**第一步：A 发送 FIN。**

A 的 FIN 使用序号 5000，A 进入 `FIN_WAIT_1`。此后该方向的新数据发送结束，A 仍可接收 B 的数据。

**第二步：B 确认 A 的 FIN。**

B 回复 `ACK = 5001`，进入 `CLOSE_WAIT`。A 收到确认后进入 `FIN_WAIT_2`。

此时 A 的发送方向已经关闭，B 的发送方向仍可继续传输。如果接收缓冲区还有尚未交给应用的数据，应继续让应用读取；读完 FIN 之前的数据后，应用才看到该方向结束。

**第三步：B 发送自己的 FIN。**

B 的应用也完成发送后，发出 FIN，进入 `LAST_ACK`。

第二步只有纯 ACK，没有数据，也没有 SYN 或 FIN，所以 B 的序号仍为 **7000**。本次 FIN 消耗这个序号。

**第四步：A 确认 B 的 FIN。**

A 回复 `ACK = 7001`，进入 `TIME_WAIT`。B 收到对 FIN 的确认后进入 `CLOSED`。

A 等待 2MSL 后进入 `CLOSED`。

</details>

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215628418.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

如果 B 收到 FIN 时也已经发送完毕，可以把第二步的 ACK 和第三步的 FIN 合在一个报文中。因此，实际关闭过程也可能只出现三个报文。

### TIME_WAIT

**TIME_WAIT** 用来保留关闭末尾的必要状态，典型等待时间为 **2MSL**。**MSL（报文段最大生存时间）** 是 **Maximum Segment Lifetime**。

它有两个主要作用：

1. **处理最终 ACK 丢失。** B 若没有收到最后一个 ACK，会重传 FIN。A 仍保留连接信息，就可以再次确认。
2. **隔离旧连接的迟到报文。** 在相同端点组合被新连接使用之前，给旧报文留出消亡时间。

A 在 TIME_WAIT 中收到重传的 FIN，会再次发 ACK，并重新开始等待。

**纯 ACK 不占序号，也不需要再被 ACK。** 最后一个 ACK 的丢失，通过对方重传 FIN 来暴露。

常规 **Four-Way Handshake** 中，主动关闭方进入 TIME_WAIT。主动关闭方可以是客户端，也可以是服务器；双方同时关闭时，两端都可能进入 TIME_WAIT。

### **TCP** State Machine

状态机中的边标为 **事件 / 动作**。例如：

- `SYN / SYN+ACK`：收到 SYN，发送 SYN-ACK。
- `FIN / ACK`：收到 FIN，发送 ACK。
- `CLOSE / FIN`：应用请求关闭，发送 FIN。
- `ACK / —`：收到相应确认，不需额外发送报文。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215700115.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

| 状态 | 含义 |
|---|---|
| CLOSED | 无连接状态 |
| LISTEN | 等待连接请求 |
| SYN_SENT | 已发出 SYN，等待对端的 SYN 与确认 |
| SYN_RCVD | 已收到 SYN 并发出自己的 SYN，等待确认 |
| ESTABLISHED | 连接已建立，可双向传输 |
| FIN_WAIT_1 | 已发送 FIN，等待其确认或对方 FIN |
| FIN_WAIT_2 | 本端 FIN 已被确认，等待对方 FIN |
| CLOSE_WAIT | 已收到对方 FIN，等待本端应用关闭发送方向 |
| CLOSING | 双方都已发送 FIN，等待对方确认本端 FIN |
| LAST_ACK | 已发送本端 FIN，等待最后的确认 |
| TIME_WAIT | 完成末尾确认后，等待 2MSL |

#### Normal Paths

正常主动建立连接：

$$
\mathrm{CLOSED}\to\mathrm{SYN\_SENT}\to\mathrm{ESTABLISHED}
$$

正常被动建立连接：

$$
\mathrm{CLOSED}\to\mathrm{LISTEN}\to
\mathrm{SYN\_RCVD}\to\mathrm{ESTABLISHED}
$$

正常主动关闭：

$$
\mathrm{ESTABLISHED}\to\mathrm{FIN\_WAIT\_1}\to
\mathrm{FIN\_WAIT\_2}\to\mathrm{TIME\_WAIT}\to\mathrm{CLOSED}
$$

正常被动关闭：

$$
\mathrm{ESTABLISHED}\to\mathrm{CLOSE\_WAIT}\to
\mathrm{LAST\_ACK}\to\mathrm{CLOSED}
$$

理解关闭状态时，可以分别问两件事：**自己的 FIN 是否已经被确认？对方的 FIN 是否已经收到？**

#### Other Transitions

<details>
<summary>同时打开、同时关闭与其余分支</summary>

**同时打开**

两端都主动发 SYN，均处于 SYN_SENT。如果先收到对方的 SYN，就回复 SYN-ACK，转入 SYN_RCVD；自己的 SYN 得到确认后进入 ESTABLISHED。

**同时关闭**

两端都先发送 FIN，处于 FIN_WAIT_1。若自己的 FIN 还没被确认就收到了对方 FIN，应确认对方 FIN，并进入 CLOSING。等本端 FIN 得到确认后进入 TIME_WAIT。

**在 FIN_WAIT_1 直接收到 FIN 与确认**

若一个报文同时携带对方 FIN，并确认了本端 FIN，本端回复 ACK，可直接从 FIN_WAIT_1 进入 TIME_WAIT。

**其余图中分支**

- LISTEN 状态下取消监听：进入 CLOSED。
- LISTEN 状态下主动发送、发起连接：发送 SYN，进入 SYN_SENT。
- SYN_SENT 状态下取消尚未建立的连接：进入 CLOSED。
- 被动打开进入 SYN_RCVD 后收到有效 RST：可以回到 LISTEN。
- SYN_RCVD 状态下应用请求关闭：发送 FIN，进入 FIN_WAIT_1。
- TIME_WAIT 定时器到期：进入 CLOSED。

</details>

## **TCP** **Sliding Window（滑动窗口）**

### Dynamic **Receive Window**

**Sliding Window** 允许发送端连续发送多段数据，再接收 **Cumulative Acknowledgment**，提高链路利用率。**TCP** 的 **Receive Window** 会随接收缓冲区的可用空间变化。

**ACK 前移表示连续接收取得进展，窗口扩大表示接收端又有了空间。**

应用读取缓冲区中的数据，会释放空间；它本身不会改变已经收到的数据范围，因此可能只改变窗口而保持 ACK 不变。

### Example: A 4 KB Receive Buffer

**接收端缓冲区为 4 KB。发送端先后发送两段 2 KB 数据，接收应用再读走 2 KB，随后发送端发送 1 KB。求各阶段的 ACK 与窗口。**

本例取 $1\ \mathrm{KB}=1024\ \mathrm{B}$，以数据起点为序号 0，不再计入此前的握手过程。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215724625.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>逐步计算 ACK、WIN 与缓冲区占用</summary>

**初始状态**

缓冲区为空，可用空间为 4096 B，下一期待字节为 0。

**1. 收到第一段 2 KB**

发送：

$$
\mathrm{SEQ}=0,\quad L=2048
$$

接收字节 0–2047，占用 2048 B，剩余 2048 B：

$$
\boxed{\mathrm{ACK}=2048,\quad\mathrm{WIN}=2048}
$$

**2. 收到第二段 2 KB**

发送：

$$
\mathrm{SEQ}=2048,\quad L=2048
$$

接收字节 2048–4095，缓冲区已满：

$$
\boxed{\mathrm{ACK}=4096,\quad\mathrm{WIN}=0}
$$

发送端暂时不能再发送新的普通数据，但前 4096 B 已经得到确认。

**3. 应用读取 2 KB**

应用读走最前面的 2048 B，缓冲区又腾出 2048 B：

$$
\boxed{\mathrm{ACK}=4096,\quad\mathrm{WIN}=2048}
$$

ACK 保持 4096，因为没有收到新的字节。接收端通过窗口更新，允许发送端继续发送。

**4. 收到随后 1 KB**

发送端可以最多发送 2048 B，这次只发送 1024 B：

$$
\mathrm{SEQ}=4096,\quad L=1024
$$

新到数据为 4096–5119。缓冲区原有 2048 B，再加 1024 B，总共占用 3072 B。

继续推算下一次确认：

$$
\boxed{\mathrm{ACK}=5120,\quad\mathrm{WIN}=1024}
$$

</details>

### Example: A **Full-Duplex** Connection

**A、B 的相对 Initial Sequence Number 均为 0，先完成 Three-Way Handshake，再按以下顺序传输并关闭：**

1. A 发送 `abc`，B 确认。
2. A 发送 `dfeg`，B 确认。
3. A 发送 `foobar`。
4. B 发送 `hello`，同时确认 `foobar`。
5. A 发送 `goodbye`，同时确认 `hello`。
6. A 发送 FIN；B 对 `goodbye` 的 ACK 与这个 FIN 在途中交叉。
7. B 确认 A 的 FIN，随后也发送 FIN。
8. A 发出最终 ACK。

**填写每个报文的 SEQ、ACK，并说明两个方向的序号如何变化。**

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215731230.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>展开完整过程</summary>

各字符串按单字节字符计算：

$$
|\texttt{abc}|=3,\quad
|\texttt{dfeg}|=4,\quad
|\texttt{foobar}|=6,\quad
|\texttt{hello}|=5,\quad
|\texttt{goodbye}|=7
$$

**1. 逐行填写**

| 步骤 | A 发送 | B 发送 |
|---:|---|---|
| 1 | SYN：**SEQ** = 0 | |
| 2 | | SYN + ACK：**SEQ** = 0，ACK = 1 |
| 3 | ACK：**SEQ** = 1，ACK = 1 | |
| 4 | `abc`：**SEQ** = 1，ACK = 1 | |
| 5 | | 确认 `abc`：**SEQ** = 1，ACK = 4 |
| 6 | `dfeg`：**SEQ** = 4，ACK = 1 | |
| 7 | | 确认 `dfeg`：**SEQ** = 1，ACK = 8 |
| 8 | `foobar`：**SEQ** = 8，ACK = 1 | |
| 9 | | `hello`：**SEQ** = 1，ACK = 14 |
| 10 | `goodbye`：**SEQ** = 14，ACK = 6 | |
| 11 | FIN：**SEQ** = 21，ACK = 6 | 确认 `goodbye`：**SEQ** = 6，ACK = 21 |
| 12 | | 确认 A 的 FIN：**SEQ** = 6，ACK = 22 |
| 13 | | FIN：**SEQ** = 6，ACK = 22 |
| 14 | 确认 B 的 FIN：**SEQ** = 22，ACK = 7 | |

除第一步 SYN 外，表中后续报文的 ACK 标志均为 1；携带 FIN 的报文也同时携带确认。

**2. A → B 的序号**

A 的 SYN 占用序号 0。数据从 1 开始：

- `abc`：1–3，下一个序号为 4。
- `dfeg`：4–7，下一个序号为 8。
- `foobar`：8–13，下一个序号为 14。
- `goodbye`：14–20，下一个序号为 21。
- FIN：占用 21，B 确认到 22。

所以 A 在第 14 步发送最终纯 ACK 时，**SEQ** 为 **22**。

**3. B → A 的序号**

B 的 SYN 占用序号 0。在发送 `hello` 之前，B 发出的都是纯 ACK，因此自己的 **SEQ** 一直为 1。

- `hello`：1–5，下一个序号为 6。
- 确认 `goodbye`、确认 A 的 FIN：均为纯 ACK，**SEQ** 仍为 6。
- B 的 FIN：占用 6，A 确认到 7。

**4. 第 11 步为什么有两个报文？**

A 已经发完 `goodbye`，可以接着发送 FIN。与此同时，B 刚收到 `goodbye`，发出 `ACK = 21`。两个报文在链路上交叉。

B 的这个 ACK 只确认到 `goodbye` 的末尾；等它再收到 A 的 FIN，还要把确认推进到 **22**。

**5. 两个方向分别计算**

A 发出的 ACK 只随它收到的 B 方向数据或 SYN、FIN 变化。A 自己发送更多数据，不会直接推动自己报文中的 ACK。

同理，B 连续确认 A 的数据时，自己的 **SEQ** 可以一直保持不变；只有 B 发送数据、SYN 或 FIN 时，才消耗 B 方向的序号。

</details>
