---
title: Mass-Storage Structure
published: 2026-12-08
description: 磁盘结构与调度、磁盘与交换空间管理、RAID、日志恢复、三级存储，以及 HDFS 和 MapReduce
tags: [操作系统]
category: 笔记
draft: false
---

## Storage Devices, Attachment, and Scheduling

### Storage Devices and Disk Structure

#### From Files to Storage Blocks

File System（**文件系统**）负责文件命名、目录、权限，以及文件内容到数据块的映射。Mass-Storage System（**大容量存储系统**）进一步负责：**数据块存在哪里，怎样访问，以及设备出错后怎样保住数据。**

对个人计算机，它可以是一块硬盘；对服务器，可以是一组磁盘；对集群，可以由多台存储服务器共同提供服务。

操作系统把设备看成从 `0` 开始编号的一维 Logical Block（**逻辑块**）数组。设备内部再把 Logical Block 映射到具体存储位置。

三个层次的粒度要分清：

- **设备层**：以 Sector（**扇区**）或设备暴露的 Logical Block 为单位读写。
- **File System 层**：分配和管理 File-System Block（**文件系统块**），一个块可以包含多个 Sector。
- **Virtual Memory**（**虚拟内存**）层：以 Page（**页**）为单位管理地址空间和换入换出。

这几种大小由各层分别确定；把一个 Page 写入磁盘，可能需要传输多个 Sector。

#### Hard Disk Drives

Hard Disk Drive（**机械硬盘**，HDD）通过磁性材料记录数据，读写时需要机械运动。

- Platter（**盘片**）：表面覆盖磁性材料，用来存储数据。
- Track（**磁道**）：盘面上的同心圆，每条 Track 划分为多个 Sector。
- Cylinder（**柱面**）：不同盘面上半径相同的一组 Track。
- Read–Write Head（**读写磁头**）：感知或改变磁性状态。
- Disk Arm（**磁臂**）：带动一组 Head 沿半径方向移动。
- Spindle（**主轴**）：带动 Platter 旋转。

**移动 Disk Arm 选择 Cylinder，选择 Head 对应的盘面，再等待目标 Sector 转到 Head 下方。**

Head 与盘面之间的距离很小。两者接触可能刮伤磁性表面，形成 Head Crash（**磁头碰撞**），造成数据损坏。

<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: flex-start; gap: 1rem;">
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191421.png" alt="活动磁头、磁道、扇区与柱面" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">活动磁头、磁道、扇区与柱面</figcaption>
</figure>
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191519.png" alt="早期硬盘的大型盘片" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">早期硬盘的大型盘片</figcaption>
</figure>
</div>

#### Logical Block Addressing

Logical Block Addressing（**逻辑块寻址**，LBA）把复杂的物理位置转换成连续编号，File System 只需请求某个 LBA。

一种简单映射顺序是：从最外侧 Cylinder 的第一条 Track 开始，依次编号该 Track 的 Sector，再编号同一 Cylinder 的其他 Track，最后向内推进。

实际映射由控制器维护，还会处理坏 Sector 替换等情况。因此，**连续的 LBA 有利于顺序访问，但操作系统不能仅凭 LBA 精确还原内部物理位置。**

#### Solid-State Drives

Solid-State Drive（**固态硬盘**，SSD）通过电子电路访问存储单元，消除了机械移动和旋转等待。

基于 NAND Flash（**NAND 闪存**）的 SSD 有另一组约束：

- 读写按 Flash Page 进行，擦除按更大的 Erase Block（**擦除块**）进行。
- 已写位置不能任意原地覆盖；更新通常写入新位置，再使旧版本失效。
- Flash Translation Layer（**闪存转换层**，FTL）维护 LBA 到当前物理位置的映射。
- Garbage Collection（**垃圾回收**）搬走仍有效的数据，集中擦除包含失效数据的 Block。
- Wear Leveling（**磨损均衡**）分散擦写，避免少数 Block 过早耗尽寿命。

HDD 的调度重点是减少机械移动；SSD 更关注并行访问、写入开销和擦写寿命。

#### Disk Access Time

一次 HDD 访问主要包含三部分：

1. Seek Time（**寻道时间**）：把 Head 移到目标 Cylinder。
2. Rotational Latency（**旋转延迟**）：等待目标 Sector 转到 Head 下方。
3. Transfer Time（**传输时间**）：实际读写数据。

设数据量为 $D$，传输速率为 $B$：

$$
T_{\text{access}}=T_{\text{seek}}+T_{\text{rotation}}+\frac{D}{B}
$$

若计入排队，完整响应时间还要加上 Queueing Time（**排队时间**）和控制器处理开销。

**小块随机访问中，Seek Time 和 Rotational Latency 往往比 Transfer Time 更显著。** 把相邻数据组织成较大的连续 I/O，可以分摊每次定位的成本。

##### Example: A 7200 RPM Disk

转速为 7200 RPM，即每分钟旋转 7200 圈。求一圈的时间和平均 Rotational Latency。

<details>
<summary>展开计算</summary>

一圈需要：

$$
T_{\text{rev}}=\frac{60}{7200}\ \text{s}=8.333\ \text{ms}
$$

目标 Sector 的初始角位置均匀分布时，平均等待半圈：

$$
E[T_{\text{rotation}}]=\frac{T_{\text{rev}}}{2}=4.167\ \text{ms}
$$

一般地，转速为 $R$ RPM：

$$
E[T_{\text{rotation}}]=\frac{30}{R}\ \text{s}
$$

例如，disk-to-buffer 速率写成 $1030\ \text{Mbit/s}$，换成字节单位为：

$$
1030/8=128.75\ \text{MB/s}
$$

这里的速率是一个历史设备参数。计算 Transfer Time 时，要先统一 bit、byte 和时间单位。

</details>

### Storage Attachment

#### Host-Attached Storage

Host-Attached Storage（**主机直连存储**）通过本机 I/O 总线连接。Host Controller（**主机控制器**）发送请求，设备内部的 Device Controller（**设备控制器**）控制实际读写，并返回结果。

典型接口包括 ATA/IDE、SATA、USB、SCSI（**小型计算机系统接口**）和 Fibre Channel（**光纤通道**，FC）。接口的传输带宽与盘片的数据访问速度共同限制 I/O 性能。

**SCSI** 中，Initiator（**发起端**）发出请求，Target（**目标端**）执行请求。一个 Target 可以包含多个 Logical Unit（**逻辑单元**），用 Logical Unit Number（**逻辑单元号**，LUN）区分。经典配置示例为 16 个总线地址，每个 Target 支持 8 个 Logical Unit。

**Fibre Channel** 是高速串行连接技术，可组成 Switched Fabric（**交换式网络**），也可使用 Arbitrated Loop（**仲裁环**）。经典示例包括 2、4、8、16 Gbit/s 链路、24-bit 地址，以及最多 126 个端口的 FC-AL。

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191935.png" alt="Fibre Channel、SCSI、ATA/IDE 与 SATA 接口" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">Fibre Channel、SCSI、ATA/IDE 与 SATA 接口</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191913.png" alt="SCSI 接口规格与设备链" loading="lazy" decoding="async" style="width: 700px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">SCSI 接口规格与设备链</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191530.png" alt="Fibre Channel 仲裁环与带集线器的公共环" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">Fibre Channel 仲裁环与带集线器的公共环</figcaption>
</figure>

#### Network-Attached Storage and Storage Area Networks

Network-Attached Storage（**网络附加存储**，NAS）通过网络提供文件访问，常用 NFS、CIFS/SMB 等协议。客户端请求远端的打开、读取、写入等操作，服务端完成 File System 管理。

例如，家庭或办公室中的多台计算机可以共享 NAS 上的文件。NFS 通过 Remote Procedure Call（**远程过程调用**，RPC）提交文件操作。

Storage Area Network（**存储区域网络**，SAN）把多台主机与多个存储阵列连接起来，向主机提供块级访问。主机再在这些块设备上建立自己的 File System。

| 方式 | 主机主要看到什么 | 常见连接方式 |
| --- | --- | --- |
| Host-Attached Storage | 本地块设备 | SATA、SCSI 等 |
| NAS | 远程文件与目录 | NFS、CIFS/SMB |
| SAN | 网络上的块设备或 LUN | Fibre Channel、iSCSI |

iSCSI 在 IP 网络中封装 SCSI 请求，提供块级存储访问。

NAS 的文件流量会占用普通网络带宽。SAN 可以用专门的存储网络承载 I/O，并允许多台主机灵活连接多个存储阵列。

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191731.png" alt="NAS 客户端通过 LAN/WAN 访问文件" loading="lazy" decoding="async" style="width: 490px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">NAS 客户端通过 LAN/WAN 访问文件</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191901.png" alt="多台服务器连接 SAN 交换机与存储阵列" loading="lazy" decoding="async" style="width: 440px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">多台服务器连接 SAN 交换机与存储阵列</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191647.png" alt="上层 LAN 传送分组，下层 SAN 提供块访问" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">上层 LAN 传送分组，下层 SAN 提供块访问</figcaption>
</figure>

### Disk Scheduling

#### Goals and Cost Model

Disk Scheduling（**磁盘调度**）决定等待队列中的请求按什么顺序执行。

主要目标是缩短访问时间、提高 Disk Bandwidth（**磁盘带宽**），同时避免部分请求长期得不到服务。

$$
\text{Disk Bandwidth}=\frac{\text{传输的总字节数}}{\text{从首个请求开始到最后一次传输完成的总时间}}
$$

HDD 中可以用移动距离近似比较 Seek Time。若磁头位置依次为 $h_0,h_1,\ldots,h_n$：

$$
D=\sum_{i=1}^{n}|h_i-h_{i-1}|
$$

这个模型用于比较 Head 的移动量；实际时间还受到旋转位置、加速减速和请求到达时刻影响。

#### Scheduling Algorithms

**First-Come, First-Served**（**先来先服务**，FCFS）：按到达顺序处理。实现简单，等待次序明确，但相邻请求可能相距很远。

**Shortest-Seek-Time-First**（**最短寻道时间优先**，SSTF）：每次处理距离当前 Head 最近的请求。它采用局部贪心，移动量通常较少；持续到来的近处请求可能使远处请求发生 Starvation（**饥饿**）。

**SCAN**（**扫描算法**）：Head 沿一个方向服务请求，到达磁盘边界后反向，往返扫描，也称 Elevator Algorithm（**电梯算法**）。

**LOOK**（**前瞻扫描算法**）：当前方向已没有请求时立即反向，省去走到物理边界的空行程。

**C-SCAN**（**循环扫描算法**）：只沿一个方向服务。到达边界后回到另一端，回程不处理请求，再沿原方向继续服务，使不同位置的等待时间更均匀。

**C-LOOK**（**循环前瞻算法**）：只走到当前方向最远的请求，然后回绕到另一侧最远的请求。回绕仍有移动成本。

##### Example: Scheduling the Same Request Queue

