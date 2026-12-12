# Operating Systems

## 1. 操作系统的介绍说明
- 操作系统（OS,Operation System）：操作系统是配置在计算机硬件上的第一层软件，是对硬件系统的首次扩充。其主要作用是管理好这些设备，提高它们的利用率和系统的吞吐量，并为用户和应用程序提供一个简单接口，便于用户使用。
- 操作系统本身也是代码编写出来的，所以也是软件。从这里我们就可以看出来，同样都是软件，操作系统可以直接控制硬件，而应用程序不能直接控制硬件，必须要通过操作系统来间接使用硬件资源。
### 1.1 操作系统的作用和功能
- 关键功能：控制CPU和内存
- 服务功能：应用程序可以通过这些服务实现各种功能
- 设备驱动：控制外设工作
## 2. 学习开发操作系统的环境
-
	- C语言的编译器：gcc
-
	- 汇编语言的编译器：NASM
-
	- 虚拟机管理器：VirtualBox 7.0.2
-
	- Linux版本：CentOS 7
### 2.1 配置虚拟机
- 选中想要读取的DVD镜像
  
  ![](../../assets/operating-systems/001_1702427588015-b7a8264e-8ed6-43b4-89f5-3c8d969302d6.png)
  
- 以此点next点到底
  
  ![](../../assets/operating-systems/002_1702427592258-2accceb1-79d4-4cf8-8d27-413413467555.png)
  
  ![](../../assets/operating-systems/003_1702427595714-0d94f41e-a619-4eab-baff-c09279e6bfa0.png)
  ![](../../assets/operating-systems/004_1702427599253-db909626-fc41-44a2-a5a5-a393ce833394.png)
### 2.2 解决虚拟机和宿主机之间的网络问题
- 因为我进去的时候使用的是自己的账户，所以首先需要在终端切换账户，切换到root账户
- 使用sudo或者sudo -i的命令切换
- 使用cd /etc/sysconfig/network-scripts 进入到/etc/sysconfig/network-scripts的文件夹下
- 使用ls命令，查看本文件夹下的文件。找到ifcfg-enp0s3这个文件，然后将里面的ONBOOT的值从no改为yes，保存退出
- 使用systemctl restart network命令重启网卡，然后ping www.baidu.com 就可以ping通了，使用宿主网络了。
  
  ![](../../assets/operating-systems/005_1702427625517-18de444e-77be-43db-9495-7956f62ff401.png)
  
  ![](../../assets/operating-systems/006_1702427630501-7ea5a0b3-4c09-4367-b5d4-6bd14ee41c1d.png)
### 2.3 在centOS中下载NASM
- NASM是什么？
	- Netwide Assembler （简称 NASM）是一款基于x86架构的汇编与反汇编软件。它可以用来编写16位（8086、80286等）、32位（IA-32）和64位（x86_64）的程序。 NASM被认为是Linux平台上最受欢迎的汇编工具之一。
- 在centOS环境下安装NASM
	- 使用yum install nasm命令来进行下载NASM
	  
	  ![](../../assets/operating-systems/007_1702427643735-18c85801-c8df-4eb2-8f1e-9b32d1bc44d3.png)
	  
- 如何使用NASM？
	- 使用 touch hello.asm 命令创建hello.asm 文件
	- 使用 gedit hello.asm 命令来编辑hello.asm 文件，具体代码如下
	- 使用 nasm -f elf64 hello.asm 命令来进行文件的编译，elf64表示的是64位系统
	- ld -s -o hello hello.o 链接
	- ./hello 运行
	  
	  ```
	  section .data
	  hello:     db 'Hello world!',10    ; 'Hello world!' plus a linefeed character
	  helloLen:  equ $-hello             ; Length of the 'Hello world!' string
	                                    ; (I'll explain soon)
	  
	  section .text
	  global _start
	  
	  _start:
	  mov eax,4            ; The system call for write (sys_write)
	  mov ebx,1            ; File descriptor 1 - standard output
	  mov ecx,hello        ; Put the offset of hello in ecx
	  mov edx,helloLen     ; helloLen is a constant, so we don't need to say
	                      ;  mov edx,[helloLen] to get it's actual value
	  int 80h              ; Call the kernel
	  
	  mov eax,1            ; The system call for exit (sys_exit)
	  mov ebx,0            ; Exit with return code of 0 (no error)
	  int 80h
	  ```
### 2.4 实现虚拟机和主机之间的拖拽和复制黏贴
- 在自动安装virtualbox的扩展包的时候，一直装不上，报 modprobe vboxguest failed 错误。后来经过确认，应该是kernel内核版本上的问题。
- 通过使用以下的语句来实现kernel-devel和kernel版本一致
  
  ```
  # yum install -y kernel-devel gcc //安装kernel-devel和gcc编译工具链
  # yum -y upgrade kernel kernel-devel //更新kernel和kernel-devel到最新版本
  # reboot //重启，重启时，选择最新版本的内核启动
  ```
