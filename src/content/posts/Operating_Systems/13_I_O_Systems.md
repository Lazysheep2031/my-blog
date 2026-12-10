---
title: I/O Systems
published: 2026-12-09
description: I/O 硬件与设备接口、Polling 与 Interrupts、DMA、内核 I/O 服务、请求处理流程、STREAMS 与性能优化
tags: [操作系统]
category: 笔记
draft: false
---

## I/O Hardware

**I/O Subsystem**（**输入输出子系统**）负责管理设备，把应用的读写请求转换为具体的硬件操作。设备的速度、传输单位和控制方式各不相同，系统通过统一接口和分层处理这些差异。

### Device Connections and Addressing

#### Ports, Buses, and Controllers

- **Port**（**端口**）：设备与计算机之间的连接点。
- **Bus**（**总线**）：连接多个部件的传输通路，同时规定地址、数据和控制信号的传输规则。
- **Daisy Chain**（**菊花链**）：设备依次连接，最后接到计算机；多个设备通过这条连接通路通信。
- **Controller**（**控制器**）：控制 Port、Bus 或设备的硬件，负责解释命令并完成底层操作。复杂的 Controller 可以做成独立的 **Host Adapter**（**主机适配器**）。
- **Device Driver**（**设备驱动程序**）：操作系统中控制设备的软件，将通用请求转换为 Controller 能执行的命令。

**Device Driver 运行在软件侧，Controller 在硬件侧执行设备操作。**

##### Example: Physical Ports and I/O Devices

常见设备包括键盘、鼠标、磁盘、显示器、打印机，也包括触摸屏、游戏手柄和头戴显示设备。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221532.png" alt="主板 I/O 接口与各端口名称" loading="lazy" decoding="async" style="width: 380px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>各接口连接什么设备？</summary>

- **PS/2**：键盘和鼠标。
- **USB**：连接鼠标、键盘、移动存储等设备。
- **Parallel Port**（**并行端口**）：传统打印机等外设。
- **LAN Port**：有线网络。
- **Coaxial / Optical S/PDIF Out**：同轴或光纤数字音频输出。
- **Microphone、Line In、Line Out**：麦克风输入、线路输入和线路输出。
- **Center Speaker / Subwoofer、Rear Speaker、Side Speaker**：多声道音频输出。

接口外形用于连接设备；CPU 控制设备时，还需要访问 Controller 中的寄存器。

</details>

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221547.png" alt="触摸界面、手机与连接器、头戴显示设备、游戏手柄和绘图板" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

这些设备产生的数据不同：触摸坐标、按键状态、手柄位置、笔迹等。I/O Subsystem 需要为它们提供合适的访问接口。

##### Example: A Typical PC Bus Structure

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221619.png" alt="PC 总线结构及 CPU、缓存、内存、PCI、SCSI、IDE 和扩展总线的连接" loading="lazy" decoding="async" style="width: 620px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

CPU 与内存通过 **Memory Bus**（**内存总线**）连接，并利用 **Cache**（**高速缓存**）减少主存访问；PCI Bus 连接 Graphics Controller、SCSI Controller、IDE Disk Controller，以及 Expansion Bus Interface。

SCSI Controller 下还可以连接多个磁盘；较慢的键盘、Parallel Port、**Serial Port**（**串行端口**）通过 **Expansion Bus**（**扩展总线**）接入。

**不同速度和功能的设备可以接在不同层次的 Bus 上，再通过 Controller 和桥接部件相连。**

#### I/O Addressing

CPU 通过读写设备寄存器，向 Controller 发命令、传数据或查询状态。常用两种寻址方式。

##### Special I/O Instructions

使用专门的 I/O 指令访问 **I/O Port Address**（**I/O 端口地址**），例如 `in`、`out`。指令给出地址，硬件据此选中对应的设备寄存器。

##### Memory-Mapped I/O

**Memory-Mapped I/O**（**内存映射 I/O，MMIO**）把设备寄存器或设备内存映射到处理器地址空间，CPU 用普通的 `load/store` 指令访问这些地址。

例如，将显示内容写入映射的显示内存，Graphics Controller 再根据其中的数据生成画面。同一台机器可以同时使用专门的 I/O 指令和 MMIO。

##### Example: Device I/O Port Addresses on PCs

下面是一组传统 PC 的 I/O Port Address 分配，地址均为十六进制。

<details>
<summary>展开地址表与读取方法</summary>

| 地址范围 | 设备 |
| --- | --- |
| `000–00F` | DMA Controller |
| `020–021` | Interrupt Controller |
| `040–043` | Timer |
| `200–20F` | Game Controller |
| `2F8–2FF` | Secondary Serial Port |
| `320–32F` | Hard-Disk Controller |
| `378–37F` | Parallel Port |
| `3D0–3DF` | Graphics Controller |
| `3F0–3F7` | Diskette-Drive Controller |
| `3F8–3FF` | Primary Serial Port |

一个 Controller 占用一段地址，可以用其中不同的地址访问数据、状态和控制寄存器。例如，`3F8–3FF` 对应 Primary Serial Port 的一组寄存器。

</details>

#### I/O Port Registers

常见的设备接口包含四类寄存器，输入、输出的方向以主机为参照。

| Register | 主机的操作 | 作用 |
| --- | --- | --- |
| **Data-in Register**（**输入数据寄存器**） | 读 | 取得设备送来的数据 |
| **Data-out Register**（**输出数据寄存器**） | 写 | 把数据交给设备 |
| **Status Register**（**状态寄存器**） | 读 | 检查 busy、data ready、error 等状态 |
| **Control Register**（**控制寄存器**） | 写 | 发出命令，或设置设备工作模式 |

