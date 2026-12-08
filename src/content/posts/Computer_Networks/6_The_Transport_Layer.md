---
title: The Transport Layer
published: 2026-11-30
updated: 2026-12-07
description: 传输层服务、UDP、RTP 与 RTCP、TCP 首部与连接管理、滑动窗口、计时器、拥塞控制及 BBR，附完整例题与计算
tags: [计算机网络]
category: 笔记
draft: false
---

## The **Transport Layer**

**Transport Layer** 为不同主机上的应用进程提供端到端通信。网络层把分组送到目的主机，**Transport Layer** 再利用端口号把数据交给相应的应用。

### End-to-End Service

端到端通信由两端主机上的传输实体完成。中间路由器主要负责网络层转发；应用看到的是两端之间的逻辑通信。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215124915.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

传输服务分为两类：

- **Connection-Oriented（面向连接）**：先建立连接，再传输数据，最后释放连接。
- **Connectionless（无连接）**：直接发送数据报，无需预先建立连接。

IP 可能丢包、损坏、重复或打乱分组顺序。**Transport Layer** 可以在端系统中加入确认、重传、排序等机制，为应用提供更可靠的服务。对使用虚电路的底层网络，还可以重新建立中断的网络连接，询问对端哪些数据已经到达，再从未完成的位置继续传输。

**Transmission Control Protocol（传输控制协议，TCP）** 提供可靠、按序的字节流，并进行 **Flow Control（流量控制）** 和 **Congestion Control（拥塞控制）**。**User Datagram Protocol（用户数据报协议，UDP）** 提供较轻量的数据报服务，保留应用对发送时机和恢复策略的控制。

### Encapsulation and **Demultiplexing**

数据向下经过协议栈时，每层加入自己的控制信息；接收端按相反顺序解析。

- **Transport Layer**：**TCP** 报文段、**UDP** 数据报，统称 **Transport Protocol Data Unit（传输协议数据单元，TPDU）**。
- 网络层：分组或 IP 数据报。
- 数据链路层：帧。
- 物理层：比特。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215203206.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

**Multiplexing（复用） 与 Demultiplexing**：多个应用共享网络层，接收端依据端口号把数据交给不同应用。可以把 IP 地址理解为公司的总机号，端口号理解为部门分机号。

## UDP and Real-Time Transport

### **UDP**

**User Datagram Protocol** 提供 **Connectionless** 的数据报传输。一个数据报保留自身边界；协议本身不提供确认、重传、**Flow Control** 和 **Congestion Control**。

**UDP** 的主要工作是：

1. 通过端口号完成应用之间的 **Demultiplexing**。
2. 使用 **Checksum（校验和）** 检测传输错误。
3. 把数据报交给 IP 发送。

常见应用包括 DNS、**Simple Service Discovery Protocol（简单服务发现协议，SSDP）**，以及承载实时音视频的 **Real-time Transport Protocol（实时传输协议，RTP）**。

#### **UDP** Header

**UDP** 首部固定为 **8 B**，由四个 16 bit 字段组成。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215217834.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

- **源端口**：标识发送端应用。需要回复时，可以将它作为回复报文的目的端口。
- **目的端口**：标识接收端应用。
- **长度**：**UDP** 首部与数据的总字节数。
- **Checksum**：校验 **Pseudoheader（伪首部）**、**UDP** 首部和数据。

在 IPv4 中，**UDP** **Checksum** 可以不使用，此时该字段为 0。

##### **UDP** Length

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

###### Example: Maximum **UDP** Payload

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

#### **UDP** **Checksum**

校验覆盖的内容是：

$$
\text{IPv4 伪首部}+\text{UDP 首部}+\text{UDP 数据}
$$

**Checksum 可以发现错误；数据恢复需要额外的确认、重传等机制。**

##### IPv4 **Pseudoheader**

**Pseudoheader** 共 **12 B**：

- 源 IP 地址：32 bit。
- 目的 IP 地址：32 bit。
- 全 0 字段：8 bit。
- 协议号：8 bit，**UDP** 为 $17=\mathtt{0x11}$。
- **UDP** 长度：16 bit，包含 **UDP** 首部和数据。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215223725.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

**Pseudoheader** 只参与校验计算，**不作为额外的 12 B 随 UDP 数据报发送**。收发两端根据 IP 地址、协议号和 **UDP** 长度构造相同内容。

把 IP 地址纳入校验，可以帮助发现数据报被送往错误主机、或被交给错误上层协议的情况。这也使 **Transport Layer** 校验依赖了部分网络层信息。

##### **One's Complement Arithmetic**

计算单位是 **16 bit，即 2 B**。**One's Complement Arithmetic** 的特点是：**最高位溢出的进位要加回最低位**。

发送端的计算过程：

1. 将 **UDP** 首部中的 **Checksum** 字段置 0。
2. 按顺序连接 **Pseudoheader**、**UDP** 首部和数据。
3. 如果总字节数为奇数，在末尾临时补一个 0 字节，凑成完整的 16 bit 字。
4. 对所有 16 bit 字做 **One's Complement Arithmetic**。
5. 对最终的 16 bit 和逐位取反，得到 **Checksum**。

补入的 0 只用于计算，不发送，也不计入 **UDP** Length。

###### Example: **Checksum** Addition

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

#### Example: **SSDP** in Wireshark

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

### **RTP** and **Real-time Transport Control Protocol**

#### Real-Time Transport

实时音视频既需要传输数据，也需要接收端在合适的时刻播放数据。网络延迟会变化，收到数据的时刻和应该播放数据的时刻通常不同。

**Real-time Transport Protocol** 在媒体数据上添加序号、时间戳、负载类型和来源标识。它常由应用或应用库实现，使用 **UDP** 承载，可以用于单播或组播。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215326008.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

**RTP** 可以将多路实时媒体来源 **Multiplexing** 到传输中，通过来源标识区分。基础 **RTP** 不提供逐包确认，也不保证按时到达；序号可以帮助接收端发现丢包和恢复顺序。

对实时数据，晚到的数据可能已经失去播放价值。例如：

- 视频丢失一帧时，可以跳过这一帧。
- 音频缺少采样时，可以利用相邻采样值插值，减轻听觉上的突变。

#### **RTP** Header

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

##### **Sequence Number** and Timestamp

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

##### Example: Audio Mixing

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

#### **RTCP**

**Real-time Transport Control Protocol** 为 **RTP** 会话提供控制信息，不承载媒体采样。主要作用有三个：

1. **质量反馈**：报告接收情况，如丢包、**Jitter（抖动）** 等，供发送端或应用调整传输。
2. **同步**：建立 **RTP** 媒体时间与共同时间基准的联系，便于同步音频和视频。
3. **成员信息**：携带来源标识等信息，支持参与者识别和会话管理。

反馈不等于逐包可靠交付。媒体如何恢复、是否重传，由使用的媒体机制决定。

#### Example: Playout with Buffering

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

## TCP Service and Reliable Delivery

### **TCP** Service Model

**Transmission Control Protocol** 在 IP 之上提供可靠、按序、无重复交付的字节流服务。它使用连接保存双方的序号、窗口等状态，适应不同链路的带宽、时延与分组大小。

**TCP** 连接是 **Full-Duplex（全双工）、Point-to-Point（点到点）** 的：两个方向都可以传输数据，双方拥有独立的序号空间。**TCP** 不提供广播或组播连接。

#### **Sockets** and Connections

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

##### Common Ports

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

#### Byte Stream

**TCP** 按字节编号，接收端按序读取字节。**应用每次写入的边界，不会自动保留到接收端。**

##### Example: Four 512-Byte Writes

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

#### Segments, **Maximum Segment Size**, and **Maximum Transmission Unit**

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

##### Example: Path **MTU** Discovery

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

### **TCP** Header

**TCP** 固定首部为 **20 B**，加上选项后最多为 **60 B**。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261129215441551.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

#### Ports and **Sequence Numbers**

源端口、目的端口各 **16 bit**，用于确定通信两端的应用端点。

**Sequence Number（SEQ）** 和 **Acknowledgment Number（确认号，ACK）** 各 **32 bit**：