Cylinder 编号为 `0–199`，当前 Head 位于 `53`，当前等待队列按到达顺序排列如下：

```text
98, 183, 37, 122, 14, 124, 65, 67
```

分别计算六种算法的总移动距离。SCAN、LOOK 初始向小编号移动；C-SCAN、C-LOOK 初始向大编号移动。**统计到最后一个请求完成，并计入回绕距离。**

<details>
<summary>FCFS：按原队列处理</summary>

$$
53\to98\to183\to37\to122\to14\to124\to65\to67
$$

$$
\begin{aligned}
D&=45+85+146+85+108+110+59+2\\
 &=\boxed{640}
\end{aligned}
$$

多次在两端之间往返，使移动距离很大。

</details>

<details>
<summary>SSTF：每次重新选择最近请求</summary>

$$
53\to65\to67\to37\to14\to98\to122\to124\to183
$$

$$
\begin{aligned}
D&=12+2+30+23+84+24+2+59\\
 &=\boxed{236}
\end{aligned}
$$

例如到达 `67` 后，剩余请求中 `37` 距离为 30，`98` 距离为 31，因此先去 `37`。

</details>

<details>
<summary>SCAN：先到边界，再反向</summary>

$$
53\to37\to14\to0\to65\to67\to98\to122\to124\to183
$$

$$
D=(53-0)+(183-0)=\boxed{236}
$$

虽然 `0` 没有请求，仍要到达该边界再反向；处理完 `183` 后结束本次统计。

</details>

<details>
<summary>LOOK：在最远请求处反向</summary>

$$
53\to37\to14\to65\to67\to98\to122\to124\to183
$$

$$
D=(53-14)+(183-14)=39+169=\boxed{208}
$$

比 SCAN 少了 `14→0→14` 的 28 个 Cylinder。

</details>

<details>
<summary>C-SCAN：单向服务，经过两个边界</summary>

$$
53\to65\to67\to98\to122\to124\to183\to199\to0\to14\to37
$$

$$
\begin{aligned}
D&=(199-53)+(199-0)+(37-0)\\
 &=146+199+37=\boxed{382}
\end{aligned}
$$

`199→0` 期间不服务请求，但 Head 仍需实际移动。

</details>

<details>
<summary>C-LOOK：在两端请求之间回绕</summary>

$$
53\to65\to67\to98\to122\to124\to183\to14\to37
$$

$$
\begin{aligned}
D&=(183-53)+(183-14)+(37-14)\\
 &=130+169+23=\boxed{322}
\end{aligned}
$$

`183→14` 是回绕阶段；到达 `14` 后，沿大编号方向服务剩余请求。

</details>

<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: flex-start; gap: 1rem;">
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191527.png" alt="FCFS 调度路径" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">FCFS 调度路径</figcaption>
</figure>
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191929.png" alt="SSTF 调度路径" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">SSTF 调度路径</figcaption>
</figure>
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191907.png" alt="SCAN 与 LOOK 调度路径（红线为 LOOK）" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">SCAN 与 LOOK 调度路径（红线为 LOOK）</figcaption>
</figure>
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191344.png" alt="C-SCAN 调度路径" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">C-SCAN 调度路径</figcaption>
</figure>
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191337.png" alt="C-LOOK 调度路径" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">C-LOOK 调度路径</figcaption>
</figure>
</div>

#### Choosing an Algorithm

SSTF、LOOK 适合用作传统 HDD 调度的基本选择；请求较密集时，SCAN、C-SCAN 能让扫描方向更稳定，兼顾吞吐量和等待时间。

最终效果取决于请求数量、随机或顺序访问比例，以及文件的物理布局。连续分配的数据更容易合并 I/O，零散分布的数据会增加定位成本。

**File System 的分配策略决定“请求落在哪里”，Disk Scheduling 决定“先处理哪个请求”。** 调度策略可以独立成模块，方便针对设备和负载替换。

## Disk and Swap-Space Management

### Disk Management

#### Physical Formatting

Physical Formatting（**物理格式化**），也称 Low-Level Formatting（**低级格式化**），建立设备能够读写的 Sector 结构，通常在出厂时完成。

一个 Sector 一般包含：

- Header（**头部**）：同步信息、位置或标识信息等。
- Data Area（**数据区**）：实际存储用户数据。
- Trailer（**尾部**）：包含 Error-Correcting Code（**纠错码**，ECC）等信息。

写入时计算并保存 ECC；读取时重新计算并校验。错误数量在纠错能力范围内时，控制器可以恢复数据，否则报告无法纠正的错误。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191435.png" alt="磁道与扇区间隙，以及扇区的 Header、Data、Trailer 和 ECC" loading="lazy" decoding="async" style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

#### Partitioning and Logical Formatting

Partitioning（**分区**）把设备的一段段 Logical Block 划成独立区域。不同 Partition（**分区区域**）可以分别用来存放系统、用户文件或交换数据。

Logical Formatting（**逻辑格式化**）在选定区域中建立 File System，包括空闲空间记录、根目录、文件控制结构等初始 Metadata（**元数据**）。

使用顺序可以理解为：

1. Physical Formatting：提供可读写的 Sector。
2. Partitioning：确定各用途占用的地址范围。
3. Logical Formatting：让某个区域具备文件和目录结构。
4. Mount（**挂载**）：把已经存在的 File System 接入系统的目录空间。

**Partition 决定空间边界，Logical Formatting 决定如何组织文件，Mount 决定从哪里访问。**

#### Boot Block

Boot Block（**引导块**）保存启动过程所需的代码。计算机刚上电时，先执行 Firmware（**固件**）中的初始程序，再逐步装入更完整的 Boot Loader（**引导加载程序**），最后装入并执行内核。

##### Example: Booting Windows 2000 from a Disk

采用传统 BIOS/MBR 启动方式。磁盘有四个 Partition，第三个是 Boot Partition（**引导分区**）。

Master Boot Record（**主引导记录**，MBR）位于磁盘起始位置，包含启动代码和 Partition Table（**分区表**）。

经典 MBR 使用 512-byte 布局，其中 Partition Table 占 64 bytes，可存放 4 个 16-byte 分区项，其余空间用于启动与标识信息。

<details>
<summary>从上电到装入内核</summary>

1. BIOS 完成必要初始化，并读取 MBR。
2. 执行 MBR 中的代码，根据 Partition Table 找到 Boot Partition。
3. 读取该 Partition 的 Boot Sector（**引导扇区**），继续执行后续 Boot Loader。
4. Boot Loader 找到 Kernel Image（**内核映像**），将其装入内存并开始执行。
5. 内核继续初始化设备、内存管理和系统服务。

初始代码只需能找到下一阶段，因此启动代码可以分阶段扩展。

</details>

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191324.png" alt="Windows 2000 磁盘的 MBR、分区表与第三分区的启动分区标记" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

#### Bad Blocks

Bad Block（**坏块**）可能在制造时就存在，也可能随使用逐渐出现。控制器或 File System 需要避免把它继续当成正常存储位置。

**Sector Sparing**（**扇区备用替换**）：用备用 Sector 替代损坏位置，控制器修改映射；原 LBA 保持不变。

**Sector Slipping**（**扇区滑移**）：把后续 Sector 依次向后移动，跳过损坏位置，使逻辑上的相邻数据尽量保持物理连续。

如果 ECC 还能恢复数据，可以先恢复，再搬到正常位置；数据已无法读取时，需要借助冗余副本或备份恢复。

##### Example: Replacing Block 87 and Slipping Block 17

<details>
<summary>两种坏块处理方式</summary>

**替换 Logical Block 87**：读取 `87` 时检测到错误，控制器为其安排备用 Sector。以后访问 LBA `87`，都会自动转向备用位置。File System 仍使用原来的编号。

**滑移 Logical Block 17**：假设 `17` 损坏，`202` 后面有一个空闲备用位置。搬移顺序为：

1. 将 `202` 的内容复制到备用位置。
2. 将 `201` 复制到 `202`，继续从后往前搬。
3. 将 `18` 复制到 `19`，腾出 `18`。
4. 将 Logical Block `17` 映射到腾出的物理位置 `18`，写入恢复出的内容。

从后往前搬可以避免覆盖尚未复制的数据。Sparing 的修改范围小；Slipping 搬移较多，但有利于保持顺序布局。

</details>

### Swap-Space Management

#### Swap Space and Virtual Memory

Swap Space（**交换空间**）为暂时离开物理内存的 Page 提供后备存储。

Page Replacement（**页置换**）决定换出哪一页；Swap-Space Management（**交换空间管理**）决定换出内容存在哪里，以及这些位置如何分配和回收。

不同 Page 的处理方式不同：

- 干净的 File-Backed Page（**文件后备页**）已有原文件副本，可以直接丢弃，需要时重新读取。
- 修改过的共享文件 Page 需要写回对应文件。
- Anonymous Page（**匿名页**），例如堆、栈上的数据，缺少可直接重读的原文件，换出时通常需要 Swap Space。

传统 Swapping（**交换**）会搬走整个进程；与分页结合后，可以只换出部分 Page。

#### Location and Allocation

Swap Space 可以放在专用 Swap Partition（**交换分区**），也可以放在普通 File System 中的 Swap File（**交换文件**）。Linux 支持这两种方式，并可同时配置多个 Swap Area（**交换区域**）。

Swap Partition 由专门的空间管理器直接分配；Swap File 创建和调整更方便。两者都需要让内核能够快速定位已经分配的交换位置。

分配时机也有不同选择：

- **4.3BSD**：进程启动时就分配交换空间，用于保存程序及数据段。
- **Solaris 2**：在 Page 真正被迫离开物理内存时才分配对应空间，避免提前占用尚未用到的交换位置。

**Swap Space 的设计重点是换入换出效率。** 其中的数据生命周期通常短于普通文件，空间管理可以更偏向速度。

#### Linux Swap Map

一个 Swap Area 划分为多个 Page Slot（**页槽**），每个 Slot 存放一个 Page。相应的 Swap Map（**交换映射表**）记录各 Slot 的使用情况。

用整数计数理解这一结构：

- `0`：Slot 空闲。
- 正数：Slot 已占用，数值表示指向该交换页的映射数量。

##### Example: Reading a Swap Map

给定五个 Slot 的 Swap Map：

```text
1, 0, 3, 0, 1
```

<details>
<summary>每个数值表示什么？什么时候可以释放 Slot？</summary>

第 1、5 个 Slot 各有一个映射；第 2、4 个 Slot 空闲；第 3 个 Slot 保存的 Page 被三个映射共同引用，例如由三个进程共享。

第 3 个 Slot 的计数从 `3→2→1` 时仍需保留；所有映射都释放后，计数归零，Slot 才能重新分配。

**计数表示共享关系，同一个交换页只占用一个 Slot。**

</details>

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191945.png" alt="Linux 交换区的页槽与 Swap Map 计数 1、0、3、0、1" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

## Redundancy and Crash Recovery