Control Register 还可以设置 Serial Port 的通信方式、校验方式、字长或传输速率。Controller 内部也可以设置小型 **FIFO**（**先进先出队列**），暂存来不及处理的数据。

##### Example: Making a Game Controller Vibrate

怎样让游戏手柄振动，并设置振动时长？

<details>
<summary>命令、参数和结果分别放在哪里？</summary>

1. 将振动时长等参数写入 Data-out Register。
2. 向 Control Register 提交“振动”命令。
3. Controller 读取命令和参数，控制手柄执行。
4. 主机读取 Status Register，或读取设备返回的数据，了解执行结果。

**Control Register 表达做什么，Data-out Register 提供这次操作的数据。**

</details>

### Polling, Interrupts, and DMA

#### Polling

**Polling**（**轮询**）由 CPU 主动读取设备状态，判断设备是否已经可以继续工作。

最直接的方式是 **Busy Waiting**（**忙等待**）：反复读取 Status Register，直到 `busy` 位变为 `0`。

三个状态位各有用途：

- `busy`：Controller 是否正在执行命令。
- `command-ready`：主机是否已经准备好一条新命令。
- `error`：执行过程是否出错。

##### Example: Sending One Byte by Polling

主机通过一个 Port 输出一个字节，怎样与 Controller 配合？

<details>
<summary>展开完整的握手过程</summary>

1. 主机反复读取 `busy`，等待 `busy = 0`。
2. 主机设置写命令，并把一个字节放入 Data-out Register。
3. 主机设置 `command-ready = 1`，表示命令与数据已经准备好。
4. Controller 检测到 `command-ready = 1`，设置 `busy = 1`。
5. Controller 读取命令和 Data-out Register，把数据写给设备。
6. 完成后，Controller 清除 `command-ready`；成功时清除 `error`，最后清除 `busy`。

下一个字节重复这一过程。

**主机先准备好命令和数据，再设置 command-ready；Controller 完成操作后，再清除 busy。**

</details>

一次状态检查很短，通常包含“读寄存器、测试状态位、条件跳转”。开销主要来自反复检查却没有进展。

等待时间长、数据到达稀疏时，CPU 会浪费大量时间；等待很短或设备持续产生数据时，Polling 可以避免频繁进入处理程序的开销。检查间隔过长又可能使 Controller 的小型 FIFO 溢出，例如 Serial Port 或键盘的数据没有及时取走。

#### Interrupts

**Interrupt**（**中断**）让设备在需要 CPU 处理时主动发出通知。

设备通过 **Interrupt-Request Line**（**中断请求线**）发出请求，CPU 保存当前执行状态，再转到 **Interrupt Handler**（**中断处理程序**）处理事件。

##### Interrupt-Driven I/O Cycle

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221625.png" alt="CPU 与 I/O 控制器之间的中断驱动 I/O 周期" loading="lazy" decoding="async" style="width: 600px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

一次典型的处理过程：

1. Device Driver 启动 I/O。
2. Controller 操作设备，CPU 继续执行其他工作。
3. 输入数据就绪、输出完成或设备出错时，Controller 发出 Interrupt。
4. CPU 保存必要的寄存器和执行位置，转入对应的 Interrupt Handler。
5. Interrupt Handler 读取状态、处理数据并确认该请求。
6. 恢复执行状态，返回被打断的工作；需要调度时，再选择要运行的线程。

##### Interrupt Types

- **Maskable Interrupt**（**可屏蔽中断，IRQ**）：可以通过屏蔽设置暂缓响应。设备完成 I/O 后发出的通知通常属于这一类。
- **Non-Maskable Interrupt**（**不可屏蔽中断，NMI**）：不受普通 **Interrupt Mask**（**中断屏蔽设置**）控制，用于严重硬件事件等。有些 **Watchdog Timer**（**看门狗定时器**）也通过 NMI 报告超时。
- **Inter-Processor Interrupt**（**处理器间中断，IPI**）：一个处理器向另一个处理器发出的通知，用于多处理器间协作。
- **Software Interrupt**（**软件中断**）：程序执行特定指令主动触发，可用于进入内核执行系统服务。
- **Spurious Interrupt**（**伪中断**）：收到通知后，没有找到有效的待处理设备请求；可能与硬件干扰或请求时序有关。

屏蔽 Maskable Interrupt 可以保护本 CPU 上的短暂关键操作。例如，单处理器内核更新信号量计数与等待队列时，可以暂时屏蔽 Interrupt，完成更新后再恢复。多处理器共享数据还需要相应的互斥机制。

##### Interrupt Vectors and Priorities

**Interrupt Vector**（**中断向量**）用事件编号定位相应的 Interrupt Handler，避免每次都检查所有设备。

多个设备共享一个入口时，可以使用 **Interrupt Chaining**（**中断链**）：依次检查该入口下的处理程序，找到实际产生请求的设备。

**Interrupt Priority**（**中断优先级**）决定事件的处理顺序。系统可以暂缓较低优先级的请求，并允许较高优先级的 Interrupt 打断较低优先级的处理程序。

###### Example: Intel Pentium Event Vectors

Pentium 的事件编号中，`0` 对应 Divide Error，`14` 对应 **Page Fault**（**缺页异常**）。CPU 根据编号找到相应处理入口。

<details>
<summary>展开 Pentium 的事件编号示例</summary>