- **SEQ** 表示本报文段在本方向序号空间中的起点；携带普通数据时，就是第一个数据字节的编号。
- ACK 表示接收端**下一个期望按序收到的序号**。
- 两个方向分别编号。A 的 **SEQ** 对应 B 发回的 ACK；B 的 **SEQ** 对应 A 发回的 ACK。

**TCP** 使用 **Cumulative Acknowledgment（累计确认）**。`ACK = k` 表示 $k$ 之前的字节已经连续收到。

##### Example: **Cumulative Acknowledgment**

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

##### **Sequence Number** Accounting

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

#### Header Length

首部长度字段又称 **Data Offset（数据偏移）**，占 **4 bit**，单位是 **32 bit 字，即 4 B**。

$$
L_{\mathrm{TCP\ header}}=4\times\mathrm{Data\ Offset}
$$

- 最小值为 5：$5\times4=20$ B。
- 最大值为 15：$15\times4=60$ B。
- 选项和填充最多为 $60-20=40$ B。

例如，**Data Offset** 为 8，表示 **TCP** 首部共 32 B，其中选项和填充共 12 B。

首部长度字段后是保留位。在这里使用的八标志位格式中，保留部分为 4 bit，通常置 0。

#### Control Flags

八个控制标志位依次为 **CWR、ECE、URG、ACK、PSH、RST、SYN、FIN**，每个占 1 bit，可以组合使用。

##### ACK and SYN

**ACK = 1** 表示 **Acknowledgment Number** 字段有效；ACK = 0 时，接收端忽略该字段。ACK 标志与 **Acknowledgment Number** 是两个字段：前者表示是否携带确认，后者给出确认到哪里。

**SYN = 1** 用于同步 **Initial Sequence Number（初始序号，ISN）**，建立连接。

普通 **Three-Way Handshake（三次握手）** 中：

- `SYN = 1, ACK = 0`：发起连接请求。
- `SYN = 1, ACK = 1`：同步本端序号，同时确认对端的 SYN。
- `SYN = 0, ACK = 1`：第三次确认，或后续的数据与确认报文。

##### FIN and RST

**FIN = 1** 表示发送方在这个方向上没有更多数据。FIN 排在此前的数据之后，单独占用一个序号，必须得到确认。

**TCP** 支持半关闭：一端结束发送后，仍可接收另一端的数据。

**RST = 1** 用于中止、重置连接，也可用于拒绝连接请求。正常释放使用 FIN；RST 表示连接被立即终止。

##### PSH and URG

**PSH = 1** 表示推送请求，提示接收端尽快把已收到的数据交给应用，减少等待后续数据造成的延迟。PSH 不提供应用消息的长度或边界。

**URG = 1** 表示 16 bit 的 **Urgent Pointer（紧急指针）** 有效。**Urgent Pointer** 给出相对于当前 **SEQ** 的偏移，标识字节流中紧急数据的结束边界。

###### Example: **Urgent Pointer**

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

##### ECE and CWR

这两个标志配合 **Explicit Congestion Notification（显式拥塞通知，ECN）** 使用：

1. 网络设备对遇到拥塞的 IP 分组作 **ECN** 标记。
2. 接收端通过 **ECE** 把拥塞信息反馈给发送端。
3. 发送端降低发送强度，再通过 **CWR** 表示已作出响应。
4. 接收端收到对应 CWR 后，可以结束该轮持续的拥塞回显。

**ECN** 反映网络中的拥塞；接收端缓冲空间由 **Receive Window（接收窗口）** 表示。

#### **Receive Window**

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

#### **TCP** **Checksum**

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

#### **TCP** Options

选项与填充合计最多 **40 B**。**TCP** 首部总长度必须是 4 B 的整数倍，必要时加入填充。

##### **Maximum Segment Size**

**MSS** 选项在带 SYN 的报文中通告本端能够接受的数据大小。**双方分别通告各自的接收上限，两个方向可以不同。**

发送端结合对方 **MSS**、路径 **MTU** 和实际首部长度决定分段大小。

在 IPv4 下，如果握手时没有收到 **MSS** 选项，默认按 **536 B** 处理：

$$
536+20_{\mathrm{TCP}}+20_{\mathrm{IP}}=576\ \mathrm{B}
$$

##### Window Scale

窗口扩大选项在建立连接时确定一个移位量 $s$，后续把 16 bit 的窗口字段扩大为：

$$
W_{\mathrm{actual}}=W_{\mathrm{field}}\times2^s
$$

这适用于带宽高、往返时延大的路径，例如卫星链路。要持续发送，窗口需要足够大，才能容纳一个往返时间内仍未确认的数据。

**SYN 与 SYN-ACK 自身的窗口字段不做扩大。** 双方分别通告自己使用的移位量。

##### Timestamps

时间戳选项包含发送端的时间戳，以及对方时间戳的回显。主要作用：

- 测量往返时间，供重传超时估计使用。
- 识别过旧的重复报文，辅助处理 32 bit 序号回绕。

时间戳提供额外的时间依据，**TCP** 的序号字段仍保持 32 bit。

##### **Selective Acknowledgment**

**Selective Acknowledgment** 在累计 ACK 之外报告已收到的数据区间。

例如，2048–3071 缺失而 3072–4095 已收到时：

- 累计 ACK 仍为 2048。
- **SACK** 可报告区间 $[3072,4096)$ 已收到。

发送端据此识别缺失部分，减少重复传输已到达的数据。握手中的 `SACK Permitted` 表示支持该机制，之后的 **SACK** 选项才携带具体区间。


### **TCP** Connection Management

#### **Three-Way Handshake**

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

##### Why Three Messages?

关键是让服务器确认：**客户端已经收到本次连接中服务器选定的 Initial Sequence Number。**

第二次握手发出后，服务器只知道自己收到了客户端的 SYN，尚不知道 SYN-ACK 是否到达客户端。第三次握手携带的 $y+1$，提供了对服务器本次 SYN 的确认。

###### Example: A Delayed SYN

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

##### **Initial Sequence Numbers**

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

###### Example: Sequence Space and Window Size

**若链路层序号字段为 3 bit，Go-Back-N（回退 N 帧，GBN） 和 Selective Repeat（选择重传，SR） 的窗口最多可以多大？**

<details>
<summary>展开解答</summary>

3 bit 一共有 $2^3=8$ 个序号。

- **Stop-and-Wait Protocol（停等协议）**：使用 1 bit，在 0、1 之间交替，区分当前帧和上一帧的重复。
- **Go-Back-N**：**Receive Window** 为 1，**Send Window（发送窗口）** 最大为 $2^3-1=7$。
- **Selective Repeat**：若收发窗口相等，窗口最大为 $2^{3-1}=4$。

窗口受序号空间限制，是为了在序号回绕后仍能区分旧帧与新帧。**TCP** 还需要处理较大的字节序号空间、报文生命周期和新旧连接之间的关系。

</details>

##### Example: SYN and SYN-ACK in Wireshark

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

##### SYN Flood and SYN Cookies

服务器收到 SYN 并返回 SYN-ACK 后，通常要暂存尚未完成握手的连接状态，例如双方序号和协商信息。

**SYN Flood** 通过大量发送 SYN、却不完成第三次握手，持续占用这些半连接资源，使正常连接难以建立。

**SYN Cookies** 的思路是把可验证的信息编码进服务器的 **Initial Sequence Number**，在握手完成前少保存或不保存每个请求的状态：

1. 收到 SYN 后，结合连接四元组、时间和本地秘密等信息生成 Cookie。
2. 把 Cookie 作为 SYN-ACK 的 **SEQ** 发出，暂不分配完整的连接状态。
3. 若客户端返回有效 ACK，取出 $\mathrm{ACK}-1$ 得到它确认的 Cookie。
4. 服务器重新计算并验证；通过后，再建立连接状态。

这样，大量没有后续 ACK 的请求不会长期占用完整连接记录。

前面的安全 **ISN** 公式描述了序号的生成思路；Cookie 还需要支持无状态验证，并编码或恢复握手所需的信息。