### RAID Structure

#### Capacity, Parallelism, and Redundancy

Redundant Array of Independent Disks（**独立磁盘冗余阵列**，RAID）把多个设备组织成一个存储单元。早期名称中的 `I` 指 Inexpensive。

多盘协作主要解决三个问题：扩充容量、提高并行 I/O 能力，以及通过 Redundancy（**冗余**）恢复丢失的数据。

例如，50 块 2 TB 的盘可以提供 $50\times2=100$ TB 原始容量。启用冗余后，部分容量用于副本或校验，可用容量相应减少。

RAID 可以由操作系统软件实现，也可以由专用控制器或存储阵列实现。

#### Striping and Mirroring

Striping（**条带化**）把连续数据分散到多个盘，使这些盘并行工作。

- Bit-Level Striping（**位级条带化**）：把同一数据单元的不同 bit 放到不同盘。一次访问会动用多个盘。
- Block-Level Striping（**块级条带化**）：把完整数据块轮流放到不同盘。独立小请求可以落到不同盘并行执行。

采用从 `0` 开始的盘编号，$n$ 盘轮转分配时，第 $i$ 个 Block 放到 $i\bmod n$ 号盘。

Mirroring（**镜像**）保存内容相同的副本，也称 Shadowing（**影子复制**）。读请求可以选择副本，写请求需要更新各副本。

**Striping 提供并行性，Mirroring 提供冗余。** 两种机制可以独立使用，也可以组合。

##### Example: Four Disks at 200 MB/s

四块盘的连续读取速率均为 200 MB/s。将一个大文件分散到四块盘后，理想总带宽是多少？

<details>
<summary>并行传输的收益</summary>

四块盘同时读取不同部分：

$$
B_{\text{total}}=4\times200=\boxed{800\ \text{MB/s}}
$$

控制器再按逻辑顺序重组数据。这要求总线、控制器能够承受相应流量，且负载能充分利用四块盘。

大请求可以通过 Striping 缩短传输时间；多个独立小请求则需要分布到不同盘，才能提高并发处理能力。

</details>

#### Parity

Parity（**奇偶校验**）通过额外的校验信息检测错误。Even Parity（**偶校验**）要求数据与校验位中 `1` 的总数为偶数。

设数据 bit 为 $d_1,\ldots,d_k$，校验位为 $p$：

$$
p=d_1\oplus d_2\oplus\cdots\oplus d_k
$$

其中 $\oplus$ 是 XOR（**异或**）。正常情况下，全部 bit 的 XOR 为 `0`。

##### Example: Even Parity Bits

为 `10101011` 和 `00001111` 添加 Even Parity，并判断传输后的错误。

<details>
<summary>计算校验位并检查位翻转</summary>

- `10101011` 有 5 个 `1`，取 $p=1$，得到 `1 | 10101011`，共有 6 个 `1`。
- `00001111` 有 4 个 `1`，取 $p=0$，得到 `0 | 00001111`，仍有 4 个 `1`。

再看合法编码 `1 | 10010001`，共有 4 个 `1`：

1. 数据从 `10010001` 变成 `10000001`，总数变为 3，检测到错误。
2. 数据最后一位翻转，变成 `10010000`，总数也变为 3。
3. 校验位从 `1` 翻成 `0`，得到 `0 | 10010001`，同样能检测到错误。

单个 Parity 可以检测奇数个位翻转；偶数个位同时翻转可能保持相同 Parity。仅知道校验失败，还无法确定哪一位发生了错误。

</details>

##### Example: Reconstructing a Failed Disk

三个数据块 $A,B,C$ 保存对应的 Parity Block：

$$
P=A\oplus B\oplus C
$$

<details>
<summary>已知 B 所在的盘失效，怎样恢复？</summary>

利用 $X\oplus X=0$：

$$
\begin{aligned}
P\oplus A\oplus C
&=(A\oplus B\oplus C)\oplus A\oplus C\\
&=B
\end{aligned}
$$

因此：

$$
\boxed{B=P\oplus A\oplus C}
$$

这里已经知道缺失块的位置，剩下的未知量只有 $B$。若同时缺失两个数据块，一个校验关系不足以唯一恢复二者。

</details>

#### RAID 0 and RAID 1

**RAID 0** 只做 Striping，不保留冗余。$n$ 块盘、每盘有效容量 $S$ 时：

$$
C_0=nS
$$

它能充分利用容量与并行带宽，但任意一盘失效都会破坏整个阵列的数据完整性。

**RAID 1** 使用 Mirroring。两块相同容量的盘保存同一份数据，可用容量为 $S$，空间效率为 $1/2$。读请求可以在副本间分摊，写入需要维护两个副本。

若一个数据单元有 $r$ 个完整副本，只要其中一个仍可用，该单元就仍可读取；常见的双盘 Mirror 是 $r=2$ 的情况。

##### Example: Capacity and Failure Probability

<details>
<summary>不同容量的盘、RAID 0 的 MTTF，以及双盘 Mirror</summary>

在按最小盘容量分配的模型中，一块 1 TB 盘与一块 512 GB 盘组成双盘 RAID 0，每块只取 512 GB：

$$
C_0=2\times512=1024\ \text{GB}
$$

大盘的剩余空间没有进入这个阵列。

设每块盘独立失效，且故障率均为常数 $\lambda$。单盘在时间 $t$ 后仍正常的概率为 $e^{-\lambda t}$。RAID 0 要求所有盘都正常：

$$
R_0(t)=\left(e^{-\lambda t}\right)^n=e^{-n\lambda t}
$$

因此 Mean Time To Failure（**平均失效时间**，MTTF）为：

$$
\operatorname{MTTF}_{\text{array}}
=\frac{1}{n\lambda}
=\frac{\operatorname{MTTF}_{\text{disk}}}{n}
$$

例如，单盘 MTTF 为 100,000 小时，100 块盘组成无冗余阵列，阵列首次盘故障的平均时间为 1,000 小时。

对双盘 Mirror，在同一观察期内，若两个盘独立失效、各自概率为 $p$，两盘都失效的概率为：

$$
P_{\text{both}}=p^2
$$

独立性很关键：共享电源、同一环境事故等可能同时影响多个副本。

</details>

#### RAID 2 and Hamming Code

RAID 2 把数据位分散到多个盘，并用额外的 ECC 盘保存 Hamming Code（**汉明码**）校验信息。

Hamming(7,4) 用 7 个 bit 保存 4 个数据 bit 和 3 个校验 bit，能够定位并纠正单 bit 错误。

<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: flex-start; gap: 1rem;">
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191613.png" alt="Hamming(7,4) 数据位与校验位" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">Hamming(7,4) 数据位与校验位</figcaption>
</figure>
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191756.png" alt="RAID 2 的数据盘与 ECC 盘" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">RAID 2 的数据盘与 ECC 盘</figcaption>
</figure>
</div>

##### Example: Hamming(7,4)

三个校验集合分别覆盖：

$$
\begin{aligned}
p_1&=d_1\oplus d_2\oplus d_4\\
p_2&=d_1\oplus d_3\oplus d_4\\
p_3&=d_2\oplus d_3\oplus d_4
\end{aligned}
$$

<details>
<summary>三个校验结果怎样定位一个错误？</summary>

对每个集合连同对应的已存校验位 $p_i$ 一起做 XOR，得到 Syndrome（**校验综合征**）$s_1s_2s_3$。这里按三个圆 $p_1,p_2,p_3$ 的顺序排列。

- `000`：校验通过。
- `110`：$d_1$ 同时属于第 1、2 个集合，定位到 $d_1$。
- `101`：定位到 $d_2$。
- `011`：定位到 $d_3$。
- `111`：定位到三个集合的交集 $d_4$。
- `100`、`010`、`001`：分别定位到 $p_1$、$p_2$、$p_3$。

每个 bit 都有唯一的“属于哪些校验集合”的模式，因此可以区分单 bit 错误的位置，然后将该 bit 翻回去。

</details>

##### Example: How Many Check Bits Are Needed?

设有 $k$ 个数据 bit、$m$ 个校验 bit，总长度 $n=k+m$。要纠正任意单 bit 错误，需要多少校验位？

<details>
<summary>从可区分状态数推导 Hamming Code 的长度</summary>

$m$ 个校验结果最多表达 $2^m$ 种状态。需要区分：

- 所有 bit 都正确：1 种。
- $n$ 个位置中恰好一个错误：$n$ 种。

所以：

$$
2^m\ge n+1=k+m+1
$$

使用全部非零 Syndrome 时，得到完整长度的 Hamming Code：

$$
n=2^m-1,\qquad k=2^m-m-1
$$

| Check Bits $m$ | Total Bits $n$ | Data Bits $k$ | Code Rate $k/n$ |
| --- | --- | --- | --- |
| 2 | 3 | 1 | $1/3$ |
| 3 | 7 | 4 | $4/7$ |
| 4 | 15 | 11 | $11/15$ |
| 5 | 31 | 26 | $26/31$ |

例如，4 个数据 bit 配 2 个校验 bit 时，$2^2<4+2+1$，状态不够；配 3 个时，$2^3=4+3+1$，刚好够用。

Hamming(7,4) 的有效数据占总容量 $4/7$，冗余占 $3/7$；26 个数据 bit 则可以用 5 个校验 bit，得到 Hamming(31,26)。

</details>

RAID 2 的编码和同步成本较高。磁盘自身已有 ECC，盘失效的位置通常也能被检测出来，因此阵列中更常采用 Parity 方案。

#### RAID 3, RAID 4, RAID 5, and RAID 6

**RAID 3**：细粒度的 Bit/Byte-Level Striping，加一块专用 Parity 盘。同一条数据分散到多个盘，大块顺序传输适合并行完成；小块随机访问也常需动用整组盘，独立请求的并发受限。

一个例子是三块数据盘依次保存 `B1/B4/B7`、`B2/B5/B8`、`B3/B6/B9`，第四块盘保存对应的 Parity。

**RAID 4**：改用 Block-Level Striping，保留专用 Parity 盘。读取一个完整 Block 可以只访问一块数据盘，但小写请求都要更新同一块 Parity 盘，容易形成写入瓶颈。

例如，三块数据盘分别保存 `A/D/G`、`B/E/H`、`C/F/I`，第四块盘保存 $P_1,P_2,P_3$，其中 $P_1=A\oplus B\oplus C$。

**RAID 5**：仍采用 Block-Level Striping，但把 Parity Block 分散到各盘，避免所有校验更新集中到一块盘。每个 Stripe（**条带**）中有一份 Parity，可以恢复一块盘的缺失内容。