| Vector | Event |
| --- | --- |
| 0 | Divide Error |
| 1 | Debug Exception |
| 2 | NMI |
| 3 | Breakpoint |
| 4 | INTO-Detected Overflow |
| 5 | BOUND Range Exception |
| 6 | Invalid Opcode |
| 7 | Device Not Available |
| 8 | Double Fault |
| 9 | Coprocessor Segment Overrun，保留 |
| 10 | Invalid Task-State Segment |
| 11 | Segment Not Present |
| 12 | Stack Fault |
| 13 | General Protection |
| 14 | Page Fault |
| 15 | Intel Reserved |
| 16 | Floating-Point Error |
| 17 | Alignment Check |
| 18 | Machine Check |
| 19–31 | Intel Reserved，按早期 Pentium 的分配 |
| 32–255 | 可分配给 Maskable Interrupt 等事件 |

`0–31` 是处理器保留的异常和特殊事件编号，其中 NMI 使用 `2`。后续处理器会使用部分原先保留的编号。

</details>

##### Exceptions and Traps

**Exception**（**异常**）由当前指令的执行触发，例如除零、非法指令和 Page Fault。外部设备请求、处理器 Exception、程序主动执行的 Software Interrupt，都可以使 CPU 进入相应的内核处理入口。

**Trap**（**陷入**）可作为用户程序主动进入内核的方式。执行 **System Call**（**系统调用**）时，CPU 保存用户状态，切换到 **Kernel Mode**（**内核态**），根据调用编号执行服务，再返回用户代码。

设备请求可能需要及时取走数据，以防 FIFO 溢出；系统可以为这类紧迫工作设置较高优先级。

###### Example: Handling a Page Fault

访问的页面尚未在内存中，并且需要从磁盘读入时，系统怎样处理？

<details>
<summary>展开处理过程</summary>

1. CPU 触发 Page Fault，保存当前执行状态，进入处理程序。
2. 内核检查访问是否合法，并安排把所需页面读入内存。
3. 请求线程进入等待状态，CPU 调度其他线程运行。
4. 页面读入后，内核更新页表，把原线程放回就绪队列。
5. 原线程再次获得 CPU 后，重新执行引起 Page Fault 的指令。

**等待磁盘期间，CPU 可以继续执行其他线程。**

</details>

#### Direct Memory Access

**Programmed I/O**（**程序控制 I/O，PIO**）由 CPU 执行指令，逐次在设备寄存器和内存之间搬运数据。

**Direct Memory Access**（**直接内存访问，DMA**）把大量数据的搬运工作交给 DMA Controller。CPU 负责设置传输参数，DMA Controller 负责设备与内存之间的数据传输，完成后再通知 CPU。

##### Example: Reading 100 MB through a 32-Bit Register

一个 32-bit 数据寄存器一次可以容纳 `4 bytes`。读取 `100 MB` 时，若每次都由 CPU 搬运这 `4 bytes`，就需要反复执行大量传输操作；若每次都触发 Interrupt，还会增加大量现场保存和恢复开销。

<details>
<summary>DMA 怎样减少 CPU 的工作？</summary>

CPU 先指定数据来源、目标内存地址和传输长度，再启动 DMA。

DMA Controller 持续把数据写入目标内存。CPU 可以同时处理其他任务，一块数据传完后再处理完成通知。

</details>

##### Example: Six Steps in a DMA Transfer

将磁盘上的 `C` 个字节读入起始地址为 `X` 的内存区域。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221631.png" alt="DMA 传输的六个步骤、地址 X、计数 C 和两条总线" loading="lazy" decoding="async" style="width: 720px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>展开六步流程</summary>

1. Device Driver 收到请求：把磁盘数据读入地址 `X`。
2. Device Driver 告诉 Disk Controller：从磁盘向 `X` 传输 `C` 个字节。
3. Disk Controller 发起 DMA 传输。
4. Disk Controller 把待传输的数据交给 DMA Controller。
5. DMA Controller 将数据写入内存，每传一个字节，目标地址加 `1`，剩余计数 `C` 减 `1`。
6. 当 `C = 0` 时，DMA Controller 发出 Interrupt，通知 CPU 传输完成。

在这个逐字节模型中，传完第 `i` 个字节后，下一个地址为 $X+i$，剩余长度为 $C_{\text{initial}}-i$。

</details>

##### DMA Modes

DMA 与 CPU 都可能需要访问 Memory Bus，三种模式决定它们如何分配 Bus 使用时间。

**Burst Mode**（**突发模式**）：取得 Bus 后连续传完一整块，再释放 Bus。传输集中、效率较高，但 CPU 的内存请求可能等待较长时间。

**Cycle Stealing Mode**（**周期窃取模式**）：每次取得 Bus 后传送一个或少量数据单元，再释放 Bus。DMA 与 CPU 的内存访问交错进行，CPU 的部分访问周期会被占用。

**Transparent Mode**（**透明模式**）：只在 CPU 不使用 Bus 时传输。对 CPU 的干扰较小，DMA 完成整块传输通常需要更长时间。

<details>
<summary>Burst 传输 100 MB 或 1 GB 时，CPU 还能执行吗？</summary>

DMA 占用 Memory Bus 时，CPU 需要通过这条 Bus 访问内存的操作必须等待。

如果所需指令和数据已经在寄存器或 Cache 中，CPU 仍可能继续执行；发生 **Cache Miss**（**缓存未命中**）、必须访问主存时，就会受到 Bus 占用的影响。

Bus 的申请与授权由硬件仲裁完成，每次交接无需触发一次 CPU Interrupt。

</details>

##### Example: The DMA Cache Problem

DMA 已把内存中的值更新为 `Y`，CPU 的 Cache 中仍保存旧值 `X`。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221636.png" alt="DMA 缓存一致性问题：缓存保留旧值 X，主存已更新为 Y" loading="lazy" decoding="async" style="width: 620px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>CPU 为什么可能读到旧数据？</summary>