#### Connection Release

##### The Two-Army Problem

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

##### **Four-Way Handshake**

**TCP** 的两个发送方向分别关闭。**FIN 表示本端发送完毕，ACK 表示对已收到内容的确认。**

收到对方 FIN 后，本端可能还有数据要发送，所以对 FIN 的确认与本端 FIN 常常分开发送，由此形成 **Four-Way Handshake**。

###### Example: Closing at **SEQ** 5000 and 7000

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

##### TIME_WAIT

**TIME_WAIT** 用来保留关闭末尾的必要状态，典型等待时间为 **2MSL**。**MSL（报文段最大生存时间）** 是 **Maximum Segment Lifetime**。

它有两个主要作用：

1. **处理最终 ACK 丢失。** B 若没有收到最后一个 ACK，会重传 FIN。A 仍保留连接信息，就可以再次确认。
2. **隔离旧连接的迟到报文。** 在相同端点组合被新连接使用之前，给旧报文留出消亡时间。

A 在 TIME_WAIT 中收到重传的 FIN，会再次发 ACK，并重新开始等待。

**纯 ACK 不占序号，也不需要再被 ACK。** 最后一个 ACK 的丢失，通过对方重传 FIN 来暴露。

常规 **Four-Way Handshake** 中，主动关闭方进入 TIME_WAIT。主动关闭方可以是客户端，也可以是服务器；双方同时关闭时，两端都可能进入 TIME_WAIT。

#### **TCP** State Machine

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

##### Normal Paths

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

##### Other Transitions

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

### **TCP** **Sliding Window**

#### Dynamic **Receive Window**

**Sliding Window** 允许发送端连续发送多段数据，再接收 **Cumulative Acknowledgment**，提高链路利用率。**TCP** 的 **Receive Window** 会随接收缓冲区的可用空间变化。

**ACK 前移表示连续接收取得进展，窗口扩大表示接收端又有了空间。**

应用读取缓冲区中的数据，会释放空间；它本身不会改变已经收到的数据范围，因此可能只改变窗口而保持 ACK 不变。

##### Example: A 4 KB Receive Buffer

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

#### Sequence and Acknowledgment Numbers in Practice

##### Example: A **Full-Duplex** Connection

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

##### Example: Independent Sequence Spaces

**A、B 建立 TCP 连接，初始序号分别为 20000、5000。A 连续发送三段 1000 B 数据，B 逐段确认；随后 B 发送一段 1000 B 数据，再发送 FIN。填写各报文的 SEQ、ACK，并补出 A 对 FIN 的确认。**

<details>
<summary>展开完整答案与序号计算</summary>

| 步骤 | 方向与报文 | SEQ | ACK |
|---:|---|---:|---:|
| 1 | A → B：SYN | 20000 | 无效 |
| 2 | B → A：SYN + ACK | 5000 | 20001 |
| 3 | A → B：纯 ACK | 20001 | 5001 |
| 4 | A → B：Data1，1000 B | 20001 | 5001 |
| 5 | B → A：纯 ACK | 5001 | 21001 |
| 6 | A → B：Data2，1000 B | 21001 | 5001 |
| 7 | B → A：纯 ACK | 5001 | 22001 |
| 8 | A → B：Data3，1000 B | 22001 | 5001 |
| 9 | B → A：纯 ACK | 5001 | 23001 |
| 10 | B → A：DataB，1000 B | 5001 | 23001 |
| 11 | A → B：纯 ACK | 23001 | 6001 |
| 12 | B → A：FIN + ACK | 6001 | 23001 |
| 13 | A → B：确认 B 的 FIN | 23001 | 6002 |

A 的 SYN 消耗一个序号，因此第一段数据从 20001 开始。三段数据依次占用：

$$
20001\text{–}21000,\qquad
21001\text{–}22000,\qquad
22001\text{–}23000
$$

B 的 ACK 分别为 **21001、22001、23001**。

B 在发送 DataB 之前只有 SYN 消耗了序号，纯 ACK 的 SEQ 始终为 5001。DataB 占用 5001–6000，FIN 接着占用 6001，所以 A 确认到 **6002**。

A 最后的 SEQ 仍为 **23001**。发送纯 ACK 不消耗自己的序号；此时只关闭了 B → A 的发送方向，A 后续还可以发送数据或 FIN。

</details>

##### Example: Segment Lengths from Sequence Numbers

**连接已建立，连续六段普通数据的 SEQ 依次为：**

$$
1,\quad566,\quad2026,\quad3486,\quad4946,\quad6406
$$

**求前五段的数据长度。**

<details>
<summary>用相邻数据段的起点求长度</summary>

连续数据段中，下一段的起始序号紧接上一段末尾：

$$
L_i=\mathrm{SEQ}_{i+1}-\mathrm{SEQ}_i
$$

因此：

$$
\begin{aligned}
L_1&=566-1=565\ \mathrm{B},\\
L_2&=2026-566=1460\ \mathrm{B},\\
L_3&=3486-2026=1460\ \mathrm{B},\\
L_4&=4946-3486=1460\ \mathrm{B},\\
L_5&=6406-4946=1460\ \mathrm{B}.
\end{aligned}
$$

第一段占用字节 1–565，共 565 B。第六段只有起点，仍需它的长度或后续序号，才能确定其大小。

</details>

#### Window Updates and Small Segments

##### Zero Window

接收窗口为 **0**，表示接收端暂时没有空间容纳新的普通数据。发送端暂停发送，等待窗口重新打开。

**窗口探测（Window Probe）** 可以用一个字节的数据段，促使接收端重新返回当前 ACK 和窗口。它解决窗口更新丢失后双方一直等待的问题，具体重试由持续计时器控制。

远程终止进程等紧急操作可以使用紧急指示。接收端在零窗口时仍处理有效的 URG 控制信息；紧急数据字节也属于 TCP 字节流，仍受接收空间约束。

##### Nagle's Algorithm

应用若每产生一个字节就发送一个 TCP 段，首部开销会远大于有效数据。**Nagle 算法** 将连续的小块数据合并：

1. 没有尚未确认的数据时，先发送到来的第一小块。
2. 已有数据等待确认时，缓存后续小块。
3. 此前未确认的数据全部得到确认，或缓存已凑够一个 MSS，就在窗口允许时继续发送。

它适合抑制大量短报文；交互游戏等对即时响应敏感的应用，可能需要关闭这种合并。

**延迟确认（Delayed ACK）** 从接收端减少报文数量：短暂等待后续数据或反向数据，将确认合并，或把 ACK 捎带在反向数据中。传统规则要求延迟小于 500 ms，连续收到满尺寸段时通常至少每两个段确认一次。

两者一起使用时，可能出现短暂等待：发送端等 ACK 才发下一小块，接收端等后续数据或反向数据再确认。延迟确认计时器到期后会发出 ACK，解除等待，但交互延迟已经增加。

##### Silly Window Syndrome

**糊涂窗口综合征（Silly Window Syndrome）** 是接收端反复通告很小的可用窗口，使发送端持续发送小数据段的现象。

**例：接收缓冲区已满，应用每次只读走 1 B。**

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207044302575.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>为什么会低效？怎样避免？</summary>

最初接收端通告 `WIN = 0`。应用读走 1 B 后，如果立即通告 `WIN = 1`，发送端就补进 1 B，缓冲区再次填满。下一次应用读取，又重复相同过程。

在无选项的 IPv4/TCP 中，携带 1 B 数据至少需要：

$$
20\ \mathrm{B\ IP首部}+20\ \mathrm{B\ TCP首部}+1\ \mathrm{B\ 数据}
=41\ \mathrm{B}
$$

这还没有计入链路层开销。

**Clark 方案** 让接收端先积累可用空间，达到下面的门槛后再扩大窗口：

$$
\boxed{
\text{可用空间}\ge
\min\left(\mathrm{MSS},\frac{\text{接收缓冲区容量}}2\right)
}
$$

Nagle 合并发送应用产生的小块数据，Clark 合并接收端的小额窗口更新。两端配合，可以减少低效的小段传输。