**RAID 6**：每个 Stripe 保留两组独立的冗余信息 $P,Q$，可容忍任意两块盘失效。第二组校验需要提供新的独立关系；简单复制同一份 XOR 结果无法求解两个缺失块。

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191743.png" alt="RAID 0–6 的条带、镜像和校验布局" loading="lazy" decoding="async" style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">RAID 0–6 的条带、镜像和校验布局</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191817.png" alt="RAID 3 的字节条带与专用校验盘" loading="lazy" decoding="async" style="width: 480px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">RAID 3 的字节条带与专用校验盘</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191834.png" alt="RAID 4 的块条带与专用校验盘" loading="lazy" decoding="async" style="width: 480px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">RAID 4 的块条带与专用校验盘</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191854.png" alt="RAID 6 的块条带与分布式双校验" loading="lazy" decoding="async" style="width: 480px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">RAID 6 的块条带与分布式双校验</figcaption>
</figure>

##### Example: The Small-Write Penalty

对 RAID 4/5 中一个数据块进行小更新，原值为 $D_{\text{old}}$，新值为 $D_{\text{new}}$。怎样更新 Parity？

<details>
<summary>为什么通常需要 4 次磁盘访问？</summary>

原 Parity 中已经包含 $D_{\text{old}}$。先 XOR 掉旧贡献，再加入新贡献：

$$
P_{\text{new}}=P_{\text{old}}\oplus D_{\text{old}}\oplus D_{\text{new}}
$$

采用 Read-Modify-Write（**读—改—写**）需要：

1. 读取 $D_{\text{old}}$。
2. 读取 $P_{\text{old}}$。
3. 写入 $D_{\text{new}}$。
4. 写入 $P_{\text{new}}$。

共 **4 次磁盘访问**。这些访问存在并行机会，因此 4 次 I/O 不能直接换算成 4 倍响应时间。

若一次写入完整 Stripe，新数据已经足够计算新 Parity，可以省去读取旧数据和旧 Parity 的步骤。

</details>

#### Capacity and Fault Tolerance

设有 $n$ 块盘，每盘参与阵列的容量为 $S$，异构容量时按最小盘计算。

| RAID | Usable Capacity | Redundancy | Guaranteed Disk Failures |
| --- | --- | --- | --- |
| RAID 0 | $nS$ | 无 | 0 |
| 双盘 RAID 1 | $S$ | 一个完整副本 | 1 |
| RAID 2 | Hamming(7,4) 示例：7 盘提供 $4S$ | 多块 ECC 盘 | 按编码能力恢复 |
| RAID 3/4/5 | $(n-1)S$ | 一盘容量的 Parity | 1 |
| RAID 6 | $(n-2)S$ | 两盘容量的独立校验 | 2 |
| RAID 1+0 | $nS/2$ | 成对 Mirroring | 1；更多取决于位置 |

RAID 3/4/5 通常至少使用 3 块盘；RAID 6 至少使用 4 块盘。RAID 3/4/5 的空间效率为 $(n-1)/n$，RAID 6 为 $(n-2)/n$。

#### Nested RAID

RAID 0+1 先将磁盘做 Striping，再对两组数据做 Mirroring。

RAID 1+0 先建立多个 Mirror Pair（**镜像对**），再在这些 Pair 之间做 Striping，也称 RAID 10。

**两者容量都可以是原始容量的一半，但故障影响的范围不同。** RAID 0+1 中，一盘故障使其所属 Striping 子组失去完整性；RAID 1+0 中，只会让相应 Mirror Pair 减少一个副本。

##### Example: Disk 0 and Disk 3 Fail

四块盘编号为 `0、1、2、3`，先后发生 `disk 0`、`disk 3` 故障。

<details>
<summary>分别分析 RAID 0+1 和 RAID 1+0</summary>

**RAID 0+1**：`{0,1}` 是一个 Striping 子组，`{2,3}` 是另一个，两组互为 Mirror。

- `disk 0` 失效后，第一组不再完整，只能依赖 `{2,3}`。
- `disk 3` 再失效，第二组也不完整，阵列无法继续提供完整数据。

**RAID 1+0**：`{0,1}` 是一组 Mirror，`{2,3}` 是另一组，两组之间 Striping。

- `disk 0` 失效，`disk 1` 仍保留第一组数据。
- `disk 3` 失效，`disk 2` 仍保留第二组数据。
- 每组都还有副本，因此阵列仍可工作。

判断 RAID 10 能否恢复，只需检查：**是否有某一组 Mirror 的所有成员都失效。**

</details>

##### Example: Eight Disks in Four Mirror Pairs

<details>
<summary>为什么最多可容忍 4 块盘失效，而 5 块一定不行？</summary>

四组 Mirror Pair 每组各坏一块时，仍有四个存活副本，数据完整。

若总共坏了五块，按 Pigeonhole Principle（**抽屉原理**），四组中至少有一组坏了两块，该组数据丢失。

所以“最多容忍 4 块”需要故障位置合适。保证能够容忍的任意故障数量仍是 1；若两块故障恰好落在同一 Pair，也会失败。

</details>

##### Example: RAID 0+3

六块盘先两两组成三个 RAID 0 子组：`{0,1}`、`{2,3}`、`{4,5}`；上层再把这三个子组组织成 RAID 3，最后一组保存 Parity。

<details>
<summary>层次结构与容量</summary>

若每盘容量为 $S$，每个 RAID 0 子组容量为 $2S$。上层三个子组中，两个保存数据，一个保存 Parity：

$$
C=2\times2S=\boxed{4S}
$$

按子组作为逻辑设备的模型，一整个子组不可用时，可以由另外两个子组恢复；两个不同子组同时不可用时，单份 Parity 已不足以恢复。

</details>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191751.png" alt="八盘 RAID 0+1 与 RAID 1+0 的镜像层和条带层" loading="lazy" decoding="async" style="width: 620px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">八盘 RAID 0+1 与 RAID 1+0 的镜像层和条带层</figcaption>
</figure>

<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: flex-start; gap: 1rem;">
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191537.png" alt="四盘 RAID 0+1" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">四盘 RAID 0+1</figcaption>
</figure>
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191542.png" alt="四盘 RAID 1+0" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">四盘 RAID 1+0</figcaption>
</figure>
</div>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191924.png" alt="六盘 RAID 0+3" loading="lazy" decoding="async" style="width: 580px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">六盘 RAID 0+3</figcaption>
</figure>

RAID 主要应对成员盘故障。误删、错误写入等操作也会更新副本，仍需要独立备份和后面的日志恢复机制。

### Stable Storage and Recovery

#### Stable-Storage Writes

Stable Storage（**稳定存储**）是一种可靠性抽象：即使发生故障，已经可靠保存的信息仍能恢复。

实现时，在故障模式相互独立的 Nonvolatile Storage（**非易失性存储**）上保留多份信息，并控制更新次序。校验信息用于识别不完整写入，版本信息用于区分新旧副本。

以两个副本 $B_1,B_2$ 为例：

1. 写入并校验 $B_1$。
2. 确认 $B_1$ 完整后，再写入并校验 $B_2$。
3. 两份完成后，报告此次写入完成。

若写 $B_1$ 时中断，可用仍完整的旧 $B_2$；若 $B_1$ 已完成、$B_2$ 尚未完成，可根据版本和校验信息，用 $B_1$ 补齐另一份。**更新过程中始终保留一份可辨认的完整数据。**

#### Write-Ahead Logging

Write-Ahead Logging（**预写式日志**，WAL）在修改持久化数据前，先持久化足以恢复该修改的 Log（**日志**）。

它有两个关键顺序：

1. **Data Page 刷盘前，描述该 Page 修改的 Log 必须先刷盘。**
2. **返回事务提交成功前，该事务的 Commit（提交）记录及此前必要 Log 必须持久化。**

内存中的 Page 可以先修改，稍后再批量写回。Log 通常顺序追加，而分散的数据更新可以在缓冲区合并，减少随机写入。

Undo（**撤销**）去除需要回滚的事务的影响；Redo（**重做**）补齐已经记录、但尚未反映到持久化数据中的修改。

这与缓冲区的两种策略有关：

- **Steal**（**允许未提交页刷盘**）：未提交事务的修改可能已经进入磁盘，因此需要 Undo。
- **No-Force**（**提交时不强制刷完数据页**）：Commit 成功时，部分数据页仍可能只在内存中，因此需要 Redo。

WAL 使这两种有利于性能的策略仍能正确恢复。

#### ARIES Recovery

##### ARIES Log Records

ARIES（**利用语义的恢复与隔离算法**）是基于 WAL 的事务恢复算法，核心流程为 **Analysis**（**分析**）、**Redo**、**Undo**。Redo 先重现故障前的历史，再由 Undo 回滚尚未提交的事务。

常见 Log Record 包含：

- `LSN`：Log Sequence Number（**日志序列号**），唯一标识一条 Log 的位置。
- `prevLSN`：同一事务的上一条 Log，把该事务的操作串成链。
- `XID`：Transaction ID（**事务标识符**）。
- `type`：Update（**更新**）、Commit、Abort（**中止**）、End（**结束**）或 CLR。
- `pageID`、`offset`、`length`：此次 Update 影响的 Page、位置和长度。
- Before-Image（**修改前映像**）：旧值，用于 Undo。
- After-Image（**修改后映像**）：新值，用于 Redo。

Commit 表示提交决定，Abort 表示开始回滚，End 表示该事务的提交或回滚收尾已经结束。

Compensation Log Record（**补偿日志记录**，CLR）记录已经执行的 Undo。**CLR 自身可以 Redo，但不会再次被 Undo。** 其中的 `undoNextLSN` 指向接下来仍需撤销的位置，使恢复过程中再次崩溃后仍能继续。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191652.png" alt="ARIES 日志记录字段、更新记录专用字段与补偿日志记录（CLR）" loading="lazy" decoding="async" style="width: 540px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

##### Recovery State and Checkpoints

恢复过程要维护两张表：

- Transaction Table（**事务表**，TT）：记录尚未结束事务的状态及 `lastLSN`。
- Dirty Page Table（**脏页表**，DPT）：记录可能有修改尚未落盘的 Page，以及对应 `recLSN`。

几个相似名字各有用途：

| Field | Meaning |
| --- | --- |
| `lastLSN(T)` | 事务 T 最后一条 Log 的位置 |
| `pageLSN(P)` | 已经应用到 Page P 的最后一条更新 Log 的位置 |
| `recLSN(P)` | P 可能尚未落盘的最早一次更新位置 |
| `flushedLSN` | 已经持久化的 Log 末尾位置 |

WAL 的刷盘约束可以写成：

$$
\boxed{\text{flushedLSN}\ge\text{pageLSN}(P)}
$$

满足这个条件后，才允许将相应版本的 $P$ 写到持久存储。

Checkpoint（**检查点**）保存恢复所需的状态，减少重启时的扫描工作。ARIES 的 Fuzzy Checkpoint（**模糊检查点**）允许事务继续运行，不要求一次性刷完所有 Dirty Page。

因此，Analysis 可以从最近的 Checkpoint 开始重建状态，而 Redo 起点由 DPT 中最小 `recLSN` 决定，可能早于 Checkpoint。

##### Three Recovery Phases