CPU 读取这个地址时，如果命中 Cache，就会得到 `X`；此时主存中的数据已经是 `Y`。

还有另一种问题：Cache 中的数据已经被 CPU 修改，但尚未写回。DMA 更新主存后，旧 **Cache Line**（**缓存行**）后续写回，可能覆盖 DMA 写入的新数据。

因此，DMA 与 CPU 交接数据时，需要维护 **Cache Coherence**（**缓存一致性**）：

- 设备读取 CPU 产生的数据前，保证相关修改已经对设备可见。
- 设备写入数据后，CPU 再次读取前，要避免继续使用旧的 Cache 内容。
- 可以由硬件提供一致性，也可以由 Device Driver 完成必要的写回、失效和访问顺序控制。

</details>

## Application I/O Interface

### Device Abstraction and Device Classes

#### Device-Independent Interfaces

操作系统把设备归为若干类，每一类提供一组通用操作。Device Driver 实现这些接口，并隐藏不同 Controller 的细节。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221640.png" alt="内核 I/O 子系统、设备驱动程序、控制器与设备的分层结构" loading="lazy" decoding="async" style="width: 720px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

例如，SCSI、键盘、鼠标、PCI Bus、Floppy 和 ATAPI 设备都有各自的 Device Driver。内核通过统一接口提出请求，Device Driver 再与对应的 Controller 交互。

这与 **Virtual File System**（**虚拟文件系统，VFS**）的思路相似：VFS 统一不同文件系统的访问接口，I/O Subsystem 统一各类设备的访问接口。

**加入一种新设备时，可以通过实现相应的 Device Driver 接入已有的软件结构。**

#### Characteristics of I/O Devices

设备可以从多个维度分类，同一个设备同时具有这些维度上的属性。

| 维度 | 分类与例子 |
| --- | --- |
| 传输单位 | **Character Stream**（**字符流**）：Terminal（**终端**）；**Block**（**块**）：Disk |
| 访问方式 | **Sequential Access**（**顺序访问**）：Modem（**调制解调器**）；**Random Access**（**随机访问**）：CD-ROM |
| 传输时间特性 | **Synchronous**（**同步**）：Tape（**磁带**）的传输时序较可预测；**Asynchronous**（**异步**）：Keyboard 的输入时刻不规则 |
| 共享方式 | **Dedicated**（**独占**）：Tape；**Sharable**（**可共享**）：由系统协调多个使用者访问 Keyboard |
| 工作速度 | Latency（**延迟**）、Seek Time（**寻道时间**）、Transfer Rate（**传输速率**）、两次操作之间的间隔 |
| 传输方向 | **Read-only**（**只读**）：CD-ROM；**Write-only**（**只写**）：显示输出模型中的 Graphics Controller；**Read-write**（**可读写**）：Disk |

这里的 Synchronous / Asynchronous 描述设备传输的时间特性；后面的调用模式关注应用如何等待或取得 I/O 结果。

#### Block and Character Devices

##### Block Devices

**Block Device**（**块设备**）按块组织数据，典型例子是磁盘。

常见操作包括 `read`、`write`，以及定位访问位置的 `seek`。应用可以通过文件系统访问，也可以使用 **Raw I/O**（**原始 I/O**），把设备看成连续编号的数据块。

**Memory-Mapped File**（**内存映射文件**）把文件内容映射到进程的虚拟地址空间。程序通过读取、修改映射区域访问文件，所需文件页由虚拟内存机制调入。

**MMIO 映射设备寄存器或设备内存；Memory-Mapped File 映射文件内容。**

##### Character Devices

**Character Device**（**字符设备**）提供 Character Stream 接口，例如键盘、鼠标和 Serial Port。

基本操作可抽象为 `get` 和 `put`；上层库还能提供按行输入、编辑和暂存功能。例如，键盘输入中按下 Backspace，可以由行编辑层删除前一个字符。

#### Network Devices

网络通信需要表示通信端点、建立连接并收发数据，因此通常使用 **Socket**（**套接字**）接口。

应用通过 `socket()`、`connect()`、`listen()`、`accept()`、`send()`、`recv()` 等操作组织通信。Socket 接口把常用网络操作与底层协议、硬件细节分开。

`select()` 可以同时等待多个描述符，返回哪些对象已经可读、可写；应用再对相应对象执行读写。

其他通信接口还包括 Pipe（**管道**）、Named Pipe（**命名管道，FIFO**）、STREAMS、Message Queue（**消息队列**）和 Mailbox（**信箱**）。

##### Example: Industrial Network I/O Devices

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221646.png" alt="工业网络 I/O 接口与电源 I/O 模块的名称和规格" loading="lazy" decoding="async" style="width: 560px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>展开图中的接口与设备例子</summary>

左侧展示不同的网络与控制接入方式，包括 DeviceNet、ProfiBus、Ethernet、Modbus、ASi、Wi-Fi、IP Address、Proprietary、Board Level、SNMP 和 DMX。

右侧展示不同规格的 Power I/O 模块：`0–3 A`、`1–75 A` 的 Motor Starter（`0.10–2 HP`）、适用于 Small Motors 的 `1–40 A` 模块，以及 `25–100 A` 模块。

相同的上层控制需求，可能接到不同的网络接口和执行设备上；Device Driver 负责处理各自的硬件差异。

</details>

#### Clocks and Timers

**Clock**（**时钟**）与 **Timer**（**定时器**）提供三类能力：

1. 获取当前时间。
2. 测量已经经过的时间。
3. 在指定时间触发某项操作。