</details>

#### Out-of-Order Segments

TCP 可以缓存乱序到达的数据，并向应用按序交付。**累计 ACK 始终指向连续数据之后的第一个缺口。**

**例：接收端依次收到分组 0、1、2、4、5、6、7，分组 3 丢失。**

<details>
<summary>收到乱序分组与补齐缺口时，ACK 如何变化？</summary>

收到 0、1、2 后，接收端可以交付这部分数据，接着等待分组 3。收到 4–7 时，先将其缓存，累计确认仍停在分组 3 的首字节。

发送端重传分组 3 后，0–7 已全部连续到达，接收端可以一次把确认推进到分组 8 的首字节，并交付此前缓存的 4–7。

如果用“下一期待分组号”简写这个过程，就是：

$$
\boxed{\mathrm{ACK}:3\longrightarrow8}
$$

实际 TCP ACK 使用字节序号。该题没有给每段字节数，因此只能确定确认的位置，不能直接将分组号当成真实 ACK 字段值。

</details>

### TCP Timer Management

TCP 的几种计时器分别解决不同的等待：

- **重传计时器**：等数据确认，超时后重传。
- **持续计时器**：等接收窗口重新打开，定时发送窗口探测。
- **保活计时器**：连接长期空闲时检测对端是否仍可达。
- **TIME_WAIT 计时器**：关闭末尾保留状态，等待旧报文消失。

#### Retransmission Timeout

**重传超时（Retransmission Timeout，RTO）** 决定发送端等待确认多久后重传。它需要适应 RTT 的均值和波动：

- 设得过短：正常报文的 ACK 尚未返回，就产生重复发送。
- 设得过长：真正丢包后，恢复时间被拖长。

单条链路上的往返时间通常较稳定；端到端 TCP 要经过多条链路与路由器，排队使 RTT 的分布更宽，且会随负载变化。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207044309553.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

##### Jacobson's Algorithm

对每个可用的 RTT 样本 $R$，维护两个估计：

- **SRTT**：平滑往返时间，跟踪 RTT 的平均水平。
- **RTTVAR**：平滑绝对偏差，跟踪 RTT 的波动，单位仍为时间。

首次得到样本时初始化：

$$
\mathrm{SRTT}=R,\qquad
\mathrm{RTTVAR}=\frac R2
$$

以后每获得一个新样本，按以下顺序更新：

$$
\boxed{
\mathrm{RTTVAR}_{\mathrm{new}}
=\frac34\mathrm{RTTVAR}_{\mathrm{old}}
+\frac14\left|\mathrm{SRTT}_{\mathrm{old}}-R\right|
}
$$

$$
\boxed{
\mathrm{SRTT}_{\mathrm{new}}
=\frac78\mathrm{SRTT}_{\mathrm{old}}+\frac18R
}
$$

**计算偏差时使用更新前的 SRTT。** 新样本只占一部分权重，使估计可以跟随网络变化，又不会随单次抖动剧烈跳变。这是指数加权移动平均（EWMA）。

忽略时钟粒度时：

$$
\mathrm{RTO}=\mathrm{SRTT}+4\,\mathrm{RTTVAR}
$$

RTT 越不稳定，预留的等待余量越大。按 RFC 6298 推荐的 1 s 下限计算：

$$
\boxed{
\mathrm{RTO}=\max\left(1\ \mathrm{s},
\mathrm{SRTT}+4\,\mathrm{RTTVAR}\right)
}
$$

<details>
<summary>计入时钟粒度与初始值</summary>

时钟粒度为 $G$ 时，计算式为：

$$
\mathrm{RTO}=\mathrm{SRTT}+\max(G,4\,\mathrm{RTTVAR})
$$

再对结果应用 1 s 下限。在还没有 RTT 样本时，可先使用初始 RTO = 1 s。

</details>

###### Example: RTT Samples and SRTT

**已知六个数据段的发送时刻、对应 ACK 到达时刻及 RTT 样本，单位均为秒。用第一项样本作为初值，取旧值权重 $7/8$，求各次 SRTT。**

| 数据段 | 发送时刻 | ACK 到达时刻 | 给定 SampleRTT |
|---:|---:|---:|---:|
| 1 | 0.026477 | 0.053937 | 0.02746 |
| 2 | 0.041737 | 0.077294 | 0.035557 |
| 3 | 0.054026 | 0.124085 | 0.070059 |
| 4 | 0.054690 | 0.169118 | 0.11443 |
| 5 | 0.077405 | 0.217299 | 0.13989 |
| 6 | 0.078157 | 0.267802 | 0.18964 |

<details>
<summary>展开六次递推</summary>

单次 RTT 由 ACK 到达时刻减发送时刻得到。例如：

$$
R_1=0.053937-0.026477=0.027460\ \mathrm{s}
$$

按表中给定样本递推，中间结果保留精度：

$$
\begin{aligned}
S_1&=R_1=0.02746,\\
S_2&=0.875S_1+0.125(0.035557)
=0.028472125\approx0.0285,\\
S_3&=0.875S_2+0.125(0.070059)
\approx0.0337,\\
S_4&=0.875S_3+0.125(0.11443)
\approx0.0438,\\
S_5&=0.875S_4+0.125(0.13989)
\approx0.0558,\\
S_6&=0.875S_5+0.125(0.18964)
\approx0.0725.
\end{aligned}
$$

这里的 $S_i$ 都是 SRTT，单位为秒。后几次样本迅速增大，SRTT 逐步跟随；要求 RTO 时，还需要继续计算 RTTVAR 和等待余量。

</details>

##### Karn's Algorithm

一个数据段超时重传后，如果收到 ACK，发送端可能无法分辨它确认的是原报文还是重传报文：

- 从原发送时刻计算，得到较长的 RTT。
- 从重传时刻计算，得到较短的 RTT。

**Karn 算法** 跳过这种归属不明的样本，不用它更新 RTT 估计。发生重传超时时，对 RTO 做指数退避：

$$
\boxed{\mathrm{RTO}\leftarrow2\,\mathrm{RTO}}
$$

连续超时，就逐次延长等待；之后取得未重传报文的有效 RTT 样本，再更新估计。**超时退避改变 RTO，SRTT 不随之翻倍。**

#### Persist Timer

**持续计时器（Persist Timer）** 处理下面的窗口更新丢失过程：

1. 接收端通告 `WIN = 0`，发送端暂停。
2. 接收应用读走数据，释放空间。
3. 接收端发出非零窗口更新，但这个报文丢失。
4. 发送端还在等窗口打开，接收端已经在等新数据。

计时器到期后，发送端发出窗口探测，接收端回复当前 ACK 与窗口。窗口仍为 0 就继续等待并再次探测；窗口非零就恢复发送。

这里要恢复的是**接收空间信息**。即使之前的数据已经全部确认，窗口更新仍可能丢失，所以需要单独处理。

#### Keepalive Timer

**保活计时器（Keepalive Timer）** 在连接长期没有数据往来时发送探测，以发现对端崩溃、重启或长期不可达等情况。保活可以按需启用，正常空闲本身不会自动表示连接失效。

#### TIME_WAIT Timer

进入 TIME_WAIT 后等待 **2MSL**，保留再次确认对端 FIN 的能力，并让旧连接的报文从网络中消失。收到重传的 FIN 时，再次发送 ACK，并重新开始等待。

<details>
<summary>最终 ACK 丢失，对端重传的 FIN 也丢失，还能结束 TIME_WAIT 吗？</summary>

可以。若本端没有再收到 FIN，TIME_WAIT 计时器仍会到期，本端进入 CLOSED。

网络不会保证通知本端“最终 ACK 已丢失”。对端可以继续重传 FIN；本端在 TIME_WAIT 内收到它，才会再次确认。关闭末尾的等待、重传和超时规则使双方最终释放状态。

</details>

## TCP Congestion Control

**拥塞控制（Congestion Control）** 调节发送端注入网络的数据量，使连接充分利用路径容量，同时限制过量排队和丢包。

当多个发送端共同向某条链路注入过多数据，路由器队列会增长，缓冲区装满后开始丢包。发送端根据收到的反馈调整发送窗口。