**Analysis**：从 Checkpoint 向前扫描，重建 TT 和 DPT，找出需要继续回滚的事务。

**Redo**：从最小 `recLSN` 开始按 LSN 递增扫描，重现需要补做的 Update 和 CLR。对于作用于 Page $P$、LSN 为 $L$ 的记录，只有同时满足下列条件，才执行 Redo：

$$
P\in DPT,\qquad L\ge recLSN(P),\qquad pageLSN(P)<L
$$

最后一个条件避免把已经反映到 Page 上的修改重复执行。

**Undo**：沿需要回滚的事务的 `prevLSN` 链回退，按待处理记录中最大的 LSN 逐个撤销；每次 Undo 写入 CLR。遇到 CLR 时，沿 `undoNextLSN` 继续。

##### Example: ARIES Recovery after a Crash

给定以下 Log。设 Checkpoint 时 TT、DPT 为空，后续没有额外给定的 Page 刷盘信息。

| LSN | Record |
| --- | --- |
| 00 | `begin_checkpoint` |
| 05 | `end_checkpoint` |
| 10 | `Update: T1 writes P5` |
| 20 | `Update: T2 writes P3` |
| 30 | `T1 Abort` |
| 40 | `CLR: Undo T1 LSN 10` |
| 45 | `T1 End` |
| 50 | `Update: T3 writes P1` |
| 60 | `Update: T2 writes P5` |
| — | `CRASH, RESTART` |

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207190847.png" alt="ARIES 恢复示例中的事务表、脏页表、ToUndo 与 prevLSN 链" loading="lazy" decoding="async" style="width: 640px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>Step 1：Analysis，重建 TT 与 DPT</summary>

按顺序扫描：

1. `10`：加入 T1，`lastLSN=10`；P5 首次变脏，`recLSN=10`。
2. `20`：加入 T2，`lastLSN=20`；P3 的 `recLSN=20`。
3. `30`：T1 状态改为 Aborting，`lastLSN=30`。
4. `40`：T1 的 `lastLSN=40`。CLR 也修改 P5，P5 仍保留最早的 `recLSN=10`。
5. `45`：T1 已结束，从 TT 删除。
6. `50`：加入 T3，`lastLSN=50`；P1 的 `recLSN=50`。
7. `60`：T2 的 `lastLSN` 更新为 60；P5 的 `recLSN` 仍为 10。

扫描结束时：

$$
TT=\{T2:(lastLSN=60),\ T3:(lastLSN=50)\}
$$

$$
DPT=\{P5:10,\ P3:20,\ P1:50\}
$$

T2、T3 尚未提交，需要回滚。T1 已经完成回滚并写入 End。

**`recLSN` 保留最早可能遗漏的修改，`lastLSN` 跟随事务的最新记录更新。** 两者不能都取最后一次写入位置。

</details>

<details>
<summary>Step 2：Redo，从 LSN 10 开始检查</summary>

$$
RedoLSN=\min(10,20,50)=10
$$

依次检查的页面修改记录为：

$$
\boxed{10\to20\to40\to50\to60}
$$

- `10`：T1 对 P5 的更新。
- `20`：T2 对 P3 的更新。
- `40`：T1 撤销 `10` 的 CLR。
- `50`：T3 对 P1 的更新。
- `60`：T2 对 P5 的更新。

读取相应 Page 后，根据 `pageLSN` 决定是否真正重做。例如，检查 `60` 时，若磁盘 P5 的 `pageLSN≥60`，就跳过；若小于 60，则按记录重做并更新 `pageLSN`。

T1 已经结束，但 `10` 和 `40` 仍属于需要检查的历史：**若原更新与撤销尚未完整落盘，Redo 要把这两步都恢复出来。**

Commit、Abort、End 不直接修改数据页，不作为数据更新重做。

</details>

<details>
<summary>Step 3：Undo，撤销 60 → 50 → 20</summary>

待回滚事务为 T2、T3。为它们写入 Abort，转入恢复回滚状态。下面从最后的原始 Update 展示待撤销记录：

$$
ToUndo=\{60,50\}
$$

**第一次：取 60。** 撤销 T2 对 P5 的修改，写入 CLR。T2 的前一条更新为 20，因此该 CLR 的 `undoNextLSN=20`。

$$
ToUndo=\{50,20\}
$$

**第二次：取 50。** 撤销 T3 对 P1 的修改，写入 CLR。T3 没有更早的更新，完成后写 End。

$$
ToUndo=\{20\}
$$

**第三次：取 20。** 撤销 T2 对 P3 的修改，写入 CLR。T2 的更新全部撤销，写 End。

最终需要撤销的原始 Update 顺序为：

$$
\boxed{60\to50\to20}
$$

恢复结束后，T1 的回滚状态保留，T2、T3 的更新也被清除。若中途再次崩溃，已经写入的 CLR 会帮助恢复程序跳过完成的 Undo。

</details>

#### Command Logging

Command Logging（**命令日志**）记录事务调用的过程、参数和执行顺序，恢复时从 Snapshot（**快照**）出发重新执行这些调用。

数据更新 Log 记录“改成了什么值”；Command Log 记录“执行了什么操作”。后者通常更紧凑，但恢复需要重新完成计算，并取得当时正确的输入。

要得到相同结果，重放必须保持必要的数据依赖；时间、随机数等会影响结果的输入也必须能够复现。

##### Example: Four Transactions on Two Nodes

Node 1 保存 `A、B、C、D`，Node 2 保存 `E、F、G、H`。过程 $f(x,y)$ 读取 $x$，执行 $y\leftarrow2x$。

| Timestamp | Transaction | Call | Updated Item | New Value |
| --- | --- | --- | --- | --- |
| 100001 | $t_1$ | $f(A,B)$ | B | $2v(A)$ |
| 100002 | $t_2$ | $f(C,G)$ | G | $2v(C)$ |
| 100003 | $t_3$ | $f(D,B)$ | B | $2v(D)$ |
| 100004 | $t_4$ | $f(G,D)$ | D | $2v(G)$ |

数据更新 Log 保存时间、事务、修改对象，以及各次执行时的旧值和新值。Command Log 保存事务编号、时间、过程指针 `p`，以及 `(A,B)`、`(C,G)`、`(D,B)`、`(G,D)` 这些参数。

<details>
<summary>完整推导数据变化与重放依赖</summary>

设初始值为 $A=a,B=b,C=c,D=d,G=g$。

1. $t_1$：$B\leftarrow2a$，Before-Image 为 $b$。
2. $t_2$：$G\leftarrow2c$，Before-Image 为 $g$。
3. $t_3$：$B\leftarrow2d$，这次 Before-Image 已经是 $2a$。
4. $t_4$：读到 $t_2$ 更新后的 $G=2c$，所以 $D\leftarrow2G=4c$。

最终：

$$
\boxed{B=2d,\qquad G=2c,\qquad D=4c}
$$

需要保留三条依赖：

- $t_1\to t_3$：二者都写 B，后写结果应覆盖前写结果。
- $t_2\to t_4$：$t_4$ 必须读到 $t_2$ 生成的 G。
- $t_3\to t_4$：$t_3$ 读取旧 D 后，$t_4$ 才能覆盖 D。

$t_1$ 与 $t_2$ 可以并行；$t_4$ 需要等待 $t_2,t_3$。如果先执行 $t_4$ 再执行 $t_3$，后者读到的 D 就变了，B 也会得到错误结果。

跨节点事务使这些依赖跨越了本机存储范围。Command Log 恢复时，节点之间需要协调重放顺序。

</details>

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191407.png" alt="两节点上四个事务的读写依赖与对应的 ARIES Log、Command Log" loading="lazy" decoding="async" style="width: 750px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

#### Runtime Cost and Recovery Cost

日志记录、缓冲区管理和并发控制都需要 CPU 时间。在一组内存数据库的开销分解中，Buffer Pool（**缓冲池**）占 31%，Locking（**加锁管理**）占 31%，Recovery（**恢复管理**）占 26%，实际业务计算占 12%。减少 Log 构造与写入开销，可能明显改善这类工作负载的吞吐量。

两种日志方式的取舍是：

- **ARIES-style Logging**：记录的数据更多，运行时开销较高；恢复时可直接应用记录的修改值，较容易重建局部数据状态。
- **Command Logging**：记录较少、构造较简单；恢复时要重执行事务，跨节点依赖还会增加协调成本。
- **Adaptive Logging**（**自适应日志**）：在两类记录方式之间选择，以平衡平时开销和故障后的恢复开销。

##### Example: Reading Logging Performance Graphs

<details>
<summary>吞吐量、恢复时间与整集群故障曲线分别看什么？</summary>

**运行时吞吐量曲线**：比较相同请求到达率下，每秒能完成多少事务。Command Log 的运行时成本较低，吞吐量更接近不记录 Log 的上界；请求压力继续增加后，吞吐量会趋于饱和。

**恢复时间柱状图**：横轴是分布式事务比例。Command Log 需要跟随依赖重放，分布式事务增多后，恢复时间可能明显增长；保存数据修改值的方式可以减少这种重算与等待。

**TPC-C 整集群故障曲线**：观察故障前的稳定吞吐量、故障后的不可用区间，以及吞吐量恢复的过程。比较方案时，既要看正常运行能力，也要看故障造成的服务损失。

</details>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191414.png" alt="CPU 时间在缓冲池、加锁、恢复与实际工作之间的占比" loading="lazy" decoding="async" style="width: 420px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">CPU 时间在缓冲池、加锁、恢复与实际工作之间的占比</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207192002.png" alt="运行时吞吐量（左）与恢复时间（右）" loading="lazy" decoding="async" style="width: 780px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">运行时吞吐量（左）与恢复时间（右）</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191349.png" alt="TPC-C 整个集群故障前后的吞吐量" loading="lazy" decoding="async" style="width: 720px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">TPC-C 整个集群故障前后的吞吐量</figcaption>
</figure>

## Tertiary Storage and Its Performance

### Tertiary Storage Devices

#### Low-Cost Storage

Tertiary Storage（**三级存储**）位于主存和在线磁盘之外，主要保存很少访问、但需要长期保留的数据，例如备份、历史交易记录和旧日志。

它通常采用 Removable Media（**可移动介质**）。**大量便宜介质共享少量昂贵驱动器，可以降低单位容量成本，代价是更长的装载和访问时间。**

#### Removable Magnetic Disks

Floppy Disk（**软盘**）使用薄而柔性的磁性盘片，外部套有保护壳。1.44 MB 软盘是一个典型的早期实例；类似的可移动磁盘技术也发展过 GB 级产品。

可移动磁盘的读写方式与 HDD 接近，但取放、暴露和机械接触会增加介质损坏风险。

#### Magneto-Optic and Optical Disks

Magneto-Optic Disk（**磁光盘**）结合激光与磁性材料：

- **写入**：激光局部加热，使该区域的磁化方向更容易被外加磁场改变。
- **读取**：利用 Kerr Effect（**克尔效应**），根据反射光偏振状态的变化识别磁化方向。