**Programmable Interval Timer**（**可编程间隔定时器**）可以在一段时间后产生 Interrupt，也可以周期性地产生 Interrupt。

操作系统据此完成：

- 维护系统时间。
- 管理 **Time Quantum**（**时间片**）：每次 Tick 减少剩余计数，归零时触发调度。
- 进行 **CPU Accounting**（**CPU 使用统计**）：记录线程已经使用的 CPU 时间。
- 处理设备延时、网络超时、周期性任务，以及 Watchdog 检查。

多个软件 Timer 可以共用一个硬件 Timer：内核按到期时间排序，先设置最近一次到期事件，处理后再设置下一次。

##### Example: Starting a Floppy-Disk Motor

软驱电机启动后，大约需要 `500 ms` 才能达到工作转速。

<details>
<summary>怎样等待设备准备好？</summary>

先启动电机，再设置 Timer。Timer 到期后继续检查设备状态，并开始后续读写。

CPU 在这段时间可以执行其他任务，无需一直循环检查已经经过多少时间。

</details>

### Device-Specific Control with ioctl()

`ioctl()` 用于设备专有的控制功能。它将命令交给相应的 Device Driver，适合难以归入普通读写接口的操作。

```c
int ioctl(int fd, int request, ...);
```

- `fd`：`open()` 返回的 **File Descriptor**（**文件描述符**），确定要操作的对象。
- `request`：请求编号，确定执行哪项设备操作。
- 后续参数：按 `request` 的约定提供，常见形式是指向参数或结果区域的指针。

#### Example: Getting and Setting a Printer Font

假设打印机的 Device Driver 定义了 `GETFONT` 和 `SETFONT` 两种请求。

<details>
<summary>三个参数怎样配合？</summary>

- `GETFONT`：读取打印机当前字体，通过参数指向的区域取得结果。
- `SETFONT`：设置打印机字体，例如传入字体名 `"ARIAL"`。

这里，`fd` 选择打印机，`request` 选择“读取字体”或“设置字体”，附加参数携带字体信息。

**同一个 ioctl() 入口，可以通过不同 request 支持多种设备控制功能。**

</details>

### Blocking, Nonblocking, and Asynchronous I/O

**Blocking I/O**（**阻塞 I/O**）：请求线程等待这次操作满足完成条件，再从调用中返回。等待期间，线程进入等待状态，CPU 可以执行其他线程。

**Nonblocking I/O**（**非阻塞 I/O**）：调用尽快返回当前能够完成的结果，例如已读到的字节数；暂时无法完成时，返回相应状态，由应用决定何时重试。

**Asynchronous I/O**（**异步 I/O，AIO**）：应用提交请求后继续执行，系统继续处理该请求，完成时通过 **Signal**（**信号**）、**Callback**（**回调**）或完成状态报告结果。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221657.png" alt="同步和异步 I/O 中请求进程、设备驱动和硬件传输的时间线" loading="lazy" decoding="async" style="width: 700px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

**Nonblocking 的返回给出当前这次调用的结果；AIO 的提交返回后，还有一项请求等待完成。**

对于带内核暂存的写入，调用可以在数据被内核接收后返回，实际设备输出随后完成。

#### Example: Blocking Read

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221702.png" alt="同步阻塞 I/O 中 read、数据就绪、内核复制与返回的时序" loading="lazy" decoding="async" style="width: 650px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>一次 read() 调用如何完成？</summary>

1. 应用调用 `read()`，进入内核。
2. 当前没有所需数据，内核安排 I/O，请求线程等待。
3. 数据就绪后，内核把数据放入用户提供的接收区域。
4. `read()` 返回实际读取的字节数，应用继续执行。

</details>

#### Example: Nonblocking Read

将支持该模式的对象设置为 `O_NONBLOCK` 后，读取暂时不可用的数据会尽快返回。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221706.png" alt="同步非阻塞 I/O 中多次 read 与 EAGAIN 返回的时序" loading="lazy" decoding="async" style="width: 620px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>没有数据时返回什么？</summary>

1. 应用调用 `read()`。
2. 如果暂时没有数据可读，返回 `-1`，并通过 `errno` 给出 `EAGAIN` 或 `EWOULDBLOCK`。
3. 应用执行其他工作，之后再次尝试。
4. 有数据时，`read()` 复制当前可读的数据，返回实际字节数。

频繁重试会形成应用层的 Polling。可以在两次检查之间执行其他工作，也可以配合就绪通知。

对于字节流读取，`0` 表示到达输入末尾；暂时无数据使用相应错误状态表示。

</details>

#### Example: I/O Multiplexing with select()

**I/O Multiplexing**（**I/O 多路复用**）让一个线程同时等待多个描述符的状态变化，常用接口有 `select()` 和 `poll()`。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221709.png" alt="read 返回 EAGAIN 后通过 select 等待就绪，再次 read 的时序" loading="lazy" decoding="async" style="width: 650px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>select() 等到了什么？</summary>

1. 一次 Nonblocking `read()` 暂时无数据，返回 `EAGAIN`。
2. 应用调用 `select()`，等待一个或多个描述符就绪。
3. 某个对象可以读取时，`select()` 返回就绪信息。
4. 应用再调用 `read()`，把数据读入用户接收区域。

**select() 报告 Ready，AIO 报告请求完成。**

等待方式可以通过超时参数控制：超时为 `0` 时立即检查状态；允许等待时，线程可以阻塞到某个描述符就绪或超时。

</details>

#### Example: Asynchronous Read

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221712.png" alt="aio_read 发起、应用继续处理、完成通知及后续数据处理" loading="lazy" decoding="async" style="width: 620px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>提交请求之后，应用做什么？</summary>