### Congestion Feedback and Window Growth

#### Flow Control and Congestion Control

发送端同时维护两个窗口：

- **接收窗口 `rwnd`**：由接收端通过 TCP 首部通告，限制接收缓冲区的占用。
- **拥塞窗口 `cwnd`**：由发送端本地维护，根据网络反馈调整，不直接放入 TCP 首部传送。

普通发送阶段，窗口预算取两者的较小值：

$$
\boxed{W=\min(\mathrm{cwnd},\mathrm{rwnd})}
$$

设已经发送但尚未累计确认的数据量为 $\mathrm{FlightSize}$，本次还能发送的新数据量为：

$$
\boxed{
\mathrm{UsableWindow}
=\max\left(0,\min(\mathrm{cwnd},\mathrm{rwnd})-\mathrm{FlightSize}\right)
}
$$

**窗口表示一共允许有多少未确认数据，计算剩余空间时还要扣除已经在途的部分。** 任一窗口预算用完，都需要暂缓新的普通数据。

持续发送、受窗口限制时，平均速率近似为：

$$
\mathrm{Rate}\approx\frac{W}{\mathrm{RTT}}
$$

窗口以字节计，得到的速率就是 B/s。`cwnd` 是数量限制，与实体发送缓冲区的容量是两个概念。

#### Congestion Feedback

Tahoe、Reno 等基于丢包反馈的算法，用超时和重复 ACK 推测丢包，再降低发送量。基本调整思想是 **加性增大、乘性减小（AIMD）**：平稳时逐步试探更多容量，发现拥塞后按比例退让。

这种推断依赖于传输差错相对较少。无线链路上的误码也可能造成丢包，若全部归因于拥塞，发送端会不必要地降速；链路层重传可以掩盖一部分无线差错。

发送端还需要解决两个问题：**已有数据按什么节奏发送，以及窗口应扩大到多大。** 前者由 ACK 时钟帮助控制，后者通过慢启动与拥塞避免逐步探测。

#### ACK Clock

**ACK 时钟（ACK Clock）** 利用确认报文返回的节奏释放新的发送机会。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207044319643.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

图中的四个数据包最初沿快速链路突发发送，在路由器前排队，再按慢速链路的服务速率逐个离开。接收端按到达节奏确认，返回的 ACK 因而带有瓶颈链路的时间间隔。

发送端每收到确认，就获得新的发送空间。这样可以让后续发送逐渐跟随瓶颈的处理节奏，减少连续突发。

慢速链路上绘得较长的数据包，表示同样字节数需要更长的串行化时间；包本身的字节数保持不变。

#### Slow Start

连接刚开始时，发送端还不知道合适的窗口。固定使用很大的窗口容易造成突发丢包，只按线性速度增长又可能耗时太长。

**慢启动（Slow Start）** 从小窗口出发，通过 ACK 快速扩大窗口。下面采用初始 `cwnd = 1 MSS`、每个满段得到一个 ACK 的增长模型。

每收到一个确认新数据的 ACK：

$$
\boxed{\mathrm{cwnd}\leftarrow\mathrm{cwnd}+\mathrm{MSS}}
$$

一轮约收到 $\mathrm{cwnd}/\mathrm{MSS}$ 个这样的 ACK，因此每经过一个 RTT，窗口近似翻倍：

$$
1,\ 2,\ 4,\ 8,\ 16,\ \ldots\quad(\mathrm{MSS})
$$

**每个 ACK 增加一个 MSS，每个 RTT 才表现为近似翻倍。**

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207044326037.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

收到 ACK 时，已确认的数据释放一个位置，慢启动又增加一个位置，因此可以接着发两个新段。图中 cwnd 逐 ACK 从 1 增到 8，前几轮发送量为 1、2、4。

当管道已经填满，示意图中的链路每 RTT 仍只能交付约 4 个包。继续扩大窗口主要增加排队，吞吐量受瓶颈容量限制。

##### Example: Packets 1 to 15

**RTT 为 $R$，从窗口 1 开始，依次说明前三轮 ACK 如何触发后续发送。**

<details>
<summary>展开各轮的包号与发送机会</summary>

- $0R$：发送 Data1。
- $1R$：ACK1 到达，释放一个旧位置、增加一个新位置，发送 Data2、Data3。
- $2R$：ACK2 触发 Data4、Data5；ACK3 触发 Data6、Data7。
- $3R$：ACK4 触发 Data8、Data9；ACK5 触发 Data10、Data11；ACK6 触发 Data12、Data13；ACK7 触发 Data14、Data15。

每轮新发的数据段数量为 1、2、4、8。包号连续增加，窗口通过每个 ACK 逐步增长。

</details>

##### Growth Time

慢启动中，从 1 个 MSS 增长到 $W$ 个 MSS：

$$
2^k\approx W
\quad\Longrightarrow\quad
\boxed{t\approx R\log_2 W}
$$

从 $W_0$ 开始时，将窗口比值代入：

$$
t\approx R\log_2\frac{W}{W_0}
$$

按完整轮次计算，达到或超过目标所需的轮数取上整。若中途达到慢启动门限，后续时间要按线性增长另算。

#### Congestion Avoidance

**慢启动门限 `ssthresh`** 限制指数增长。达到门限后，进入**拥塞避免（Congestion Avoidance）**，每 RTT 将窗口增加约一个 MSS。

若 `cwnd` 和 MSS 都以字节计，每个确认新数据的 ACK 对应增量近似为：

$$
\boxed{
\mathrm{cwnd}\leftarrow\mathrm{cwnd}
+\frac{\mathrm{MSS}^2}{\mathrm{cwnd}}
}
$$

若窗口用满段数 $w=\mathrm{cwnd}/\mathrm{MSS}$ 表示，则每个 ACK 约增加 $1/w$ 个段。

**例：窗口为 3 个段时，每个 ACK 约贡献 $1/3$ 个段的增长，收到这一轮的三个 ACK 后，窗口约从 3 增到 4。** 线性增长的各轮窗口依次为 1、2、3、4、5……。

<details>
<summary>为什么每 RTT 约增加一个 MSS？</summary>

一轮有约 $\mathrm{cwnd}/\mathrm{MSS}$ 个满段获得确认，总增量约为：

$$
\frac{\mathrm{cwnd}}{\mathrm{MSS}}
\cdot
\frac{\mathrm{MSS}^2}{\mathrm{cwnd}}
=\mathrm{MSS}
$$

这里第一项是 ACK 数量，第二项是每个 ACK 带来的字节增量。

</details>

连接初始门限可以设得较高。慢启动迅速接近可用容量，拥塞避免在门限以上缓慢试探；丢包后降低门限与窗口，再重新寻找合适的发送量。

### Loss Detection and Recovery

#### Fast Retransmit

接收端连续收到缺口之后的数据时，会反复确认同一个期待位置。**三个重复 ACK** 提示发送端：后面的数据持续到达，前面的某一段很可能已经丢失。

**快速重传（Fast Retransmit）** 在收到第三个重复 ACK 时，立即重传缺失段，无需等 RTO 到期。

例如，先收到正常 ACK = $x$，后来又连续收到三个 ACK = $x$，才累计成三个重复 ACK。保留少量重复的余地，也可以容忍短暂的网络乱序。

快速重传回答“何时重传”；重传后窗口如何调整，由 Tahoe、Reno 等算法决定。

#### TCP Tahoe

Tahoe 将慢启动、拥塞避免和快速重传结合起来：

1. 初始用小窗口，先慢启动。
2. 达到 `ssthresh` 后，改为每 RTT 约增加一个 MSS。
3. 超时或收到三个重复 ACK，降低门限，令 `cwnd = 1 MSS`，重新慢启动。
4. 三个重复 ACK 触发的丢包可以立即重传，超时检测则等待 RTO 到期。

满窗口发送的例题中，门限取丢包前窗口的一半：

$$
\mathrm{ssthresh}\leftarrow\frac{\mathrm{cwnd}_{\mathrm{loss}}}{2}
$$