其 Head 与介质距离较大，表面又有保护层，可减少 Head 接触造成的损坏。

Optical Disk（**光盘**）通过材料的光学性质变化保存信息，以激光读取。更小的光斑和更紧密的 Track 可以提高记录密度。

##### Example: CD, DVD, HD DVD, and Blu-ray

四类光盘的激光波长与 Track Pitch（**轨距**）如下：

| Format | Laser Wavelength | Track Pitch |
| --- | --- | --- |
| CD | 780 nm | 1.6 μm |
| DVD | 650 nm | 740 nm |
| HD DVD | 405 nm | 400 nm |
| Blu-ray | 405 nm | 320 nm |

介质尺寸相近时，缩小记录点和 Track Pitch，便可以在同一面积内存放更多数据。HD DVD 和 Blu-ray 都使用 405 nm 激光，光学设计与记录间距也会影响容量。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191737.png" alt="CD、DVD、HD DVD 与 Blu-ray 的记录点、轨距、波长与光学结构" loading="lazy" decoding="async" style="width: 700px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

#### WORM and Read-Only Media

Write Once, Read Many（**一次写入、多次读取**，WORM）允许在尚未使用的区域写入，但已经写好的区域不能原地改写。

一种示意实现是在两层保护材料之间放置薄铝膜，用激光形成不可逆的记录痕迹，之后反复读取。它适合保存不需要修改的记录。

根据写入能力，可以区分：

- Read-Write（**可读写**）：同一位置可反复更新。
- WORM：各记录位置只写一次，后续可以继续使用空白区域。
- Read-Only（**只读**）：出厂时已记录内容，例如 CD-ROM、DVD-ROM。

#### Magnetic Tapes

Magnetic Tape（**磁带**）把磁性材料卷在带盘上，使用时让介质经过读写头。定位数据需要卷带或倒带，因此随机访问很慢；定位完成后，可以连续传输大量数据。

早期设备实例包括 4 mm、8 mm、19 mm 磁带，以及 LTO-2、SDLT，单盒容量曾常见于 20–200 GB 范围。理解 Tape 的关键是访问方式：**顺序流式读写适合大批量数据，频繁随机定位会浪费大量时间。**

Tape Library（**磁带库**）使用机械装置在存储槽和驱动器之间搬运 Tape：

- Stacker（**小型换带库**）：管理少量 Tape。
- Silo（**大型磁带库**）：可管理成千上千盒 Tape。

Archive（**归档**）把不活跃文件从在线磁盘迁到 Tape；Stage（**调回**）在需要使用时把内容取回磁盘。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191949.png" alt="磁带库的存储槽与机械换带装置" loading="lazy" decoding="async" style="width: 530px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

### Operating System Support for Tertiary Storage

#### Raw Devices and File Systems

操作系统既要管理物理设备，也要向应用提供统一的访问抽象。

Raw Device（**原始设备**）把设备作为数据块序列交给应用。应用自行决定数据组织方式，通常仍通过操作系统的 I/O 接口访问。

File System 则进一步提供文件名、目录、空间分配和权限管理，并把多个应用的读写请求排队、调度到设备上。

普通可移动磁盘可以像固定磁盘一样格式化、建立 File System，再 Mount 使用。

#### Tape Interfaces

传统 Tape 接口常把整个驱动器交给一个应用独占。应用负责定义记录、文件边界和数据格式，因而另一程序未必能直接解释其中内容。

Tape 的几个基本操作是：

- `locate`：移动到指定 Logical Block。
- `read position`：查询当前位置对应的 Logical Block 编号。
- `space`：相对当前位置跳过若干 Block 或文件标记。

写入后，结束标记确定新的有效数据终点，示意中记作 EOT。对这种顺序写模型，在中部重新写入会使后面的原内容失效，因此通常采用 **Append**（**尾部追加**）。

#### File Naming on Removable Media

文件名通常只在某个介质自己的目录结构中有意义。两个介质都可以保存 `report.txt`；Mount 到不同位置后，完整路径才区分开它们。

跨计算机使用时，还需要一致的文件格式、目录格式和字符编码，以及能够辨认介质的标识。标准化光盘格式易于交换；应用自行设计的 Tape 格式通常还需要对应的读写程序。

#### Hierarchical Storage Management

Hierarchical Storage Management（**分层存储管理**，HSM）把存储层次扩展到 Tape 或可移动磁盘组成的 Jukebox（**自动介质库**）。

常用、小而活跃的文件留在在线磁盘；体积大、长期不访问的文件迁到低成本介质。目录仍可保留文件入口，访问时再 Stage 回磁盘。

例如，一份多年前的交易记录可以长期保存在 Tape。用户打开文件时，系统根据 Metadata 找到介质，装载并定位，取回内容，之后的活跃访问由磁盘承担。

HSM 与 Virtual Memory 都利用 Locality（**局部性**）：让活跃内容留在更快的一层。前者通常以文件或数据集迁移，后者以 Page 换入换出。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191642.png" alt="自动换盘设备及其内部取放机构" loading="lazy" decoding="async" style="width: 500px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

### Tertiary Storage Performance

#### Sustained and Effective Bandwidth

Sustained Bandwidth（**持续带宽**）描述实际传输期间的数据速率：

$$
B_{\text{sustained}}=\frac{D}{T_{\text{transfer}}}
$$

Effective Bandwidth（**有效带宽**）把定位、装载和换介质的时间也算进去：

$$
B_{\text{effective}}
=\frac{D}{T_{\text{switch}}+T_{\text{locate}}+T_{\text{transfer}}}
$$

若持续传输速率为 $B$，把准备时间合并为 $T_0$：

$$
B_{\text{effective}}=\frac{D}{T_0+D/B}
$$

**数据量越大，准备时间越容易被分摊；小数据量下，即使持续传输很快，端到端带宽也可能很低。**

#### Access Latency

Access Latency（**访问延迟**）表示找到目标数据所需的时间。

传统 HDD 的定位通常是毫秒级，例如小于 35 ms；Tape 的定位可能需要数十到数百秒。随机访问的差距可达约三个数量级，而定位后的顺序传输速率可以接近。

因此，Tape Library 适合低频、大批量访问。若每次只读取一个很小的片段，再不断换带、定位，驱动器每小时能够完成的请求数量会很有限。

#### Reliability

Reliability（**可靠性**）需要同时看设备是否容易失效，以及设备失效时介质上的数据是否仍然完整。

固定 HDD 封闭运行，减少了反复取放造成的损伤；但 Head Crash 会直接损伤盘面。Tape 或 Optical Disk 的驱动器失效时，独立的介质可能仍然完好，可以换一台驱动器继续读取。

不同层次的恢复手段各有作用：ECC 纠正局部 bit 错误，备用 Sector 处理坏块，RAID 或复制应对成员设备故障，Log 和 Checkpoint 恢复一致的系统状态，独立备份保留历史版本。

#### Cost per Unit of Capacity

比较存储成本时，需要同时计算驱动器和介质。

设有 $N_d$ 个驱动器、$N_m$ 盒介质，单个成本分别为 $C_d,C_m$，每盒容量为 $S$：

$$
C_{\text{per capacity}}=\frac{N_dC_d+N_mC_m}{N_mS}
$$

若一个 Tape Drive 只配一盒 Tape，驱动器成本很难摊薄。随着 $N_m/N_d$ 增大，每盒数据分摊的驱动器成本下降，Tertiary Storage 的经济优势才更明显。

##### Example: Historical Storage Price Curves

DRAM、HDD 和 Tape 的单位容量价格都经历了长期下降。观察历史曲线时，需要同时看时间轴、价格单位和纵轴刻度。

<details>
<summary>怎样读三组价格图？</summary>

- **DRAM**：速度快，但单位容量成本较高，适合保存正在处理的数据。
- **HDD**：在容量、价格和随机访问能力之间折中，承担大量在线存储。
- **Tape**：大规模保存低频数据时，通过介质与驱动器分离降低成本。

图中跨越多个数量级的价格下降，应按纵轴标出的实际数值比较。不同图中的同一高度不代表相同价格。

价格下降会让更大容量的方案变得可行，但数据的访问频率与延迟要求仍决定它适合放在哪一层。

</details>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191439.png" alt="每 MB DRAM 的历史价格" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">每 MB DRAM 的历史价格</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191429.png" alt="磁盘每 MB 的历史价格" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">磁盘每 MB 的历史价格</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191953.png" alt="磁带驱动器每 MB 的历史价格" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">磁带驱动器每 MB 的历史价格</figcaption>
</figure>

## Distributed Storage and Processing with Hadoop

### MapReduce and Hadoop

#### MapReduce Programming Model

MapReduce（**映射—归约**）把大规模数据处理拆成许多可以并行执行的局部任务，再按相同的 Key 汇总结果。

用户主要实现两个函数，输入输出使用 Key–Value Pair（**键值对**）：

$$
map(k_1,v_1)\to list(k_2,v_2)
$$

$$
reduce(k_2,list(v_2))\to list(k_3,v_3)
$$

Map（**映射函数**）独立处理输入记录，生成零个或多个中间结果；Reduce（**归约函数**）处理同一个 Key 对应的一组 Value。

框架负责分割输入、分配任务、传输和分组中间数据、调度与故障重试。**把相同 Key 的数据送到一起，是从局部处理走向全局汇总的关键。**

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191700.png" alt="Map 分解地图区域，Reduce 汇总结果" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">Map 分解地图区域，Reduce 汇总结果</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191705.png" alt="输入块、Map 任务、分组、Reduce 任务与输出" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">输入块、Map 任务、分组、Reduce 任务与输出</figcaption>
</figure>

##### Example: Word Count

输入为三行文本：

```text
Deer Bear River
Car Car River
Deer Car Bear
```

求每个词出现的次数。

<details>
<summary>Splitting、Mapping、Shuffling、Reducing</summary>

**Splitting**（**输入切分**）：此例把三行交给三个 Map Task（**映射任务**）。

**Mapping**：每遇到一个词，输出 `(word, 1)`：

```text
Map 1: (Deer, 1), (Bear, 1), (River, 1)
Map 2: (Car, 1),  (Car, 1),  (River, 1)
Map 3: (Deer, 1), (Car, 1),  (Bear, 1)
```

**Shuffle**（**混洗**）：把相同 Key 对应的数据送到同一个 Reduce Task（**归约任务**），并完成分组：

```text
Bear  → [1, 1]
Car   → [1, 1, 1]
Deer  → [1, 1]
River → [1, 1]
```

**Reducing**：对每组 Value 求和：

```text
Bear  2
Car   3
Deer  2
River 2
```

一个 Reduce Task 可以处理多个 Key；每个 Key 都会作为独立的一组交给 Reduce。

</details>

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207192009.png" alt="Word Count 从三行输入到 Bear 2、Car 3、Deer 2、River 2 的全过程" loading="lazy" decoding="async" style="width: 760px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