1. 应用用 `aio_read()` 提交读取请求。
2. 提交调用返回，应用继续做其他工作。
3. 系统执行读取，把结果放入约定的接收区域。
4. I/O 完成后，应用通过完成通知或状态查询取得结果，再处理数据。

接收区域需要保留到这次请求完成，避免传输中被复用。

例如，一个服务进程可以在等待某位用户的数据时，继续处理其他用户的请求。先提交 Disk Read，再提交显示相关请求，后者也可能先完成；有依赖关系的操作应在相应结果完成后继续。

</details>

多线程也能使计算与 I/O 重叠：一个工作线程执行 Blocking I/O，其他线程继续工作。是否使用多线程，与单次 I/O 调用采用哪种模式可以分别选择。

## Kernel I/O Subsystem

### Scheduling and Data Transfer

#### I/O Scheduling

**I/O Scheduling**（**I/O 调度**）决定多个请求的执行顺序。内核通常为每个设备维护请求队列，在设备可以继续工作时选择下一项请求。

目标包括提高设备利用率、减少平均等待时间，并兼顾公平性。

例如，磁盘可以通过 Elevator / SCAN 一类算法减少磁头移动；打印机可以按 FCFS 处理完整作业。

##### Example: Device-Status Table

**Device-Status Table**（**设备状态表**）记录设备类型、地址、状态及对应请求队列，也称 Device-Control Table。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221715.png" alt="设备状态表与设备请求链表中的文件、操作、地址和长度" loading="lazy" decoding="async" style="width: 720px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>怎样读出设备状态和待处理请求？</summary>

Keyboard、Mouse 和 Disk Unit 1 处于 `idle`；Laser Printer 与 Disk Unit 2 处于 `busy`。

Laser Printer 对应一个请求：

- `address: 38546`
- `length: 1372`

Disk Unit 2 的队列中有两个请求：

1. 文件 `xxx`，操作 `read`，`address: 43046`，`length: 20000`。
2. 文件 `yyy`，操作 `write`，`address: 03458`，`length: 500`。

内核既要知道设备是否忙，也要保存请求的操作、数据位置和长度。调度发生在各设备自己的请求队列上。

</details>

#### Buffering

**Buffer**（**缓冲区**）是在数据传输途中暂存数据的内存区域。**Buffering**（**缓冲**）主要解决三个问题：速度不匹配、传输单位不匹配，以及保存提交时的数据内容。

##### Example: Receiving Data from a Modem to Disk

Modem 缓慢产生数据，磁盘适合成批写入。

<details>
<summary>为什么先放入 Buffer？</summary>

接收到的数据先累积在 Buffer 中，积累到一定数量后，再集中写入磁盘。

如果采用 **Double Buffering**（**双缓冲**），可以交替使用两个 Buffer：

1. Modem 收到的数据先写入 Buffer A。
2. A 填满后，磁盘开始写出 A；Modem 同时把新收到的数据写入 B。
3. B 填满后，交换两者的角色。

这样，接收数据和写磁盘可以重叠进行，双方不必在每个字节上同步等待。

</details>

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221722.png" alt="Sun Enterprise 6000 各设备传输速率的对数坐标图" loading="lazy" decoding="async" style="width: 610px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

图中的对象从较快到较慢包括 Gigaplane Bus、SBUS、SCSI Bus、Fast Ethernet、Hard Disk、Ethernet、Laser Printer、Modem、Mouse 和 Keyboard。速度跨度很大，需要 Buffering 衔接不同部件。

##### Example: Network Packets and Transfer Sizes

应用提交的一条长消息，可能需要分成多个 **Network Packet**（**网络分组**）发送。

<details>
<summary>Buffer 怎样衔接不同的传输单位？</summary>

发送端在 Buffer 中组织数据，再按网络允许的大小分片。接收端把陆续到达的分片放入 Buffer，重组为完整消息。

**应用处理的消息大小与设备一次传输的大小，可以通过 Buffering 衔接。**

</details>

##### Example: Copy Semantics after write()

**Copy Semantics**（**复制语义**）保证已经被 `write()` 接受的数据，不受应用随后修改原 Buffer 的影响。

例如，应用提交 `"ABC"` 后，在调用返回时把自己的 Buffer 改为 `"XYZ"`。

<details>
<summary>最终应该输出哪一份内容？</summary>

已经提交的这次写入应使用 `"ABC"`。

一种实现方法是：

1. `write()` 把应用数据复制到 **Kernel Buffer**（**内核缓冲区**）。
2. 内核接收数据后，调用返回。
3. 应用可以修改自己的 Buffer。
4. 后续设备输出使用 Kernel Buffer 中保存的内容。

这里保存的是这次写入的数据版本。写入被内核接收后，仍可能等待后续的实际磁盘传输。

</details>

#### Caching

**Caching**（**缓存**）把数据保留在较快的存储中，供后续访问复用，减少对较慢设备的访问。

例如，一些文件数据被反复读取时，内核可以从内存中的 Cache 返回数据，避免再次访问磁盘。

**Buffering 关注一次传输怎样衔接；Caching 关注已经取得的数据怎样复用。** 同一片内存可以同时承担两种用途：先接收磁盘数据，再把这些数据保留下来服务后续读取。

采用 **Write-back**（**写回**）时，内存中的 **Dirty Block**（**脏块**）可能比磁盘内容更新，需要在之后写回。

#### Spooling and Device Reservation

**Spooling**（**假脱机**）先保存完整的设备输出作业，再由系统按顺序送给设备。典型设备是一次处理一个作业的打印机。

##### Example: Printing a 10 MB File