标准计算会考虑实际未确认的数据量和最小门限：

$$
\mathrm{ssthresh}
=\max\left(\frac{\mathrm{FlightSize}}2,\ 2\,\mathrm{MSS}\right)
$$

##### Example: Tahoe Window Evolution

**MSS = 1 KB。原拥塞窗口为 64 KB，在第 0 轮发生超时；恢复后，到第 13 轮窗口为 40 KB 时，又通过三个重复 ACK 检测到丢包。求门限与窗口的变化。**

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207044336497.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>按两次丢包分段分析</summary>

**第一次：超时前窗口为 64 KB。**

$$
\mathrm{ssthresh}=64/2=32\ \mathrm{KB},\qquad
\mathrm{cwnd}=1\ \mathrm{KB}
$$

随后慢启动：

$$
1\to2\to4\to8\to16\to32\ \mathrm{KB}
$$

达到 32 KB 后进入拥塞避免，每 RTT 约增加 1 KB，继续向 40 KB 增长。

**第二次：第 13 轮，窗口为 40 KB，收到三个重复 ACK。**

立即重传缺失段，并设置：

$$
\mathrm{ssthresh}=40/2=20\ \mathrm{KB},\qquad
\mathrm{cwnd}=1\ \mathrm{KB}
$$

再次从小窗口慢启动，到达 20 KB 门限后转为线性增长。门限已经变为 20 KB，不能继续把后续整轮都按无条件翻倍处理。

两次检测方式不同，但 Tahoe 都把窗口退回 1 MSS，再重新慢启动。

</details>

#### TCP Reno and Fast Recovery

重复 ACK 同时说明：**有后续数据成功离开网络、到达了接收端。** 利用这些信息，可以在重传缺失段时继续维持发送节奏。

Reno 在快速重传后加入**快速恢复（Fast Recovery）**：

1. 收到第三个重复 ACK，设置新门限，立即重传缺失段。
2. 临时设置：

   $$
   \mathrm{cwnd}=\mathrm{ssthresh}+3\,\mathrm{MSS}
   $$

   其中三个 MSS 对应三个重复 ACK 所反映的离网数据。
3. 每再收到一个重复 ACK，临时窗口增加一个 MSS；**窗口允许时**发送新数据。
4. 收到确认新数据的 ACK 后，退出这次快速恢复，取消临时增加的部分：

   $$
   \mathrm{cwnd}=\mathrm{ssthresh}
   $$

   随后进入拥塞避免。
5. 如果发生超时，仍把窗口退回 1 MSS，重新慢启动。

临时扩大的 `cwnd` 用来补偿“已到接收端、尚未被累计确认”的数据。恢复结束后，窗口回到减半后的门限。

##### Example: Data10 Is Lost

**窗口为 10 个段，发送 Data9–Data18，Data10 丢失。收到正常 ACK9 后，发送端继续发出 Data19。分析重复 ACK 到来后的恢复过程。**

本例图中的 **ACK9 表示已经连续收到 Data9，接着等待 Data10**；ACK19 同理。图用“最后收到的分组号”标记确认，实际 TCP ACK 字段仍表示下一个期待字节。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207044342240.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>展开 EFS、门限和新数据发送的全过程</summary>

**1. 三个重复 ACK：发现 Data10 的缺口。**

Data11、Data12、Data13 依次到达，各触发一个重复 ACK9。发送端将门限减为：

$$
\mathrm{ssthresh}=10/2=5\ \text{个段}
$$

立即重传 Data10。此时估计仍在网络中的数据为：

$$
\underbrace{\mathrm{Data14}\text{–}\mathrm{Data19}}_{6\text{ 个}}
+
\underbrace{\text{重传的 Data10}}_{1\text{ 个}}
=7\text{ 个}
$$

这个估计记为 **EFS（Estimated Flight Size）**。EFS = 7 已超过新的目标 5，暂时不发送新数据。

**2. 后续重复 ACK：等网络中的数据减少到新窗口以内。**

| 收到的确认 | 说明刚到达的数据 | 发送新数据前的 EFS | 动作 |
|---|---|---:|---|
| 第 3 个重复 ACK9 | Data11–Data13 已到达 | 7 | 重传 Data10，等待 |
| 第 4 个重复 ACK9 | Data14 | 6 | 等待 |
| 第 5 个重复 ACK9 | Data15 | 5 | 等待 |
| 第 6 个重复 ACK9 | Data16 | 4 | 发送 Data20，EFS 回到 5 |
| 第 7 个重复 ACK9 | Data17 | 4 | 发送 Data21 |
| 第 8 个重复 ACK9 | Data18 | 4 | 发送 Data22 |
| 第 9 个重复 ACK9 | Data19 | 4 | 发送 Data23 |

第六个重复 ACK 到来时，尚在网络中的旧数据只剩 Data17–Data19 和重传的 Data10，共 4 个，因此可以加入 Data20。

之后每有一个数据段被确认已经离网，就可以补入一个新段，维持约 5 个段的在途量。

**3. 重传到达：累计确认跳跃。**

重传的 Data10 到达后，先前缓存的 Data11–Data19 与它接成连续数据，确认直接推进到图中的 **ACK19**。

发送端退出快速恢复，令 `cwnd = 5`。Data20–Data23 尚未确认，占用四个位置，因此可以继续发送 Data24，并转入线性增长。

此后 ACK20、ACK21、ACK22 依次释放发送机会，发送端继续发出 Data25、Data26、Data27，恢复正常滑动窗口传输。

**4. 与临时膨胀窗口的写法对应。**

第三个重复 ACK 到来时：

$$
\mathrm{cwnd}=5+3=8
$$

Data10–Data19 共 10 个段仍未得到累计确认，临时窗口 8 还没有新数据的空间。后续三个重复 ACK 依次让临时窗口变为 **9、10、11**；到 11 时，才能在原有 10 个未累计确认段之外发送 Data20。

EFS 估计仍在网络中的数量；未累计确认量还包含接收端已经缓存的乱序数据。理解这两个量的区别，就能同时看懂时序图和 Reno 的窗口公式。

</details>

##### Example: Reno Window Evolution

沿用前面的 64 KB、32 KB、40 KB、20 KB 数值：

- 开始发生超时：窗口仍退回 1 KB，慢启动至 32 KB 门限。
- 窗口达到 40 KB 后收到三个重复 ACK：门限设为 20 KB，进入快速恢复。
- 恢复完成后，窗口从 **20 KB** 继续线性增长。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207044348529.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

窗口在减半和线性增长之间形成锯齿：快速退让给其他流量，再逐步争取可用容量。

#### Tahoe and Reno Compared

| 检测事件 | Tahoe | Reno |
|---|---|---|
| 三个重复 ACK | 快速重传；窗口回到 1 MSS，重新慢启动 | 快速重传并进入快速恢复；恢复后从新门限线性增长 |
| 重传超时 | 重传；窗口回到 1 MSS，重新慢启动 | 重传；窗口回到 1 MSS，重新慢启动 |

两者都降低 `ssthresh`。关键区别是 **Reno 用重复 ACK 保持 ACK 时钟，在快速重传后接上快速恢复**。

#### SACK and Multiple Losses

累计确认只能告诉发送端“缺口在哪里开始”。如果一个窗口内有多个缺口，仅凭相同的 ACK，难以知道后面哪些数据已经到达。

**选择确认（SACK）** 在 TCP 选项中列出已经收到的连续字节区间。发送端据此定位多个缺口，选择性地重传。

##### Example: Segments 2 and 5 Are Lost

**发送分组 1–6，其中 2、5 丢失，接收端依次收到 1、3、4、6。说明累计确认与 SACK 的变化。**

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207044356592.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>按到达顺序分析</summary>

图中 ACK:1 表示已经连续收到分组 1，仍在等待分组 2。

1. 收到分组 1：累计确认到 1。
2. 收到分组 3：累计位置不变，SACK 报告已收到 **3**。
3. 收到分组 4：3、4 连成一块，SACK 报告 **3–4**。
4. 收到分组 6：新增一个分离区间，SACK 报告 **6** 和 **3–4**。