#### Hadoop Components

Hadoop 将存储、资源管理和计算分工：

- Hadoop Distributed File System（**Hadoop 分布式文件系统**，HDFS）：保存文件内容及其副本。
- Yet Another Resource Negotiator（**资源协调框架**，YARN）：给应用分配集群中的计算资源。
- MapReduce：执行并行数据处理任务。

计算任务尽量靠近数据所在节点执行，可以减少网络传输。真正需要跨节点汇聚的数据，再通过 Shuffle 交换。

### HDFS

#### Design Goals

HDFS 借鉴 Google File System 的设计思路，在普通商用服务器组成的集群上保存大规模文件，并通过复制容忍节点故障。

它适合：

- TB、PB 级数据集和大文件。
- 一次写入、多次读取，以及尾部 Append。
- 大块顺序读取和流式处理。
- 以吞吐量为主的批量计算。

大量小文件会使 Metadata 管理成本突出；低延迟的小块随机读写、多写者同时修改同一文件，以及任意偏移的原地覆盖，也不适合直接交给 HDFS 的文件接口。需要随机记录访问时，可以在其上使用 HBase 等系统。

文件达到数百 MB，甚至更大时，管理和定位成本更容易由大量连续传输分摊。HDFS 仍允许小文件，只是文件数量过多时效率较低。

#### NameNode and DataNodes

NameNode（**名称节点**）管理目录、文件 Metadata，以及文件到 Block、Block 到存储节点的映射。

DataNode（**数据节点**）保存实际数据块，响应客户端读写，并向 NameNode 报告存活状态和所持有的 Block。

客户端先从 NameNode 查询位置，再与 DataNode 直接传输数据。**NameNode 负责 Metadata 路径，DataNode 承担文件内容传输。**

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191637.png" alt="HDFS 客户端、NameNode、DataNode 和跨机架副本" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

#### File Blocks and Replication

HDFS Block（**HDFS 数据块**）是存储与复制的单位，远大于设备的 Sector。文件如何分块对用户透明。

常见配置包括 64 MB、128 MB；早期配置使用 64 MB。Replication Factor（**复制因子**）控制每个 Block 的副本数，典型配置为 3，副本放在不同节点，并考虑跨 Rack（**机架**）分布。

大 Block 可以减少定位次数和 Metadata 数量，使一次 Seek 之后有足够长的连续传输。

##### Example: Choosing a 100 MB Block

设 Seek Time 为 10 ms，连续传输速率为 100 MB/s。若希望 Seek Time 只占 Transfer Time 的 1%，Block 应有多大？

<details>
<summary>从时间比例推导 Block 大小</summary>

设 Block 大小为 $D$ MB，则：

$$
T_{\text{seek}}=0.01\ \text{s},\qquad
T_{\text{transfer}}=\frac{D}{100}\ \text{s}
$$

要求：

$$
\frac{0.01}{D/100}=0.01
$$

解得：

$$
\boxed{D=100\ \text{MB}}
$$

此时连续传输需要 1 s，加上一次 Seek，总共约 1.01 s。定位成本已经很小。

</details>

##### Example: Replicas of hamlet.txt

文件 `hamlet.txt` 分为 `B1、B2`。把图中五个 DataNode 从左到右编号为 `DN1–DN5`：

- `B1` 位于 `DN1、DN3、DN4`。
- `B2` 位于 `DN1、DN2、DN5`。

前三个节点在 Rack 1，后两个在另一个 Rack。每个 Block 有三份副本，但整个文件的两块内容不必始终由同一组节点提供。

若 `DN1` 故障，B1 和 B2 都还各有两个副本，可以继续读取并安排补副本。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191623.png" alt="hamlet.txt 的 B1、B2 在两个机架的五个 DataNode 上的副本分布" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

#### Writing a File

写入一个三副本 Block 的基本过程：

1. 客户端请求 NameNode 创建文件，并申请存储该 Block 的 DataNode 列表。
2. 客户端向第一个 DataNode 发送数据。
3. 第一个保存并转发给第二个，第二个再保存并转发给第三个。
4. 确认消息沿相反方向返回客户端。

数据管道为：

$$
Client\to DN_1\to DN_2\to DN_3
$$

确认方向为：

$$
DN_3\to DN_2\to DN_1\to Client
$$

流水线中，各节点可以一边接收当前数据，一边向下游转发已经收到的部分。

#### Reading a File

1. 客户端向 NameNode 查询文件的 Block 位置。
2. 从合适的健康副本读取，优先考虑距离较近的 DataNode。
3. 按文件的逻辑顺序重组各 Block；某个副本失败时，可以切换到其他副本。

<div style="display: flex; flex-wrap: wrap; justify-content: center; align-items: flex-start; gap: 1rem;">
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191632.png" alt="HDFS 写入的七个步骤" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">HDFS 写入的七个步骤</figcaption>
</figure>
<figure style="flex: 1 1 280px; min-width: 0; max-width: 460px; margin: 0;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191629.png" alt="HDFS 读取的元数据查询与数据传输路径" loading="lazy" decoding="async" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">HDFS 读取的元数据查询与数据传输路径</figcaption>
</figure>
</div>

#### NameNode Metadata and Checkpointing

NameNode 将大量 Metadata 保存在内存中以便快速查询。文件和 Block 的数量越多，Metadata 占用越大；这就是大量小文件容易造成瓶颈的原因。

Metadata 的持久化使用两类内容：

- `fsimage`：某个时刻的命名空间状态。
- `edits`：之后发生的 Metadata 修改 Log。

Secondary NameNode（**辅助检查点节点**）周期性合并 `fsimage` 与 `edits`，生成新的 Checkpoint，缩短后续恢复需要处理的 Log。

自动故障接管由 High Availability（**高可用性**，HA）架构中的 Active/Standby NameNode 等机制承担。

Federation（**联邦机制**）使用多个独立 NameNode，各自管理一部分命名空间及 Block Pool（**数据块池**），共享 DataNode 集群，以分散 Metadata 压力。

**Checkpoint 控制恢复工作量，HA 提高可用性，Federation 扩展 Metadata 管理能力。**

#### Example: Reading and Writing Files with the HDFS Java API

下面的例子创建 `demo.txt`，写入一个字符串，再读取并输出。保留 Hadoop 1.1.0 的配置路径示例，实际运行时将路径替换为对应安装位置。

<details>
<summary>创建、写入、读取与删除文件</summary>

```java
import java.io.IOException;
import org.apache.hadoop.conf.Configuration;
import org.apache.hadoop.fs.FSDataInputStream;
import org.apache.hadoop.fs.FSDataOutputStream;
import org.apache.hadoop.fs.FileSystem;
import org.apache.hadoop.fs.Path;

public class HdfsExample {
    public static void main(String[] args) throws IOException {
        Configuration conf = new Configuration();
        conf.addResource(new Path("/u/hadoop-1.1.0/conf/core-site.xml"));
        conf.addResource(new Path("/u/hadoop-1.1.0/conf/hdfs-site.xml"));

        FileSystem fileSystem = FileSystem.get(conf);
        System.out.println(fileSystem.getUri());

        Path file = new Path("demo.txt");
        if (fileSystem.exists(file)) {
            System.out.println("File exists.");
        } else {
            FSDataOutputStream outStream = fileSystem.create(file);
            outStream.writeUTF("Welcome to HDFS Java API!!!");
            outStream.close();
        }

        FSDataInputStream inStream = fileSystem.open(file);
        String data = inStream.readUTF();
        System.out.println(data);
        inStream.close();

        // 删除文件；false 表示不递归删除目录。
        // fileSystem.delete(file, false);
        fileSystem.close();
    }
}
```

`FileSystem.get(conf)` 根据配置取得 File System 客户端。`exists()` 检查文件，`create()` 创建输出流，`open()` 创建输入流。

`writeUTF()` 与 `readUTF()` 配套使用，按带长度信息的字符串格式写入和读取。底层 Block 定位、复制管道等由 HDFS 客户端完成。

</details>

### YARN and MapReduce Execution

#### YARN Architecture

YARN 将集群资源分配与具体应用的执行管理分开：

- ResourceManager（**资源管理器**，RM）：全局分配资源，接受应用提交。
- NodeManager（**节点管理器**，NM）：管理本机执行环境，监控 CPU、内存等资源并报告状态。
- ApplicationMaster（**应用管理器**，AM）：每个应用自己的协调者，向 RM 申请资源，与 NM 协作启动、监控任务。
- Container（**资源容器**）：分配给任务的一组资源及执行环境，例如一定数量的内存和 CPU。

应用提交后，先获得运行 AM 的 Container；AM 再为具体任务申请 Container，并联系对应 NM 启动任务。

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191554.png" alt="Hadoop 2.0 的 HDFS 与 YARN 组件" loading="lazy" decoding="async" style="width: 680px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">Hadoop 2.0 的 HDFS 与 YARN 组件</figcaption>
</figure>

<figure style="margin: 0.75rem auto;">
<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207192013.png" alt="ResourceManager、NodeManager、ApplicationMaster 与 Container 的关系" loading="lazy" decoding="async" style="width: 620px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />
<figcaption style="text-align: center;">ResourceManager、NodeManager、ApplicationMaster 与 Container 的关系</figcaption>
</figure>

#### From Input to Output

一次 MapReduce Job（**作业**）大致经过以下处理：

1. **InputFormat**（**输入格式**）：确定输入如何切分成 InputSplit（**输入分片**）。
2. **RecordReader**（**记录读取器**）：把 Split 中的字节组织成输入记录，例如一行文本。
3. **Map**：为每条记录产生中间 Key–Value Pair。
4. **Partitioner**（**分区函数**）：决定每个中间结果送给哪个 Reduce Task。
5. **Sort and Merge**（**排序与归并**）：按 Key 整理中间数据。
6. **Combiner**（**局部合并器**）：可选地先在本地汇总，减少传输量。
7. **Shuffle**：Reduce 端获取属于自己的分区，再归并并按 Key 分组。
8. **Reduce**：处理每个 Key 对应的一组 Value。
9. **OutputFormat**（**输出格式**）：组织并写出最终结果，通常保存到 HDFS。

一个 InputSplit 通常对应一个 Map Task。**HDFS Block 是存储单位，InputSplit 是计算输入单位。** Split 的边界和大小由输入格式决定，不必与 Block 完全重合。

Map 的中间结果通常存放在节点本地临时存储中。已经完成的 Map 输出可以提前被 Shuffle 拉取；某个 Key 的最终 Reduce 聚合，需要收到相应的全部 Map 输出。

##### Example: Three Map Tasks and Two Reduce Tasks

三个 Map Task 的输出，经过 Partitioner 后进入两个 Reduce Task：

```text
Reduce Task 1:
    k2 → [v]
    k4 → [v, v, v]
    k5 → [v]

Reduce Task 2:
    k1 → [v, v, v, v]
    k3 → [v, v]
```

<details>
<summary>怎样判断分区与分组是否正确？</summary>