多个应用都希望打印，其中一个应用提交了 `10 MB` 文件。

<details>
<summary>怎样避免等待打印机，并防止不同作业混在一起？</summary>

1. 各应用把输出写入独立的 **Spool File**（**假脱机文件**）。
2. 作业进入打印队列，应用可以继续执行。
3. 打印服务按作业顺序读取 Spool File。
4. 打印机按自己的速度逐页输出，完成一个作业后再处理下一个。

Spool File 通常保存在磁盘上，可以容纳较大的待打印内容。队列还能支持查看、取消和暂停作业。

**多个应用可以提交打印任务，物理打印机按完整作业依次输出。**

</details>

**Device Reservation**（**设备预留**）提供独占访问：进程申请设备，使用后释放。

例如，进程 A 占有设备 1 并等待设备 2，进程 B 占有设备 2 并等待设备 1，就可能出现 **Deadlock**（**死锁**）。设备申请与释放需要统一的顺序或协调规则。

### Error Handling, Protection, and Kernel Data Structures

#### Error Handling

I/O 可能出现设备暂时不可用、磁盘读取失败、短暂写入失败等问题。

内核需要：

- 尝试恢复可处理的错误，例如重试读取。
- 无法完成时，向应用返回错误状态或错误码。
- 把故障信息记入系统日志，供后续定位。

恢复成功后可以继续原请求；持续的硬件故障则可能导致请求失败。

#### I/O Protection

设备控制会影响整个系统，操作系统必须检查调用者是否有权访问相应设备。

专门的 I/O 指令属于 **Privileged Instruction**（**特权指令**）。应用通过 System Call 请求服务，由内核检查参数、权限和操作类型，再驱动硬件执行。

MMIO 使用普通内存访问指令，因此还必须通过内存保护，限制设备寄存器区域的映射和访问权限。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221739.png" alt="用户程序通过系统调用陷入内核、执行 I/O 并返回" loading="lazy" decoding="async" style="width: 470px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

#### Kernel Data Structures

内核需要保存 I/O 的运行状态，包括：

- **Open-File Table**（**打开文件表**）。
- 网络连接和 Character Device 的状态。
- Device-Status Table 及各设备的请求队列。
- Buffer 的分配和使用情况。
- Cache 中哪些 Block 已修改、需要写回。

##### Example: UNIX I/O Kernel Structure

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221746.png" alt="UNIX 进程级与系统级打开文件表及文件系统和网络记录中的函数指针" loading="lazy" decoding="async" style="width: 680px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>同一个 read() 接口怎样访问不同对象？</summary>

1. 应用传入 File Descriptor。
2. 内核从进程级 Open-File Table 找到系统级记录。
3. 记录指向相应对象及其操作函数。
4. 内核通过函数指针调用这个对象的具体读写实现。

File-System Record 可以包含 Inode Pointer；Networking Record 可以指向网络连接信息。两类记录都可以提供 `read/write`、`select`、`ioctl`、`close` 等操作入口。

因此，相同的 `read()` 入口可以访问普通文件、Raw Disk 或 Socket，后续处理路径由对象类型决定。

</details>

### Transforming I/O Requests to Hardware Operations

#### From File Names to Devices

文件访问需要逐步确定：**文件在哪个设备上、所需数据位于哪些块、由哪个 Device Driver 与 Controller 完成访问。**

- **MS-DOS**：路径中的 `C:` 等标识用于找到对应卷，再经设备表定位底层设备。
- **UNIX**：通过 **Mount Table**（**挂载表**）确定路径所属的文件系统及设备，再通过文件的元数据确定所需数据块。

对于 UNIX 设备对象，**Major Device Number**（**主设备号**）用于选择 Device Driver，**Minor Device Number**（**次设备号**）由 Device Driver 用于区分具体设备实例。Device Driver 最终取得 Controller 的 I/O Port Address 或 MMIO 地址。

完成寻址后，系统才能发出硬件命令，把数据读入 Buffer，再提供给请求进程。

##### Example: Reading a File from a USB Drive

应用已经打开 USB 盘上的文件，现在执行一次 Blocking `read()`。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221756.png" alt="I/O 请求生命周期中的缓存命中分支、设备驱动、控制器与中断处理路径" loading="lazy" decoding="async" style="width: 560px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>展开从 read() 到返回的完整过程</summary>

1. **提出请求**：应用调用 `read(fd, buffer, count)`，进入内核。
2. **检查并查找数据**：内核检查描述符、参数和权限，查看所需数据是否已经在 Cache 中。
3. **Cache 命中**：直接把数据复制到用户 Buffer，返回实际读取量，这次请求完成。
4. **需要设备访问**：内核建立 I/O 请求，将其放入相应设备队列，请求线程进入等待状态。
5. **交给 Device Driver**：轮到该请求时，Device Driver 准备接收区域，并把命令与参数写入 Controller。
6. **设备执行与传输**：Controller 读取存储内容，借助 DMA 等方式把数据传到内存。
7. **报告完成**：设备或 DMA Controller 发出 Interrupt，Interrupt Handler 记录状态并通知相应处理路径。
8. **完成请求**：Device Driver 确认哪项请求完成，以及是否成功，将结果交给 I/O Subsystem。
9. **交付结果并唤醒**：内核把数据或错误状态交给调用者，把等待线程放回就绪队列。
10. **返回应用**：线程再次获得 CPU 后，`read()` 返回，应用继续执行。

**Cache 命中可以直接完成；需要物理 I/O 时，才经过设备排队、传输和完成通知。**

</details>

### STREAMS

#### STREAMS Structure