发送端由已收到的区间推出缺口 **2、5**，重传这两段。补齐缺口后，累计 ACK 才继续前进。

实际 SACK 块使用字节序号区间：

$$
[\mathrm{LeftEdge},\mathrm{RightEdge})
$$

左端是该块的首字节，右端是该块之后的第一个字节。SACK 报告已收到的数据区间，ACK 字段保留原来的累计确认含义。

</details>

每个 SACK 块使用两个 32 位边界，带 $n$ 个块的选项长度为 $2+8n$ B。TCP 的 40 B 选项空间最多容纳 **4 块**；同时使用时间戳选项时，通常最多容纳 **3 块**。

#### NewReno

Reno 在收到第一个确认新数据的 ACK 后退出快速恢复。一个窗口内若丢失多段，这个 ACK 可能只补上第一个缺口，剩余缺口仍未恢复，容易导致后续超时。

**NewReno** 区分两种确认：

- **部分确认（Partial ACK）**：确认了新数据，但没有覆盖进入恢复时全部未确认的数据。继续留在快速恢复中，重传下一个缺失段。
- **完整确认**：进入恢复时未确认的那批数据已经全部确认，退出快速恢复。

这样可以在一次恢复过程中逐个修补多个缺口。SACK 提供更直接的已收区间信息，发送端能更准确地安排多处重传。

### Congestion Signals

#### Explicit Congestion Notification

**显式拥塞通知（ECN）** 允许路由器在发生拥塞迹象时给 IP 分组加标记，让端系统提前降速。

启用后，一次反馈的过程为：

1. 路由器对支持 ECN 的分组设置拥塞标记。
2. 接收端收到该分组，在 TCP ACK 中设置 **ECE**，回显拥塞。
3. 发送端降低发送窗口，并用 **CWR** 表明已经响应。
4. 接收端看到 CWR，结束这一轮持续回显。

经典协商中，支持 ECN 的客户端在 SYN 上置 `ECE = 1、CWR = 1`；支持的服务器在 SYN-ACK 上回复 `ECE = 1、CWR = 0`。

ECN 需要端点以及相关路由器支持，可以在缓冲区溢出前反馈拥塞。

#### Congestion Signals Compared

| 信号 | 使用示例 | 主要特点 |
|---|---|---|
| 丢包 | TCP NewReno | 丢失事件明确，但排队和拥塞可能已经持续了一段时间 |
| 时延增加 | Compound TCP | 可以较早感知排队，需要区分拥塞与其他时延变化 |
| 路由器标记 | TCP with ECN | 可以较早通知端点，需要路由器支持 |

### BBR

BBR 根据路径的**瓶颈带宽与往返传播时间**建立模型，同时控制发送速率和在途数据量，目标是在充分利用带宽的同时减少排队。

基于丢包的拥塞控制需要等到丢包后再降低发送量。缓冲区很大时，网络可能已经积累很长的队列，造成**缓冲膨胀（Bufferbloat）**；缓冲区较小时，短暂突发也可能引起丢包，使发送端过度降低速率。BBR 通过持续测量路径的带宽和时延，寻找合适的发送位置。

#### Bottleneck Model

对于一个发送方向，可以用一条等效的瓶颈链路描述整条路径，抓住两个参数：

- **瓶颈带宽（Bottleneck Bandwidth，BtlBw）**：路径能够持续交付数据的速率上限。
- **往返传播时间（Round-trip Propagation Time，RTprop）**：没有排队等额外等待时，路径的基本往返时间。

把路径想成一根管道：BtlBw 决定单位时间能流出多少数据，RTprop 决定数据和确认完成一次往返需要多久。发送速率超过瓶颈的处理能力，数据就会在瓶颈前排队。

这两个参数可以分别变化。例如，路由改变可能增加 RTprop，同时保留原来的瓶颈链路；无线链路速率下降可能降低 BtlBw，而路径长度保持不变。因此，需要分别维护并持续更新两个估计值。

##### BDP and Little's Law

**带宽时延积（Bandwidth-Delay Product，BDP）** 为：

$$
\boxed{\mathrm{BDP}=\mathrm{BtlBw}\times\mathrm{RTprop}}
$$

若带宽用 B/s、时间用 s，BDP 的单位就是 B。它表示**刚好填满无排队管道所需的在途数据量**。

这里使用往返时间，是因为发送端要等数据到达接收端、确认再返回，才能知道这批数据已经交付。在这段等待期间，仍需有足够数据维持瓶颈连续发送。带宽相同而 RTT 更长的路径，需要更大的在途量才能充分利用带宽。

**在途数据（Inflight Data）** 指已经发送、尚未得到确认的数据。若在途量不足，发送端可能等上一批确认回来后才能继续发送，瓶颈链路会出现空闲；在途量超过 BDP，多出来的数据可能积压在队列中。因此，在途量可以大于 BDP，代价是更多排队和时延。

利特尔定律（Little's Law）描述稳态下三个平均量的关系：

$$
\boxed{\overline{N}=\lambda\overline{T}}
$$

其中，$\overline{N}$ 为平均在途数据量，$\lambda$ 为平均交付速率，$\overline{T}$ 为数据从发送到被确认的平均时间。这些量需要采用一致单位：在途量按字节计算时，交付速率也按字节每秒计算。用于这里的模型时，$\overline{T}$ 对应 RTT，因此：

$$
\lambda\approx\frac{\overline{N}}{\mathrm{RTT}}
$$

BBR 希望同时满足两个条件：

1. **速率匹配**：数据到达瓶颈的速率接近 BtlBw，让瓶颈持续工作。
2. **管道填满**：在途量接近 BDP，保留维持传输所需的数据，减少持续排队。

两个条件要配合。仅把速率降到 BtlBw，已有队列还可能保留下来；仅控制平均在途量，也可能因集中突发造成短时排队。后面的定速发送与在途量限制分别处理这两件事。

##### Operating Regions

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207044403348.png"  style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

两幅图共用横轴——在途数据量 $N$。上图观察 RTT，下图观察交付速率。设瓶颈缓冲区容量为 $Q$，按照两个边界可以分成三个区域。

**1. 应用受限区（App-limited）：$N<\mathrm{BDP}$**

在途量不足以填满路径，瓶颈还没有持续满负荷工作。此时基本没有排队：

$$
\mathrm{RTT}\approx\mathrm{RTprop},\qquad
\lambda\approx\frac{N}{\mathrm{RTprop}}
$$

上图近似水平；下图随 $N$ 线性上升，斜率为 $1/\mathrm{RTprop}$。增加在途量可以提高链路利用率。

图中把这一段称为应用受限区。在途量不足也可能来自较小的发送窗口；后面代码中的 `app_limited` 专门标记应用暂时没有数据可发的情况。

**2. 带宽受限区（Bandwidth-limited）：$\mathrm{BDP}\le N\le\mathrm{BDP}+Q$**

管道已经填满，交付速率达到瓶颈附近：

$$
\lambda\approx\mathrm{BtlBw}
$$

继续增加在途量，超过 BDP 的部分进入队列。排队量和 RTT 近似为：

$$
N_{\mathrm{queue}}\approx N-\mathrm{BDP}
$$

$$
\mathrm{RTT}\approx\mathrm{RTprop}
+\frac{N-\mathrm{BDP}}{\mathrm{BtlBw}}
=\frac{N}{\mathrm{BtlBw}}
$$

下图保持水平，上图线性上升，斜率为 $1/\mathrm{BtlBw}$。这一段增加窗口主要增加排队时延，吞吐量已接近瓶颈上限。

**3. 缓冲区受限区（Buffer-limited）：$N>\mathrm{BDP}+Q$**

瓶颈缓冲区已满，额外的数据无法全部容纳，开始丢包。继续加大发送量，也无法让交付速率突破 BtlBw。

**BBR 的目标位于带宽受限区的左边界，即 $N\approx\mathrm{BDP}$。** 这里已经接近满带宽，RTT 又接近 RTprop。依赖缓冲区溢出触发降速的算法，容易运行在该区域右侧，付出更大的排队时延。