- 具体关于如何在virtualbox中设置，可以通过百度来解决问题。
### 2.5 在Linux环境下安装bochs
#### 2.5.1 Bochs介绍
- 简单来说bochs是一个模拟器，能够完整的模拟一台计算机。详细来讲bochs是X86硬件平台的开源模拟器，完全可以通过软件来给我们提供各种所需的硬件资源。
- 和bochs类似的虚拟机软件还有我们常用的VMware、Virtuabox，但区别也是明显的。bochs是完全依靠软件来模拟整个环境的：从启动到重启包括PC的外设键盘、鼠标、磁盘以及网卡等，全部都是由软件来模拟的，而其余软件则不然(部分依赖于硬件)。
- 个人是按照书上的建议，首先使用virtualbox安装了centos7的一个虚拟机，然后再在虚拟机上安装bochs这样的一款模拟器。发现最大的好处就是，bochs可以通过配置文件来模拟一个虚拟机，而不是一个软件。
#### 2.5.2 安装方法
-
	- 下载bochs的安装包
	- [https://sourceforge.net/projects/bochs/files/bochs/](https://sourceforge.net/projects/bochs/files/bochs/) 下载网址
	- 个人下载的是2.6.8 （因为网上有教程）
-
	- 使用 tar zxvf XXXX（包名）来解压相关文件
-
	- cd到这个文件夹下面，使用命令进行配置
	  
	  ```
	  ./configure --with-x11 --with-x --enable-debugger --enable-disasm --enable-all-optimizations --enable-readline --enable-long-phy-address --enable-ltdl-install --enable-idle-hack --enable-a20-pin --enable-x86-64 --enable-smp --enable-cpu-level=6 --enable-large-ramfile --enable-repeat-speedups --enable-fast-function-calls  --enable-handlers-chaining  --enable-trace-linking --enable-configurable-msrs --enable-show-ips --enable-cpp --enable-debugger-gui --enable-iodebug --enable-logging --enable-assert-checks --enable-fpu --enable-vmx=2 --enable-svm --enable-3dnow --enable-alignment-check  --enable-monitor-mwait --enable-avx  --enable-evex --enable-x86-debugger --enable-pci --enable-usb --enable-voodoo
	  ```
-
	- 使用命令 make 进行编译
	- 编译的时候，会遇到这样的错误：
	- make: *** No rule to make target 'misc/bximage.cc', needed by 'misc/bximage.o'. Stop.
	- 在终端中输入如下命令即可
	  
	  ```
	  cp misc/bximage.cpp misc/bximage.cc
	  cp iodev/hdimage/hdimage.cpp iodev/hdimage/hdimage.cc
	  cp iodev/hdimage/vmware3.cpp iodev/hdimage/vmware3.cc
	  cp iodev/hdimage/vmware4.cpp iodev/hdimage/vmware4.cc
	  cp iodev/hdimage/vpc-img.cpp iodev/hdimage/vpc-img.cc
	  cp iodev/hdimage/vbox.cpp iodev/hdimage/vbox.cc
	  ```
-
	- 接下来就是安装的过程 sudo make install
-
	- 检查bochs命令是否生效。使用type bochs。如果输出地址，那就是生效了。
#### 2.5.3 使用方法
-
	- 为了更好使用bochs，创建一个配置文件，我将其命名为bochsrc。这个文件名字可以是任何名字，只为了方便自己识别。其内容如下：
	  
	  ```
	  plugin_ctrl: unmapped=1, biosdev=1, speaker=1, extfpuirq=1, parallel=1, serial=1, iodebug=1
	  config_interface: textconfig
	  #使用GUI调试
	  display_library: x, options="gui_debug"
	  cpu: model=core2_penryn_t9600, count=1, ips=50000000, reset_on_triple_fault=1, ignore_bad_msrs=1, msrs="msrs.def"
	  cpu: cpuid_limit_winnt=0
	  cpuid: x86_64=1, mmx=1, sep=1, simd=sse4_2, apic=xapic, aes=1, movbe=1, xsave=1
	  cpuid: family=6, model=0x1a, stepping=5
	  romimage: file=$BXSHARE/BIOS-bochs-latest
	  vgaromimage: file=$BXSHARE/VGABIOS-lgpl-latest
	  vga: extension=vbe, update_freq=5
	  keyboard: type=mf, serial_delay=250, paste_delay=100000, user_shortcut=none
	  mouse: type=ps2, enabled=0, toggle=ctrl+mbutton
	  pci: enabled=1, chipset=i440fx
	  clock: sync=none, time0=local, rtc_sync=0
	  private_colormap: enabled=0
	  
	  #软盘启动的配置，a.img为软盘名
	  floppya: type=1_44, 1_44=a.img, status=inserted, write_protected=0
	  
	  ata0: enabled=1, ioaddr1=0x1f0, ioaddr2=0x3f0, irq=14
	  ata1: enabled=0, ioaddr1=0x170, ioaddr2=0x370, irq=15
	  ata2: enabled=0, ioaddr1=0x1e8, ioaddr2=0x3e0, irq=11
	  ata3: enabled=0, ioaddr1=0x168, ioaddr2=0x360, irq=9
	  
	  # 硬盘启动配置，a.img为硬盘名，根据硬盘大小不同需改变后三个参数的值
	  #ata0-master: type=disk, mode=flat, path=a.img, cylinders=130, heads=16, spt=63
	  #ata0-slave: type=none
	  #ata0-master: type=none
	  #ata1-slave: type=none
	  
	  # 软盘启动/硬盘启动
	  boot: floppy
	  # boot: disk
	  
	  floppy_bootsig_check: disabled=0
	  log: -
	  logprefix: %t%e%d
	  panic: action=ask
	  error: action=report
	  info: action=report
	  debug: action=ignore
	  debugger_log: -
	  com1: enabled=1, mode=null
	  com2: enabled=0
	  com3: enabled=0
	  com4: enabled=0
	  parport1: enabled=1, file=none
	  parport2: enabled=0
	  speaker: enabled=1, mode=system
	  magic_break: enabled=0
	  print_timestamps: enabled=0
	  port_e9_hack: enabled=0
	  megs: 2048
	  ```
- 在使用上面这一段的配置方案的时候，我自己出现了问题，那就是启动不了GUI界面。我们只需要**将使用GUI调试的那一段注掉即可**。
-
	- 编写一个测试的汇编语言文件test.S
	  
	  ```
	  org 0x7c00
	  
	  mov cx, 19
	  mov bx, 0x0007
	  mov bp, msg
	  mov ax, 0x1301
	  int 0x10
	  
	  loop:
	  jmp loop
	  
	  msg:
	  db 13, 10
	  db "This is a test!"
	  db 13, 10
	  ```
-
	- 使用命令 nasm test.s -o test.bin 编译文件
-
	- 利用bximage创建一个软盘镜像。bximage是安装bochs时顺带安装的软件。
	  
	  ![](../../assets/operating-systems/008_1702427669198-65def5d3-0ab8-494d-bea6-a737cccb6ac9.png)
-
	- 将编译完成文件导入到镜像中：dd if=test.bin of=a.img bs=512 count=1 conv=notrunc
-
	- 使用配置文件，启动bochs虚拟机 bochs -f bochsrc
## 3. 学习操作系统之旅
### 3.1 MBR
#### 3.1.1 MBR介绍
- MBR（Main Boot Record）主引导记录是位于磁盘最前边的一段引导代码，由磁盘操作系统（DOS）在对磁盘初始化时产生，负责磁盘操作系统（DOS）对磁盘进行读写时磁盘分区合法性的检查以及磁盘分区引导信息的定位。
- 包含MRB主引导记录的扇区称为主引导扇区。
- 由于这一扇区承担有不同于磁盘上其他普通存储空间的特殊管理职能，作为管理整个磁盘存储空间的一个特殊存储空间，它不属于磁盘上的任何分区，因而分区内的格式化命令不能清除MBR主引导记录的任何信息。
- 主引导扇区占512个字节。
- 主引导扇区由三个部分组成：
	- 1.主引导记录（MBR）（占446个字节）
		- 它可在FDISK程序中找到，它用于硬盘启动时将系统控制转给用户指定的并在分区表中登记了的某个操作系统。
	- 2.磁盘分区表（DPT）（DiskPartitionTable）（占64个字节）
		- 它由四个分区表项组成，它说明磁盘上的分区情况，其内容由磁盘介质及用户在使用FDISK程序定义分区时决定。
	- 3.结束标志（占2个字节）
		- 它的值为AA55（十六进制），存储时低位在前，高位在后（小端存储），即顺看是55AA（十六进制）。
#### 3.1.2 写一个简单的MBR
  
  ```
  ;主引导程序MBR
  ;---------------------------
  SECTION MBR vstart=0x7c00
  mov ax,cs
  mov ds,ax
  mov es,ax
  mov ss,ax
  mov fs,ax
  mov sp,0x7c00
  
  ; 清屏利用0x600号功能，上卷全部行，则可清屏
  ;---------------------------
  ; INT 0x10 功能号：0x600 功能描述：上卷窗口
  mov ax,0x600
  mov bx,0x700
  mov cx,0
  mov dx,0x184f
  int 0x10
  
  mov ah,3
  mov bh,0
  int 0x10
  
  mov ax,message
  mov bp,ax
  mov cx,5
  mov ax,0x1301
  mov bx,0x2
  int 0x10
  jmp $
  message db "1 MBR"
  times 510-($-$$) db 0
  db 0x55,0xaa
  ```
- 使用nasm命令进行编译以后，再使用dd命令将文件流放入到镜像文件中去。启动虚拟机，然后就能看到MBR的效果了。
### 3.2 CPU的实模式
#### 3.2.1 CPU的实模式介绍
- 实模式是相对于保护模式的叫法。指的是8086CPU的工作环境，工作方式，工作状态。
- 实模式出现于早起8088CPU时期。当时由于CPU的性能有限，一共只有20位地址线（所以地址空间只有1MB），以及8个16位的通用寄存器，以及4个16位的段寄存器。所以为了能够通过这些16位的寄存器去构成20位的主存地址，必须采用一种特殊的方式。当某个指令想要访问某个内存地址时，它通常需要用下面的这种格式来表示：（段基址：段偏移量）
- 其中第一个字段是段基址，它的值是由段寄存器提供的（一般来说，段寄存器有6种，分别为cs，ds，ss，es，fs，gs）
- 第二个字段是段内偏移量，代表我们要访问的这个内存地址距离这个段基址的偏移。它的值就是由通用寄存器来提供的，所以也是16位。CPU采用段基址左移4位加段内偏移量的方式来组成20位的地址：物理地址=段基址<<4+段内偏移
- 所以假设段寄存器中的值是0xff00，段偏移量为0x0110。则这个地址对应的真实物理地址是：
	- 0xff00<<4+0x0110=0xff110
- 由上面的介绍可见，实模式的”实“更多地体现在其地址是真实的物理地址。
- 在实模式下， 用户程序和操作系统可以说是同一特权的程序， 因为实模式下没有特权级, 它处处和操作系统平起平坐, 所以可以执行一些具有破坏性的指令。程序可以随意修改自己的段基址， 这样便在 1MB 的内存空间内不受阻拦， 可以随意访问任意物理内存，包括访问操作系统所在的内存数据这就给程序员开放了无限的自由， 程序员访问内存可以说是指哪打哪。由于完全没有保护性可言， 用户程序甚至可以盖操作系统在内存中的映像， 整个计算机世界的和平全靠程序员的心情。
#### 3.2.2 完善MBR
- 让你的MBR完善起来，操作显卡和硬盘
  
  ```
  ; 主引导程序
  ; -----------------------------------
  %include "boot.inc"
  SECTION MBR vstart=0x7c00
  mov ax,cs
  mov ds,ax
  mov es,ax
  mov ss,ax
  mov fs,ax
  mov sp,0x7c00
  mov ax,0xb800
  mov gs,ax
  
  ; 清屏利用0x600号功能，上卷全部行，则可清屏
  ; -----------------------------------
  ; INT 0x10 功能号：0x600 功能描述：上卷窗口
  ; 输入：
  ; AH 功能号=0x06
  ; AL=上卷的行数（如果为0，表示全部）
  ; BH=上卷行属性
  ;(CL,CH)=窗口左上角的（X，Y）的位置
  ;(DL,DH)=窗口右下角的（X，Y）的位置
  mov ax,0x600
  mov bx,0x700
  mov cx,0		;左上角：（0，0）
  mov dx,0x184f	;右下角：（80，25）
  ;因为VGA文本模式中，一行只能容纳80个字符，共25行
  int 0x10
  
  mov byte [gs:0x00],'1'
  mov byte [gs:0x01],0xA4
  
  mov byte [gs:0x02],' '
  mov byte [gs:0x03],0xA4
  
  mov byte [gs:0x04],'M'
  mov byte [gs:0x05],0xA4
  
  mov byte [gs:0x06],'B'
  mov byte [gs:0x07],0xA4
  
  mov byte [gs:0x08],'R'
  mov byte [gs:0x09],0xA4
  
  mov eax,LOADER_START_SECTOR
  mov bx,LOADER_BASE_ADDR
  mov cx,1
  call rd_disk_m_16
  
  jmp LOADER_BASE_ADDR
  ; -----------------------------------
  ; 功能：读取硬盘的n个扇区
  rd_disk_m_16:
  ; -----------------------------------
  mov esi,eax
  mov di,cx
  ; 读写硬盘：
  ; 第一步：设置要读取的扇区数
  mov dx,0x1f2
  mov al,cl
  out dx,al
  
  mov eax,esi
  ; 第二步：将LBA地址存入0x1f3 - 0x1f6
  
  ; LBA地址7 - 0 位写入端口0x1f3
  mov dx,0x1f3
  out dx,al
  
  ; LBA地址15 - 8 位写入端口0x1f4
  mov cl,8
  shr eax,cl
  mov dx,0x1f4
  out dx,al
  
  ; LBA地址23 - 16 位写入端口0x1f5
  shr eax,cl
  mov dx,0x1f5
  out dx,al
  
  shr eax,cl
  and al,0x0f		;lba第24 - 27 位
  or al,0xe0		;设置 7 - 4 位为1110，表示lba模式
  mov dx,0x1f6
  out dx,al
  
  ; 第三步：向0x1f7 端口写入读命令，0x20
  mov dx,0x1f7
  mov al,0x20
  out dx,al
  
  ; 第四步：检测硬盘状态
   .not_ready:
  nop
  in al,dx
  and al,0x88
  cmp  al,0x08
  jnz .not_ready
  
  ; 第五步：从 0x1f0 端口读数据
  mov ax,di
  mov dx,256
  mul dx
  mov cx,ax
  
  mov dx,0x1f0
   .go_on_read:
  in ax,dx
  mov [bx],ax
  add bx,2
  loop .go_on_read
  ret
  
   times 510-($-$$) db 0
   db 0x55,0xaa
  ```
- boot.inc文件的内容
  
  ```
  ;----------- loader和kernel --------------
  LOADER_BASE_ADDR equ 0x900
  LOADER_START_SECTOR equ 0x2
  ```
- MBR完善之后，还不能执行。可以编译一下，但是呢，一旦执行会出问题，CPU会占满。因为这时候内核加载器还没搞定。
### 3.3 CPU的保护模式
#### 3.3.1 浅谈保护模式
- CPU有两种工作模式：实模式和保护模式，开始CPU是工作在实模式下的，经过某种机制后，才进入保护模式
- 保护模式下，CPU有着巨大的寻址能力，并为强大的32位操作系统提供了更好的硬件保障
- 8086 是 16 位的CPU，用"段: 偏移"这种方法可以达到1MB的寻址能力
- 相对于实模式，保护模式就是对于一些寄存器加以保护，不让程序员直接操作。
#### 3.3.2 启动保护模式并在保护模式下打印
- mbr.S
	- 相对于上面的代码，因为这次的修改，会使loader加载器的大小超过512个字节，因此，需要扩大扫描的扇区。将扇区的扫描数扩大到4。
	  
	  ```
	  mov eax,LOADER_START_SECTOR
	  mov bx,LOADER_BASE_ADDR
	  mov cx,4
	  call rd_disk_m_16
	  ```
- boot.inc文件
  
  ```
  ;----------------------- loader and kernel -----------------------
  
  LOADER_BASE_ADDR equ 0x900
  LOADER_START_SECTOR equ 0x2  
  ;--------------------------- gdt描述符属性 ------------------------
  DESC_G_4K equ  1_00000000000000000000000b     ; 23
  DESC_D_32 equ   1_0000000000000000000000b      ; 22
  DESC_L equ       0_000000000000000000000b       ; 21
  ; 64位代码标记，此处标记为0便可
  DESC_AVL equ      0_00000000000000000000b   ; cpu不用此位，暂置为0   ; 20
  DESC_LIMIT_CODE2 equ  1111_0000000000000000b                   ; 16-19
  DESC_LIMIT_DATA2 equ  DESC_LIMIT_CODE2
  DESC_LIMIT_VIDEO2 equ 0000_0000000000000000b                    ; 16-19
  DESC_P equ     1_000000000000000b                ; 15
  DESC_DPL_0 equ  00_0000000000000b             ; 13-14
  DESC_DPL_1 equ  01_0000000000000b
  DESC_DPL_2 equ  10_0000000000000b
  DESC_DPL_3 equ  11_0000000000000b
  DESC_S_CODE equ   1_000000000000b            ; 12
  DESC_S_DATA equ  DESC_S_CODE
  DESC_S_sys equ    0_000000000000b               ; 12
  DESC_TYPE_CODE equ 1000_00000000b            ; 8-11
  ; x=1,r=0,c=0,a=0 代码段是可执行的，非一致性，不可读，已访问位a清0
  
  DESC_TYPE_DATA equ 0010_00000000b            ; 8-11
  ; x=0,w=1,e=0,a=0 代码断不可执行，向上扩展的，可写，已访问为a清0
  
  DESC_CODE_HIGH4 equ  (0x00 << 24) + DESC_G_4K + DESC_D_32 + DESC_L + DESC_AVL + DESC_LIMIT_CODE2 + DESC_P + DESC_DPL_0 + DESC_S_CODE + DESC_TYPE_CODE + 0x00
  
  DESC_DATA_HIGH4 equ  (0x00 << 24) + DESC_G_4K + DESC_D_32 + DESC_L + DESC_AVL + DESC_LIMIT_DATA2 + DESC_P + DESC_DPL_0 + DESC_S_DATA + DESC_TYPE_DATA + 0x00
  
  DESC_VIDEO_HIGH4 equ (0x00 << 24) + DESC_G_4K + DESC_D_32 + DESC_L + DESC_AVL + DESC_LIMIT_VIDEO2 + DESC_P + DESC_DPL_0 + DESC_S_DATA + DESC_TYPE_DATA + 0x0b
  
  ;--------------------------- 选择子属性 ------------------------
  RPL0 equ 00b
  RPL1 equ 01b
  RPL2 equ 10b
  RPL3 equ 11b
  TI_GDT equ 000b
  TI_LDT equ 100b
  ```
- loader.S
  
  ```
  %include "boot.inc"
  section loader vstart=LOADER_BASE_ADDR
  LOADER_STACK_TOP equ LOADER_BASE_ADDR
  jmp loader_start
  
  ; 构建gdt及其内部描述符
  GDT_BASE: dd 0x00000000
          dd 0x00000000
  
  CODE_DESC: dd 0x0000FFFF
           dd DESC_CODE_HIGH4
  
  DATA_STACK_DESC: dd 0x0000FFFF
                 dd DESC_DATA_HIGH4
  
  VIDEO_DESC: dd 0x80000007     ; limit=(0xbffff-0xb8000)/4k =0x7
            dd DESC_VIDEO_HIGH4 ; 此时dpl为0
  
  GDT_SIZE equ $ - GDT_BASE
  GDT_LIMIT equ GDT_SIZE - 1
  times 60 dq 0          ; 此处预留60个描述符的空位
  SELECTOR_CODE equ (0x0001 << 3) + TI_GDT + RPL0   ; 相当于（CODE_DESC - GDT_BASE)/8 + TI_GDT + RPL0
  SELECTOR_DATA equ (0x0002 << 3) + TI_GDT + RPL0
  SELECTOR_VIDEO equ (0x0003 << 3) + TI_GDT + RPL0
  
  ; 以下所gdt 的指针，前2个字节所gdt界限，后4字节的gdt起始地址
  
  gdt_ptr dw GDT_LIMIT
        dd GDT_BASE
  loadermsg db '2 loader in real.'
  
  loader_start:
  
  ;--------------------------------------------------------------------------------------------------
  ; INT 0x10   功能号：0x13   功能描述符：打印字母
  ;--------------------------------------------------------------------------------------------------
  ; 输入：
  ; AH 子功能号=13H
  ; BH = 页码
  ; BL = 属性（若 AL = 00H 或 01H）
  ; CX = 字符串长度
  ; (DH、DL) = 坐标（行、列）
  ; ES:BP = 字符串地址
  ; AL = 显示输出方式
  ;    0————字符串中只含显示字符，其显示属性在BL中
  ;         显示后，光标位置不变
  ;    1————字符串中
  ;
  ;    2————
  ;    3————
  ; 无返回值
  mov  sp, LOADER_BASE_ADDR
  mov  bp, loadermsg                           ; ES：BP = 字符串地址
  mov  cx, 17                                  ; CX = 字符串长度
  mov  ax, 0x1301                          ; AH=13, AL=01
  mov  bx, 0x001f     ; 页号为0 蓝底粉红字
  mov  dx, 0x1800
  int  0x10           ; 10h 号中断
  
  ;----------------------------------------准备进入保护模式-----------------------------------------------
  ; 1 打开A20
  ; 2 加载gdt
  ; 3 将cr0的pe位置1
  
  ;-----------------------打开A20---------------------------
  in al,0x92
  or al,0000_0010b
  out 0x92,al
  
  ;------------------------加载GDT--------------------------
  lgdt [gdt_ptr]
  
  ;----------------------将cr0第0位置1-----------------------
  mov eax, cr0
  or eax, 0x00000001
  mov cr0, eax
  
  ;mov byte [gs:160], 'P'
  
  jmp dword SELECTOR_CODE:p_mode_start      ; 刷新流水线
  
  [bits 32]
  p_mode_start:
    mov ax, SELECTOR_DATA
    mov ds, ax
    mov es, ax
    mov ss, ax
    mov esp, LOADER_STACK_TOP
    mov ax, SELECTOR_VIDEO
    mov gs, ax
  
    mov byte [gs:160], 'P'
  
    jmp $
  ```
#### 3.3.3 流水线和处理器微架构介绍
- 流水线：流水线的个人理解就是将CPU的各个阶段，也就是取指令、编译、执行分开，分为三个阶段，相互独立；然后就可以在同时进行三个操作。遇到jmp这样的指令的时候还需要清空整条流水线。
#### 3.3.4 获取物理内存
- 在操作系统中，CPU是不会直接与外设或者其他设备进行沟通，与这些低速设备沟通都是通过内存的，因此，我们需要知道内存的大小。
- 获取物理内存的方法还是使用BIOS的0x15的功能。
	- EAX=0xE820 遍历主机上全部内存
	- AX=0xE801 分别检测低15MB和16MB-4GB的内存，最大支持4GB
	- AH=0x88 最多检测64MB内存，实际内存超过此容量也按照64MB返回。
- 获取物理内存的loader的编写：
  
  ```
  %include "boot.inc"
  section loader vstart=LOADER_BASE_ADDR
  LOADER_STACK_TOP equ LOADER_BASE_ADDR	;保护模式下的栈
  
  ;构建 gdt 及其内部的描述符
  GDT_BASE: dd 0x00000000		;GDT的第0个段不可用
    dd 0x00000000
  ; 定义了三个有用的段描述符
  CODE_DESC: dd 0x0000FFFF	;段描述符的低4字节,其中的低2字节是段长度 FFFF,高2字节是段基址 0000,
    dd DESC_CODE_HIGH4	;代码段的高四节,已经定义好了
  
  DATA_STACK_DESC: dd 0x0000FFFF	;数据段和栈段的段描述符
     dd DESC_DATA_HIGH4
  ;显存段描述符,0xb8000~0xbffff是用于文本模式的显示内存,段基址:0x8000 长度 0007
  VIDEO_DESC:	  dd 0x80000007		;limit=(0xbffff-0xb8000)/4k = 0x7	4k是段粒度
    dd DESC_VIDEO_HIGH4	;此时dpl为0
  
  GDT_SIZE equ $ - GDT_BASE	;19~20 获取GDT的大小,为加载GDT做准备
  GDT_LIMIT equ GDT_SIZE - 1
  times 60 dq 0			;此处预留60个描述符的空位,为了将来往GDT中添加其它描述符,提前保留空间
  SELECTOR_CODE equ (0x0001<<3) + TI_GDT + RPL0	;相当于(CODE_DESC - GDT_BASE)/8 + TI_GDT + RPL0,构建代码段的段选择子,段描述符+TI+PRL
  SELECTOR_DATA equ (0x0002<<3) + TI_GDT + RPL0	;同上
  SELECTOR_VIDEO equ (0x0003<<3) + TI_GDT + RPL0	;同上
  ;total_mem_bytes用于保存内存容量,以字节为单位,此位置比较好记
  ;当前偏移 loader.bin 文件头0x200字节 loader.bin的加载地址是0x900	4个段描述符的定义 32 dq了60个 480 = 512 = 0x200
  ;故total_mem_bytes内存中的地址是0xb00 将来在内核咱们会引用此地址
  total_mem_bytes dd 0		;存储获取到的内存容量
  ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
  
  ;以下是gdt的指针,前2字节是gdt界限,后四字节是gdt起始地址
  gdt_ptr dw GDT_LIMIT		;定义GDT的指针.前16位,是GDT以字节为单位的长度,也就是GDT大小减1
  dd GDT_BASE		;GDT的起始位置
  
  ;人工对齐:total_mem_bytes 4+gdt_ptr 6+ards_buf 244+ards_nr2,共256字节
  ards_buf times 244 db 0
  ards_nr dw 0			;用于记录ARDS结构体数量,每执行一次中断就会获得一个ards结构的数据
  
  loader_start:
  
  ;int 15h eax = 0000E820h,edx = 534D4150h('SMAP')获取内存布局
  
  xor ebx,ebx			;第一次调用ebx要为0
  mov edx,0x543d4150		;edx只赋值一次,循环体中不改变
  mov di,ards_buf			;ards结构缓冲区,es:di,BIOS将获取到的内存信息写到此寄存器指向的内存,每次都以ARDS格式返回
  .e820_mem_get_loop:			;循环获取每个ARDS内存范围描述结构
  mov eax,0x0000e820		;子功能号,eax用来指定子功能号,每次执行 int 0x15后,eax值会变为0x534d4150
  mov ecx,20			;ARDS结构的字节大小,ARDS地址范围描述符是20字节
  int 0x15
  jc .e820_failed_so_try_e801	;若cf位为1啧有错误发生,尝试0xe801子功能
  add di,cx			;使di增加20字节指向缓冲区中新ARDS结构位置
  inc word [ards_nr]		;记录ARDS数量
  cmp ebx,0			;ebx存放后续值,下一个ARDS的地址,在cf为0的情况下,若ebx为0,表示这是最后一个ARDS结构
  jnz .e820_mem_get_loop
  
  ;在只有ards结构中,找出(base_add_low + length_low)的最大值,即内存大小
  mov cx,[ards_nr]		;遍历每一个ARDS结构体,循环次数是ARDS的数量
  mov ebx,ards_buf
  xor edx,edx			;edx为最大的内存容量,在此先清0
  .find_max_mem_area:			;无需判断type是否为1,最大内存块一定是可被使用的
  mov eax,[ebx]			;base_add_low
  add eax,[ebx+8]			;length_low
  add ebx,20			;指向缓冲区中下一个ARDS结构
  cmp edx,eax			;冒泡排序,找出最大,edx寄存器始终是最大的内存容量
  jge .next_ards
  mov edx,eax
  .next_ards:
  loop .find_max_mem_area
  jmp .mem_get_ok
  
  ;-----------	int 15h ax = E801h 获取内存大小,最大支持4G -------------------
  ; 返回后,ax cx 值一样,以KB为单位,bx dx 值都一样,以64KB为单位
  ; 在ax和cx寄存器中为低16MB,在bx和dx寄存器中为16Mb到4GB
  .e820_failed_so_try_e801:
  mov ax,0xe801			;功能号
  int 0x15
  jc .e801_failed_so_try88	;若当前e801方法失败,就尝试0x88方法
  
  ;1. 先算出低15MB的内存,ax和cx中是以KB为单位的内存数量,将其转化成以byte为单位
  mov cx,0x400			;cx和ax一样,cx用作乘数
  mul cx
  shl edx,16
  and eax,0x0000FFFF
  or edx,eax
  add edx,0x100000		;ax只是15MB,故要加1MB
  mov esi,edx			;先把低15MB的内存容量存入esi寄存器备份
  
  ;2. 再将16MB以上的内存转化为byte为单位,寄存器bx和dx中是以64KB为单位的内存数量
  xor eax,eax
  mov ax,bx
  mov ecx,0x10000			;0x10000 十进制为 64KB
  mul ecx				;32位乘法,默认的被乘数是eax,积为64位,高32位存入edx,低32位存入eax
  add esi,eax			;由于此方法只能测出4GB以内的内存,故32位eax足够了 edx肯定为0
  mov edx,esi			;edx为总内存大小
  jmp .mem_get_ok
  
  ;-----------	int 15h	ah = 0x88 获取内存大小,只能获取64MB之内	-----------------------
  .e801_failed_so_try88:
  ;int 15后,ax存入的是以KB为单位的内存容量
  mov ah,0x88
  int 0x15
  ;jc .error_hlr
  and eax,0x0000FFFF
  
  ;16位乘法,被乘数是ax,积为32位.积的高16位在dx中,积的低16位在ax中
  mov cx,0x400			;0x400等于1024,将ax中的内存容量换为byte为三维
  mul cx
  shl edx,16			;把dx移到高16位
  or edx,eax			;把积的低16位组合到edx,为32位的积
  add edx,0x100000		;0x88子功能只会返回1MB以上的内存,故实际内存要加上1MB
  
  .mem_get_ok:
  mov [total_mem_bytes],edx	;将内存换成byte单位后存入total_mem_bytes处
  
  ;----------------------进入保护模式--------------------------------
  ;1 打开A20
  ;2 加载gdt
  ;3 将cr0的pe位置1
  
  ;----------------    打开A20	----------------------------------
  in al,0x92
  or al,0000_0010B
  out 0x92,al
  
  ;----------------     加载GDT	----------------------------------
  lgdt [gdt_ptr]
  
  ;----------------     cr0 第0位置1 -------------------------------
  mov eax,cr0
  or eax,0x00000001
  mov cr0,eax
  
  jmp dword SELECTOR_CODE:p_mode_start	;刷新流水线
  
  [bits 32]
  p_mode_start:
  mov ax,SELECTOR_DATA	;83~89 用选择子初始化成各段寄存器
  mov ds,ax
  mov es,ax
  mov ss,ax
  mov esp,LOADER_STACK_TOP
  mov ax,SELECTOR_VIDEO
  mov gs,ax
  
  mov byte [gs:160], 'P'
  
  jmp $
  ```
#### 3.3.5 分页机制
##### 3.3.5.1 分段机制
- 分段机制就是把虚拟地址空间中的虚拟内存组织成一些长度可变的称为段的内存块单元。
- 每个段由三个参数定义：段基地址、段限长和段属性。段的基地址、段限长以及段的保护属性存储在一个称为段描述符的结构项中。
- 段可以用来存放程序的代码、数据和堆栈，或者用来存放系统数据结构。
- 系统中所有使用的段都包含在处理器线性地址空间中。
- 逻辑地址包括一个段选择符或一个偏移量，段选择符是一个段的唯一标识，提供了段描述符表，段描述符表指明短的大小、访问权限和段的特权级、段类型以及段的第一个字节在线性地址空间中的位置（称为段的基地址）。逻辑地址的偏移量部分到段的基地址上就可以定位段中某个字节的位置。因此基地址加上偏移量就形成了处理器线性地址空间中的地址。
  
  ![](../../assets/operating-systems/009_1702427703645-edb14ce9-eb25-433b-9a04-f5b4dceaba97.png)
  
- 如果没有开启分页，那么处理器直接把线性地址映射到物理地址，即线性地址被送到处理器地址总线上；如果对线性地址空间进行了分页处理，那么就会使用二级地址转换把线性地址转换成物理地址。
  
  ![](../../assets/operating-systems/010_1702427707743-bc32c36a-3276-4a30-a502-6d4755b95271.png)
  
##### 3.3.5.2 分页机制
- 分页机制：分页机制在段机制之后进行的，它进一步将线性地址转换为物理地址。
- 分页机制支持虚拟存储技术，在使用虚拟存储的环境中，大容量的线性地址空间需要使用小块的物理内存（RAM或ROM）以及某些外部存储空间来模拟。当使用分页时，每个段被划分成页面（通常每页为4K大小），页面会被存储于物理内存中或硬盘中。操作系统通过维护一个页目录和一些页表来留意这些页面。当程序（或任务）试图访问线性地址空间中的一个地址位置时，处理器就会使用页目录和页表把线性地址转换成一个物理地址，然后在该内存位置上执行所要求的操作。
  
  ![](../../assets/operating-systems/011_1702427713359-6bcc2fc6-d45a-471c-9591-412886c8acb1.png)
  
##### 3.3.5.3 分页机制和分段机制的区别
- 1、分页机制会使用大小固定的内存块，而分段管理则使用了大小可变的块来管理内存。
- 2、分页使用固定大小的块更为适合管理物理内存，分段机制使用大小可变的块更适合处理复杂系统的逻辑分区。
- 3、段表存储在线性地址空间，而页表则保存在物理地址空间。
##### 3.3.5.4 分页机制方面的修改
- boot.inc文件
  
  ```
  ;-------------	 loader和kernel   ----------
  
  LOADER_BASE_ADDR equ 0x900
  LOADER_START_SECTOR equ 0x2
  KERNEL_BIN_BASE_ADDR equ 0x70000
  KERNEL_IMAGE_BASE_ADDR  equ   0x1500
  KERNEL_START_SECTOR equ 0x9
  
  PAGE_DIR_TABLE_POS equ 0x100000
  
  ;--------------   gdt描述符属性  -------------
  DESC_G_4K   equ	  1_00000000000000000000000b   
  DESC_D_32   equ	   1_0000000000000000000000b
  DESC_L	    equ	    0_000000000000000000000b	;  64位代码标记，此处标记为0便可。
  DESC_AVL    equ	     0_00000000000000000000b	;  cpu不用此位，暂置为0  
  DESC_LIMIT_CODE2  equ 1111_0000000000000000b
  DESC_LIMIT_DATA2  equ DESC_LIMIT_CODE2
  DESC_LIMIT_VIDEO2  equ 0000_000000000000000b
  DESC_P	    equ		  1_000000000000000b
  DESC_DPL_0  equ		   00_0000000000000b
  DESC_DPL_1  equ		   01_0000000000000b
  DESC_DPL_2  equ		   10_0000000000000b
  DESC_DPL_3  equ		   11_0000000000000b
  DESC_S_CODE equ		     1_000000000000b
  DESC_S_DATA equ	  DESC_S_CODE
  DESC_S_sys  equ		     0_000000000000b
  DESC_TYPE_CODE  equ	      1000_00000000b	;x=1,c=0,r=0,a=0 代码段是可执行的,非依从的,不可读的,已访问位a清0.  
  DESC_TYPE_DATA  equ	      0010_00000000b	;x=0,e=0,w=1,a=0 数据段是不可执行的,向上扩展的,可写的,已访问位a清0.
  
  DESC_CODE_HIGH4 equ (0x00 << 24) + DESC_G_4K + DESC_D_32 + DESC_L + DESC_AVL + DESC_LIMIT_CODE2 + DESC_P + DESC_DPL_0 + DESC_S_CODE + DESC_TYPE_CODE + 0x00
  DESC_DATA_HIGH4 equ (0x00 << 24) + DESC_G_4K + DESC_D_32 + DESC_L + DESC_AVL + DESC_LIMIT_DATA2 + DESC_P + DESC_DPL_0 + DESC_S_DATA + DESC_TYPE_DATA + 0x00
  DESC_VIDEO_HIGH4 equ (0x00 << 24) + DESC_G_4K + DESC_D_32 + DESC_L + DESC_AVL + DESC_LIMIT_VIDEO2 + DESC_P + DESC_DPL_0 + DESC_S_DATA + DESC_TYPE_DATA + 0x0b
  
  ;--------------   选择子属性  ---------------
  RPL0  equ   00b
  RPL1  equ   01b
  RPL2  equ   10b
  RPL3  equ   11b
  TI_GDT	 equ   000b
  TI_LDT	 equ   100b
  
  ;----------------   页表相关属性    --------------
  PG_P  equ   1b
  PG_RW_R	 equ  00b
  PG_RW_W	 equ  10b
  PG_US_S	 equ  000b
  PG_US_U	 equ  100b
  ```
- loader.S文件
  
  ```
  %include "boot.inc"
  section loader vstart=LOADER_BASE_ADDR
  LOADER_STACK_TOP equ LOADER_BASE_ADDR
  
  ;构建gdt及其内部的描述符
  GDT_BASE:   dd    0x00000000
      dd    0x00000000
  
  CODE_DESC:  dd    0x0000FFFF
      dd    DESC_CODE_HIGH4
  
  DATA_STACK_DESC:  dd    0x0000FFFF
      dd    DESC_DATA_HIGH4
  
  VIDEO_DESC: dd    0x80000007	       ; limit=(0xbffff-0xb8000)/4k=0x7
      dd    DESC_VIDEO_HIGH4  ; 此时dpl为0
  
  GDT_SIZE   equ   $ - GDT_BASE
  GDT_LIMIT   equ   GDT_SIZE -	1
  times 60 dq 0					 ; 此处预留60个描述符的空位(slot)
  SELECTOR_CODE equ (0x0001<<3) + TI_GDT + RPL0         ; 相当于(CODE_DESC - GDT_BASE)/8 + TI_GDT + RPL0
  SELECTOR_DATA equ (0x0002<<3) + TI_GDT + RPL0	 ; 同上
  SELECTOR_VIDEO equ (0x0003<<3) + TI_GDT + RPL0	 ; 同上
  
  ; total_mem_bytes用于保存内存容量,以字节为单位,此位置比较好记。
  ; 当前偏移loader.bin文件头0x200字节,loader.bin的加载地址是0x900,
  ; 故total_mem_bytes内存中的地址是0xb00.将来在内核中咱们会引用此地址
  total_mem_bytes dd 0					 
  ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
  
  ;以下是定义gdt的指针，前2字节是gdt界限，后4字节是gdt起始地址
  gdt_ptr  dw  GDT_LIMIT
   dd  GDT_BASE
  
  ;人工对齐:total_mem_bytes4字节+gdt_ptr6字节+ards_buf244字节+ards_nr2,共256字节
  ards_buf times 244 db 0
  ards_nr dw 0		      ;用于记录ards结构体数量
  
  loader_start:
  
  ;-------  int 15h eax = 0000E820h ,edx = 534D4150h ('SMAP') 获取内存布局  -------
  
  xor ebx, ebx		      ;第一次调用时，ebx值要为0
  mov edx, 0x534d4150	      ;edx只赋值一次，循环体中不会改变
  mov di, ards_buf	      ;ards结构缓冲区
  .e820_mem_get_loop:	      ;循环获取每个ARDS内存范围描述结构
  mov eax, 0x0000e820	      ;执行int 0x15后,eax值变为0x534d4150,所以每次执行int前都要更新为子功能号。
  mov ecx, 20		      ;ARDS地址范围描述符结构大小是20字节
  int 0x15
  jc .e820_failed_so_try_e801   ;若cf位为1则有错误发生，尝试0xe801子功能
  add di, cx		      ;使di增加20字节指向缓冲区中新的ARDS结构位置
  inc word [ards_nr]	      ;记录ARDS数量
  cmp ebx, 0		      ;若ebx为0且cf不为1,这说明ards全部返回，当前已是最后一个
  jnz .e820_mem_get_loop
  
  ;在所有ards结构中，找出(base_add_low + length_low)的最大值，即内存的容量。
  mov cx, [ards_nr]	      ;遍历每一个ARDS结构体,循环次数是ARDS的数量
  mov ebx, ards_buf
  xor edx, edx		      ;edx为最大的内存容量,在此先清0
  .find_max_mem_area:	      ;无须判断type是否为1,最大的内存块一定是可被使用
  mov eax, [ebx]	      ;base_add_low
  add eax, [ebx+8]	      ;length_low
  add ebx, 20		      ;指向缓冲区中下一个ARDS结构
  cmp edx, eax		      ;冒泡排序，找出最大,edx寄存器始终是最大的内存容量
  jge .next_ards
  mov edx, eax		      ;edx为总内存大小
  .next_ards:
  loop .find_max_mem_area
  jmp .mem_get_ok
  
  ;------  int 15h ax = E801h 获取内存大小,最大支持4G  ------
  ; 返回后, ax cx 值一样,以KB为单位,bx dx值一样,以64KB为单位
  ; 在ax和cx寄存器中为低16M,在bx和dx寄存器中为16MB到4G。
  .e820_failed_so_try_e801:
  mov ax,0xe801
  int 0x15
  jc .e801_failed_so_try88   ;若当前e801方法失败,就尝试0x88方法
  
  ;1 先算出低15M的内存,ax和cx中是以KB为单位的内存数量,将其转换为以byte为单位
  mov cx,0x400	     ;cx和ax值一样,cx用做乘数
  mul cx
  shl edx,16
  and eax,0x0000FFFF
  or edx,eax
  add edx, 0x100000 ;ax只是15MB,故要加1MB
  mov esi,edx	     ;先把低15MB的内存容量存入esi寄存器备份
  
  ;2 再将16MB以上的内存转换为byte为单位,寄存器bx和dx中是以64KB为单位的内存数量
  xor eax,eax
  mov ax,bx		
  mov ecx, 0x10000	;0x10000十进制为64KB
  mul ecx		;32位乘法,默认的被乘数是eax,积为64位,高32位存入edx,低32位存入eax.
  add esi,eax		;由于此方法只能测出4G以内的内存,故32位eax足够了,edx肯定为0,只加eax便可
  mov edx,esi		;edx为总内存大小
  jmp .mem_get_ok
  
  ;-----------------  int 15h ah = 0x88 获取内存大小,只能获取64M之内  ----------
  .e801_failed_so_try88:
  ;int 15后，ax存入的是以kb为单位的内存容量
  mov  ah, 0x88
  int  0x15
  jc .error_hlt
  and eax,0x0000FFFF
  
  ;16位乘法，被乘数是ax,积为32位.积的高16位在dx中，积的低16位在ax中
  mov cx, 0x400     ;0x400等于1024,将ax中的内存容量换为以byte为单位
  mul cx
  shl edx, 16	     ;把dx移到高16位
  or edx, eax	     ;把积的低16位组合到edx,为32位的积
  add edx,0x100000  ;0x88子功能只会返回1MB以上的内存,故实际内存大小要加上1MB
  
  .mem_get_ok:
  mov [total_mem_bytes], edx	 ;将内存换为byte单位后存入total_mem_bytes处。
  
  ;-----------------   准备进入保护模式   -------------------
  ;1 打开A20
  ;2 加载gdt
  ;3 将cr0的pe位置1
  
  ;-----------------  打开A20  ----------------
  in al,0x92
  or al,0000_0010B
  out 0x92,al
  
  ;-----------------  加载GDT  ----------------
  lgdt [gdt_ptr]
  
  ;-----------------  cr0第0位置1  ----------------
  mov eax, cr0
  or eax, 0x00000001
  mov cr0, eax
  
  jmp dword SELECTOR_CODE:p_mode_start	     ; 刷新流水线，避免分支预测的影响,这种cpu优化策略，最怕jmp跳转，
            ; 这将导致之前做的预测失效，从而起到了刷新的作用。
  .error_hlt:		      ;出错则挂起
  hlt
  
  [bits 32]
  p_mode_start:
  mov ax, SELECTOR_DATA
  mov ds, ax
  mov es, ax
  mov ss, ax
  mov esp,LOADER_STACK_TOP
  mov ax, SELECTOR_VIDEO
  mov gs, ax
  
  ; 创建页目录及页表并初始化页内存位图
  call setup_page
  
  ;要将描述符表地址及偏移量写入内存gdt_ptr,一会用新地址重新加载
  sgdt [gdt_ptr]	      ; 存储到原来gdt所有的位置
  
  ;将gdt描述符中视频段描述符中的段基址+0xc0000000
  mov ebx, [gdt_ptr + 2]  
  or dword [ebx + 0x18 + 4], 0xc0000000      ;视频段是第3个段描述符,每个描述符是8字节,故0x18。
             ;段描述符的高4字节的最高位是段基址的31~24位
  
  ;将gdt的基址加上0xc0000000使其成为内核所在的高地址
  add dword [gdt_ptr + 2], 0xc0000000
  
  add esp, 0xc0000000        ; 将栈指针同样映射到内核地址
  
  ; 把页目录地址赋给cr3
  mov eax, PAGE_DIR_TABLE_POS
  mov cr3, eax
  
  ; 打开cr0的pg位(第31位)
  mov eax, cr0
  or eax, 0x80000000
  mov cr0, eax
  
  ;在开启分页后,用gdt新的地址重新加载
  lgdt [gdt_ptr]             ; 重新加载
  
  mov byte [gs:160], 'V'     ;视频段段基址已经被更新,用字符v表示virtual addr
  
  jmp $
  
  ;-------------   创建页目录及页表   ---------------
  setup_page:
  ;先把页目录占用的空间逐字节清0
  mov ecx, 4096
  mov esi, 0
  .clear_page_dir:
  mov byte [PAGE_DIR_TABLE_POS + esi], 0
  inc esi
  loop .clear_page_dir
  
  ;开始创建页目录项(PDE)
  .create_pde:				     ; 创建Page Directory Entry
  mov eax, PAGE_DIR_TABLE_POS
  add eax, 0x1000 			     ; 此时eax为第一个页表的位置及属性
  mov ebx, eax				     ; 此处为ebx赋值，是为.create_pte做准备，ebx为基址。
  
  ;   下面将页目录项0和0xc00都存为第一个页表的地址，
  ;   一个页表可表示4MB内存,这样0xc03fffff以下的地址和0x003fffff以下的地址都指向相同的页表，
  ;   这是为将地址映射为内核地址做准备
  or eax, PG_US_U | PG_RW_W | PG_P	     ; 页目录项的属性RW和P位为1,US为1,表示用户属性,所有特权级别都可以访问.
  mov [PAGE_DIR_TABLE_POS + 0x0], eax       ; 第1个目录项,在页目录表中的第1个目录项写入第一个页表的位置(0x101000)及属性(7)
  mov [PAGE_DIR_TABLE_POS + 0xc00], eax     ; 一个页表项占用4字节,0xc00表示第768个页表占用的目录项,0xc00以上的目录项用于内核空间,
            ; 也就是页表的0xc0000000~0xffffffff共计1G属于内核,0x0~0xbfffffff共计3G属于用户进程.
  sub eax, 0x1000
  mov [PAGE_DIR_TABLE_POS + 4092], eax	     ; 使最后一个目录项指向页目录表自己的地址
  
  ;下面创建页表项(PTE)
  mov ecx, 256				     ; 1M低端内存 / 每页大小4k = 256
  mov esi, 0
  mov edx, PG_US_U | PG_RW_W | PG_P	     ; 属性为7,US=1,RW=1,P=1
  .create_pte:				     ; 创建Page Table Entry
  mov [ebx+esi*4],edx			     ; 此时的ebx已经在上面通过eax赋值为0x101000,也就是第一个页表的地址
  add edx,4096
  inc esi
  loop .create_pte
  
  ;创建内核其它页表的PDE
  mov eax, PAGE_DIR_TABLE_POS
  add eax, 0x2000 		     ; 此时eax为第二个页表的位置
  or eax, PG_US_U | PG_RW_W | PG_P  ; 页目录项的属性US,RW和P位都为1
  mov ebx, PAGE_DIR_TABLE_POS
  mov ecx, 254			     ; 范围为第769~1022的所有目录项数量
  mov esi, 769
  .create_kernel_pde:
  mov [ebx+esi*4], eax
  inc esi
  add eax, 0x1000
  loop .create_kernel_pde
  ret
  ```
#### 3.3.6 走进内核
##### 3.3.6.1 什么是内核
- 内核是操作系统的核心。内核是操作系统执行的第一道程序，被率先加载到内存中开始系统行为。内核始终保持在主内存中直到系统被关闭。内核将用户输入的命令转换成计算机硬件能理解的机器语言。
- 内核是系统应用软件和硬件的桥梁。内核直接与硬件联系，并告之它由应用软件发起的请求。操作系统不能脱离内核工作，内核是系统正常运行最重要的程序。
- 内核的主要职责是：进程管理、磁盘管理、任务调度、内存管理等，具体如下：
	- 文件管理
		- 为了更有效地搜索和使用文件，内核使用文件系统(file system)来组织文件，并通过文件系统保持对文件数据存储、文件状态、访问设置的监视。
	- 进程管理
		- 在多进程环境下，内核决定哪一道进程被CPU优先运行，以及分配的运行时间片长度是多少，称为进程调度。当进程不再被需要的时候，将被内核自动销毁。
	- 内存管理
		- 内核检测内存空间——生成或销毁内存，以确保应用程序被正确执行。
- 内核分为单核(Monolithic Kernel)和微核(Microkernel)两种。对于单核，所有操作系统服务运行在单核的主线程中，单核提供了对系统硬件的广泛访问。对于微核，其提供的是硬件抽象，意味着操作系统必须在系统调用(system calls)和原语(primitives)的帮助下工作。
- 操作系统的内核是使用C语言来实现的。loader加载器就是把内核从硬盘中，搬到内存中来。
  
  loader.S
  
  ```
  %include "boot.inc"
  section loader vstart=LOADER_BASE_ADDR
  ;构建gdt及其内部的描述符
  GDT_BASE:   dd    0x00000000
      dd    0x00000000
  
  CODE_DESC:  dd    0x0000FFFF
      dd    DESC_CODE_HIGH4
  
  DATA_STACK_DESC:  dd    0x0000FFFF
      dd    DESC_DATA_HIGH4
  
  VIDEO_DESC: dd    0x80000007	       ; limit=(0xbffff-0xb8000)/4k=0x7
      dd    DESC_VIDEO_HIGH4  ; 此时dpl为0
  
  GDT_SIZE   equ   $ - GDT_BASE
  GDT_LIMIT   equ   GDT_SIZE -	1
  times 60 dq 0					 ; 此处预留60个描述符的空位(slot)
  SELECTOR_CODE equ (0x0001<<3) + TI_GDT + RPL0         ; 相当于(CODE_DESC - GDT_BASE)/8 + TI_GDT + RPL0
  SELECTOR_DATA equ (0x0002<<3) + TI_GDT + RPL0	 ; 同上
  SELECTOR_VIDEO equ (0x0003<<3) + TI_GDT + RPL0	 ; 同上
  
  ; total_mem_bytes用于保存内存容量,以字节为单位,此位置比较好记。
  ; 当前偏移loader.bin文件头0x200字节,loader.bin的加载地址是0x900,
  ; 故total_mem_bytes内存中的地址是0xb00.将来在内核中咱们会引用此地址
  total_mem_bytes dd 0					 
  ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
  
  ;以下是定义gdt的指针，前2字节是gdt界限，后4字节是gdt起始地址
  gdt_ptr  dw  GDT_LIMIT
   dd  GDT_BASE
  
  ;人工对齐:total_mem_bytes4字节+gdt_ptr6字节+ards_buf244字节+ards_nr2,共256字节
  ards_buf times 244 db 0
  ards_nr dw 0		      ;用于记录ards结构体数量
  
  loader_start:
  
  ;-------  int 15h eax = 0000E820h ,edx = 534D4150h ('SMAP') 获取内存布局  -------
  
  xor ebx, ebx		      ;第一次调用时，ebx值要为0
  mov edx, 0x534d4150	      ;edx只赋值一次，循环体中不会改变
  mov di, ards_buf	      ;ards结构缓冲区
  .e820_mem_get_loop:	      ;循环获取每个ARDS内存范围描述结构
  mov eax, 0x0000e820	      ;执行int 0x15后,eax值变为0x534d4150,所以每次执行int前都要更新为子功能号。
  mov ecx, 20		      ;ARDS地址范围描述符结构大小是20字节
  int 0x15
  jc .e820_failed_so_try_e801   ;若cf位为1则有错误发生，尝试0xe801子功能
  add di, cx		      ;使di增加20字节指向缓冲区中新的ARDS结构位置
  inc word [ards_nr]	      ;记录ARDS数量
  cmp ebx, 0		      ;若ebx为0且cf不为1,这说明ards全部返回，当前已是最后一个
  jnz .e820_mem_get_loop
  
  ;在所有ards结构中，找出(base_add_low + length_low)的最大值，即内存的容量。
  mov cx, [ards_nr]	      ;遍历每一个ARDS结构体,循环次数是ARDS的数量
  mov ebx, ards_buf
  xor edx, edx		      ;edx为最大的内存容量,在此先清0
  .find_max_mem_area:	      ;无须判断type是否为1,最大的内存块一定是可被使用
  mov eax, [ebx]	      ;base_add_low
  add eax, [ebx+8]	      ;length_low
  add ebx, 20		      ;指向缓冲区中下一个ARDS结构
  cmp edx, eax		      ;冒泡排序，找出最大,edx寄存器始终是最大的内存容量
  jge .next_ards
  mov edx, eax		      ;edx为总内存大小
  .next_ards:
  loop .find_max_mem_area
  jmp .mem_get_ok
  
  ;------  int 15h ax = E801h 获取内存大小,最大支持4G  ------
  ; 返回后, ax cx 值一样,以KB为单位,bx dx值一样,以64KB为单位
  ; 在ax和cx寄存器中为低16M,在bx和dx寄存器中为16MB到4G。
  .e820_failed_so_try_e801:
  mov ax,0xe801
  int 0x15
  jc .e801_failed_so_try88   ;若当前e801方法失败,就尝试0x88方法
  
  ;1 先算出低15M的内存,ax和cx中是以KB为单位的内存数量,将其转换为以byte为单位
  mov cx,0x400	     ;cx和ax值一样,cx用做乘数
  mul cx
  shl edx,16
  and eax,0x0000FFFF
  or edx,eax
  add edx, 0x100000 ;ax只是15MB,故要加1MB
  mov esi,edx	     ;先把低15MB的内存容量存入esi寄存器备份
  
  ;2 再将16MB以上的内存转换为byte为单位,寄存器bx和dx中是以64KB为单位的内存数量
  xor eax,eax
  mov ax,bx		
  mov ecx, 0x10000	;0x10000十进制为64KB
  mul ecx		;32位乘法,默认的被乘数是eax,积为64位,高32位存入edx,低32位存入eax.
  add esi,eax		;由于此方法只能测出4G以内的内存,故32位eax足够了,edx肯定为0,只加eax便可
  mov edx,esi		;edx为总内存大小
  jmp .mem_get_ok
  
  ;-----------------  int 15h ah = 0x88 获取内存大小,只能获取64M之内  ----------
  .e801_failed_so_try88:
  ;int 15后，ax存入的是以kb为单位的内存容量
  mov  ah, 0x88
  int  0x15
  jc .error_hlt
  and eax,0x0000FFFF
  
  ;16位乘法，被乘数是ax,积为32位.积的高16位在dx中，积的低16位在ax中
  mov cx, 0x400     ;0x400等于1024,将ax中的内存容量换为以byte为单位
  mul cx
  shl edx, 16	     ;把dx移到高16位
  or edx, eax	     ;把积的低16位组合到edx,为32位的积
  add edx,0x100000  ;0x88子功能只会返回1MB以上的内存,故实际内存大小要加上1MB
  
  .mem_get_ok:
  mov [total_mem_bytes], edx	 ;将内存换为byte单位后存入total_mem_bytes处。
  
  ;-----------------   准备进入保护模式   -------------------
  ;1 打开A20
  ;2 加载gdt
  ;3 将cr0的pe位置1
  
  ;-----------------  打开A20  ----------------
  in al,0x92
  or al,0000_0010B
  out 0x92,al
  
  ;-----------------  加载GDT  ----------------
  lgdt [gdt_ptr]
  
  ;-----------------  cr0第0位置1  ----------------
  mov eax, cr0
  or eax, 0x00000001
  mov cr0, eax
  
  jmp dword SELECTOR_CODE:p_mode_start	     ; 刷新流水线，避免分支预测的影响,这种cpu优化策略，最怕jmp跳转，
            ; 这将导致之前做的预测失效，从而起到了刷新的作用。
  .error_hlt:		      ;出错则挂起
  hlt
  
  [bits 32]
  p_mode_start:
  mov ax, SELECTOR_DATA
  mov ds, ax
  mov es, ax
  mov ss, ax
  mov esp,LOADER_STACK_TOP
  mov ax, SELECTOR_VIDEO
  mov gs, ax
  
  ; -------------------------   加载kernel  ----------------------
  mov eax, KERNEL_START_SECTOR        ; kernel.bin所在的扇区号
  mov ebx, KERNEL_BIN_BASE_ADDR       ; 从磁盘读出后，写入到ebx指定的地址
  mov ecx, 200			       ; 读入的扇区数
  
  call rd_disk_m_32
  
  ; 创建页目录及页表并初始化页内存位图
  call setup_page
  
  ;要将描述符表地址及偏移量写入内存gdt_ptr,一会用新地址重新加载
  sgdt [gdt_ptr]	      ; 存储到原来gdt所有的位置
  
  ;将gdt描述符中视频段描述符中的段基址+0xc0000000
  mov ebx, [gdt_ptr + 2]  
  or dword [ebx + 0x18 + 4], 0xc0000000      ;视频段是第3个段描述符,每个描述符是8字节,故0x18。
             ;段描述符的高4字节的最高位是段基址的31~24位
  
  ;将gdt的基址加上0xc0000000使其成为内核所在的高地址
  add dword [gdt_ptr + 2], 0xc0000000
  
  add esp, 0xc0000000        ; 将栈指针同样映射到内核地址
  
  ; 把页目录地址赋给cr3
  mov eax, PAGE_DIR_TABLE_POS
  mov cr3, eax
  
  ; 打开cr0的pg位(第31位)
  mov eax, cr0
  or eax, 0x80000000
  mov cr0, eax
  
  ;在开启分页后,用gdt新的地址重新加载
  lgdt [gdt_ptr]             ; 重新加载
  
  ;;;;;;;;;;;;;;;;;;;;;;;;;;;;  此时不刷新流水线也没问题  ;;;;;;;;;;;;;;;;;;;;;;;;
  ;由于一直处在32位下,原则上不需要强制刷新,经过实际测试没有以下这两句也没问题.
  ;但以防万一，还是加上啦，免得将来出来莫句奇妙的问题.
  jmp SELECTOR_CODE:enter_kernel	  ;强制刷新流水线,更新gdt
  enter_kernel:    
  ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
  call kernel_init
  mov esp, 0xc009f000
  jmp KERNEL_ENTRY_POINT                 ; 用地址0x1500访问测试，结果ok
  
  ;-----------------   将kernel.bin中的segment拷贝到编译的地址   -----------
  kernel_init:
  xor eax, eax
  xor ebx, ebx		;ebx记录程序头表地址
  xor ecx, ecx		;cx记录程序头表中的program header数量
  xor edx, edx		;dx 记录program header尺寸,即e_phentsize
  
  mov dx, [KERNEL_BIN_BASE_ADDR + 42]	  ; 偏移文件42字节处的属性是e_phentsize,表示program header大小
  mov ebx, [KERNEL_BIN_BASE_ADDR + 28]   ; 偏移文件开始部分28字节的地方是e_phoff,表示第1 个program header在文件中的偏移量
         ; 其实该值是0x34,不过还是谨慎一点，这里来读取实际值
  add ebx, KERNEL_BIN_BASE_ADDR
  mov cx, [KERNEL_BIN_BASE_ADDR + 44]    ; 偏移文件开始部分44字节的地方是e_phnum,表示有几个program header
  .each_segment:
  cmp byte [ebx + 0], PT_NULL		  ; 若p_type等于 PT_NULL,说明此program header未使用。
  je .PTNULL
  
  ;为函数memcpy压入参数,参数是从右往左依然压入.函数原型类似于 memcpy(dst,src,size)
  push dword [ebx + 16]		  ; program header中偏移16字节的地方是p_filesz,压入函数memcpy的第三个参数:size
  mov eax, [ebx + 4]			  ; 距程序头偏移量为4字节的位置是p_offset
  add eax, KERNEL_BIN_BASE_ADDR	  ; 加上kernel.bin被加载到的物理地址,eax为该段的物理地址
  push eax				  ; 压入函数memcpy的第二个参数:源地址
  push dword [ebx + 8]			  ; 压入函数memcpy的第一个参数:目的地址,偏移程序头8字节的位置是p_vaddr，这就是目的地址
  call mem_cpy				  ; 调用mem_cpy完成段复制
  add esp,12				  ; 清理栈中压入的三个参数
  .PTNULL:
  add ebx, edx				  ; edx为program header大小,即e_phentsize,在此ebx指向下一个program header
  loop .each_segment
  ret
  
  ;----------  逐字节拷贝 mem_cpy(dst,src,size) ------------
  ;输入:栈中三个参数(dst,src,size)
  ;输出:无
  ;---------------------------------------------------------
  mem_cpy:		      
  cld
  push ebp
  mov ebp, esp
  push ecx		   ; rep指令用到了ecx，但ecx对于外层段的循环还有用，故先入栈备份
  mov edi, [ebp + 8]	   ; dst
  mov esi, [ebp + 12]	   ; src
  mov ecx, [ebp + 16]	   ; size
  rep movsb		   ; 逐字节拷贝
  
  ;恢复环境
  pop ecx		
  pop ebp
  ret
  
  ;-------------   创建页目录及页表   ---------------
  setup_page:
  ;先把页目录占用的空间逐字节清0
  mov ecx, 4096
  mov esi, 0
  .clear_page_dir:
  mov byte [PAGE_DIR_TABLE_POS + esi], 0
  inc esi
  loop .clear_page_dir
  
  ;开始创建页目录项(PDE)
  .create_pde:				     ; 创建Page Directory Entry
  mov eax, PAGE_DIR_TABLE_POS
  add eax, 0x1000 			     ; 此时eax为第一个页表的位置及属性
  mov ebx, eax				     ; 此处为ebx赋值，是为.create_pte做准备，ebx为基址。
  
  ;   下面将页目录项0和0xc00都存为第一个页表的地址，
  ;   一个页表可表示4MB内存,这样0xc03fffff以下的地址和0x003fffff以下的地址都指向相同的页表，
  ;   这是为将地址映射为内核地址做准备
  or eax, PG_US_U | PG_RW_W | PG_P	     ; 页目录项的属性RW和P位为1,US为1,表示用户属性,所有特权级别都可以访问.
  mov [PAGE_DIR_TABLE_POS + 0x0], eax       ; 第1个目录项,在页目录表中的第1个目录项写入第一个页表的位置(0x101000)及属性(3)
  mov [PAGE_DIR_TABLE_POS + 0xc00], eax     ; 一个页表项占用4字节,0xc00表示第768个页表占用的目录项,0xc00以上的目录项用于内核空间,
            ; 也就是页表的0xc0000000~0xffffffff共计1G属于内核,0x0~0xbfffffff共计3G属于用户进程.
  sub eax, 0x1000
  mov [PAGE_DIR_TABLE_POS + 4092], eax	     ; 使最后一个目录项指向页目录表自己的地址
  
  ;下面创建页表项(PTE)
  mov ecx, 256				     ; 1M低端内存 / 每页大小4k = 256
  mov esi, 0
  mov edx, PG_US_U | PG_RW_W | PG_P	     ; 属性为7,US=1,RW=1,P=1
  .create_pte:				     ; 创建Page Table Entry
  mov [ebx+esi*4],edx			     ; 此时的ebx已经在上面通过eax赋值为0x101000,也就是第一个页表的地址
  add edx,4096
  inc esi
  loop .create_pte
  
  ;创建内核其它页表的PDE
  mov eax, PAGE_DIR_TABLE_POS
  add eax, 0x2000 		     ; 此时eax为第二个页表的位置
  or eax, PG_US_U | PG_RW_W | PG_P  ; 页目录项的属性RW和P位为1,US为0
  mov ebx, PAGE_DIR_TABLE_POS
  mov ecx, 254			     ; 范围为第769~1022的所有目录项数量
  mov esi, 769
  .create_kernel_pde:
  mov [ebx+esi*4], eax
  inc esi
  add eax, 0x1000
  loop .create_kernel_pde
  ret
  
  ;-------------------------------------------------------------------------------
      ;功能:读取硬盘n个扇区
  rd_disk_m_32:	   
  ;-------------------------------------------------------------------------------
            ; eax=LBA扇区号
            ; ebx=将数据写入的内存地址
            ; ecx=读入的扇区数
   mov esi,eax	   ; 备份eax
   mov di,cx		   ; 备份扇区数到di
  ;读写硬盘:
  ;第1步：设置要读取的扇区数
   mov dx,0x1f2
   mov al,cl
   out dx,al            ;读取的扇区数
  
   mov eax,esi	   ;恢复ax
  
  ;第2步：将LBA地址存入0x1f3 ~ 0x1f6
  
   ;LBA地址7~0位写入端口0x1f3
   mov dx,0x1f3                       
   out dx,al                          
  
   ;LBA地址15~8位写入端口0x1f4
   mov cl,8
   shr eax,cl
   mov dx,0x1f4
   out dx,al
  
   ;LBA地址23~16位写入端口0x1f5
   shr eax,cl
   mov dx,0x1f5
   out dx,al
  
   shr eax,cl
   and al,0x0f	   ;lba第24~27位
   or al,0xe0	   ; 设置7～4位为1110,表示lba模式
   mov dx,0x1f6
   out dx,al
  
  ;第3步：向0x1f7端口写入读命令，0x20
   mov dx,0x1f7
   mov al,0x20                        
   out dx,al
  
  ;;;;;;; 至此,硬盘控制器便从指定的lba地址(eax)处,读出连续的cx个扇区,下面检查硬盘状态,不忙就能把这cx个扇区的数据读出来
  
  ;第4步：检测硬盘状态
  .not_ready:		   ;测试0x1f7端口(status寄存器)的的BSY位
   ;同一端口,写时表示写入命令字,读时表示读入硬盘状态
   nop
   in al,dx
   and al,0x88	   ;第4位为1表示硬盘控制器已准备好数据传输,第7位为1表示硬盘忙
   cmp al,0x08
   jnz .not_ready	   ;若未准备好,继续等。
  
  ;第5步：从0x1f0端口读数据
   mov ax, di	   ;以下从硬盘端口读数据用insw指令更快捷,不过尽可能多的演示命令使用,
      ;在此先用这种方法,在后面内容会用到insw和outsw等
  
   mov dx, 256	   ;di为要读取的扇区数,一个扇区有512字节,每次读入一个字,共需di*512/2次,所以di*256
   mul dx
   mov cx, ax	   
   mov dx, 0x1f0
  .go_on_read:
   in ax,dx		
   mov [ebx], ax
   add ebx, 2
     ; 由于在实模式下偏移地址为16位,所以用bx只会访问到0~FFFFh的偏移。
     ; loader的栈指针为0x900,bx为指向的数据输出缓冲区,且为16位，
     ; 超过0xffff后,bx部分会从0开始,所以当要读取的扇区数过大,待写入的地址超过bx的范围时，
     ; 从硬盘上读出的数据会把0x0000~0xffff的覆盖，
     ; 造成栈被破坏,所以ret返回时,返回地址被破坏了,已经不是之前正确的地址,
     ; 故程序出会错,不知道会跑到哪里去。
     ; 所以改为ebx代替bx指向缓冲区,这样生成的机器码前面会有0x66和0x67来反转。
     ; 0X66用于反转默认的操作数大小! 0X67用于反转默认的寻址方式.
     ; cpu处于16位模式时,会理所当然的认为操作数和寻址都是16位,处于32位模式时,
     ; 也会认为要执行的指令是32位.
     ; 当我们在其中任意模式下用了另外模式的寻址方式或操作数大小(姑且认为16位模式用16位字节操作数，
     ; 32位模式下用32字节的操作数)时,编译器会在指令前帮我们加上0x66或0x67，
     ; 临时改变当前cpu模式到另外的模式下.
     ; 假设当前运行在16位模式,遇到0X66时,操作数大小变为32位.
     ; 假设当前运行在32位模式,遇到0X66时,操作数大小变为16位.
     ; 假设当前运行在16位模式,遇到0X67时,寻址方式变为32位寻址
     ; 假设当前运行在32位模式,遇到0X67时,寻址方式变为16位寻址.
  
   loop .go_on_read
   ret
  ```
  
  boot.inc文件
  
  ```
  ;-------------	 loader和kernel   ----------
  
  LOADER_BASE_ADDR equ 0x900
  LOADER_STACK_TOP equ LOADER_BASE_ADDR
  LOADER_START_SECTOR equ 0x2
  
  KERNEL_BIN_BASE_ADDR equ 0x70000
  KERNEL_START_SECTOR equ 0x9
  KERNEL_ENTRY_POINT equ 0xc0001500
  
  ;-------------   页表配置   ----------------
  PAGE_DIR_TABLE_POS equ 0x100000
  
  ;--------------   gdt描述符属性  -----------
  DESC_G_4K   equ	  1_00000000000000000000000b   
  DESC_D_32   equ	   1_0000000000000000000000b
  DESC_L	    equ	    0_000000000000000000000b	;  64位代码标记，此处标记为0便可。
  DESC_AVL    equ	     0_00000000000000000000b	;  cpu不用此位，暂置为0  
  DESC_LIMIT_CODE2  equ 1111_0000000000000000b
  DESC_LIMIT_DATA2  equ DESC_LIMIT_CODE2
  DESC_LIMIT_VIDEO2  equ 0000_000000000000000b
  DESC_P	    equ		  1_000000000000000b
  DESC_DPL_0  equ		   00_0000000000000b
  DESC_DPL_1  equ		   01_0000000000000b
  DESC_DPL_2  equ		   10_0000000000000b
  DESC_DPL_3  equ		   11_0000000000000b
  DESC_S_CODE equ		     1_000000000000b
  DESC_S_DATA equ	  DESC_S_CODE
  DESC_S_sys  equ		     0_000000000000b
  DESC_TYPE_CODE  equ	      1000_00000000b	;x=1,c=0,r=0,a=0 代码段是可执行的,非依从的,不可读的,已访问位a清0.  
  DESC_TYPE_DATA  equ	      0010_00000000b	;x=0,e=0,w=1,a=0 数据段是不可执行的,向上扩展的,可写的,已访问位a清0.
  
  DESC_CODE_HIGH4 equ (0x00 << 24) + DESC_G_4K + DESC_D_32 + DESC_L + DESC_AVL + DESC_LIMIT_CODE2 + DESC_P + DESC_DPL_0 + DESC_S_CODE + DESC_TYPE_CODE + 0x00
  DESC_DATA_HIGH4 equ (0x00 << 24) + DESC_G_4K + DESC_D_32 + DESC_L + DESC_AVL + DESC_LIMIT_DATA2 + DESC_P + DESC_DPL_0 + DESC_S_DATA + DESC_TYPE_DATA + 0x00
  DESC_VIDEO_HIGH4 equ (0x00 << 24) + DESC_G_4K + DESC_D_32 + DESC_L + DESC_AVL + DESC_LIMIT_VIDEO2 + DESC_P + DESC_DPL_0 + DESC_S_DATA + DESC_TYPE_DATA + 0x0b
  
  ;--------------   选择子属性  ---------------
  RPL0  equ   00b
  RPL1  equ   01b
  RPL2  equ   10b
  RPL3  equ   11b
  TI_GDT	 equ   000b
  TI_LDT	 equ   100b
  
  ;----------------   页表相关属性    --------------
  PG_P  equ   1b
  PG_RW_R	 equ  00b
  PG_RW_W	 equ  10b
  PG_US_S	 equ  000b
  PG_US_U	 equ  100b
  
  ;-------------  program type 定义   --------------
  PT_NULL equ 0
  ```
  
  mian.c
  
  ```
  int main(void) {
   while(1);
   return 0;
  }
  ```
##### 3.3.6.2 特权级
- 最早的操作系统运行在实模式下， 现在发展到运行在保护模式下。在保护模式下，各个程序的代码段，数据段等都要注册到全局描述符表中，全局描述符表项占8字节，包含了几个重要的信息，包括：段起始地址，界限，该段的权限级DPL，type，是否是一致性代码段（如果是代码段的话）等.CPU通过选择子找到对应的代码段和数据段。选择子：共占2字节，前2位标识RPL,标识当前段请求级别，也就是CPU所在的特权级别，即CPL. 第三个bit：0标识是全局描述符选择子，1：标识是局部描述符选择子。后面13bit标识该段在全局描述符表中的下标。
- 特权级一共有四级，分别是0、1、2、3 四级。0级是最高级，是给操作系统用的；3级是最低等级，是给用户程序用的。
- 一致性代码段：用来从低特权级的代码向高特权级的代码转移。如果自己是转移后的目标段，自己的特权级别DPL要大于等于转移前的CPL,数值上CPL>=一致性代码段的DPL 。一致性代码段的特点是转移后的特权级别不与自己的特权级别（DPL）为主，而是与转移前的低特权级别一致，也就是说，处理器遇到目标段是一致性代码段时，并不会将CPL用该目标段的DPL替换。在这种情况下，在特权级别检查中，请求者的RPL并不参与。代码段有一致性和非一致性区别，但是数据段总是非一致性的，也就是说数据段不允许被比本数据段特权级别更低的代码段访问。非一致性代码段只能平级转移。
- 为了避免低特权级的访问而被操作系统保护起来的系统代码。向不同特权级的非一致代码段转移将导致一般保护异常，除非使用了任务门或者调用门。产生一致性代码和非一致性代码的主要原因是：单纯的0-3特权级只能保证高特权级可以访问特权级的东西，而低特权级的段有时候要访问内核数据段，此时就需要一些灵活策略。对于非一致代码段来说，只允许同级间访问，绝对禁止不同级访问:核心态不用用户态，而用户态也不使用核心态。
#### 3.3.7 完善内核
##### 3.3.7.1 C语言和汇编语言混合编程
- C语言和汇编语言混合编程的方式有两种：第一种就是分开写汇编和C语言的文件，然后两者分开编译不链接，然后后面对分开的o文件进行链接；第二种就是直接把两种语言放在一起编写，这就是所谓的内联汇编。
  
  汇编语言文件
  
  ```
  _start:
  mov r0, #1
    mov r1, #2
    bl func
    mov r2, #3
  
    .global func_asm
  func_asm:
    mov r0, #1
    add r0, #1
    mov pc, lr
  
    .end
  ```
  
  C语言文件
  
  ```
  void func_asm(void);
  
  void func(void)
  {
    func_asm();
  }
  ```
- 编译方式
	- 首先使用 nasm -f elf -o XXX.o XXXX.s 对汇编文件进行编译不链接
	- 然后使用 gcc -I XXX -c -o XXX.o XXXX.c 对C语言文件进行编译不链接
	- 最后使用 ld -Ttext 0xc0001500 -e main -o kernel.bin XXX.o XXXX.o 对文件进行最后的链接
	- 说明：一般来说，需要被调用的函数定义文件在前，调用在后。
##### 3.3.7.2 内联汇编
- C语言内联汇编是在高级语言内部嵌入汇编代码的成分，再实现某些功能的时候，C语言是一门高级语言，虽然它与其它语言相比，有着比较高的底层相容性，但是针对某些情形的境况还是不太够，而内联汇编正是解决了这个问题，让C语言可以利用汇编语言的硬件亲和性来亲近底层开发，这也是原来用C语言来开发操作系统的重要原因之一
- 在C语言中，如果要使用内联汇编，他需要以asm或**asm**开头。
- 内联汇编的格式：
	- asm(代码列表: 输出运算符列表: 输入运算符列表: 被更改资源（破坏描述）列表);
	- 在每一部分中，也可以通过双引号加一定的标识符来进行拓展。
	- ![](../../assets/operating-systems/012_1702427760640-1372fb05-1b53-4282-ba9b-9c8518a7ac0f.png)
	- ![](../../assets/operating-systems/013_1702427764431-f1726448-6fc3-49ba-99c8-37ef41d8786b.png)
##### 3.3.7.3 实现自己的打印函数
- print.S
  
  ```
  TI_GDT equ  0
  RPL0  equ   0
  SELECTOR_VIDEO equ (0x0003<<3) + TI_GDT + RPL0
  
  section .data
  put_int_buffer    dq    0     ; 定义8字节缓冲区用于数字到字符的转换
  
  [bits 32]
  section .text
  ;--------------------------------------------
  ;put_str 通过put_char来打印以0字符结尾的字符串
  ;--------------------------------------------
  ;输入：栈中参数为打印的字符串
  ;输出：无
  
  global put_str
  put_str:
  ;由于本函数中只用到了ebx和ecx,只备份这两个寄存器
   push ebx
   push ecx
   xor ecx, ecx		      ; 准备用ecx存储参数,清空
   mov ebx, [esp + 12]	      ; 从栈中得到待打印的字符串地址
  .goon:
   mov cl, [ebx]
   cmp cl, 0		      ; 如果处理到了字符串尾,跳到结束处返回
   jz .str_over
   push ecx		      ; 为put_char函数传递参数
   call put_char
   add esp, 4		      ; 回收参数所占的栈空间
   inc ebx		      ; 使ebx指向下一个字符
   jmp .goon
  .str_over:
   pop ecx
   pop ebx
   ret
  
  ;------------------------   put_char   -----------------------------
  ;功能描述:把栈中的1个字符写入光标所在处
  ;-------------------------------------------------------------------   
  global put_char
  put_char:
   pushad	   ;备份32位寄存器环境
   ;需要保证gs中为正确的视频段选择子,为保险起见,每次打印时都为gs赋值
   mov ax, SELECTOR_VIDEO	       ; 不能直接把立即数送入段寄存器
   mov gs, ax
  
  ;;;;;;;;;  获取当前光标位置 ;;;;;;;;;
   ;先获得高8位
   mov dx, 0x03d4  ;索引寄存器
   mov al, 0x0e	   ;用于提供光标位置的高8位
   out dx, al
   mov dx, 0x03d5  ;通过读写数据端口0x3d5来获得或设置光标位置
   in al, dx	   ;得到了光标位置的高8位
   mov ah, al
  
   ;再获取低8位
   mov dx, 0x03d4
   mov al, 0x0f
   out dx, al
   mov dx, 0x03d5
   in al, dx
  
   ;将光标存入bx
   mov bx, ax	  
   ;下面这行是在栈中获取待打印的字符
   mov ecx, [esp + 36]	      ;pushad压入4×8＝32字节,加上主调函数的返回地址4字节,故esp+36字节
   cmp cl, 0xd				  ;CR是0x0d,LF是0x0a
   jz .is_carriage_return
   cmp cl, 0xa
   jz .is_line_feed
  
   cmp cl, 0x8				  ;BS(backspace)的asc码是8
   jz .is_backspace
   jmp .put_other	   
  ;;;;;;;;;;;;;;;;;;
  
  .is_backspace:		      
  ;;;;;;;;;;;;       backspace的一点说明	     ;;;;;;;;;;
  ; 当为backspace时,本质上只要将光标移向前一个显存位置即可.后面再输入的字符自然会覆盖此处的字符
  ; 但有可能在键入backspace后并不再键入新的字符,这时在光标已经向前移动到待删除的字符位置,但字符还在原处,
  ; 这就显得好怪异,所以此处添加了空格或空字符0
   dec bx
   shl bx,1
   mov byte [gs:bx], 0x20		  ;将待删除的字节补为0或空格皆可
   inc bx
   mov byte [gs:bx], 0x07
   shr bx,1
   jmp .set_cursor
  ;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;;
  
  .put_other:
   shl bx, 1				  ; 光标位置是用2字节表示,将光标值乘2,表示对应显存中的偏移字节
   mov [gs:bx], cl			  ; ascii字符本身
   inc bx
   mov byte [gs:bx],0x07		  ; 字符属性
   shr bx, 1				  ; 恢复老的光标值
   inc bx				  ; 下一个光标值
   cmp bx, 2000		   
   jl .set_cursor			  ; 若光标值小于2000,表示未写到显存的最后,则去设置新的光标值
  			  ; 若超出屏幕字符数大小(2000)则换行处理
  .is_line_feed:				  ; 是换行符LF(\n)
  .is_carriage_return:			  ; 是回车符CR(\r)
  			  ; 如果是CR(\r),只要把光标移到行首就行了。
   xor dx, dx				  ; dx是被除数的高16位,清0.
   mov ax, bx				  ; ax是被除数的低16位.
   mov si, 80				  ; 由于是效仿linux，linux中\n便表示下一行的行首，所以本系统中，
   div si				  ; 把\n和\r都处理为linux中\n的意思，也就是下一行的行首。
   sub bx, dx				  ; 光标值减去除80的余数便是取整
  			  ; 以上4行处理\r的代码
  
  .is_carriage_return_end:                 ; 回车符CR处理结束
   add bx, 80
   cmp bx, 2000
  .is_line_feed_end:			  ; 若是LF(\n),将光标移+80便可。  
   jl .set_cursor
  
  ;屏幕行范围是0~24,滚屏的原理是将屏幕的1~24行搬运到0~23行,再将第24行用空格填充
  .roll_screen:				  ; 若超出屏幕大小，开始滚屏
   cld  
   mov ecx, 960				  ; 一共有2000-80=1920个字符要搬运,共1920*2=3840字节.一次搬4字节,共3840/4=960次
   mov esi, 0xb80a0			  ; 第1行行首
   mov edi, 0xb8000			  ; 第0行行首
   rep movsd				  
  
  ;;;;;;;将最后一行填充为空白
   mov ebx, 3840			  ; 最后一行首字符的第一个字节偏移= 1920 * 2
   mov ecx, 80                            ;一行是80字符(160字节),每次清空1字符(2字节),一行需要移动80次
  .cls:
   mov word [gs:ebx], 0x0720              ;0x0720是黑底白字的空格键
   add ebx, 2
   loop .cls
   mov bx,1920				  ;将光标值重置为1920,最后一行的首字符.
  
  .set_cursor:   
  			  ;将光标设为bx值
  ;;;;;;; 1 先设置高8位 ;;;;;;;;
   mov dx, 0x03d4			  ;索引寄存器
   mov al, 0x0e				  ;用于提供光标位置的高8位
   out dx, al
   mov dx, 0x03d5			  ;通过读写数据端口0x3d5来获得或设置光标位置
   mov al, bh
   out dx, al
  
  ;;;;;;; 2 再设置低8位 ;;;;;;;;;
   mov dx, 0x03d4
   mov al, 0x0f
   out dx, al
   mov dx, 0x03d5
   mov al, bl
   out dx, al
  .put_char_done:
   popad
   ret
  
  ;--------------------   将小端字节序的数字变成对应的ascii后，倒置   -----------------------
  ;输入：栈中参数为待打印的数字
  ;输出：在屏幕上打印16进制数字,并不会打印前缀0x,如打印10进制15时，只会直接打印f，不会是0xf
  ;------------------------------------------------------------------------------------------
  global put_int
  put_int:
   pushad
   mov ebp, esp
   mov eax, [ebp+4*9]		       ; call的返回地址占4字节+pushad的8个4字节
   mov edx, eax
   mov edi, 7                          ; 指定在put_int_buffer中初始的偏移量
   mov ecx, 8			       ; 32位数字中,16进制数字的位数是8个
   mov ebx, put_int_buffer
  
  ;将32位数字按照16进制的形式从低位到高位逐个处理,共处理8个16进制数字
  .16based_4bits:			       ; 每4位二进制是16进制数字的1位,遍历每一位16进制数字
   and edx, 0x0000000F		       ; 解析16进制数字的每一位。and与操作后,edx只有低4位有效
   cmp edx, 9			       ; 数字0～9和a~f需要分别处理成对应的字符
   jg .is_A2F
   add edx, '0'			       ; ascii码是8位大小。add求和操作后,edx低8位有效。
   jmp .store
  .is_A2F:
   sub edx, 10			       ; A~F 减去10 所得到的差,再加上字符A的ascii码,便是A~F对应的ascii码
   add edx, 'A'
  
  ;将每一位数字转换成对应的字符后,按照类似“大端”的顺序存储到缓冲区put_int_buffer
  ;高位字符放在低地址,低位字符要放在高地址,这样和大端字节序类似,只不过咱们这里是字符序.
  .store:
  ; 此时dl中应该是数字对应的字符的ascii码
   mov [ebx+edi], dl		       
   dec edi
   shr eax, 4
   mov edx, eax
   loop .16based_4bits
  
  ;现在put_int_buffer中已全是字符,打印之前,
  ;把高位连续的字符去掉,比如把字符000123变成123
  .ready_to_print:
   inc edi			       ; 此时edi退减为-1(0xffffffff),加1使其为0
  .skip_prefix_0:  
   cmp edi,8			       ; 若已经比较第9个字符了，表示待打印的字符串为全0
   je .full0
  ;找出连续的0字符, edi做为非0的最高位字符的偏移
  .go_on_skip:   
   mov cl, [put_int_buffer+edi]
   inc edi
   cmp cl, '0'
   je .skip_prefix_0		       ; 继续判断下一位字符是否为字符0(不是数字0)
   dec edi			       ;edi在上面的inc操作中指向了下一个字符,若当前字符不为'0',要恢复edi指向当前字符		       
   jmp .put_each_num
  
  .full0:
   mov cl,'0'			       ; 输入的数字为全0时，则只打印0
  .put_each_num:
   push ecx			       ; 此时cl中为可打印的字符
   call put_char
   add esp, 4
   inc edi			       ; 使edi指向下一个字符
   mov cl, [put_int_buffer+edi]	       ; 获取下一个字符到cl寄存器
   cmp edi,8
   jl .put_each_num
   popad
   ret
  ```
### 3.4 中断
- 计算机的世界里处处都有中断，任何工作都离不开中断，可以说整个计算机系统就是由中断来驱动的。中断就是CPU停下当前的工作任务，去处理其他的其他的事情，处理完成后回来继续执行刚才的任务。
- 对于中断来说，首先需要保存中断之前的现场，然后执行完新的任务之后，恢复现场。
- 中断的分类
	- 外部中断：不可屏蔽中断、可屏蔽中断
	- 内部中断：陷阱、故障、终止
- 通知中断的三种方式
	- INTR——中断请求信号，高电平有效。8255A输出的信号，可用于向CPU提出中断请求，要求CPU读取外设数据
	- INTE ——中断允许信号，高电平有效。用于控制中断允许或中断屏蔽。
	- NMI通常用于通知操作系统发生了无法恢复的硬件错误。指不可屏蔽的中断。NMI的来源有两个，NMI通常用于通知操作系统发生了无法恢复的硬件错误，也可以用于系统调试与采样，大多数服务器还提供了人工触发NMI的接口，比如NMI按钮或者iLO命令等。无法恢复的硬件错误通常包括：芯片错误、内存ECC校验错、总线数据损坏等等。当系统挂起，失去响应的时候，可以人工触发NMI。
- 软中断的说明
	- 内部中断分为三类：陷阱、故障、终止
	-
		- 陷阱：是一种有意的，预先安排的异常事件，一般都是写程序时故意编写的陷阱指令，而后执行到陷阱指令后，CPU将会调用特定程序进行相应的处理，处理结束后返回到陷阱指令的下一个指令。如系统调用，程序调试功能等。调用Scanner时，程序中断，输入内容后，程序向下执行。在平时写程序时是并没有设下陷阱，但是那是因为我们所写的语言对底层的指令进行了多次封装，我们看不到了底层的实现，但是它实际是存在的，例如printf函数，最底层的实现中会有一条int 0x80指令，这就是一条陷阱指令，使用0x80号中断进行系统调用。
	-
		- 故障：故障是引起故障的指令被执行，但还没有执行结束时，CPU检测到的一类的意外事件。出错时交由故障处理程序处理，如果能修正这个错误，就将控制返回到引起故障的指令即CPU重新执行这条指令。如果不能处理就报错。
		- 常见故障：
			- 缺页：当CPU引用虚拟内存地址对应的物理地址不存在时，会发生故障，报异常。缺页异常是能够修正的，有着专门的缺页处理程序，他会将缺失的物理页从磁盘中重新调进主存。而后再次执行引起故障的指令时便能够顺利执行了。
	-
		- 终止：执行指令的过程中发生了一些不可修复的错误，程序无法继续执行，只能终止，通常会是一些硬件的错误。
- 对于中断，是专门使用中断处理芯片来处理外设的一些中断信号。这个芯片就是8259芯片。这个芯片的作用就是定义中断向量描述表，也就是各个中断向量与各个错误的对应，即IDT。
- 中断处理代码
  
  ```
  #include "interrupt.h"
  #include "stdint.h"
  #include "global.h"
  #include "io.h"
  #include "print.h"
  
  #define PIC_M_CTRL 0x20	       // 这里用的可编程中断控制器是8259A,主片的控制端口是0x20
  #define PIC_M_DATA 0x21	       // 主片的数据端口是0x21
  #define PIC_S_CTRL 0xa0	       // 从片的控制端口是0xa0
  #define PIC_S_DATA 0xa1	       // 从片的数据端口是0xa1
  
  #define IDT_DESC_CNT 0x21      // 目前总共支持的中断数
  
  /*中断门描述符结构体*/
  struct gate_desc {
   uint16_t    func_offset_low_word;
   uint16_t    selector;
   uint8_t     dcount;   //此项为双字计数字段，是门描述符中的第4字节。此项固定值，不用考虑
   uint8_t     attribute;
   uint16_t    func_offset_high_word;
  };
  
  // 静态函数声明,非必须
  static void make_idt_desc(struct gate_desc* p_gdesc, uint8_t attr, intr_handler function);
  static struct gate_desc idt[IDT_DESC_CNT];   // idt是中断描述符表,本质上就是个中断门描述符数组
  
  char* intr_name[IDT_DESC_CNT];		     // 用于保存异常的名字
  intr_handler idt_table[IDT_DESC_CNT];	     // 定义中断处理程序数组.在kernel.S中定义的intrXXentry只是中断处理程序的入口,最终调用的是ide_table中的处理程序
  extern intr_handler intr_entry_table[IDT_DESC_CNT];	    // 声明引用定义在kernel.S中的中断处理函数入口数组
  
  /* 初始化可编程中断控制器8259A */
  static void pic_init(void) {
  
   /* 初始化主片 */
   outb (PIC_M_CTRL, 0x11);   // ICW1: 边沿触发,级联8259, 需要ICW4.
   outb (PIC_M_DATA, 0x20);   // ICW2: 起始中断向量号为0x20,也就是IR[0-7] 为 0x20 ~ 0x27.
   outb (PIC_M_DATA, 0x04);   // ICW3: IR2接从片.
   outb (PIC_M_DATA, 0x01);   // ICW4: 8086模式, 正常EOI
  
   /* 初始化从片 */
   outb (PIC_S_CTRL, 0x11);    // ICW1: 边沿触发,级联8259, 需要ICW4.
   outb (PIC_S_DATA, 0x28);    // ICW2: 起始中断向量号为0x28,也就是IR[8-15] 为 0x28 ~ 0x2F.
   outb (PIC_S_DATA, 0x02);    // ICW3: 设置从片连接到主片的IR2引脚
   outb (PIC_S_DATA, 0x01);    // ICW4: 8086模式, 正常EOI
  
   /* 打开主片上IR0,也就是目前只接受时钟产生的中断 */
   outb (PIC_M_DATA, 0xfe);
   outb (PIC_S_DATA, 0xff);
  
   put_str("   pic_init done\n");
  }
  
  /* 创建中断门描述符 */
  static void make_idt_desc(struct gate_desc* p_gdesc, uint8_t attr, intr_handler function) {
   p_gdesc->func_offset_low_word = (uint32_t)function & 0x0000FFFF;
   p_gdesc->selector = SELECTOR_K_CODE;
   p_gdesc->dcount = 0;
   p_gdesc->attribute = attr;
   p_gdesc->func_offset_high_word = ((uint32_t)function & 0xFFFF0000) >> 16;
  }
  
  /*初始化中断描述符表*/
  static void idt_desc_init(void) {
   int i;
   for (i = 0; i < IDT_DESC_CNT; i++) {
      make_idt_desc(&idt[i], IDT_DESC_ATTR_DPL0, intr_entry_table[i]);
   }
   put_str("   idt_desc_init done\n");
  }
  
  /* 通用的中断处理函数,一般用在异常出现时的处理 */
  static void general_intr_handler(uint8_t vec_nr) {
   if (vec_nr == 0x27 || vec_nr == 0x2f) {	// 0x2f是从片8259A上的最后一个irq引脚，保留
      return;		//IRQ7和IRQ15会产生伪中断(spurious interrupt),无须处理。
   }
   put_str("int vector: 0x");
   put_int(vec_nr);
   put_char('\n');
  }
  
  /* 完成一般中断处理函数注册及异常名称注册 */
  static void exception_init(void) {			    // 完成一般中断处理函数注册及异常名称注册
   int i;
   for (i = 0; i < IDT_DESC_CNT; i++) {
  
  /* idt_table数组中的函数是在进入中断后根据中断向量号调用的,
  * 见kernel/kernel.S的call [idt_table + %1*4] */
      idt_table[i] = general_intr_handler;		    // 默认为general_intr_handler。
  					    // 以后会由register_handler来注册具体处理函数。
      intr_name[i] = "unknown";				    // 先统一赋值为unknown
   }
   intr_name[0] = "#DE Divide Error";
   intr_name[1] = "#DB Debug Exception";
   intr_name[2] = "NMI Interrupt";
   intr_name[3] = "#BP Breakpoint Exception";
   intr_name[4] = "#OF Overflow Exception";
   intr_name[5] = "#BR BOUND Range Exceeded Exception";
   intr_name[6] = "#UD Invalid Opcode Exception";
   intr_name[7] = "#NM Device Not Available Exception";
   intr_name[8] = "#DF Double Fault Exception";
   intr_name[9] = "Coprocessor Segment Overrun";
   intr_name[10] = "#TS Invalid TSS Exception";
   intr_name[11] = "#NP Segment Not Present";
   intr_name[12] = "#SS Stack Fault Exception";
   intr_name[13] = "#GP General Protection Exception";
   intr_name[14] = "#PF Page-Fault Exception";
   // intr_name[15] 第15项是intel保留项，未使用
   intr_name[16] = "#MF x87 FPU Floating-Point Error";
   intr_name[17] = "#AC Alignment Check Exception";
   intr_name[18] = "#MC Machine-Check Exception";
   intr_name[19] = "#XF SIMD Floating-Point Exception";
  
  }
  
  /*完成有关中断的所有初始化工作*/
  void idt_init() {
   put_str("idt_init start\n");
   idt_desc_init();	   // 初始化中断描述符表
   exception_init();	   // 异常名初始化并注册通常的中断处理函数
   pic_init();		   // 初始化8259A
  
   /* 加载idt */
   uint64_t idt_operand = ((sizeof(idt) - 1) | ((uint64_t)(uint32_t)idt << 16));
   asm volatile("lidt %0" : : "m" (idt_operand));
   put_str("idt_init done\n");
  }
  ```
### 3.5 内存管理
#### 3.5.1 make和makefile命令
- 代码变成可执行文件，叫做编译（compile）；先编译这个，还是先编译那个（即编译的安排），叫做构建（build）
- make是最常用的构建工具，诞生于1977年，主要用于C语言的项目。但是实际上 ，任何只要某个文件有变化，就要重新构建的项目，都可以用Make构建。
- make只是一个根据指定的Shell命令进行构建的工具。它的规则很简单，你规定要构建哪个文件、它依赖哪些源文件，当那些文件有变动时，如何重新构建它。
##### 3.5.1.1 makefile命令
- 构建规则都写在Makefile文件里面，要学会如何Make命令，就必须学会如何编写Makefile文件。
- Makefile文件由一系列规则（rules）构成。每条规则的形式如下。
  
  ```
  <target : <prerequisites
  [tab]  <commands
  ```
- 上面第一行冒号前面的部分，叫做"目标"（target），冒号后面的部分叫做"前置条件"（prerequisites）；第二行必须由一个tab键起首，后面跟着"命令"（commands）。
- "目标"是必需的，不可省略；"前置条件"和"命令"都是可选的，但是两者之中必须至少存在一个。
- 每条规则就明确两件事：构建目标的前置条件是什么，以及如何构建。
- [makefile命令的具体使用方法](https://blog.csdn.net/weixin_44966641/article/details/120572185)
- makefile文件的内容：
  
  ```
  BUILD_DIR = ./build
  ENTRY_POINT = 0xc0001500
  AS = nasm
  CC = gcc
  LD = ld
  LIB = -I lib/ -I lib/kernel/ -I lib/user/ -I kernel/ -I device/
  ASFLAGS = -f elf
  CFLAGS = -Wall $(LIB) -c -fno-builtin -W -Wstrict-prototypes \
         -Wmissing-prototypes
  LDFLAGS = -Ttext $(ENTRY_POINT) -e main -Map $(BUILD_DIR)/kernel.map
  OBJS = $(BUILD_DIR)/main.o $(BUILD_DIR)/init.o $(BUILD_DIR)/interrupt.o \
      $(BUILD_DIR)/timer.o $(BUILD_DIR)/kernel.o $(BUILD_DIR)/print.o \
      $(BUILD_DIR)/debug.o
  
  ##############     c代码编译     ###############
  $(BUILD_DIR)/main.o: kernel/main.c lib/kernel/print.h \
        lib/stdint.h kernel/init.h
  $(CC) $(CFLAGS) $< -o $@
  
  $(BUILD_DIR)/init.o: kernel/init.c kernel/init.h lib/kernel/print.h \
        lib/stdint.h kernel/interrupt.h device/timer.h
  $(CC) $(CFLAGS) $< -o $@
  
  $(BUILD_DIR)/interrupt.o: kernel/interrupt.c kernel/interrupt.h \
        lib/stdint.h kernel/global.h lib/kernel/io.h lib/kernel/print.h
  $(CC) $(CFLAGS) $< -o $@
  
  $(BUILD_DIR)/timer.o: device/timer.c device/timer.h lib/stdint.h\
         lib/kernel/io.h lib/kernel/print.h
  $(CC) $(CFLAGS) $< -o $@
  
  $(BUILD_DIR)/debug.o: kernel/debug.c kernel/debug.h \
        lib/kernel/print.h lib/stdint.h kernel/interrupt.h
  $(CC) $(CFLAGS) $< -o $@
  
  ##############    汇编代码编译    ###############
  $(BUILD_DIR)/kernel.o: kernel/kernel.S
  $(AS) $(ASFLAGS) $< -o $@
  $(BUILD_DIR)/print.o: lib/kernel/print.S
  $(AS) $(ASFLAGS) $< -o $@
  
  ##############    链接所有目标文件    #############
  $(BUILD_DIR)/kernel.bin: $(OBJS)
  $(LD) $(LDFLAGS) $^ -o $@
  
  .PHONY : mk_dir hd clean all
  
  mk_dir:
  if [[ ! -d $(BUILD_DIR) ]];then mkdir $(BUILD_DIR);fi
  
  hd:
  dd if=$(BUILD_DIR)/kernel.bin \
           of=/home/work/my_workspace/bochs/hd60M.img \
           bs=512 count=200 seek=9 conv=notrunc
  
  clean:
  cd $(BUILD_DIR) && rm -f ./*
  
  build: $(BUILD_DIR)/kernel.bin
  
  all: mk_dir build hd
  ```
#### 3.5.2 内存管理
- 内存管理：操作系统对内存的划分和动态分配
- 内存管理的功能有
  
  ![](../../assets/operating-systems/014_1702427793530-a1d06d39-ea86-4518-92c6-92136eac2ab6.png)
  
- 内存管理系统实际上就是将现在的电脑内的内存空间分为给操作系统内核执行的空间和用户进程执行的空间两部分，并对这两部分进行相应的映射管理。因为在保护模式之下，所有的地址都是虚拟地址，需要通过一张表来进行相应的映射才可以使用。
- memory.h
  
  ```
  #ifndef __KERNEL_MEMORY_H
  #define __KERNEL_MEMORY_H
  #include "stdint.h"
  #include "bitmap.h"
  
  /* 内存池标记,用于判断用哪个内存池 */
  enum pool_flags {
   PF_KERNEL = 1,    // 内核内存池
   PF_USER = 2	     // 用户内存池
  };
  
  #define	 PG_P_1	  1	// 页表项或页目录项存在属性位
  #define	 PG_P_0	  0	// 页表项或页目录项存在属性位
  #define	 PG_RW_R  0	// R/W 属性位值, 读/执行
  #define	 PG_RW_W  2	// R/W 属性位值, 读/写/执行
  #define	 PG_US_S  0	// U/S 属性位值, 系统级
  #define	 PG_US_U  4	// U/S 属性位值, 用户级
  
  /* 用于虚拟地址管理 */
  struct virtual_addr {
  /* 虚拟地址用到的位图结构，用于记录哪些虚拟地址被占用了。以页为单位。*/
   struct bitmap vaddr_bitmap;
  /* 管理的虚拟地址 */
   uint32_t vaddr_start;
  };
  
  extern struct pool kernel_pool, user_pool;
  void mem_init(void);
  void* get_kernel_pages(uint32_t pg_cnt);
  void* malloc_page(enum pool_flags pf, uint32_t pg_cnt);
  void malloc_init(void);
  uint32_t* pte_ptr(uint32_t vaddr);
  uint32_t* pde_ptr(uint32_t vaddr);
  #endif
  ```
- memory.c
  
  ```
  #include "memory.h"
  #include "bitmap.h"
  #include "stdint.h"
  #include "global.h"
  #include "debug.h"
  #include "print.h"
  #include "string.h"
  
  #define PG_SIZE 4096
  
  /***************  位图地址 ********************
  * 因为0xc009f000是内核主线程栈顶，0xc009e000是内核主线程的pcb.
  * 一个页框大小的位图可表示128M内存, 位图位置安排在地址0xc009a000,
  * 这样本系统最大支持4个页框的位图,即512M */
  #define MEM_BITMAP_BASE 0xc009a000
  /*************************************/
  
  #define PDE_IDX(addr) ((addr & 0xffc00000) >> 22)
  #define PTE_IDX(addr) ((addr & 0x003ff000) >> 12)
  
  /* 0xc0000000是内核从虚拟地址3G起. 0x100000意指跨过低端1M内存,使虚拟地址在逻辑上连续 */
  #define K_HEAP_START 0xc0100000
  
  /* 内存池结构,生成两个实例用于管理内核内存池和用户内存池 */
  struct pool {
   struct bitmap pool_bitmap;	 // 本内存池用到的位图结构,用于管理物理内存
   uint32_t phy_addr_start;	 // 本内存池所管理物理内存的起始地址
   uint32_t pool_size;		 // 本内存池字节容量
  };
  
  struct pool kernel_pool, user_pool;      // 生成内核内存池和用户内存池
  struct virtual_addr kernel_vaddr;	 // 此结构是用来给内核分配虚拟地址
  
  /* 在pf表示的虚拟内存池中申请pg_cnt个虚拟页,
  * 成功则返回虚拟页的起始地址, 失败则返回NULL */
  static void* vaddr_get(enum pool_flags pf, uint32_t pg_cnt) {
   int vaddr_start = 0, bit_idx_start = -1;
   uint32_t cnt = 0;
   if (pf == PF_KERNEL) {
      bit_idx_start  = bitmap_scan(&kernel_vaddr.vaddr_bitmap, pg_cnt);
      if (bit_idx_start == -1) {
  return NULL;
      }
      while(cnt < pg_cnt) {
  bitmap_set(&kernel_vaddr.vaddr_bitmap, bit_idx_start + cnt++, 1);
      }
      vaddr_start = kernel_vaddr.vaddr_start + bit_idx_start * PG_SIZE;
   } else {
   // 用户内存池,将来实现用户进程再补充
   }
   return (void*)vaddr_start;
  }
  
  /* 得到虚拟地址vaddr对应的pte指针*/
  uint32_t* pte_ptr(uint32_t vaddr) {
   /* 先访问到页表自己 + \
    * 再用页目录项pde(页目录内页表的索引)做为pte的索引访问到页表 + \
    * 再用pte的索引做为页内偏移*/
   uint32_t* pte = (uint32_t*)(0xffc00000 + \
  ((vaddr & 0xffc00000) >> 10) + \
  PTE_IDX(vaddr) * 4);
   return pte;
  }
  
  /* 得到虚拟地址vaddr对应的pde的指针 */
  uint32_t* pde_ptr(uint32_t vaddr) {
   /* 0xfffff是用来访问到页表本身所在的地址 */
   uint32_t* pde = (uint32_t*)((0xfffff000) + PDE_IDX(vaddr) * 4);
   return pde;
  }
  
  /* 在m_pool指向的物理内存池中分配1个物理页,
  * 成功则返回页框的物理地址,失败则返回NULL */
  static void* palloc(struct pool* m_pool) {
   /* 扫描或设置位图要保证原子操作 */
   int bit_idx = bitmap_scan(&m_pool->pool_bitmap, 1);    // 找一个物理页面
   if (bit_idx == -1 ) {
      return NULL;
   }
   bitmap_set(&m_pool->pool_bitmap, bit_idx, 1);	// 将此位bit_idx置1
   uint32_t page_phyaddr = ((bit_idx * PG_SIZE) + m_pool->phy_addr_start);
   return (void*)page_phyaddr;
  }
  
  /* 页表中添加虚拟地址_vaddr与物理地址_page_phyaddr的映射 */
  static void page_table_add(void* _vaddr, void* _page_phyaddr) {
   uint32_t vaddr = (uint32_t)_vaddr, page_phyaddr = (uint32_t)_page_phyaddr;
   uint32_t* pde = pde_ptr(vaddr);
   uint32_t* pte = pte_ptr(vaddr);
  
  /************************   注意   *************************
  * 执行*pte,会访问到空的pde。所以确保pde创建完成后才能执行*pte,
  * 否则会引发page_fault。因此在*pde为0时,*pte只能出现在下面else语句块中的*pde后面。
  * *********************************************************/
   /* 先在页目录内判断目录项的P位，若为1,则表示该表已存在 */
   if (*pde & 0x00000001) {	 // 页目录项和页表项的第0位为P,此处判断目录项是否存在
      ASSERT(!(*pte & 0x00000001));
  
      if (!(*pte & 0x00000001)) {   // 只要是创建页表,pte就应该不存在,多判断一下放心
  *pte = (page_phyaddr | PG_US_U | PG_RW_W | PG_P_1);    // US=1,RW=1,P=1
      } else {			    //应该不会执行到这，因为上面的ASSERT会先执行。
  PANIC("pte repeat");
  *pte = (page_phyaddr | PG_US_U | PG_RW_W | PG_P_1);      // US=1,RW=1,P=1
      }
   } else {			    // 页目录项不存在,所以要先创建页目录再创建页表项.
      /* 页表中用到的页框一律从内核空间分配 */
      uint32_t pde_phyaddr = (uint32_t)palloc(&kernel_pool);
  
      *pde = (pde_phyaddr | PG_US_U | PG_RW_W | PG_P_1);
  
      /* 分配到的物理页地址pde_phyaddr对应的物理内存清0,
       * 避免里面的陈旧数据变成了页表项,从而让页表混乱.
       * 访问到pde对应的物理地址,用pte取高20位便可.
       * 因为pte是基于该pde对应的物理地址内再寻址,
       * 把低12位置0便是该pde对应的物理页的起始*/
      memset((void*)((int)pte & 0xfffff000), 0, PG_SIZE);
  
      ASSERT(!(*pte & 0x00000001));
      *pte = (page_phyaddr | PG_US_U | PG_RW_W | PG_P_1);      // US=1,RW=1,P=1
   }
  }
  
  /* 分配pg_cnt个页空间,成功则返回起始虚拟地址,失败时返回NULL */
  void* malloc_page(enum pool_flags pf, uint32_t pg_cnt) {
   ASSERT(pg_cnt > 0 && pg_cnt < 3840);
  /***********   malloc_page的原理是三个动作的合成:   ***********
      1通过vaddr_get在虚拟内存池中申请虚拟地址
      2通过palloc在物理内存池中申请物理页
      3通过page_table_add将以上得到的虚拟地址和物理地址在页表中完成映射
  ***************************************************************/
   void* vaddr_start = vaddr_get(pf, pg_cnt);
   if (vaddr_start == NULL) {
      return NULL;
   }
  
   uint32_t vaddr = (uint32_t)vaddr_start, cnt = pg_cnt;
   struct pool* mem_pool = pf & PF_KERNEL ? &kernel_pool : &user_pool;
  
   /* 因为虚拟地址是连续的,但物理地址可以是不连续的,所以逐个做映射*/
   while (cnt-- > 0) {
      void* page_phyaddr = palloc(mem_pool);
      if (page_phyaddr == NULL) {  // 失败时要将曾经已申请的虚拟地址和物理页全部回滚，在将来完成内存回收时再补充
  return NULL;
      }
      page_table_add((void*)vaddr, page_phyaddr); // 在页表中做映射
      vaddr += PG_SIZE;		 // 下一个虚拟页
   }
   return vaddr_start;
  }
  
  /* 从内核物理内存池中申请pg_cnt页内存,成功则返回其虚拟地址,失败则返回NULL */
  void* get_kernel_pages(uint32_t pg_cnt) {
   void* vaddr =  malloc_page(PF_KERNEL, pg_cnt);
   if (vaddr != NULL) {	   // 若分配的地址不为空,将页框清0后返回
      memset(vaddr, 0, pg_cnt * PG_SIZE);
   }
   return vaddr;
  }
  
  /* 初始化内存池 */
  static void mem_pool_init(uint32_t all_mem) {
   put_str("   mem_pool_init start\n");
   uint32_t page_table_size = PG_SIZE * 256;	  // 页表大小= 1页的页目录表+第0和第768个页目录项指向同一个页表+
                                                  // 第769~1022个页目录项共指向254个页表,共256个页框
   uint32_t used_mem = page_table_size + 0x100000;	  // 0x100000为低端1M内存
   uint32_t free_mem = all_mem - used_mem;
   uint16_t all_free_pages = free_mem / PG_SIZE;		  // 1页为4k,不管总内存是不是4k的倍数,
  						  // 对于以页为单位的内存分配策略，不足1页的内存不用考虑了。
   uint16_t kernel_free_pages = all_free_pages / 2;
   uint16_t user_free_pages = all_free_pages - kernel_free_pages;
  
  /* 为简化位图操作，余数不处理，坏处是这样做会丢内存。
  好处是不用做内存的越界检查,因为位图表示的内存少于实际物理内存*/
   uint32_t kbm_length = kernel_free_pages / 8;			  // Kernel BitMap的长度,位图中的一位表示一页,以字节为单位
   uint32_t ubm_length = user_free_pages / 8;			  // User BitMap的长度.
  
   uint32_t kp_start = used_mem;				  // Kernel Pool start,内核内存池的起始地址
   uint32_t up_start = kp_start + kernel_free_pages * PG_SIZE;	  // User Pool start,用户内存池的起始地址
  
   kernel_pool.phy_addr_start = kp_start;
   user_pool.phy_addr_start   = up_start;
  
   kernel_pool.pool_size = kernel_free_pages * PG_SIZE;
   user_pool.pool_size	 = user_free_pages * PG_SIZE;
  
   kernel_pool.pool_bitmap.btmp_bytes_len = kbm_length;
   user_pool.pool_bitmap.btmp_bytes_len	  = ubm_length;
  
  /*********    内核内存池和用户内存池位图   ***********
  *   位图是全局的数据，长度不固定。
  *   全局或静态的数组需要在编译时知道其长度，
  *   而我们需要根据总内存大小算出需要多少字节。
  *   所以改为指定一块内存来生成位图.
  *   ************************************************/
  // 内核使用的最高地址是0xc009f000,这是主线程的栈地址.(内核的大小预计为70K左右)
  // 32M内存占用的位图是2k.内核内存池的位图先定在MEM_BITMAP_BASE(0xc009a000)处.
   kernel_pool.pool_bitmap.bits = (void*)MEM_BITMAP_BASE;
  
  /* 用户内存池的位图紧跟在内核内存池位图之后 */
   user_pool.pool_bitmap.bits = (void*)(MEM_BITMAP_BASE + kbm_length);
   /******************** 输出内存池信息 **********************/
   put_str("      kernel_pool_bitmap_start:");put_int((int)kernel_pool.pool_bitmap.bits);
   put_str(" kernel_pool_phy_addr_start:");put_int(kernel_pool.phy_addr_start);
   put_str("\n");
   put_str("      user_pool_bitmap_start:");put_int((int)user_pool.pool_bitmap.bits);
   put_str(" user_pool_phy_addr_start:");put_int(user_pool.phy_addr_start);
   put_str("\n");
  
   /* 将位图置0*/
   bitmap_init(&kernel_pool.pool_bitmap);
   bitmap_init(&user_pool.pool_bitmap);
  
   /* 下面初始化内核虚拟地址的位图,按实际物理内存大小生成数组。*/
   kernel_vaddr.vaddr_bitmap.btmp_bytes_len = kbm_length;      // 用于维护内核堆的虚拟地址,所以要和内核内存池大小一致
  
  /* 位图的数组指向一块未使用的内存,目前定位在内核内存池和用户内存池之外*/
   kernel_vaddr.vaddr_bitmap.bits = (void*)(MEM_BITMAP_BASE + kbm_length + ubm_length);
  
   kernel_vaddr.vaddr_start = K_HEAP_START;
   bitmap_init(&kernel_vaddr.vaddr_bitmap);
   put_str("   mem_pool_init done\n");
  }
  
  /* 内存管理部分初始化入口 */
  void mem_init() {
   put_str("mem_init start\n");
   uint32_t mem_bytes_total = (*(uint32_t*)(0xb00));
   mem_pool_init(mem_bytes_total);	  // 初始化内存池
   put_str("mem_init done\n");
  }
  ```
### 3.6 进程和线程
#### 3.6.1 概念
- 进程：操作系统分配资源的最小单位
- 线程：CPU调度的最小单位
	- 每个线程共享进程的代码段
	- 每个线程共享进程的数据段
	- 每个线程共享进程的堆
	- 每个线程都有自己的栈和一些私有的数据，所以相互之间可以不受影响
- 以上的意思就是进程是线程的”容器“，而线程是可以被CPU调度的最小单元。
- 执行流：逻辑上独立的指令区域，简单点就是能上CPU执行的，它具有：
	- 内存资源
	- 一套寄存器映像
- 独立体现在每个执行流都有自己的栈
- 线程就是一套机制，为一般的代码块创造上下文环境，从而让代码块独立，使这块代码块能被调度器认可，从而能被专门调度到处理器上执行。
- 比如一个进程上有多个函数，那么对函数A pthread_create，其实就是为函数A创建上下文，让它成为了能在CPU上执行的独立指令区域，即执行流。
- 线程本质上就是函数。[1]
- 代码块（函数） + 上下文 = 执行流（线程），可被OS调度。
- 进程 = 资源 + 线程
#### 3.6.2 用户级线程和内核级线程
- 根据运行环境和调度者的身份，线程可分为内核线程和用户线程。人为分的，CPU无所谓你内核还是用户。
	- 内核线程运行在内核空间，由内核来调度
	- 用户线程运行在用户空间，线程库调度
- 那操作系统怎么给这些用户线程分配时间片运行呢？
	- 答案是内核线程。操作系统只能“看到”内核线程，当进程的一个内核线程获得CPU的使用权后，它就加载并运行一个用户线程。可以说内核线程相当于用户线程运行的“容器”。
#### 3.6.3 简单的线程实现
- thread.c
  
  ```
  #include "thread.h"
  #include "stdint.h"
  #include "string.h"
  #include "global.h"
  #include "memory.h"
  
  #define PG_SIZE 4096
  
  /* 由kernel_thread去执行function(func_arg) */
  static void kernel_thread(thread_func* function, void* func_arg) {
   function(func_arg);
  }
  
  /* 初始化线程栈thread_stack,将待执行的函数和参数放到thread_stack中相应的位置 */
  void thread_create(struct task_struct* pthread, thread_func function, void* func_arg) {
   /* 先预留中断使用栈的空间,可见thread.h中定义的结构 */
   pthread->self_kstack -= sizeof(struct intr_stack);
  
   /* 再留出线程栈空间,可见thread.h中定义 */
   pthread->self_kstack -= sizeof(struct thread_stack);
   struct thread_stack* kthread_stack = (struct thread_stack*)pthread->self_kstack;
   kthread_stack->eip = kernel_thread;
   kthread_stack->function = function;
   kthread_stack->func_arg = func_arg;
   kthread_stack->ebp = kthread_stack->ebx = kthread_stack->esi = kthread_stack->edi = 0;
  }
  
  /* 初始化线程基本信息 */
  void init_thread(struct task_struct* pthread, char* name, int prio) {
   memset(pthread, 0, sizeof(*pthread));
   strcpy(pthread->name, name);
   pthread->status = TASK_RUNNING;
   pthread->priority = prio;
  /* self_kstack是线程自己在内核态下使用的栈顶地址 */
   pthread->self_kstack = (uint32_t*)((uint32_t)pthread + PG_SIZE);
   pthread->stack_magic = 0x19870916;	  // 自定义的魔数
  }
  
  /* 创建一优先级为prio的线程,线程名为name,线程所执行的函数是function(func_arg) */
  struct task_struct* thread_start(char* name, int prio, thread_func function, void* func_arg) {
  /* pcb都位于内核空间,包括用户进程的pcb也是在内核空间 */
   struct task_struct* thread = get_kernel_pages(1);
  
   init_thread(thread, name, prio);
   thread_create(thread, function, func_arg);
  
   asm volatile ("movl %0, %%esp; pop %%ebp; pop %%ebx; pop %%edi; pop %%esi; ret" : : "g" (thread->self_kstack) : "memory");
   return thread;
  }
  ```
- thread.h
  
  ```
  #ifndef __THREAD_THREAD_H
  #define __THREAD_THREAD_H
  #include "stdint.h"
  
  /* 自定义通用函数类型,它将在很多线程函数中做为形参类型 */
  typedef void thread_func(void*);
  
  /* 进程或线程的状态 */
  enum task_status {
   TASK_RUNNING,
   TASK_READY,
   TASK_BLOCKED,
   TASK_WAITING,
   TASK_HANGING,
   TASK_DIED
  };
  
  /***********   中断栈intr_stack   ***********
  * 此结构用于中断发生时保护程序(线程或进程)的上下文环境:
  * 进程或线程被外部中断或软中断打断时,会按照此结构压入上下文
  * 寄存器,  intr_exit中的出栈操作是此结构的逆操作
  * 此栈在线程自己的内核栈中位置固定,所在页的最顶端
  ********************************************/
  struct intr_stack {
    uint32_t vec_no;	 // kernel.S 宏VECTOR中push %1压入的中断号
    uint32_t edi;
    uint32_t esi;
    uint32_t ebp;
    uint32_t esp_dummy;	 // 虽然pushad把esp也压入,但esp是不断变化的,所以会被popad忽略
    uint32_t ebx;
    uint32_t edx;
    uint32_t ecx;
    uint32_t eax;
    uint32_t gs;
    uint32_t fs;
    uint32_t es;
    uint32_t ds;
  
  /* 以下由cpu从低特权级进入高特权级时压入 */
    uint32_t err_code;		 // err_code会被压入在eip之后
    void (*eip) (void);
    uint32_t cs;
    uint32_t eflags;
    void* esp;
    uint32_t ss;
  };
  
  /***********  线程栈thread_stack  ***********
  * 线程自己的栈,用于存储线程中待执行的函数
  * 此结构在线程自己的内核栈中位置不固定,
  * 用在switch_to时保存线程环境。
  * 实际位置取决于实际运行情况。
  ******************************************/
  struct thread_stack {
   uint32_t ebp;
   uint32_t ebx;
   uint32_t edi;
   uint32_t esi;
  
  /* 线程第一次执行时,eip指向待调用的函数kernel_thread
  其它时候,eip是指向switch_to的返回地址*/
   void (*eip) (thread_func* func, void* func_arg);
  
  /*****   以下仅供第一次被调度上cpu时使用   ****/
  
  /* 参数unused_ret只为占位置充数为返回地址 */
   void (*unused_retaddr);
   thread_func* function;   // 由Kernel_thread所调用的函数名
   void* func_arg;    // 由Kernel_thread所调用的函数所需的参数
  };
  
  /* 进程或线程的pcb,程序控制块 */
  struct task_struct {
   uint32_t* self_kstack;	 // 各内核线程都用自己的内核栈
   enum task_status status;
   uint8_t priority;		 // 线程优先级
   char name[16];
   uint32_t stack_magic;	 // 用这串数字做栈的边界标记,用于检测栈的溢出
  };
  
  void thread_create(struct task_struct* pthread, thread_func function, void* func_arg);
  void init_thread(struct task_struct* pthread, char* name, int prio);
  struct task_struct* thread_start(char* name, int prio, thread_func function, void* func_arg);
  #endif
  ```
#### 3.6.4 内核数据结构队列的实现
- 在内核中，需要一些数据结构来实现相应的功能，比如，线程的调度问题。
- 我们使用的是时间片轮转法来进行的CPU调度，因此我们需要先来实现一下队列的相关内容。
- list.h
  
  ```
  #ifndef __LIB_KERNEL_LIST_H
  #define __LIB_KERNEL_LIST_H
  #include "global.h"
  
  #define offset(struct_type,member) (int)(&((struct_type*)0)->member)
  #define elem2entry(struct_type, struct_member_name, elem_ptr) \
  (struct_type*)((int)elem_ptr - offset(struct_type, struct_member_name))
  
  /**********   定义链表结点成员结构   ***********
  *结点中不需要数据成元,只要求前驱和后继结点指针*/
  struct list_elem {
   struct list_elem* prev; // 前躯结点
   struct list_elem* next; // 后继结点
  };
  
  /* 链表结构,用来实现队列 */
  struct list {
  /* head是队首,是固定不变的，不是第1个元素,第1个元素为head.next */
   struct list_elem head;
  /* tail是队尾,同样是固定不变的 */
   struct list_elem tail;
  };
  
  /* 自定义函数类型function,用于在list_traversal中做回调函数 */
  typedef bool (function)(struct list_elem*, int arg);
  
  void list_init (struct list*);
  void list_insert_before(struct list_elem* before, struct list_elem* elem);
  void list_push(struct list* plist, struct list_elem* elem);
  void list_iterate(struct list* plist);
  void list_append(struct list* plist, struct list_elem* elem);  
  void list_remove(struct list_elem* pelem);
  struct list_elem* list_pop(struct list* plist);
  bool list_empty(struct list* plist);
  uint32_t list_len(struct list* plist);
  struct list_elem* list_traversal(struct list* plist, function func, int arg);
  bool elem_find(struct list* plist, struct list_elem* obj_elem);
  #endif
  ```
- list.c
  
  ```
  #include "list.h"
  #include "interrupt.h"
  
  /* 初始化双向链表list */
  void list_init (struct list* list) {
   list->head.prev = NULL;
   list->head.next = &list->tail;
   list->tail.prev = &list->head;
   list->tail.next = NULL;
  }
  
  /* 把链表元素elem插入在元素before之前 */
  void list_insert_before(struct list_elem* before, struct list_elem* elem) {
   enum intr_status old_status = intr_disable();
  
  /* 将before前驱元素的后继元素更新为elem, 暂时使before脱离链表*/
   before->prev->next = elem;
  
  /* 更新elem自己的前驱结点为before的前驱,
  * 更新elem自己的后继结点为before, 于是before又回到链表 */
   elem->prev = before->prev;
   elem->next = before;
  
  /* 更新before的前驱结点为elem */
   before->prev = elem;
  
   intr_set_status(old_status);
  }
  
  /* 添加元素到列表队首,类似栈push操作 */
  void list_push(struct list* plist, struct list_elem* elem) {
   list_insert_before(plist->head.next, elem); // 在队头插入elem
  }
  
  /* 追加元素到链表队尾,类似队列的先进先出操作 */
  void list_append(struct list* plist, struct list_elem* elem) {
   list_insert_before(&plist->tail, elem);     // 在队尾的前面插入
  }
  
  /* 使元素pelem脱离链表 */
  void list_remove(struct list_elem* pelem) {
   enum intr_status old_status = intr_disable();
  
   pelem->prev->next = pelem->next;
   pelem->next->prev = pelem->prev;
  
   intr_set_status(old_status);
  }
  
  /* 将链表第一个元素弹出并返回,类似栈的pop操作 */
  struct list_elem* list_pop(struct list* plist) {
   struct list_elem* elem = plist->head.next;
   list_remove(elem);
   return elem;
  }
  
  /* 从链表中查找元素obj_elem,成功时返回true,失败时返回false */
  bool elem_find(struct list* plist, struct list_elem* obj_elem) {
   struct list_elem* elem = plist->head.next;
   while (elem != &plist->tail) {
      if (elem == obj_elem) {
  return true;
      }
      elem = elem->next;
   }
   return false;
  }
  
  /* 把列表plist中的每个元素elem和arg传给回调函数func,
  * arg给func用来判断elem是否符合条件.
  * 本函数的功能是遍历列表内所有元素,逐个判断是否有符合条件的元素。
  * 找到符合条件的元素返回元素指针,否则返回NULL. */
  struct list_elem* list_traversal(struct list* plist, function func, int arg) {
   struct list_elem* elem = plist->head.next;
  /* 如果队列为空,就必然没有符合条件的结点,故直接返回NULL */
   if (list_empty(plist)) {
      return NULL;
   }
  
   while (elem != &plist->tail) {
      if (func(elem, arg)) {		  // func返回ture则认为该元素在回调函数中符合条件,命中,故停止继续遍历
  return elem;
      }					  // 若回调函数func返回true,则继续遍历
      elem = elem->next;	       
   }
   return NULL;
  }
  
  /* 返回链表长度 */
  uint32_t list_len(struct list* plist) {
   struct list_elem* elem = plist->head.next;
   uint32_t length = 0;
   while (elem != &plist->tail) {
      length++;
      elem = elem->next;
   }
   return length;
  }
  
  /* 判断链表是否为空,空时返回true,否则返回false */
  bool list_empty(struct list* plist) {		// 判断队列是否为空
   return (plist->head.next == &plist->tail ? true : false);
  }
  ```
#### 3.6.5 多线程调度
- 多线程调度涉及到的问题主要就是，首先根据每个任务占有CPU的时间进行分配调度，其次就是遇到中断时，需要将中断前的场景保存下来，然后恢复中断前的场景这样几个问题。
- thread.h
  
  ```
  #ifndef __THREAD_THREAD_H
  #define __THREAD_THREAD_H
  #include "stdint.h"
  #include "list.h"
  
  /* 自定义通用函数类型,它将在很多线程函数中做为形参类型 */
  typedef void thread_func(void*);
  
  /* 进程或线程的状态 */
  enum task_status {
   TASK_RUNNING,
   TASK_READY,
   TASK_BLOCKED,
   TASK_WAITING,
   TASK_HANGING,
   TASK_DIED
  };
  
  /***********   中断栈intr_stack   ***********
  * 此结构用于中断发生时保护程序(线程或进程)的上下文环境:
  * 进程或线程被外部中断或软中断打断时,会按照此结构压入上下文
  * 寄存器,  intr_exit中的出栈操作是此结构的逆操作
  * 此栈在线程自己的内核栈中位置固定,所在页的最顶端
  ********************************************/
  struct intr_stack {
    uint32_t vec_no;	 // kernel.S 宏VECTOR中push %1压入的中断号
    uint32_t edi;
    uint32_t esi;
    uint32_t ebp;
    uint32_t esp_dummy;	 // 虽然pushad把esp也压入,但esp是不断变化的,所以会被popad忽略
    uint32_t ebx;
    uint32_t edx;
    uint32_t ecx;
    uint32_t eax;
    uint32_t gs;
    uint32_t fs;
    uint32_t es;
    uint32_t ds;
  
  /* 以下由cpu从低特权级进入高特权级时压入 */
    uint32_t err_code;		 // err_code会被压入在eip之后
    void (*eip) (void);
    uint32_t cs;
    uint32_t eflags;
    void* esp;
    uint32_t ss;
  };
  
  /***********  线程栈thread_stack  ***********
  * 线程自己的栈,用于存储线程中待执行的函数
  * 此结构在线程自己的内核栈中位置不固定,
  * 用在switch_to时保存线程环境。
  * 实际位置取决于实际运行情况。
  ******************************************/
  struct thread_stack {
   uint32_t ebp;
   uint32_t ebx;
   uint32_t edi;
   uint32_t esi;
  
  /* 线程第一次执行时,eip指向待调用的函数kernel_thread
  其它时候,eip是指向switch_to的返回地址*/
   void (*eip) (thread_func* func, void* func_arg);
  
  /*****   以下仅供第一次被调度上cpu时使用   ****/
  
  /* 参数unused_ret只为占位置充数为返回地址 */
   void (*unused_retaddr);
   thread_func* function;   // 由Kernel_thread所调用的函数名
   void* func_arg;    // 由Kernel_thread所调用的函数所需的参数
  };
  
  /* 进程或线程的pcb,程序控制块 */
  struct task_struct {
   uint32_t* self_kstack;	 // 各内核线程都用自己的内核栈
   enum task_status status;
   char name[16];
   uint8_t priority;
   uint8_t ticks;	   // 每次在处理器上执行的时间嘀嗒数
  
  /* 此任务自上cpu运行后至今占用了多少cpu嘀嗒数,
  * 也就是此任务执行了多久*/
   uint32_t elapsed_ticks;
  
  /* general_tag的作用是用于线程在一般的队列中的结点 */
   struct list_elem general_tag;				    
  
  /* all_list_tag的作用是用于线程队列thread_all_list中的结点 */
   struct list_elem all_list_tag;
  
   uint32_t* pgdir;              // 进程自己页表的虚拟地址
   uint32_t stack_magic;	 // 用这串数字做栈的边界标记,用于检测栈的溢出
  };
  
  void thread_create(struct task_struct* pthread, thread_func function, void* func_arg);
  void init_thread(struct task_struct* pthread, char* name, int prio);
  struct task_struct* thread_start(char* name, int prio, thread_func function, void* func_arg);
  struct task_struct* running_thread(void);
  void schedule(void);
  void thread_init(void);
  #endif
  ```
- thread.c
  
  ```
  #include "thread.h"
  #include "stdint.h"
  #include "string.h"
  #include "global.h"
  #include "debug.h"
  #include "interrupt.h"
  #include "print.h"
  #include "memory.h"
  
  #define PG_SIZE 4096
  
  struct task_struct* main_thread;    // 主线程PCB
  struct list thread_ready_list;	    // 就绪队列
  struct list thread_all_list;	    // 所有任务队列
  static struct list_elem* thread_tag;// 用于保存队列中的线程结点
  
  extern void switch_to(struct task_struct* cur, struct task_struct* next);
  
  /* 获取当前线程pcb指针 */
  struct task_struct* running_thread() {
   uint32_t esp;
   asm ("mov %%esp, %0" : "=g" (esp));
  /* 取esp整数部分即pcb起始地址 */
   return (struct task_struct*)(esp & 0xfffff000);
  }
  
  /* 由kernel_thread去执行function(func_arg) */
  static void kernel_thread(thread_func* function, void* func_arg) {
  /* 执行function前要开中断,避免后面的时钟中断被屏蔽,而无法调度其它线程 */
   intr_enable();
   function(func_arg);
  }
  
  /* 初始化线程栈thread_stack,将待执行的函数和参数放到thread_stack中相应的位置 */
  void thread_create(struct task_struct* pthread, thread_func function, void* func_arg) {
   /* 先预留中断使用栈的空间,可见thread.h中定义的结构 */
   pthread->self_kstack -= sizeof(struct intr_stack);
  
   /* 再留出线程栈空间,可见thread.h中定义 */
   pthread->self_kstack -= sizeof(struct thread_stack);
   struct thread_stack* kthread_stack = (struct thread_stack*)pthread->self_kstack;
   kthread_stack->eip = kernel_thread;
   kthread_stack->function = function;
   kthread_stack->func_arg = func_arg;
   kthread_stack->ebp = kthread_stack->ebx = kthread_stack->esi = kthread_stack->edi = 0;
  }
  
  /* 初始化线程基本信息 */
  void init_thread(struct task_struct* pthread, char* name, int prio) {
   memset(pthread, 0, sizeof(*pthread));
   strcpy(pthread->name, name);
  
   if (pthread == main_thread) {
  /* 由于把main函数也封装成一个线程,并且它一直是运行的,故将其直接设为TASK_RUNNING */
      pthread->status = TASK_RUNNING;
   } else {
      pthread->status = TASK_READY;
   }
  
  /* self_kstack是线程自己在内核态下使用的栈顶地址 */
   pthread->self_kstack = (uint32_t*)((uint32_t)pthread + PG_SIZE);
   pthread->priority = prio;
   pthread->ticks = prio;
   pthread->elapsed_ticks = 0;
   pthread->pgdir = NULL;
   pthread->stack_magic = 0x19870916;	  // 自定义的魔数
  }
  
  /* 创建一优先级为prio的线程,线程名为name,线程所执行的函数是function(func_arg) */
  struct task_struct* thread_start(char* name, int prio, thread_func function, void* func_arg) {
  /* pcb都位于内核空间,包括用户进程的pcb也是在内核空间 */
   struct task_struct* thread = get_kernel_pages(1);
  
   init_thread(thread, name, prio);
   thread_create(thread, function, func_arg);
  
   /* 确保之前不在队列中 */
   ASSERT(!elem_find(&thread_ready_list, &thread->general_tag));
   /* 加入就绪线程队列 */
   list_append(&thread_ready_list, &thread->general_tag);
  
   /* 确保之前不在队列中 */
   ASSERT(!elem_find(&thread_all_list, &thread->all_list_tag));
   /* 加入全部线程队列 */
   list_append(&thread_all_list, &thread->all_list_tag);
  
   return thread;
  }
  
  /* 将kernel中的main函数完善为主线程 */
  static void make_main_thread(void) {
  /* 因为main线程早已运行,咱们在loader.S中进入内核时的mov esp,0xc009f000,
  就是为其预留了tcb,地址为0xc009e000,因此不需要通过get_kernel_page另分配一页*/
   main_thread = running_thread();
   init_thread(main_thread, "main", 31);
  
  /* main函数是当前线程,当前线程不在thread_ready_list中,
  * 所以只将其加在thread_all_list中. */
   ASSERT(!elem_find(&thread_all_list, &main_thread->all_list_tag));
   list_append(&thread_all_list, &main_thread->all_list_tag);
  }
  
  /* 实现任务调度 */
  void schedule() {
  
   ASSERT(intr_get_status() == INTR_OFF);
  
   struct task_struct* cur = running_thread();
   if (cur->status == TASK_RUNNING) { // 若此线程只是cpu时间片到了,将其加入到就绪队列尾
      ASSERT(!elem_find(&thread_ready_list, &cur->general_tag));
      list_append(&thread_ready_list, &cur->general_tag);
      cur->ticks = cur->priority;     // 重新将当前线程的ticks再重置为其priority;
      cur->status = TASK_READY;
   } else {
      /* 若此线程需要某事件发生后才能继续上cpu运行,
      不需要将其加入队列,因为当前线程不在就绪队列中。*/
   }
  
   ASSERT(!list_empty(&thread_ready_list));
   thread_tag = NULL;	  // thread_tag清空
  /* 将thread_ready_list队列中的第一个就绪线程弹出,准备将其调度上cpu. */
   thread_tag = list_pop(&thread_ready_list);   
   struct task_struct* next = elem2entry(struct task_struct, general_tag, thread_tag);
   next->status = TASK_RUNNING;
   switch_to(cur, next);
  }
  
  /* 初始化线程环境 */
  void thread_init(void) {
   put_str("thread_init start\n");
   list_init(&thread_ready_list);
   list_init(&thread_all_list);
  /* 将当前main函数创建为线程 */
   make_main_thread();
   put_str("thread_init done\n");
  }
  ```
- switch.S
  
  ```
  [bits 32]
  section .text
  global switch_to
  switch_to:
   ;栈中此处是返回地址	       
   push esi
   push edi
   push ebx
   push ebp
  
   mov eax, [esp + 20]		 ; 得到栈中的参数cur, cur = [esp+20]
   mov [eax], esp                ; 保存栈顶指针esp. task_struct的self_kstack字段,
  		 ; self_kstack在task_struct中的偏移为0,
  		 ; 所以直接往thread开头处存4字节便可。
  ;------------------  以上是备份当前线程的环境，下面是恢复下一个线程的环境  ----------------
   mov eax, [esp + 24]		 ; 得到栈中的参数next, next = [esp+24]
   mov esp, [eax]		 ; pcb的第一个成员是self_kstack成员,用来记录0级栈顶指针,
  		 ; 用来上cpu时恢复0级栈,0级栈中保存了进程或线程所有信息,包括3级栈指针
   pop ebp
   pop ebx
   pop edi
   pop esi
   ret				 ; 返回到上面switch_to下面的那句注释的返回地址,
  		 ; 未由中断进入,第一次执行时会返回到kernel_thread
  ```
### 3.7 同步锁机制
- 多线程调度中出现了字符乱象，本质是访问公共资源需要很多步操作，但是这些操作不具备原子性，它被任务调度器给断开了，从而让其他线程有机会去破坏显存和光标寄存器这两类公共资源。
	- 公共资源：公共内存、公共文件、公共硬件等，我们这里的是显存和光标寄存器
	- 临界区：各个任务中访问公共资源的指令代码组成的区域就是临界区，，强调一下，临界区是指程序中那些访问公共资源的代码，即临界区是指令代码。
	- 互斥：指某一时刻公共资源只能被1个任务独享，不允许多个任务同时出现在自己的临床区中，其他任务想访问临界区，必须等其他任务访问完后在去访问。
	- 竞争条件：多个任务以非互斥的当时同时进入临界区。这里的“同时”指的是伪并行，即一个任务在自己的临界区中访问公共资源，还没有执行完代码，其他任务也进入了自己的临界区访问了同一个资源。
- 因此我们的目的是：实现互斥，排除竞争。我们的临界区是：put_char函数，每一个任务都调用了put_char函数，所以它是每个任务的临界区。
- 总结：多线程访问公共资源时出现问题是因为产生了竞争条件，即一个任务没有完全执行完临界区代码时候，通过中断，它的时间片到了，所以调度器换上另一个任务来执行。因此执行临界区时候关中断是最简单有效的方法。要保证临界区中的所有代码都是原子操作，要么一条不做，要么一气呵成。临界区中的指令多余一条时候才需要互斥。我们通过锁来实现互斥。
#### 3.7.1 信号量
- 信号量是个计数器，它的计数值是自然数，用来记录所积累信号的数量。我们用 P来表示减少，V 来表示增加。
- 增加操作 up 的包括：
	-
		- 将信号量的值加1
	-
		- 唤醒在此信号量上等待的下一个线程。
- 减少操作 dowm 包括：
	-
		- 若信号量大于0，则信号量减1
	- 2.若信号量等于0，当前线程将自己阻塞，等待被唤醒。
- 我们用二元信号量来实现锁。down 操作是获得锁，up 操作是释放锁。我们可以让线程通过 锁 进入临界区，可以保证只有一个线程进入临界区，从而实现互斥。
	-
		- 线程A进入临界区前先通过 down 操作获得锁，此时信号量变为0。但是中断还是在继续，A的时间片还是一直在减1。
	-
		- 线程B通过中断调用调度函数上了处理器，此时A还在临界区里面，想执行临界区。首先进行 down 操作，此时信号量为0，线程B 便在此信号量上等待，也就是线程B进入了睡眠状态等待被唤醒。中断还在继续，线程C、D依次执行它们各自的程序，假设C、D没有临界区。
	-
		- 线程A又经过中断上了处理器，接着执行上次被中断的代码（还在临界区内），执行完临界区后，就通过 up 操作释放锁。此时信号量变成了1，然后线程A将线程B唤醒。中断继续。
	- 4.线程B通过中断被换上处理器，接着执行上次被中断的地址，即执行临界区：还是先 down 操作，获得锁，信号量变成0，然后开始执行临界区代码。中断还是在继续。
#### 3.7.2 线程的阻塞与唤醒
- 阻塞：线程自己阻塞自己，并不是别人阻塞自己的。阻塞是线程主动的行为。阻塞的实现就是不让线程出现在就绪队列中，而是出现在被阻塞临界区那个锁（不同的临界区都有锁）中的阻塞队列即可。
- 唤醒：唤醒是需要别人唤醒的，是被动行为。
- 在线程阻塞自己的时候要关闭中断，如果开着中断，可能线程B正在阻塞自己就被换下了，此时线程A已经释放了锁，发现该锁的阻塞队列什么也没有也就不用唤醒什么，换到线程B后继续阻塞自己，但是临界区已经空闲了，线程B阻塞了自己就没有什么用了。所以要关中断保持原子操作：当关中断后，开始阻塞自己，阻塞完成，中断开启，然后线程A释放锁，然后唤醒线程B，B获得锁开始执行临界区。
  
  ```
  /* 当前线程将自己阻塞,标志其状态为stat */
  void thread_block(enum task_status stat) {
  /* stat取值为TASK_BLOCKED,TASK_WAITING,TASK_HANGING,也就是只有这三种状态才不会被调度*/
   ASSERT(((stat == TASK_BLOCKED) || (stat == TASK_WAITING) || (stat == TASK_HANGING)));
   enum intr_status old_status = intr_disable(); //关中断，
   struct task_struct* cur_thread = running_thread();
   cur_thread->status = stat; // 置其状态为stat
   schedule();		      // 将当前线程换下处理器
  /* 待当前线程被解除阻塞后才继续运行下面的intr_set_status */
   intr_set_status(old_status);
  }
  
  /* 将线程pthread解除阻塞 */
  void thread_unblock(struct task_struct* pthread) {
   enum intr_status old_status = intr_disable();
   ASSERT(((pthread->status == TASK_BLOCKED) || (pthread->status == TASK_WAITING) || (pthread->status == TASK_HANGING)));
   if (pthread->status != TASK_READY) {
      ASSERT(!elem_find(&thread_ready_list, &pthread->general_tag));
      if (elem_find(&thread_ready_list, &pthread->general_tag))   {
  PANIC("thread_unblock: blocked thread in ready_list\n");
      }
      list_push(&thread_ready_list, &pthread->general_tag);    // 放到 就绪队列 的最前面,使其尽快得到调度
      pthread->status = TASK_READY;
   }
   intr_set_status(old_status);
  }
  ```
#### 3.7.3 锁的实现
- 信号量结构
  
  ```
  /* 信号量结构 */
  struct semaphore {
   uint8_t  value;
   struct   list waiters;
  };
  ```
- 锁结构：这个锁目前的持有者、信号量、等待序列、持有者重复申请锁的次数
  
  ```
  struct lock {
   struct   task_struct* holder;	    // 锁的持有者
   struct   semaphore semaphore;	    // 用二元信号量实现锁
   uint32_t holder_repeat_nr;		    // 锁的持有者重复申请锁的次数
  };
  ```
- 锁 down 操作：如果信号量为1，线程获得锁，信号量减1。如果信号量为0，线程阻塞自己，加入该锁的阻塞队列，调用调度函数换上下一个线程，等待唤醒。
- 同理，也要关中断，如果不关中断，中断继续，时间片减1，当还没有获得锁时候就被中断换下处理器，下一个线程也去执行临界区，因为上个线程没有down锁，此时信号量还为1，就可以获得锁，继续访问公共资源。换下处理器后，上个线程开始继续执行，它已经判断过信号量了，但是不知道公共资源被抢占了，继续运行，引起了竞争。所以要关中断。
  
  ```
  void sema_down(struct semaphore* psema) {
  /* 关中断来保证原子操作 */
   enum intr_status old_status = intr_disable();
   while(psema->value == 0) {	// 若value为0,表示已经被别人持有
      ASSERT(!elem_find(&psema->waiters, &running_thread()->general_tag));
      /* 当前线程不应该已在信号量的waiters队列中 */
      if (elem_find(&psema->waiters, &running_thread()->general_tag)) {
  PANIC("sema_down: thread blocked has been in waiters_list\n");
      }
  /* 若信号量的值等于0,则当前线程把自己加入该锁的等待队列,然后阻塞自己 */
      list_append(&psema->waiters, &running_thread()->general_tag);
      thread_block(TASK_BLOCKED);    // 阻塞线程,直到被唤醒
   }
  /* 若value为1或被唤醒后,会执行下面的代码,也就是获得了锁。*/
   psema->value--;
   ASSERT(psema->value == 0);	    
  /* 恢复之前的中断状态 */
   intr_set_status(old_status);
  }
  ```
- 锁 up 操作：将信号量加1，并换下该锁的阻塞列表中一个线程。
  
  ```
  void sema_up(struct semaphore* psema)
  {
  /* 关中断,保证原子操作 */
  enum intr_status old_status = intr_disable();
  ASSERT(psema->value == 0);
  if (!list_empty(&psema->waiters))
  {
  struct task_struct* thread_blocked = elem2entry(struct task_struct, general_tag, list_pop(&psema->waiters));
  thread_unblock(thread_blocked);
  }
  psema->value++;
  ASSERT(psema->value == 1);
  /* 恢复之前的中断状态 */
  intr_set_status(old_status);
  }
  ```
- 获取锁：线程对 锁 进行 down 操作
  
  ```
  void lock_acquire(struct lock* plock)
  {
  /* 排除曾经自己已经持有锁但还未将其释放的情况*/
  if (plock->holder != running_thread())
  {
  sema_down(&plock->semaphore);    // 对信号量P操作,原子操作
  plock->holder = running_thread();
  ASSERT(plock->holder_repeat_nr == 0);
  plock->holder_repeat_nr = 1;
  }
  else
  {
  plock->holder_repeat_nr++;
  }
  }
  ```
- 释放锁
  
  ```
  void lock_release(struct lock* plock)
  {
  ASSERT(plock->holder == running_thread());
  if (plock->holder_repeat_nr > 1)
  {
  plock->holder_repeat_nr--;
  return;
  }
  ASSERT(plock->holder_repeat_nr == 1);
  
  plock->holder = NULL;	   // 把锁的持有者置空放在V操作之前
  plock->holder_repeat_nr = 0;
  sema_up(&plock->semaphore);	   // 信号量的V操作,也是原子操作
  }
  ```
#### 3.7.4 用锁实现输入输出
- 我们通过给临界区加锁，可以实现互斥。临界区就是 put_char、put_str、put_int，这几个程序。
  
  ```
  /* 终端中输出字符 */
  void console_put_char(uint8_t char_asci) {
   lock_acquire();
   put_char(char_asci);
   lock_release();
  }
  ```
#### 3.7.5 输入环形缓冲区
- 在键盘上操作是为了与系统进行交互，交互过程一般是键入各种 shell 命令，然后 shell 解析并执行。shell 命令是由多个字符组成的，并且要以回车键结束的。因此我们要找个缓冲区把已键入的信息存起来，当凑成完成的命令时再一并由其他模块处理。
- 缓冲区是多个线程共同使用的共享内存，问题的关键在于缓冲区操作上，设计出合理的缓冲区操作方式，就能够解决生产者与消费者问题。
  环形缓冲区本质上依然是线性缓冲区，没有固定的起始地址和终止地址。我们提供两个指针，一个头指针，用于往缓冲区中写数据，另一个是尾指针，用于从缓冲区内读数据。每次通过头指针往缓冲区内写入一个数据后，使头指针加1指向缓冲区下一个可以写入数据的地址，每次通过尾指针从缓冲区中读取一个数据后，使尾指针加1指向缓冲区中下一个可读入数据的地址。我们只要控制好头指针和尾指针的位置就好了，无论怎么样变化，始终让它们落在缓冲区空间之内。
  我们要对环形缓冲区加锁，每次对缓冲区操作时都要先申请这个锁，从而保证缓冲区操作互斥。
### 3.8 用户进程
#### 3.8.1 实现用户进程
- 进程与内核线程最大的区别就是进程有单独的4GB空间。每一个进程都有4GB的空间，也就是说每个进程都有一个页表。进程是基于线程实现的，它与线程一样使用相同的pcb结构，即 struct task_struct。我们在进程的PCB结构中加入两个成员：
  
  ```
  uint32_t* pgdir;	//进程自己页表的虚拟地址
  struct virtual_addr userprog_vaddr;	//用户进程的虚拟地址池
  ```
- 用户进程的本质其实就是由操作系统为这个进程创建一个PCB，然后将其放入到就绪队列中去。然后等到其执行的时候拿给CPU执行即可。
### 3.9 系统调用的实现
- 应用程序不能随意访问内核区域，但是它又需要特权级别完成一些任务。
- 中断 是硬件提供的进入内核的唯一方法， int 指令使 CS 中的 CPL 改成 0，可以"进入内核"。
- 系统调用就是一段包含 int 指令的代码，表现为一系列的内核函数。
- 由应用程序来调用，在内核中执行，将结果返回给应用程序
- 即系统调用是操作系统提供给上层程序访问内核的接口
- 系统调用：
	- 应用程序以系统调用的方式访问内核，防止程序随意更改、访问数据与指令
	- 屏蔽底层细节，使应用程序有更好的移植性
- 系统调用的过程：
	- ① 用户程序通过系统调用触发相应的中断
	- ② 操作系统进行中断处理，获取系统调用号（入口地址）
	- ③ 操作系统根据系统调用号执行相应的程序代码
- 系统调用函数的实现
	- 可以看到，系统调用通过内联汇编传递参数、调用中断
	  
	  ```
	  //<unistd.h>
	  #define _syscall3(type,name,atype,a,btype,b,ctype,c) \
	  type name(atype a,btype b,ctype c) \
	  { \
	  long __res; \
	  __asm__ volatile ("int $0x80" \
	  : "=a" (__res) \
	  : "0" (__NR_##name),"b" ((long)(a)),"c" ((long)(b)),"d" ((long)(c))); \
	  if (__res>=0) \
	  return (type) __res; \
	  errno=-__res; \
	  return -1; \
	  }
	  
	  //write.c
	  _syscall3(int,write,int,fd,const char *,buf,off_t,count)
	  ```
- write实现为
  
  ```
  int write(int fd, const char * buf, off_t count){
  long __res;
  __asm__ volatile(
  "int $0x80"
  : "=a"(__res)
  : "0" (__NR_write),"b" ((long)(fd)),"c" ((long)(buf)),"d" ((long)(count))
  );
  if(__res>=0)
  return (int) __res;
  errno =- __res;
  return -1;
  }
  ```
### 3.10 完善堆内存管理
- 精细化的内存分配依赖于arena、mem_block_desc、mem_block三种基础的数据结构。
	- 1、arena：arena是内存分配的仓库，其中包含仓库的元信息以及数个规模一致的内存块。以该仓库本质上是一页内存，然后将该页内存开始12字节储存仓库元信息，后面的所有字节均用于等分成小内存块。
	- 2、mem_block_desc：该结构是内存块描述符，这个描述符主要用于管理由多个同类arena产生的内存块，其结构为当前描述的内存块大小、一个arena中可容纳这样大小的内存块数量、以及该规模空闲的内存块链表。
	- 3、mem_block：该结构用于将所有空闲内存块串联起来形成链表，该链表即是2中的链表
- 三个基础数据结构如下（memory.c、memroy.h中）：
  
  ```
  struct arena {
    struct mem_block_desc* desc;
    uint32_t cnt;
    bool large;
  };
  
  struct mem_block_desc {
    uint32_t block_size;
    uint32_t blocks_per_arena;
    struct list free_list;
  };
  
  struct mem_block {
    struct list_elem free_elem;
  };
  ```
- 我们需要提前设置好内存块的种类，这里以2为底的指数方程来设计，准备了16、32、64、128、256、512、1024这七种大小的内存块。因为4KB-12字节后最多能容纳1个2048字节大小的内存块，所以单页能容纳的内存块规格截止到1024字节大小。大于1024则直接分配整页内存块，会在后面细说。
- 设置并初始化内存块描述符数组代码如下（memory.c、memory.h中）：
  
  ```
  #define DESC_CNT 7
  
  struct mem_block_desc k_block_descs[DESC_CNT];
  
  void block_desc_init(struct mem_block_desc* desc_array) {
    uint16_t desc_idx, block_size = 16;
    for(desc_idx = 0; desc_idx < DESC_CNT; desc_idx++) {
        desc_array[desc_idx].block_size = block_size;
        desc_array[desc_idx].blocks_per_arena = (PG_SIZE - sizeof(struct arena)) / block_size;
        list_init(&desc_array[desc_idx].free_list);
        block_size *= 2;
    }
  }
  
  void mem_init() {
    put_str("mem_init start\n");
    uint32_t mem_bytes_total = (*(uint32_t*)(0xb00));
    mem_pool_init(mem_bytes_total);
    block_desc_init(k_block_descs);    //此行新加，初始化内存块描述符用于精细化管理内存
    put_str("mem_init done\n");
  }
  ```
- 内核线程内存块管理用k_block_descs描述符数组，每个用户进程的堆内存块管理也要单独使用一个描述符数组，因此为了试验用户进程的堆内存管理功能，需要在pcb中增加内存块描述符数组u_block_descs[DESC_CNT]。且该数组在使用前必须初始化，我们是在process.c中的函数process_execute中完成初始化工作的。
- 思路如下：
	- 1、首先声明enum pool_flags PF、struct pool* mem_pool、uint32_t pool_size、struct mem_block_desc* descs以及struct task_struct* cur_thread
	- cur_thread用于判断是核心线程还是用户进程，PF用于判断使用核心内存池还是用户内存池，mem_pool用于分配内存时上锁，pool_size用于检查申请的内存大小是否超出内存池容量，descs用于匹配内存块规格及管理（放入、弹出）对应规格的内存块。
	- 2、判断使用那个内存池，并对1的变量进行初始化
	- 3、判断申请内存块的大小，超过1024字节直接分配页框（对应if）
	- 4、未超过1024字节需要在各种规格的mem_block_desc中去进行适配，找到大于等于需求内存块大小并且离该大小最近的内存块，若该规格mem_block_desc的free_list中无可用的mem_block则申请一页内存作为arena来提供mem_block，需要对新分配的arena进行初始化并将arena拆分成内存块并添加到内存块描述符free_list中（对应else中的if）
	- 5、从free_list中弹出一个mem_block返回给调用方（对应最后分配内存块420~426行）
- 内存管理系统不仅能分配内存，还应该能回收内存，这是最基本的内存管理机制，一直以来我们对内存的管理都是只借不还，本节就是结束这一现状。
- 本节的主要工作分为四大部分：
	- 一、实现以块为单位（4KB）内存释放的三个基础函数pfree、page_table_pte_remove、vaddr_remove
	- 二、将三个基础函数拼接实现以块为单位（4KB）的内存释放函数mfree_page
	- 三、实现精细化（通过上篇提到的arena机制）的内存释放函数sys_free
	- 四、将上篇的sys_malloc函数以及本篇实现的sys_free函数包装成为系统调用供用户态进程使用。
- 释放内存是于分配内存相反的过程，所以步骤如下：
	- （1）在物理地址池中释放物理页地址，函数起名pfree，操作的位图同palloc
	- （2）在页表中去掉虚拟地址的映射，原理是将虚拟地址对应pte（页表）的P位置0，函数起名page_table_pte_remove。
	- （3）在虚拟地址池中释放虚拟地址，函数起名vaddr_remove，操作的位图同vaddr_get
- 函数的具体实现如下：
  
  ```
  /* 将物理地址pg_phy_addr回收到物理内存池 */
  void pfree(uint32_t pg_phy_addr) {
    struct pool* mem_pool;
    uint32_t bit_idx = 0;
    if(pg_phy_addr >= user_pool.phy_addr_start) {
        mem_pool = &user_pool;
        bit_idx = (pg_phy_addr - user_pool.phy_addr_start) / PG_SIZE;
    } else {
        mem_pool = &kernel_pool;
        bit_idx = (pg_phy_addr - kernel_pool.phy_addr_start) / PG_SIZE;
    }
    bitmap_set(&mem_pool->pool_bitmap, bit_idx, 0);
  
  }
  /* 去掉页表中虚拟地址vaddr的映射,只处理pte不处理pde,处理pde的意义不大 */
  static void page_table_pte_remove(uint32_t vaddr) {
    uint32_t* pte = pte_ptr(vaddr);
    *pte &= ~PG_P_1;
    asm volatile("invlpg %0"::"m"(vaddr):"memory");
  }
  
  /* 在虚拟地址池中释放_vaddr起始的连续pg_cnt个虚拟页地址 */
  static void vaddr_remove(enum pool_flags pf, void* addr, uint32_t pg_cnt) {
    uint32_t bit_idx = 0;
    struct virtual_addr* vaddr_pool;
    if(pf == PF_KERNEL) {
        bit_idx = ((uint32_t) addr - kernel_vaddr.vaddr_start) / PG_SIZE;
        vaddr_pool = &kernel_vaddr;
    } else {
        struct task_struct* cur_thread = running_thread();
        bit_idx = ((uint32_t) addr - cur_thread->userprog_vaddr.vaddr_start) / PG_SIZE;
        vaddr_pool = &cur_thread->userprog_vaddr;
    }
    uint32_t cnt = 0;
    while(cnt < pg_cnt) {
        bitmap_set(&vaddr_pool->vaddr_bitmap, bit_idx++, 0);
        cnt++;
    }
  }
  ```
- 以块为单位进行内存释放的函数mfree_page的实现
	- 内存回收工作如上所述分为三大步骤，先调用pfree清空物理地址位图中的响应位，再调用page_table_pte_remove删除页表中此地址的pte，最后调用vaddr_remove清楚虚拟地址位图中的相应位（需要注意的是，物理内存申请时是不保证连续的，而虚拟内存是每个进程独享的所以我们保证了虚拟地址的连续性，所以每页虚拟地址对应的物理地址都需要通过函数addr_v2p找到后再进行释放，而清楚虚拟地址位图直接用vaddr_remove就可以将连续cnt页的虚拟地址在虚拟地址位图进行一次性释放）
	  
	  ```
	  /* 释放以虚拟地址vaddr为起始的cnt个物理页框 */
	  void mfree_page(enum pool_flags pf, void* _vaddr, uint32_t pg_cnt) {
	  
	   /*
	    * 1、确保释放的内存在低端1MB+1KB大小的页目录+1KB大小的页表范围外
	    * 2、循环pg_cnt次将物理地址与页表映射释放
	    * 3、释放虚拟地址
	    * */
	   uint32_t vaddr = (uint32_t) _vaddr;
	   uint32_t paddr = addr_v2p(vaddr);
	   ASSERT(pg_cnt >= 1 && (vaddr % PG_SIZE) == 0);
	   ASSERT((paddr % PG_SIZE) == 0 && paddr >= 0x102000);
	  
	   uint32_t cnt = 0;
	   while (cnt < pg_cnt) {
	       vaddr = _vaddr + cnt * PG_SIZE;
	       paddr = addr_v2p(vaddr);
	       if(pf == PF_KERNEL) {
	           ASSERT((paddr % PG_SIZE) == 0 && paddr >= kernel_pool.phy_addr_start && paddr < user_pool.phy_addr_start);
	       } else {
	           ASSERT((paddr % PG_SIZE) == 0 && paddr >= user_pool.phy_addr_start);
	       }
	       pfree(paddr);
	       page_table_pte_remove(vaddr);
	       cnt++;
	   }
	   vaddr_remove(pf, _vaddr, pg_cnt);
	  }
	  ```
- 实现精细化（通过arena机制）的内存释放函数sys_free。思路如下：
	- 1、首先判断是内核线程还是用户进程，该步的目的是如果后面要进行整页的内存释放需要知道释放的是内核内存还是用户内存，另外在释放内存时因为涉及到公共资源所以需要上锁，锁用到的是kernel_pool或user_pool中的锁
	- 2、如果是>1024KB的内存块则直接释放内存页框
	- 3、如果是<=1024KB的内存块则释放当前内存块到desc的free_list中，如果一个arena中所有块都没被使用将该arena所占用的一页内存进行释放
- 代码如下：
  
  ```
  /* 精细化释放内存,只需要给内存块起始指针即可
  * 如果是>1024KB的内存块则直接释放内存页框
  * 如果是<=1024KB的内存块则释放当前内存块到desc的free_list中
  * */
  void sys_free(void* ptr) {
  
    enum pool_flags PF;
    struct pool* mem_pool;
  
    if(running_thread()->pgdir == NULL) {
        PF = PF_KERNEL;
        mem_pool = &kernel_pool;
    } else {
        PF = PF_USER;
        mem_pool = &user_pool;
    }
  
    struct mem_block* b = (struct mem_block*) ptr;
    struct arena* a = block2arena(b);
    ASSERT(a->large == 0 || a->large == 1);
    lock_acquire(&mem_pool->lock);
    if(a->desc == NULL || a->large == true) {
        /* 大块内存直接释放整个内存页 */
        mfree_page(PF, a, a->cnt);
    } else {
        /* 小块内存将当前内存块归还到free_list中 */
        ASSERT(!elem_find(&a->desc->free_list, &b->free_elem));
        list_append(&a->desc->free_list, &b->free_elem);
        if(++a->cnt == a->desc->blocks_per_arena) {
            uint32_t block_idx;
            for(block_idx = 0; block_idx < a->desc->blocks_per_arena; block_idx++) {
                ASSERT(elem_find(&a->desc->free_list, &(arena2block(a, block_idx)->free_elem)));
                list_remove(&(arena2block(a, block_idx)->free_elem));
            }
            mfree_page(PF, a, 1);
        }
    }
    lock_release(&mem_pool->lock);
  }
  ```
- 将sys_malloc函数以及sys_free函数包装为系统调用。实现梳理一下0x80号系统调用的整体流程
	- 用户态下：
		- （1）调用包装函数（如getpid、malloc、free），包装函数内部调用_syscallN进行宏展开
		- （2）宏会将调用号存入到eax，参数存入ebx，ecx，edx
		- （3）宏紧接着调用int 0x80号软中断指令，用来调用系统函数
		- （4）宏会从eax中拿到返回值
	- 内核态下：
		- （1）进入0x80号中断处理程序，第一步先要保存中断前的上下文环境（ess、esp、eflags、cs、eip、错误号、四个段寄存器ds、es、fs、gs、pushad）
		- （2）接着push中断号，三个参数（edx、ecx、ebx），然后通过call [syscall_table + eax*4]调用对应的系统调用函数
		- （3）mov [esp+4+7*4],eax将函数返回结果覆盖到保存的中断前上下文环境的eax中接着跳到intr_exit还原中断前寄存器值然后通过iret返回用户态
	- 根据以上0x80号系统调用中断过程的梳理，我们需要做的是分为以下几步：
		- （1）定义新增的系统调用的调用号（syscall.h中）
		- （2）创建包装函数（如sys_malloc的包装函数为malloc供用户态程序调用），包装函数内部通过_syscallN进行宏展开（syscall.c中）
		- （3）将对应的系统函数注册到syscall_table中（syscall-init.c中）
### 3.11 硬盘驱动
#### 3.11.1 DBR、EBR
- 分区引导扇区也称DBR（DOS BOOT RECORD），是由FORMAT高级格式化命令写到该扇区的内容，DBR是由硬盘的MBR装载的程序段。DBR装入内存后，即开始执行该引导程序段，其主要功能是完成操作系统的自举并将控制权交给操作系统。每个分区都有引导扇区，但只有被设为活动分区才会被MBR装的DBR入内存运行。
- 在对硬盘分区之后，每一个分区均有一个DBR与之对应。DBR位于每个分区的第一个扇区，大小为512字节。
- DBR的结构与分区格式有关，NTFS与FAT32的DBR格式是不同的。
- EBR（Extended Boot Record）是与MBR相对应的一个概念。前边已经讲过，MBR里有一个DPT(Disk Partition Table，磁盘分区表)的区域，它一共是64字节，按每16个字节作为一个分区表项，它最多只能容纳4个分区。能够在MBR的DPT里进行说明的分区称为主分区。如果我们想分区多于4个的时候，MBR的DPT里就会容纳不下来，于是微软就想出了另一个解决方案，在MBR里，只放不多于三个主分区，剩下的分区，则由与MBR结构很相像的另一种分区结构（EBR，也就是扩展分区引导记录）进行说明。一个EBR不够用时，可以增加另一个EBR，如此像一根链条一样地接下去，直到够用为止。
#### 3.11.2 编写硬盘驱动
- 打开硬盘中断，编写供内核使用的格式化输出函数
	- 硬盘在收到写入或读出的命令后，硬盘就会开始工作，此时CPU就可以去处理其他事情了，通常是换个线程继续执行，但是硬盘的工作处理完毕后如何通知刚才执行写入或读出命令的线程呢这就要通过中断处理程序来实现，所以我们需要先把硬盘中断打开，之前我们实现了用户态下的格式化输出函数printf，这里我们为了在内核态下调试方便补充一个内核态格式化输出函数printk。
	- 1、修改interrupt.c，初始化可编程中断控制器8259A
	  
	  ```
	  /* 初始化可编程中断控制器8259A */
	  static void pic_init(void) {
	  
	  /* 初始化主片 */
	  outb (PIC_M_CTRL, 0x11);   // ICW1: 边沿触发,级联8259, 需要ICW4.
	  outb (PIC_M_DATA, 0x20);   // ICW2: 起始中断向量号为0x20,也就是IR[0-7] 为 0x20 ~ 0x27.
	  outb (PIC_M_DATA, 0x04);   // ICW3: IR2接从片.
	  outb (PIC_M_DATA, 0x01);   // ICW4: 8086模式, 正常EOI
	  
	  /* 初始化从片 */
	  outb (PIC_S_CTRL, 0x11);    // ICW1: 边沿触发,级联8259, 需要ICW4.
	  outb (PIC_S_DATA, 0x28);    // ICW2: 起始中断向量号为0x28,也就是IR[8-15] 为 0x28 ~ 0x2F.
	  outb (PIC_S_DATA, 0x02);    // ICW3: 设置从片连接到主片的IR2引脚
	  outb (PIC_S_DATA, 0x01);    // ICW4: 8086模式, 正常EOI
	  
	  /* IRQ2用于级联从片,必须打开,否则无法响应从片上的中断
	  主片上打开的中断有IRQ0的时钟,IRQ1的键盘和级联从片的IRQ2,其它全部关闭 */
	  outb (PIC_M_DATA, 0xfc);
	  
	  /* 打开从片上的IRQ14,此引脚接收硬盘控制器的中断 */
	  outb (PIC_S_DATA, 0xff);
	  
	  put_str("   pic_init done\n");
	  }
	  ```
- 2、在lib/kernel下添加stdio-kernel.c、stdio-kernel.h，在其中创建printk函数
  
  ```
  #include "stdio-kernel.h"
  #include "stdio.h"
  
  void printk(const char* format, ...) {
    va_list args;
    va_start(args, format);
    char buf[1024] = {0};
    vsprintf(buf, format, args);
    va_end(args);
    console_put_str(buf);
  }
  ```
- stdio-kernel.h如下：
  
  ```
  #ifndef __LIB__STDIO_KERNEL_H
  #define __LIB__STDIO_KERNEL_H
  
  void printk(const char* format, ...);
  
  #endif //__LIB__STDIO_KERNEL_H
  ```
- 编写与硬盘相关的数据结构
	- 硬盘是插在主板的ide通道上的，硬盘是通过ide线与主板连接，一根ide线上可以挂主、从两块硬盘（但同一时刻只能有一块硬盘占据ide线与ide通道），且硬盘是被我们划分了不同分区后进行使用的，所以我们这里需要设计硬盘、ide通道、分区这三种数据结构。
	  
	  ```
	  /* 分区结构 */
	  struct partition {
	   uint32_t start_lba;    //分区起始扇区lba号
	   uint32_t sec_cnt;      //分区总共扇区数
	   struct disk* my_disk;  //分区所属硬盘
	   struct list_elem part_tag;    //用于将所有分区串联成队列
	   char name[8];                 //分区名称
	   struct super_block* sb;       //分区的超级块指针
	   struct bitmap block_bitmap;   //分区的空闲块位图
	   struct bitmap inode_bitmap;   //分区的inode位图
	   struct list open_inodes;      
	  };
	  
	  /* 硬盘结构 */
	  struct disk {
	   char name[8];                    //硬盘名称
	   struct ide_channel* my_channel;  //硬盘挂载的ide通道
	   uint8_t dev_no;                  //主盘还是副盘
	   struct partition prim_parts[4];  //主分区
	   struct partition logic_parts[8]; //逻辑分区
	  };
	  
	  /* ata通道结构 */
	  struct ide_channel {
	   char name[8];                //通道名称
	   uint16_t port_base;          //通道起始端口号
	   uint8_t irq_no;              //通道所用中断号
	   struct lock lock;            //通道锁
	   bool expecting_intr;         //是否等待硬盘的中断
	   struct semaphore disk_done;  //用于阻塞、唤醒驱动程序    
	   struct disk devices[2];      //一个通道上连接两个硬盘，一主一从
	  };
	  ```
- 宏定义硬盘各寄存器端口，初始化内存中的ide通道数据结构
- 位于device/ide.c文件中
  
  ```
  #include "ide.h"
  #include "stdio-kernel.h"
  #include "global.h"
  #include "interrupt.h"
  #include "debug.h"
  #include "memory.h"
  #include "io.h"
  
  /* 定义硬盘各寄存器端口号 */
  #define reg_data(channel) (channel->port_base + 0)
  #define reg_error(channel) (channel->port_base + 1)
  #define reg_sect_cnt(channel) (channel->port_base + 2)
  #define reg_lba_l(channel) (channel->port_base + 3)
  #define reg_lba_m(channel) (channel->port_base + 4)
  #define reg_lba_h(channel) (channel->port_base + 5)
  #define reg_dev(channel) (channel->port_base + 6)
  #define reg_status(channel) (channel->port_base + 7)
  #define reg_cmd(channel) (reg_status(channel))
  #define reg_alt_status(channel) (channel->port_base + 0x206)
  #define reg_ctl(channel) (reg_alt_status(channel))
  
  /* reg_alt_status寄存器的关键位 */
  #define BIT_ALT_STAT_BSY 0x80       //硬盘正忙
  #define BIT_ALT_STAT_DRDY 0x40      //驱动器准备好了
  #define BIT_ALT_STAT_DRQ 0x40       //数据传输准备好了
  
  /* device寄存器的关键位 */
  #define BIT_DEV_MBS 0xa0        //第5和第7位固定为1
  #define BIT_DEV_LBA 0x40        //是否启用LBA模式
  #define BIT_DEV_DEV 0x10        //指定主盘或从盘
  
  /* 命令寄存器的一些命令 */
  #define CMD_IDENTIFY 0xec       //identify指令
  #define CMD_READ_SECTOR 0x20    //读扇区指令
  #define CMD_WRITE_SECTOR 0x30   //写扇区指令
  
  /* 定义可读写的最大扇区,调试用 */
  #define max_lba ((80*1024*1024/512) - 1)    //只支持80MB硬盘
  
  uint8_t channel_cnt;                //按硬盘数计算的通道数
  struct ide_channel channels[2];     //有两个ide通道
  
  /* 硬盘数据结构初始化 */
  void ide_init() {
    printk("ide_init start\n");
    /* 通过硬盘数倒推出通道数，一个ide上有两个硬盘，只初始化插有硬盘的ide通道对应的数据结构 */
    uint8_t hd_cnt = *((uint8_t *) (0x475));
    ASSERT(hd_cnt > 0);
    channel_cnt = DIV_ROUND_UP(hd_cnt, 2);
  
    struct ide_channel* channel;
    uint8_t channel_no = 0;
  
    while (channel_no < channel_cnt) {
        channel = &channels[channel_no];
        sprintf(channel->name, "ide%d", channel_no);
        switch (channel_no) {
            case 0:
                channel->port_base = 0x1f0;
                channel->irq_no = 0x2e
                break;
            case 1:
                channel->port_base = 0x170;
                channel->irq_no = 0x2f;
                break;
        }
        channel->expecting_intr = false;
        lock_init(&channel->lock);
        sema_init(&channel->disk_done, 0);
        channel_no++;
    }
    printk("ide_init done\n");
  }
  ```
- 实现idle线程以及thread_yield
	- 这一步是由于我们系统之前设计的缺陷，当就绪队列中没有线程可以上处理器执行时，整个系统会通过ASSERT(判断就绪队列不为空)报错，并通过while(1)悬停住，这里我们要改变这个局面。
	- 本步主要是修改thread.c向其中加入全局变量struct task_struct* idle_thread以及增加idle函数作为idle线程运行的函数、修改schedule函数在无线程调用时唤醒idle线程，最后在thread_init中将idle线程创建出来并加入到就绪队列。
	- thread_yield函数是为后面的休眠函数做准备，核心原理就3步
		- （1）、将当前任务重新加入到就绪队列
		- （2）、将当前任务的status置为TASK_READY
		- （3）、调用schedule重新调度其他线程
	- 修改后的thread.c如下：
	  
	  ```
	  #include "thread.h"
	  #include "print.h"
	  #include "string.h"
	  #include "list.h"
	  #include "debug.h"
	  #include "interrupt.h"
	  #include "process.h"
	  #include "console.h"
	  #include "sync.h"
	  #define PG_SIZE 4096
	  
	  static struct task_struct* main_task_struct;
	  struct list thread_ready_list;
	  struct list thread_all_list;
	  struct lock pid_lock;
	  struct task_struct* idle_thread;
	  
	  extern void switch_to(struct task_struct* cur_thread, struct task_struct* next_thread);
	  
	  /* 为线程分配pid */
	  static pid_t allocate_pid() {
	   static pid_t next_pid = 0;
	   lock_acquire(&pid_lock);
	   next_pid++;
	   lock_release(&pid_lock);
	   return next_pid;
	  }
	  
	  /* 获取当前线程指针 */
	  struct task_struct* running_thread() {
	  
	   uint32_t esp;
	   asm volatile("mov %%esp, %0":"=g"(esp));
	   return (struct task_struct*) (esp & 0xfffff000);
	  }
	  
	  /* 线程启动函数 */
	  static void kernel_thread(thread_func* func, void* arg) {
	   intr_enable();
	   func(arg);
	  }
	  
	  /* 初始化线程栈thread_stack,将待执行的函数和参数放到thread_stack相应位置 */
	  void init_thread_stack(struct task_struct* pthread, thread_func* function, void* arg) {
	   pthread->self_kstack -= sizeof(struct intr_stack);
	   struct thread_stack* ts = (struct thread_stack*) pthread->self_kstack;
	   ts->ebp = 0;
	   ts->ebx = 0;
	   ts->edi = 0;
	   ts->esi = 0;
	   ts->eip = kernel_thread;
	   ts->func = function;
	   ts->arg = arg;
	  }
	  /* 初始化线程基本信息 */
	  void init_thread_pcb(struct task_struct* pthread, char* thread_name, uint8_t priority) {
	   pthread->self_kstack = (uint32_t*) ((uint32_t) pthread + PG_SIZE);
	   pthread->pid = allocate_pid();
	   pthread->status = TASK_READY;
	   pthread->priority = priority;
	   strcpy(pthread->name, thread_name);
	   pthread->stack_magic = (uint32_t) 0x19970814;
	   pthread->ticks = priority;
	   pthread->elapsed_ticks = 0;
	   pthread->pgdir = NULL;
	  }
	  
	  /* 根据提供的基本信息，创建线程并启动线程 */
	  struct task_struct* thread_start(char* thread_name, uint32_t priority, thread_func* function, void* arg) {
	   struct task_struct* pcb = get_kernel_pages(1);
	   init_thread_pcb(pcb, thread_name, priority);
	   init_thread_stack(pcb, function, arg);
	  
	   /* 初始化线程后将PCB加入就绪队列 */
	   ASSERT(!elem_find(&thread_ready_list, &pcb->thread_ready_list_tag))
	   list_append(&thread_ready_list, &pcb->thread_ready_list_tag);
	  
	   /* 确保线程不在all_list中 */
	   ASSERT(!elem_find(&thread_all_list, &pcb->thread_all_list_tag));
	   /* 将线程加入all_list中 */
	   list_append(&thread_all_list, &pcb->thread_all_list_tag);
	  
	   return pcb;
	  }
	  
	  /* 为主线程创造PCB并初始化 */
	  static void make_main_thread() {
	   /* 获得主线程的PCB在Loader将kernel.bin加载进来时我们就将主线程的栈设置为0x0009f000(开启页表后是0xc009f000) */
	   /* 所以PCB为0xc009e000 */
	   main_task_struct = running_thread();
	   init_thread_pcb(main_task_struct, "main thread", 31);
	   main_task_struct->status = TASK_RUNNING;
	   /* 确保main线程不在all_list中 */
	   ASSERT(!elem_find(&thread_all_list, &main_task_struct->thread_all_list_tag));
	   /* 将主线程加入all_list中 */
	   list_append(&thread_all_list, &main_task_struct->thread_all_list_tag);
	  }
	  
	  void schedule() {
	   ASSERT(intr_get_status() == INTR_OFF);
	   struct task_struct* cur_thread = running_thread();
	   if(cur_thread->status == TASK_RUNNING) {
	       cur_thread->ticks = cur_thread->priority;
	       cur_thread->status = TASK_READY;
	  
	       ASSERT(!elem_find(&thread_ready_list, &cur_thread->thread_ready_list_tag));
	       list_append(&thread_ready_list, &cur_thread->thread_ready_list_tag);
	   } else {
	       /* 如果不是由于时间片到期而进行调度,需要另外考虑(后续处理) */
	   }
	  
	   if(list_empty(&thread_ready_list)) {
	       thread_unblock(idle_thread);
	   }
	   ASSERT(!list_empty(&thread_ready_list));
	   struct list_elem* next_elem = list_pop(&thread_ready_list);
	   struct task_struct* next_thread = elem2entry(struct task_struct, thread_ready_list_tag, next_elem);
	   next_thread->status = TASK_RUNNING;
	  
	   process_activate(next_thread);
	  
	   switch_to(cur_thread, next_thread);
	  }
	  
	  /* 线程阻塞 */
	  void thread_block(enum task_status stat) {
	   ASSERT((stat == TASK_BLOCKED) || (stat == TASK_WAITING) || (stat == TASK_HANGING));
	   enum intr_status old_status = intr_disable();
	   struct task_struct* cur_thread = running_thread();
	   cur_thread->status = stat;
	   schedule();
	   intr_set_status(old_status);
	  }
	  
	  /* 解除正在阻塞的线程 */
	  void thread_unblock(struct task_struct* thread) {
	   enum task_status stat = thread->status;
	   ASSERT(stat == TASK_BLOCKED || (stat == TASK_WAITING) || (stat == TASK_HANGING));
	   thread->status = TASK_READY;
	   enum intr_status old_status = intr_disable();
	   ASSERT(!elem_find(&thread_ready_list, &thread->thread_ready_list_tag));
	   list_push(&thread_ready_list, &thread->thread_ready_list_tag);
	   intr_set_status(old_status);
	  }
	  
	  static void idle(void* arg) {
	   while (1) {
	       thread_block(TASK_BLOCKED);
	       asm volatile("sti; hlt":::"memory");
	   }
	  }
	  
	  void thread_yield() {
	   struct task_struct* cur = running_thread();
	   enum intr_status old_status = intr_disable();
	   ASSERT(!elem_find(&thread_ready_list, &cur->thread_ready_list_tag));
	   list_append(&thread_ready_list, &cur->thread_ready_list_tag);
	   cur->status = TASK_READY;
	   schedule();
	   intr_set_status(old_status);
	  }
	  
	  void thread_init() {
	   put_str("thread_init start\n");
	   /* 初始化相关数据结构 */
	   list_init(&thread_ready_list);
	   list_init(&thread_all_list);
	   lock_init(&pid_lock);
	   /* 初始化main线程 */
	   make_main_thread();
	   /* 创建idle线程 */
	   idle_thread = thread_start("idle", 10, idle, NULL);
	   put_str("thread_init done\n");
	  }
	  ```
- 实现简单的休眠函数
	- 休眠函数的核心思路是：
		- （1）、将要休眠的毫秒数转化为滴答数（我们的时钟中断频率是每秒100次）
		- （2）、当轮到休眠线程执行时会判断经过的滴答数是否小于转化后的滴答数，如果小于说明时间未到，通过thread_yield将CPU让出。如果不小于说明已经达到指定的滴答数则线程可以继续执行。
	- 修改后的timer.c如下（增加了ticks_to_sleep函数以及mtime_sleep函数）
	  
	  ```
	  #include "io.h"
	  #include "print.h"
	  #include "thread.h"
	  #include "debug.h"
	  #include "interrupt.h"
	  
	  #define IRQ0_FREQUENCY	   100
	  #define INPUT_FREQUENCY	   1193180
	  #define COUNTER0_VALUE	   INPUT_FREQUENCY / IRQ0_FREQUENCY
	  #define CONTRER0_PORT	   0x40
	  #define COUNTER0_NO	   0
	  #define COUNTER_MODE	   2
	  #define READ_WRITE_LATCH    3
	  #define PIT_CONTROL_PORT    0x43
	  #define IRQ0_FREQUENCY  100                             //时钟中断频率为每秒100次
	  #define mil_seconds_per_intr (1000 / IRQ0_FREQUENCY)    //一个中断周期的毫秒数
	  uint32_t ticks;
	  
	  static void intr_timer_handler() {
	   struct task_struct* cur_pcb = running_thread();
	  if(cur_pcb->stack_magic != 0x19970814) {
	  put_str("\ncur_pcb:");
	  put_str(cur_pcb->name);
	  put_str("\ncur_pcb->stack_magic:");
	  put_int(cur_pcb->stack_magic);
	  }
	  
	   ASSERT(cur_pcb->stack_magic == 0x19970814);
	  
	   ticks++;
	   cur_pcb->elapsed_ticks++;
	  
	   if(cur_pcb->ticks == 0) {
	       schedule();
	   } else {
	       cur_pcb->ticks--;
	   }
	  }
	  
	  /* 把操作的计数器counter_no、读写锁属性rwl、计数器模式counter_mode写入模式控制寄存器并赋予初始值counter_value */
	  static void frequency_set(uint8_t counter_port, \
	    uint8_t counter_no, \
	    uint8_t rwl, \
	    uint8_t counter_mode, \
	    uint16_t counter_value) {
	  /* 往控制字寄存器端口0x43中写入控制字 */
	  outb(PIT_CONTROL_PORT, (uint8_t)(counter_no << 6 | rwl << 4 | counter_mode << 1));
	  /* 先写入counter_value的低8位 */
	  outb(counter_port, (uint8_t)counter_value);
	  /* 再写入counter_value的高8位 */
	  outb(counter_port, (uint8_t)counter_value >> 8);
	  }
	  
	  /* 初始化PIT8253 */
	  void timer_init() {
	  put_str("timer_init start\n");
	  /* 设置8253的定时周期,也就是发中断的周期 */
	  frequency_set(CONTRER0_PORT, COUNTER0_NO, READ_WRITE_LATCH, COUNTER_MODE, COUNTER0_VALUE);
	  register_handler(intr_timer_handler, 0x20);
	  put_str("timer_init done\n");
	  }
	  
	  /* sleep_ticks表示需要睡眠的时间转化成中断数是几次,本函数的作用是睡眠sleep_ticks个中断周期 */
	  static void ticks_to_sleep(uint32_t sleep_ticks) {
	   uint32_t start_tick = ticks;
	  
	   /* 间隔的ticks数不够就让CPU */
	   while (ticks - start_tick < sleep_ticks) {
	       thread_yield();
	   }
	  }
	  
	  /* 以毫秒为单位的sleep */
	  void mtime_sleep(uint32_t m_seconds) {
	   uint32_t sleep_ticks = DIV_ROUND_UP(m_seconds, mil_seconds_per_intr);
	   ASSERT(sleep_ticks > 0);
	   ticks_to_sleep(sleep_ticks);
	  }
	  ```
- 编写硬盘驱动程序基础函数
	- 我们最终要实现的目的是从硬盘读取sec_cnt个扇区到缓冲区buf，将缓冲区buf中sec_cnt个扇区写入到硬盘，而实现硬盘操作都需要经历以下的步骤，这些步骤在书中第三章提到过，这里重新拿出来看一下：
		- （1）、设置本次操作硬盘对应通道的device寄存器是否启用lba模式，读写主盘还是从盘
		- （2）、写入要读写的扇区数，即设置sector count寄存器读写扇区数量
		- （3）、在该通道的三个lba寄存器中写入扇区起始地址低24位
		- （4）、往device寄存器写入lba地址24~27位，由于不能单独写入这四位所以还需要重新设置第一位的lba模式以及读写主盘还是从盘
		- （5）、往该通道cmd寄存器写入操作命令
		- （6）、读取该通道的status寄存器判断硬盘工作是否完成
	- 需要额外注意的是主板上的硬盘通道对应着固定的端口号，所以选择硬盘就是选择通道，又因为通道上可以安两块硬盘，所以再对主盘还是从盘进行选择。
### 3.12 文件管理系统
#### 3.12.1 文件管理方式
- 硬盘是低速设备，其读写单位是扇区，为了避免频繁访问硬盘，操作系统不会有了一扇区数据就去读写一次扇区，往往等数据积攒到“足够大小”时才一次性访问，这足够的大小就是块，硬盘读写单位是扇区，因此一个块由多个扇区组成。
- 块是文件系统的读写单位，因此文件至少要占据一个块，当文件体积大于一个块时，文件肯定被拆分成多个块来存储，那么这多个块如何组织到一起？即文件的组织方式是什么？
- 直接说结论，链式文件组织方式的弊端是当访问文件中的某个块时，必须从头开始遍历块节点，因为文件的各个块是分散存储在硬盘上的，所以每访问一个节点就要涉及一次硬盘寻道，使得对原本低速的设备访问更加频繁了，所以这种方式没被采用。真正采用的方法是索引表的文件系统，这种文件系统依然保持了文件中的块可以分散到不连续的零散空间中的优势，保留了磁盘高利用率的优点，更重要的是为每个文件建立了一个索引表，这里的索引表的实现是块地址数组，每个数组元素就是块的地址，数组元素下标是文件块的索引，第n个数组元素指向文件中的第n个块，这样访问任意一个块的时候，只要从索引表中获得块的地址就可以，速度大大提升。
- ![](../../assets/operating-systems/015_1702427870244-c51796c4-b417-439b-bea4-c239f66fdf95.png)
- 包含索引表的索引结构称为inode，即index node，每个文件都对应一个inode，inode的逻辑结构如下所示：
- ![](../../assets/operating-systems/016_1702427874139-21ebd162-d77b-4245-80e5-cc672f40d160.png)
#### 3.12.2 目录项与目录
- 用户通过文件名来查找文件，所以文件系统需要将inode与文件名关联起来，inode与文件名相关联的关键就是目录，无论文件在哪个路径，它肯定要位于某个目录中。在Linux中，目录和文件都用inode表示，区分inode是普通文件还是目录文件是通过该inode所指向的数据块中的内容。目录中存储的是一个个目录项，目录项中包含文件名、inode编号和文件类型，这三项的作用主要是：
	- （1）标识每个目录项中的inode表示的文件是目录还是普通文件
	- （2）将文件名与inode绑定关联，这样用户便可以通过文件名找到文件的实体数据
- 有了目录项后，通过文件名找文件实体数据块的流程是：
	- （1）在目录中找到文件名所在目录项
	- （2）从目录项中获取inode编号
	- （3）用inode编号作为inode数组的索引下标，找到inode
	- （4）从该inode中获取数据块的地址，读取数据块
- ![](../../assets/operating-systems/017_1702427882925-c469446c-7bf9-4a3b-b72f-69cc693eadaa.png)
- 但是现在还存在一个问题，就是要想找到文件（普通文件或目录文件）的数据块，必须找到文件的inode，inode之所以被找到，是因为文件名所在的目录项中记录了它的inode下标，但目录项是在目录文件的数据块中，所以我们必须有个起始目录来解决这种死循环，这个目录就是根目录'/'，他是所有目录的父目录。
#### 3.12.3 超级块与文件系统布局
- 根目录的存储位置以及大小，inode数组的存储位置以及大小这些信息虽然是我们已经规划好的，但是他们具体存储在哪，我们并没进行规划，而这些数据结构都是我们管理磁盘的关键，所以这些信息要存储在一个地方，这个地方就是超级块。
- 管理每个分区我们需要的基本信息有，分区的起始扇区地址、数据块数量，inode相关信息、根目录相关信息、空闲块相关信息，而inode和空闲块都是需要分配回收的资源，管理这种资源我们还需要为其增加相应的位图结构，所以最终我们确定的超级块中的信息如下：
- ![](../../assets/operating-systems/018_1702427891629-51b08435-cc27-4a24-9ab6-a4ec07aff0bc.png)
- 因为所有管理信息都存储在超级块中了，所以我们必须要知道超级块的位置，这个位置是固定的，在每个分区的第二个块中，通常占用一个扇区的大小，所以文件系统在磁盘上的布局如下：
- ![](../../assets/operating-systems/019_1702427895546-673f3405-ac0f-47e6-bf7b-06d35f66c46d.png)
### 3.13 系统交互
#### 3.13.1 fork原理与实现
- fork 函数原型是 pid_t fork(void)，返回值是数字，该数字有可能是子进程的 pid，有可能是 0，也有可能是 -1。
- fork 要分两步，先复制进程资源，再跳进去执行。
- 进程的资源：
	- 进程的 pcb，即 task_struct
	- 程序体，即代码段数据段等
	- 用户栈
	- 内核栈，进入内核态时，需要保存上下文环境
	- 虚拟地址池，每个进程拥有独立的内存空间，其虚拟地址是用虚拟地址池来管理的
	- 页表，让进程拥有独立的内存空间
#### 3.13.2 实现一个简单的 shell
- shell 雏形
	- 操作系统要想实现和用户的交互，需要感知用户的输入并给予回馈，也就是要为用户提供个交互接口。
	- shell 的功能大致是获取用户的键入，然后分析输入的字符串，判断是内部命令，还是外部命令，然后执行不同的策略。
- 添加 ctrl+u 和 ctrl+l 快捷键
	- Linux 中，ctrl+u 的作用是清除本次的输入，相当于连续按下退格键的效果。ctrl+l 的作用是清屏，但是 ctrl+l 并不会清掉本次的输入。
- 路径解析转换
	- 操作系统虽是中断驱动的，但我们又希望它不停地运行，故不希望执行中断处理程序的时间过长，因此我们要为内核代码减荷，让它们尽快从内核态返回，以处理更多的中断。
- 实现 ls、cd、mkdir、ps、rm 等命令
	- 命令分为两大类，一种是外部命令，另一种是内部命令。
	- 外部命令是指该命令是个存储在文件系统上的外部程序，执行该命令实际上是从文件系统上加载该程序到内存后运行的过程，也就是说外部命令会以进程的方式执行。
	- 内部命令也称为内建命令，是系统本身提供的功能，它们并不以单独的程序文件存在，只是一些单独的功能函数，系统执行这些命令实际上是在调用这些函数，比如 cd、fg、jobs 等命令是由 bash 提供的。
#### 3.13.3 加载用户进程
- 实现 exec
	- exec 会把一个可执行文件的绝对路径作为参数，把当前正在运行的用户进程的进程体（代码段、数据段、堆、栈）用该可执行文件的进程体替换，从而实现了新进程的执行。
- 使用户进程支持参数
	- C 运行库也称为 CRT（C RunTime library），它是与操作系统息息相关的，属于 C 标准库的扩展。CRT 多是补充 C 标准库中没有的功能，为适配本操作系统环境而定制开发的。因此 CRT 并不通用，只适用于在本操作系统上运行的程序。
	- CRT 的主要工作是初始化运行环境，在进入 main 函数之前为用户进程准备条件，传递参数等，还要负责回收用户进程的资源。
	- CRT 代码才是用户程序的第一部分，我们的 main 函数实质上是被夹在 CRT 中执行的，它只是用户程序的中间部分，编译后的二进制可执行程序中还包括了 CRT 的指令。
	  
	  ![](../../assets/operating-systems/020_1702427908663-a53c66da-06b4-4a3e-be2a-5c577409264e.png)
#### 3.13.4 管道
- 进程间通信方式有很多种，有消息队列、共享内存、socket 网络通信等，还有一种就是管道。
- 管道是进程间通信的方式之一，在 Linux 中一切皆文件，因此管道也被视为文件，只是该文件不存在与文件系统上，只存在于内存中。
- 管道是个环形缓冲区。管道有两端，一端用于从管道中读入数据，另一端用于往管道中写入数据。这两端使用文件描述符的方式来读写。
- ![](../../assets/operating-systems/021_1702427916338-d80c8cd0-47b0-4c09-8aef-02a1eeb61d66.png)
- 通常的用法是进程在创建管道之后，马上调用 fork，克隆出一个子进程，子进程完全继承了父进程的一切，也继承了管道的描述符，这为父子进程通信提供了保证。
- ![](../../assets/operating-systems/022_1702427919741-bd64e7c7-4b8d-4242-897f-b8bb400935aa.png)
- ![](../../assets/operating-systems/023_1702427922686-f1ff2dd8-866e-4298-8d0e-41581a4a2dd7.png)
- 一般情况下，父子进程中都是一个读数据，一个写数据，并不会存在一方又读又写的情况，因此在父子进程中会分别关掉不使用的管道描述符。
- 管道分为两种：匿名管道和命名管道。以上说的是匿名管道，只能用于父子进程间的通信。
- 命名管道在 Linux 中通过命令 mkfifo 来创建，成功创建之后便会在文件系统上存在个管道文件，使得该管道对任何进程都可见，因此多个进程即使没有父子关系也都通过访问该管道文件进行通信。