**STREAMS** 是 UNIX System V 的模块化 I/O 框架。一个 **STREAM**（**流**）为用户进程和设备提供 **Full-Duplex**（**全双工**）通信通道。

它包含三个部分：

- **Stream Head**（**流首**）：连接用户进程。
- 零个或多个 **Stream Module**（**流模块**）：处理经过的数据和控制消息。
- **Driver End**（**驱动端**）：连接实际设备，处理设备操作和 Interrupt。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221802.png" alt="STREAMS 的流头、两级模块、驱动端以及读写队列" loading="lazy" decoding="async" style="width: 520px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

各部分都有一对队列：

- **Read Queue**（**读队列**）：数据从设备向用户进程传递。
- **Write Queue**（**写队列**）：数据从用户进程向设备传递。

相邻模块通过 **Message Passing**（**消息传递**）交换数据。功能可以按需要组合，便于逐步增加 Device Driver 或网络协议的处理能力。

#### Message Flow and Flow Control

用户可以用 `write()`、`putmsg()` 向 STREAM 写入数据或消息，也可以用 `read()`、`getmsg()` 读取。`putmsg/getmsg` 可以保留消息边界和控制信息。

**Flow Control**（**流量控制**）根据下游 Queue 的空间决定是否继续接收消息。下游处理较慢时，先在 Queue 中暂存，避免不断压入数据造成溢出。

内部消息可以逐层异步处理；用户从 Stream Head 读取时，仍可能等待数据到达，写入时也可能等待 Queue 腾出空间。

##### Example: Adding a Stream Module

<details>
<summary>怎样增加输入编辑或网络过滤功能？</summary>

对于键盘输入，可以在 STREAM 中加入处理行编辑的 Module，让它先处理 Backspace 等输入，再把整理后的数据交给上层。

对于网络输入，可以组合多个 Module：分别检查报文信息、协议或连接信息，并决定放行、记录或丢弃。

Module 可以通过 `ioctl()` 等接口加入 STREAM。各模块遵守相邻 Queue 之间的消息接口，就能组合出不同的处理流程。

</details>

## I/O Performance

### Where I/O Overhead Comes From

I/O 除了设备传输时间，还会消耗系统资源：

- CPU 执行 Device Driver、协议处理和内核 I/O 代码。
- Interrupt 的现场保存、处理和恢复。
- 线程阻塞与唤醒带来的调度，以及 **Context Switch**（**上下文切换**）。
- 设备、Kernel Buffer、**User Buffer**（**用户缓冲区**）之间的数据复制。
- 数据传输对 Memory Bus 和内存带宽的占用。

小请求也有固定处理开销。因此，传输的数据量很少，CPU 的工作量仍可能很大。

#### Example: Sending One Character to Another Computer

远程登录时，用户敲下一个字符，这个字符怎样到达另一台计算机？

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221808.png" alt="两台主机间通信的收发路径、驱动程序、内核及上下文切换" loading="lazy" decoding="async" style="width: 580px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

<details>
<summary>展开字符的传递过程</summary>

**发送端：**

1. 键盘产生输入，引发 Interrupt。
2. Keyboard Driver 和内核处理字符，将其交给用户程序。
3. 用户程序调用网络发送接口，再次进入内核。
4. 协议处理代码组织数据，Network Driver 把数据交给网络设备。
5. 网络设备发送数据，并报告相应完成状态。

**接收端：**

1. 网络设备收到数据，发出 Interrupt。
2. Network Driver 和内核处理数据，将其交给网络服务进程。
3. 服务进程找到对应的远程登录会话，把字符交给该会话的处理程序。
4. 如果需要回显，还要沿反方向把字符传回发送端。

一个字符也会经过多层处理、数据复制和执行状态变化。网络请求很多时，这些固定开销会累积起来。

</details>

### Improving I/O Performance

1. **减少 Context Switch**：合并请求，减少不必要的线程唤醒与跨层交互。
2. **减少数据复制**：避免数据在多个中间 Buffer 之间反复搬运。
3. **减少 Interrupt 次数**：采用较大的批量传输、智能 Controller；事件密集时可以使用 Polling。
4. **使用 DMA**：把连续数据搬运交给硬件，使 CPU 计算与 I/O 重叠。
5. **平衡系统吞吐量**：协调 CPU、内存、Bus 和设备速度，避免其中一个部件成为瓶颈。

Polling 与 Interrupts 可以结合使用：设备活动稀疏时，通过 Interrupt 唤起处理；进入持续高负载后，集中 Polling 并批量处理数据，减少重复通知的开销。

#### Device-Functionality Progression

一个新的 I/O 功能可以逐步从应用层移到 Kernel、Device Driver、Controller 或设备硬件中。

<img src="https://lazysheep-tuchuang-1345706147.cos.ap-shanghai.myqcloud.com/blog/20261209221818.png" alt="设备功能从应用到设备的五个层次，以及效率、开发成本与灵活性的变化" loading="lazy" decoding="async" style="width: 700px; max-width: 100%; height: auto; display: block; margin: 0 auto;" />

**Application Code**：实现和调试方便，修改灵活；访问设备需要经过 System Call 和多层处理，开销可能较大。

**Kernel / Device-Driver Code**：可以使用内核已有的数据结构与调度机制，减少跨边界开销；开发和调试要求更高，错误影响范围也更大。

**Controller / Device Hardware**：把稳定的功能交给专用硬件，可以与 CPU 并行执行；修改困难、开发成本较高，功能灵活性降低。

选择放在哪一层，需要同时考虑性能、开发成本和后续修改需求。常见过程是先在应用层验证功能，再把成熟、频繁使用的部分逐步下移。