同一个 Key 无论来自哪个 Map Task，都必须送到同一个 Reduce Task。不同 Key 可以共享同一个 Reduce Task。

因此，Map 与 Reduce 的任务数量不需要相同，也不需要一一配对。上例由两个 Reduce Task 分别处理 3 个和 2 个 Key。

Partitioner 决定“交给哪个 Reduce Task”；分组决定“哪些 Value 属于同一次 Reduce 调用”。

</details>

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191722.png" alt="三个 Map 任务对 k1–k5 分区、排序与分组后交给两个 Reduce 任务" loading="lazy" decoding="async" style="width: 700px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

#### Combiners

Combiner 在本地提前汇总部分中间结果。例如 Word Count 的第二个 Map 可以把两条 `(Car,1)` 合成一条 `(Car,2)`，最终 Reduce 再与其他计数相加。

框架可能不执行 Combiner，也可能执行多次，因此结果必须与合并次数无关。求和适合；平均值需要保留足够的中间信息。

<details>
<summary>为什么不能直接把局部平均值再次平均？</summary>

两组数据分别为 `[1,3]` 和 `[10]`，局部平均值为 `2、10`。直接平均得到 `6`，但全部数据的平均值为：

$$
\frac{1+3+10}{3}=\frac{14}{3}
$$

正确的局部结果应保留 `(sum,count)`：`(4,2)`、`(10,1)`。合并为 `(14,3)`，最后再计算 `sum/count`。

</details>

##### Example: WordCount in Java

使用 `org.apache.hadoop.mapred` 的经典 API。Map 按词输出计数，Reduce 求和；求和过程同时可作为 Combiner。

<details>
<summary>Map、Reduce 与 Job 配置代码</summary>

```java
import java.io.IOException;
import java.util.Iterator;
import java.util.StringTokenizer;
import org.apache.hadoop.fs.Path;
import org.apache.hadoop.io.IntWritable;
import org.apache.hadoop.io.LongWritable;
import org.apache.hadoop.io.Text;
import org.apache.hadoop.mapred.*;

public class WordCount {
    public static class Map extends MapReduceBase
            implements Mapper<LongWritable, Text, Text, IntWritable> {
        private static final IntWritable one = new IntWritable(1);
        private final Text word = new Text();

        public void map(LongWritable key, Text value,
                        OutputCollector<Text, IntWritable> output,
                        Reporter reporter) throws IOException {
            String line = value.toString();
            StringTokenizer tokenizer = new StringTokenizer(line);
            while (tokenizer.hasMoreTokens()) {
                word.set(tokenizer.nextToken());
                output.collect(word, one);
            }
        }
    }

    public static class Reduce extends MapReduceBase
            implements Reducer<Text, IntWritable, Text, IntWritable> {
        public void reduce(Text key, Iterator<IntWritable> values,
                           OutputCollector<Text, IntWritable> output,
                           Reporter reporter) throws IOException {
            int sum = 0;
            while (values.hasNext()) {
                sum += values.next().get();
            }
            output.collect(key, new IntWritable(sum));
        }
    }

    public static void main(String[] args) throws Exception {
        JobConf conf = new JobConf(WordCount.class);
        conf.setJobName("wordcount");
        conf.setOutputKeyClass(Text.class);
        conf.setOutputValueClass(IntWritable.class);
        conf.setMapperClass(Map.class);
        conf.setCombinerClass(Reduce.class);
        conf.setReducerClass(Reduce.class);
        conf.setInputFormat(TextInputFormat.class);
        conf.setOutputFormat(TextOutputFormat.class);
        FileInputFormat.setInputPaths(conf, new Path(args[0]));
        FileOutputFormat.setOutputPath(conf, new Path(args[1]));
        JobClient.runJob(conf);
    }
}
```

`LongWritable key` 表示输入行的起始偏移，`Text value` 是一行文本。Map 输出 `(Text,IntWritable)`，Reduce 按同一词汇遍历全部计数并相加。

主函数把输入输出类型、Map、Combiner、Reduce 和路径交给 Job，再由框架安排实际执行。

</details>

#### Example: Scheduling Map and Reduce Tasks in Waves

一个 Job 有 8 个 InputSplit，同时只能执行 4 个 Map Task；另有 6 个 Reduce Task，同时只能执行 3 个。需要多少轮？

<details>
<summary>区分任务数量、并发度与 Wave</summary>

Wave（**执行波次**）表示资源限制下分批运行任务的轮次。任务时长相近、没有重试时：

$$
W=\left\lceil\frac{\text{任务总数}}{\text{可同时执行的任务数}}\right\rceil
$$

因此：

$$
W_{\text{map}}=\lceil8/4\rceil=2,\qquad
W_{\text{reduce}}=\lceil6/3\rceil=2
$$

增加可用资源可以提高并发度、减少 Wave；改变输入切分会影响 Map Task 总数；Reduce Task 总数则由 Job 配置决定。

</details>

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261207191956.png" alt="InputSplit、两轮 Map 与两轮 Reduce 沿时间轴执行" loading="lazy" decoding="async" style="width: 710px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

#### Job Configuration

Job 的性能还受任务数、内存、排序缓冲区和归并参数影响。以下是早期 Hadoop 配置中的三个示例：

```xml
<configuration>
  <property>
    <name>mapred.reduce.tasks</name>
    <value>1</value>
  </property>
  <property>
    <name>io.sort.factor</name>
    <value>10</value>
  </property>
  <property>
    <name>io.sort.record.percent</name>
    <value>0.05</value>
  </property>
</configuration>
```

`mapred.reduce.tasks` 设置 Reduce Task 数量；`io.sort.factor` 控制一次归并的输入流数；`io.sort.record.percent` 指定排序缓冲区中用于记录边界等 Metadata 的比例。

配置值需要与输入规模、Key 分布、内存和网络能力配合。Reduce Task 太少可能形成瓶颈，过多则增加调度与小文件开销；Shuffle 数据量大时，网络也可能成为主要限制。

## Storage Hierarchy Design

### Example: Allocating the Orange Pro Storage Budget

#### Problem

为 Orange Pro 笔记本配置存储层次。显示屏、机箱等部件已经选好，剩余预算为 **\$460**，可用于：

| Component | Access Latency | Minimum Size | Cost |
| --- | --- | --- | --- |
| Translation Lookaside Buffer（**快表**，TLB） | 10 ns | 256 entries | \$0.10 / entry |
| Main Memory（**主存**） | 180 ns | 2 GB | \$10 / GB |
| Magnetic Disk | 8 ms，即 8,000,000 ns | 300 GB | \$0.10 / GB |

Page 大小为 64 KB，最多同时运行 20 个应用。每个应用最大规模为 1 GB，Working Set（**工作集**）大小为 256 MB。TLB 条目中不包含 Process Identifier（**进程标识符**）。

怎样分配预算，以获得较好的性能？本题按 $1\ \text{GB}=1024\ \text{MB}$、$1\ \text{MB}=1024\ \text{KB}$ 计算容量。

#### Solution

**配置选择：300 GB Magnetic Disk、5 GB Main Memory、3,800-entry TLB。**

<details>
<summary>Step 1：先满足磁盘容量</summary>

20 个应用的最大规模合计为：

$$
20\times1\ \text{GB}=20\ \text{GB}
$$

300 GB 的最低配置已能容纳题目给出的应用规模。继续扩大容量不会改变题设的 8 ms 访问时间，因此选择最低容量：

$$
C_{\text{disk}}=300\times\$0.10=\$30
$$

剩余预算：

$$
\$460-\$30=\$430
$$

</details>

<details>
<summary>Step 2：让全部活跃 Working Set 留在 Main Memory</summary>

20 个应用同时活跃时，Working Set 总量为：

$$
20\times256\ \text{MB}=5120\ \text{MB}=5\ \text{GB}
$$

为这些 Working Set 配置 5 GB Main Memory：

$$
C_{\text{memory}}=5\times\$10=\$50
$$

这里按活跃数据量配置内存。每个应用的 1 GB 最大规模，并不要求全部同时驻留。

如果只满足 2 GB 的最低配置，20 个应用的 Working Set 无法同时容纳，可能持续发生 Page Fault（**缺页异常**），引起磁盘 I/O。

</details>

<details>
<summary>Step 3：用剩余预算配置 TLB</summary>

单个应用的 Working Set 包含：

$$
\frac{256\ \text{MB}}{64\ \text{KB}}=\boxed{4096\ \text{Pages}}
$$

TLB 中没有 Process Identifier，地址空间切换时需要使原地址空间的相关条目失效。因此，这里围绕当前应用的 Working Set 配置 TLB。

完全覆盖 4096 个 Page 需要：

$$
4096\times\$0.10=\$409.60
$$

若先买这么大的 TLB，扣除磁盘后只剩：

$$
\$460-\$30-\$409.60=\$20.40
$$

这只能购买约 2 GB Main Memory，无法容纳全部 Working Set。

先保留 5 GB Main Memory 后，TLB 的预算为：

$$
\$460-\$30-\$50=\$380
$$

因此可购买：

$$
N_{\text{TLB}}=\frac{\$380}{\$0.10}=\boxed{3800\ \text{entries}}
$$

对应的 TLB Reach（**快表覆盖范围**）为：

$$
3800\times64\ \text{KB}=237.5\ \text{MB}
$$

它比单个 Working Set 小 18.5 MB，但能保住全部应用活跃数据所需的物理内存。

</details>

<details>
<summary>Step 4：为什么优先减少 Page Fault？</summary>

TLB Miss（**快表未命中**）后，如果 Page 已在 Main Memory 中，查 Page Table（**页表**）即可继续访问。

按一次内存查表的简化模型：

$$
T_{\text{hit}}=10+180=190\ \text{ns}
$$

$$
T_{\text{miss, resident}}=10+180+180=370\ \text{ns}
$$

一次 TLB Miss 额外增加约 180 ns；一次需要读取磁盘的 Page Fault 仅设备访问就达到 8,000,000 ns：

$$
\frac{8{,}000{,}000}{180}\approx44{,}444
$$

因此，牺牲少量 TLB 覆盖范围、让全部 Working Set 保持驻留，更符合这个题目的延迟层次。

若 TLB 命中率为 $h$，忽略 Page Fault 时，Effective Access Time（**有效访问时间**）为：

$$
EAT=h\cdot190+(1-h)\cdot370=370-180h\ \text{ns}
$$

$h$ 由实际访问局部性决定，TLB 容量只给出能同时保存多少条地址映射。

</details>

最终预算：

$$
\underbrace{\$30}_{300\ \text{GB Disk}}
+\underbrace{\$50}_{5\ \text{GB Memory}}
+\underbrace{\$380}_{3800\ \text{TLB Entries}}
=\boxed{\$460}
$$

这道题把三个层次连在一起：**Disk 提供足够容量，Main Memory 容纳 Working Set，TLB 加速当前地址空间的地址转换。**