#### Parameter Estimation

BBR 持续维护两个过滤器：**用近期最小 RTT 估计 RTprop，用近期最大有效交付率估计 BtlBw。**

**1. 估计 RTprop**

一次实测 RTT 可以写成：

$$
\mathrm{RTT}_t=\mathrm{RTprop}_t+\eta_t,\qquad\eta_t\ge0
$$

$\eta_t$ 包括排队、延迟确认和 ACK 聚集等额外等待。较小的 RTT 样本更接近路径本身的基本时延，因此在最近的时间窗口 $W_R$ 内取最小值：

$$
\widehat{\mathrm{RTprop}}(T)
=\min_{t\in[T-W_R,T]}\mathrm{RTT}_t
$$

这里采用的窗口量级为**数十秒到数分钟**。取最小值可以减少偶发排队对估计的影响；如果把所有 RTT 简单平均，持续排队也会被混入基本时延。随着时间推进，过旧样本被移出，估计值才能适应路径变化。

**2. 估计 BtlBw**

一次交付率样本为：

$$
\mathrm{deliveryRate}
=\frac{\Delta\mathrm{delivered}}{\Delta t}
$$

分子统计测量区间内新交付的字节数，分母使用同一区间的时长。发送端根据 ACK 得知哪些数据已经交付，并使用发送时保存的历史状态确定测量区间。

在最近的窗口 $W_B$ 内，对可用样本取最大值：

$$
\widehat{\mathrm{BtlBw}}(T)
=\max_{t\in[T-W_B,T]}\mathrm{deliveryRate}_t
$$

这里 $W_B$ 约为 **6–10 个 RTT**。低交付率可能来自应用提供数据太少；较高的有效样本更能说明路径可以达到的交付能力。

**3. 为什么需要不同的测量条件？**

低排队时容易看到接近 RTprop 的 RTT，但发送数据太少会低估带宽；充分填充路径后容易观察 BtlBw，形成的队列又会抬高 RTT。BBR 在运行过程中分别收集合适的样本，更新两个估计值。

应用受限标记也参与样本筛选：若应用没有足够数据可发，低速样本不能用来认定瓶颈容量下降；若样本已经高于当前带宽估计，它仍能说明原来的估计偏低。

##### ACK Processing

ACK 处理负责更新时延与带宽模型。先区分下面几个变量：

- `delivered`：连接累计新确认的字节数；`delivered_time`：最近一次更新该计数的时刻。
- `packet.size`、`packet.sendtime`：被确认分组的数据大小与发送时刻。
- `packet.delivered`、`packet.delivered_time`：发送该分组时保存的上述累计计数与时刻。
- `packet.app_limited`：该分组的测量是否受应用缺少数据影响。

以下按新确认的分组更新状态。同一批数据只计入 `delivered` 一次。

<details>
<summary>展开 ACK 处理伪代码</summary>

```text
function onAck(packet)
    // 更新基本往返时间的估计
    rtt = now - packet.sendtime
    update_min_filter(RTpropFilter, rtt)

    // 更新累计交付量及对应时刻
    delivered += packet.size
    delivered_time = now

    // 与发送时保存的历史状态比较，得到交付率样本
    deliveryRate = (delivered - packet.delivered)
                   / (now - packet.delivered_time)

    // 接纳更高的样本，或接纳不受应用限制的样本
    if (deliveryRate > BtlBwFilter.currentMax
        || !packet.app_limited)
        update_max_filter(BtlBwFilter, deliveryRate)

    // 逐步结束应用受限阶段的标记
    if (app_limited_until > 0)
        app_limited_until -= packet.size
```

</details>

例如，发出该分组时保存了累计交付量 $D_0$ 及其更新时刻 $t_0$；等该分组被确认，累计量已变为 $D_1$，当前时间为 $t_1$。这次样本就是 $(D_1-D_0)/(t_1-t_0)$。多个分组可以保存不同的历史快照，在各自被确认时形成新的测量。

带宽过滤器的条件使用逻辑“或”：

- 样本高于 `currentMax`：无论是否应用受限，都纳入，修正偏低的估计。
- 样本未超过 `currentMax`，但没有应用受限：仍纳入近期样本；旧的高样本过期后，模型可以反映容量下降。
- 应用受限且速率不高：不纳入带宽过滤器，避免把应用供给不足解释成路径变慢。

`app_limited_until` 在这段代码中是字节计数标记。应用暂时断供时，发送端记录当时的在途量；随后每确认一些字节，就相应减少计数。这样，应用暂停对后续测量的影响会保留一段传输过程，再逐渐结束。

#### Packet Pacing

**定速发送（Pacing）** 通过安排每个分组的发送时刻，减少集中突发。BBR 使用两个增益控制不同的量：

$$
\mathrm{pacing\_rate}
=\mathrm{pacing\_gain}\times\widehat{\mathrm{BtlBw}}
$$

$$
\mathrm{inflight\_limit}
=\mathrm{cwnd\_gain}\times
\widehat{\mathrm{BtlBw}}\times\widehat{\mathrm{RTprop}}
$$

`pacing_gain` 调节发送速率；`cwnd_gain` 限制在途量，使其保持在估计 BDP 的有限倍数内，给网络和接收端行为留出一定余量。前者决定多久发一个包，后者决定已有多少数据等待确认时需要暂停。

若包大小与发送速率分别使用 B、B/s，发送间隔为：

$$
\Delta t_{\mathrm{send}}
=\frac{\mathrm{packet.size}}{\mathrm{pacing\_rate}}
$$

<details>
<summary>展开发送伪代码</summary>

```text
function send(packet)
    bdp = BtlBwFilter.currentMax * RTpropFilter.currentMin

    // 在途量达到上限，等待确认或超时处理
    if (inflight >= cwnd_gain * bdp)
        return

    if (now >= nextSendTime)
        packet = nextPacketToSend()

        // 应用暂时没有可发送的数据
        if (!packet)
            app_limited_until = inflight
            return

        packet.app_limited = (app_limited_until > 0)

        // 保存发送与交付状态，供收到 ACK 时使用
        packet.sendtime = now
        packet.delivered = delivered
        packet.delivered_time = delivered_time

        ship(packet)

        // 依据本包大小和目标速率安排下次发送
        nextSendTime = now + packet.size /
                       (pacing_gain * BtlBwFilter.currentMax)

    timerCallbackAt(send, nextSendTime)
```

</details>

这里有两道发送条件：在途量没有达到上限，并且已经到达 `nextSendTime`。满足条件后，`nextPacketToSend()` 取出待发送分组，`ship()` 发出分组，`timerCallbackAt()` 安排下一次发送检查。

**这些测量、过滤和发送调度都由发送端完成。** BBR 可以作为 TCP 的拥塞控制算法部署，无需为此修改接收端或中间路由器。

## TCP and UDP

TCP、UDP 都通过端口区分应用。端口号为 16 位无符号整数，取值范围为 **0–65535**。

| 比较项 | TCP | UDP |
|---|---|---|
| 连接 | 传输前建立连接 | 直接发送数据报 |
| 数据组织 | 字节流，不保留应用写入边界 | 数据报，保留报文边界 |
| 可靠性 | 确认、重传、按序交付、去重 | 协议本身不确认、不重传，可能丢失、乱序或重复 |
| 流量与拥塞控制 | 提供接收窗口与拥塞控制 | 协议本身不提供 |
| 双向通信 | 一条连接支持全双工字节流 | 两端可分别发送数据报 |

需要可靠传输、持续交换大量数据时，TCP 提供完整的传输机制。短查询或重视发送时机的应用可以使用 UDP，并根据需要自行处理超时、重试和速率控制。

### Application Protocols and Ports

| 应用 | 常见传输协议 | 默认服务端口 |
|---|---|---:|
| DNS 普通查询 | UDP | 53 |
| FTP 控制连接 | TCP | 21 |
| HTTP | TCP | 80 |
| POP3 | TCP | 110 |
| Telnet | TCP | 23 |

DNS 也支持 TCP；FTP 的 21 端口用于控制连接，数据连接另行建立。
