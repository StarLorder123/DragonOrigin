# Network Security

## 1. 信息收集概述及分类
### 1.1 信息收集分类
- 信息收集分类：
	- 主动信息收集：需要与目标机器进行直接的交互，缺点：容易被目标机器记录操作信息或者屏蔽，比如：nmap，Scapy；
	- 被动信息收集：不需要与目标机器进行交互，主要利用第三方站点或者渠道来进行信息的收集，比如：google、shadan、fofa
- 收集内容：
	- IP地址、公司地址、邮件地址、域名信息、联系电话、公司组织、技术成员、网站技术架构、主机活动情况、端口信息、敏感信息。
### 1.2 使用google搜索引擎信息收集
#### 1.2.1 搜索基本规则
- Google 不分大小写
- Google 可以使用通配符：*表示一个词/字
- Google 会智能地保留一些内容，比如一些过时的词，一些不适合呈现的内容（比如违法信息）
- 最常用的："关键字" ，双引号会使Google强制搜索包含关键字的内容
- 布尔操作符：AND(+) 、NOT(-) 、OR(|)，AND 现在已不需要，多个关键字google会都匹配到
#### 1.2.2 搜索范围
- site：限制你搜索域名的范围，将搜索范围限制在某网站或顶级域名中
- “关键词”：给关键词加上半角引号实现精确搜索
- 通配符 * ：必须在半角双引号内使用，用通配符代替关键词中无法确定的字词， * 前后需要加空格
- 布尔逻辑：
	- 逻辑与：and 【A and B ：检索同时含有A和B的内容】
	- 逻辑或：| 【关键词（A|B）：检索包含关键词带有A或B的内容】
	- 逻辑非：- 【去掉相关检索内容】
- 约束条件：
	- “+”用于强制搜索，几必须包含+后的内容，一般与精确搜索一起应用
	- “+” 表示的是谷歌搜索结果中包含XXX的结果
	- “-” 表示的是搜索返回的结果中不包含XXX
#### 1.2.3 搜索语法
  
  site：#主要用于搜索网站子域名
  
  info：#查看指定站点的基本信息
  
  intitle：#标题搜索
  
  intext：#内容(正文)搜索--（描述栏）
  
  inurl：#搜索URL中含有关键字的内容
  
  filetype：#对文档类型进行限定doc、pdf、xml
  
  related：#搜索相关信息
  
  link：#搜索所有链接到某个特定url的页面
  
  define:#关键词定义
#### 1.2.4 用法和配合用法
- 后台地址
	- site: xx.com 管理后台/登陆/管理员/系统
	- site: xx.com inurl:login/admin/system/guanli/denglu
	- site: xx.com intext:"登陆"
	- site: xx.com intext:管理
	- site: xx.com inurl:login
	- site: xx.com intitle:后台
- 查看服务器使用的程序
	- site: xx.com filetype:asp
	- site: xx.com filetype:php
	- site: xx.com filetype:jsp
	- site: xx.com filetype:aspx
- 敏感文件
	- filetype:pdf/doc/xls/txtxx.comsite:
	- site: xx.com filetype:log/sql/conf
	- site: xx.com filetype:doc intext:pass
	- site: xx.com filetype:xls intext:pass
	- site: xx.com filetype:conf
	- site: xx.com filetype:inc
	- site: xx.com filetype:log iserror.logfiletype:log iserror.log
- 查看上传漏洞
	- site: xx.com inurl:file
	- site: xx.com inurl:load
- 测试环境
	- site: xx.com inurl:test/ceshi
	- site: xx.com intitle:测试
- 其他
	- site: xx.com inurl:api
	- site: xx.com inurl:uid=/id=
	- site: xx.com intitle:index of
- 搜索邮箱
	- site: xx.com [intext:@xxx.com](mailto:intext:@xxx.com)
	- site: xx.com [intext:@xxx.com](mailto:intext:@xxx.com)
	- site: xx.com 邮件/email
	- site: xx.com qq/群/企鹅/腾讯
- 查看服务器使用的程序
	- site:xx.com filetype:asp
	- site:xx.com filetype:php
	- site:xx.com filetype:jsp
### 1.3 网络常用命令及工具
#### 1.3.1 arping和netdiscover
- 这两个工具是使用在第二层也就是数据链路层进行嗅探的工具
- 二层信息发现：OSI模型中，链路层一般使用ARP协议。
	- 二层扫描的优缺点
		- 优点：扫描速度快、可靠性高
		- 缺点：不可进行路由扫描
- arping
	- 1.arping 是一个通过地址解析协议，攻击机通过靶机的IP地址获得靶机的MAC地址。
	- 2.命令格式：
		- arping [参数] [目标IP]
- netdiscover
	- 1.netdiscover 是一个主动/被动的ARP侦查工具。
	- 2.使用netdiscover工具 可以在网络上扫描IP地址，检查在线主机或搜索，为它们发送ARP请求。
	- 3.命令格式：netdiscover [参数] [目标IP]
	- 4.主动模式的优缺点：
		- 优点：速度快
		- 缺点：会引起网络管理员的注意
#### 1.3.2 ping、telnet、traceroute
- ping
	- ping是一个十分基本但又十分重要的TCP/IP网络工具。它的作用主要为：
		- （1）通常用来检测网络的连通情况和测试网络速度；
		- （2）也可以根据域名得到相应主机的IP地址；
		- （3）根据ping返回的TTL值来判断对方所使用的操作系统及数据包经过路由器数量。
		- （4）因为具备以上功能，ping命令常常被黑客用来进行网络扫描和攻击。
	- 对于网络管理员和普通用户来说，我们通常用它来测试网络的连通情况，如果无法正常上网，ping命令是检测网络故障的基本工具。
- telnet
	- 对于Telnet的认识，不同的人持有不同的观点，可以把Telnet当成一种通信协议，但是对于入侵者而言，Telnet只是一种远程登录的工具。一旦入侵者与远程主机建立了Telnet连接，入侵者便可以使用目标主机上的软、硬件资源，而入侵者的本地机只相当于一个只有键盘和显示器的终端而已。
	- telnet就是查看某个端口是否可访问。我们在搞开发的时候，经常要用的端口就是 8080。那么你可以启动服务器，用telnet 去查看这个端口是否可用。
	- Telnet协议是TCP/IP协议家族中的一员，是Internet远程登陆服务的标准协议和主要方式。它为用户提供了在本地计算机上完成远程主机工作的能力。在终端使用者的电脑上使用telnet程序，用它连接到服务器。终端使用者可以在telnet程序中输入命令，这些命令会在服务器上运行，就像直接在服务器的控制台上输入一样。可以在本地就能控制服务器。要开始一个telnet会话，必须输入用户名和密码来登录服务器。Telnet是常用的远程控制Web服务器的方法。
- traceroute
	- traceroute (Windows系统下是tracert) 命令利用ICMP 协议定位您的计算机和目标计算机之间的所有路由器。TTL值可以反映数据包经过的路由器或网关的数量，通过操纵独立ICMP呼叫报文的TTL值和观察该报文被抛弃的返回信息，traceroute命令能够遍历到数据包传输路径上的所有路由器。traceroute是一条缓慢的命令，因为每经过一台路由器都要花去大约10到15秒。
#### 1.3.3 Nmap
- Nmap(Network Mapper(网络映射器))是一个网络连接端扫描软件，用来扫描网上电脑开放的网络连接端。确定哪些服务运行在哪些连接端，并且推断计算机运行哪个操作系统（这是亦称 fingerprinting）。它是网络管理员必用的软件之一，以及用以评估网络系统安全。
- 正如大多数被用于网络安全的工具，nmap 也是不少黑客及骇客（又称脚本小子）爱用的工具 。系统管理员可以利用nmap来探测工作环境中未经批准使用的服务器，但是黑客会利用nmap来搜集目标电脑的网络设定，从而计划攻击的方法。
- Nmap包含四项基本功能：主机发现（Host Discovery）端口扫描（Port Scanning）版本侦测（Version Detection）操作系统侦测（Operating System Detection）而这四项功能之间，又存在大致的依赖关系（通常情况下的顺序关系，但特殊应用另外考虑），首先需要进行主机发现，随后确定端口状况，然后确定端口上运行具体应用程序与版本信息，然后可以进行操作系统的侦测。而在四项基本功能的基础上，Nmap提供防火墙与IDS（IntrusionDetection System,入侵检测系统）的规避技巧，可以综合应用到四个基本功能的各个阶段；另外Nmap提供强大的NSE（Nmap Scripting Language）脚本引擎功能，脚本可以对基本功能进行补充和扩展。
## 2. 抓包工具——WireShark
### 2.1 WireShark介绍
  
  WireShark是非常流行的网络封包分析工具，可以截取各种网络数据包，并显示数据包详细信息。常用于开发测试过程中各种问题定位。
### 2.2 WireShark的使用
- 打开WireShark软件，选择对应的网卡和网络
- ![](../../assets/network-security/001_1702426991389-c5233463-888a-473c-a644-f12a689fcb8c.png)
- 进入混合模式，会截取所有这一网卡上的所有网络通信包
- ![](../../assets/network-security/002_1702426995142-e471ce8b-d9ae-4d2c-b6ed-2846ee55860e.png)
### 2.3 WireShark的界面介绍
- 1、Display Filter(显示过滤器)， 用于设置过滤条件进行数据包列表过滤。菜单路径：Analyze --> Display Filters。
- ![](../../assets/network-security/003_1702427005031-9bbc6490-773a-447b-a09d-bf32aa044cce.png)
- 2、Packet List Pane(数据包列表)， 显示捕获到的数据包，每个数据包包含编号，时间截，源地址，目标地址，协议，长度，以及数据包信息。 不同协议的数据包使用了不同的颜色区分显示。
- ![](../../assets/network-security/004_1702427008563-9a0b1b50-fe3f-411c-8b83-d7674a81979f.png)
- 3、Packet Details Pane(数据包详细信息), 在数据包列表中选择指定数据包，在数据包详细信息中会显示数据包的所有详细信息内容。数据包详细信息面板是最重要的，用来查看协议中的每一个字段。各行信息分别为
	- （1）Frame: 物理层的数据帧概况
	- （2）Ethernet II: 数据链路层以太网帧头部信息
	- （3）Internet Protocol Version 4: 互联网层IP包头部信息
	- （4）Transmission Control Protocol: 传输层T的数据段头部信息，此处是TCP
	- （5）Hypertext Transfer Protocol: 应用层的信息，此处是HTTP协议
- ![](../../assets/network-security/005_1702427013280-cbbbe100-60c2-492f-94b6-ae04530ec120.png)
### 2.4 wireshark过滤器表达式的规则
- 抓包过滤器类型Type（host、net、port）、方向Dir（src、dst）、协议Proto（ether、ip、tcp、udp、http、icmp、ftp等）、逻辑运算符（&& 与、|| 或、！非）
- （1）协议过滤
	- 比较简单，直接在抓包过滤框中直接输入协议名即可。
	- TCP，只显示TCP协议的数据包列表
	- HTTP，只查看HTTP协议的数据包列表
	- ICMP，只显示ICMP协议的数据包列表
- （2）IP过滤
	- host 192.168.1.104
	- src host 192.168.1.104
	- dst host 192.168.1.104
- （3）端口过滤
	- port 80
	- src port 80
	- dst port 80
- （4）逻辑运算符&& 与、|| 或、！非
	- src host 192.168.1.104 && dst port 80 抓取主机地址为192.168.1.80、目的端口为80的数据包
	- host 192.168.1.104 || host 192.168.1.102 抓取主机为192.168.1.104或者192.168.1.102的数据包
	- ！broadcast 不抓取广播数据包
### 2.5 分析时小技巧
- 调整数据包列表中时间截显示格式。调整方法为View -->Time Display Format --> Date and Time of Day。调整后格式如下：
- ![](../../assets/network-security/006_1702427023880-e9080fb6-30c3-4f4a-bb3d-993374d82dab.png)
## 3. Nmap网络工具使用
### 3.1 Nmap的几个使用方式
- 端口扫描
- 主机探测
- 服务识别
- 系统识别
- 扫描结果导出
### 3.2 端口扫描
- 扫描主机的「开放端口」，在nmap后面直接跟主机IP（默认扫描1000个端口）
- 扫描「指定端口」，使用 -p 参数，可以一次扫描单个端口、多个端口、或扫描一个范围的端口
- 我们通过kali中的「wireshark」抓包分析不同扫描方式的请求信息，从而判断这些方式的区别。
- 使用 -sT 参数进行TCP全连接扫描。“全连接扫描”使用完整的三次握手建立链接，能够建立链接就判定端口开放，否则判定端口关闭。
- 使用 -sS 参数进行SYN半链接扫描。“半链接扫描”只进行两次握手，对方返回确认帧（ACK=1）就判定端口开放，否则判定端口关闭。
- 隐秘扫描，只适用于Linux系统。“隐秘扫描”向目标主机的端口发送TCP FIN包 或 Xmas tree包 或 Null包，如果收到RST响应包，就判定端口关闭，否则就判定端口开放或被屏蔽（open/filtered）
### 3.3 主机探测
- 扫描网段中有哪些主机在线，使用 -sP 参数，不扫描端口，只扫描「存活主机」。
- 本质上是Ping扫描，能Ping通有回包，就判定主机在线。
### 3.4 服务识别
- 扫描端口时，默认显示端口对应的服务，但不显示服务版本。想要识别具体的「服务版本」，可以使用 -sV 参数。
### 3.5 系统识别
- 想要识别「操作系统版本」，可以使用 -O 参数。
### 3.6 扫描结果导出
- Nmap的扫描结果可以保存到文件中，比如文本格式、XML格式。
## 4. BurpSuite工具的使用
- Burp Suite 是用于攻击web 应用程序的集成平台。它包含了许多Burp工具，这些不同的burp工具通过协同工作，有效的分享信息，支持以某种工具中的信息为基础供另一种工具使用的方式发起攻击。
- 它主要用来做安全性渗透测试，可以实现拦截请求、Burp Spider爬虫、漏洞扫描（付费）等类似Fiddler和Postman但比其更强大的功能。那么我们开始安装教程
### 4.1 主界面显示
  
  ![](../../assets/network-security/007_1702427035219-2ac5040e-e51a-4752-856b-4555e2309783.png)
### 4.2 Dashboard模块的介绍（扫描与审计）
- 新建扫描对象，这里使用的是爬取与审计测试，下面protocol模块可以设定爬取的条件，即不爬取某些对象
- ![](../../assets/network-security/008_1702427040322-53a31d5f-c01f-4eda-8d26-cccf0db422f1.png)
- 其他按照默认的配置，可以设置自己的UA头
- ![](../../assets/network-security/009_1702427043711-10d7435c-a92c-499e-9f7d-080c77d40670.png)
- 设置账户密码访问
- ![](../../assets/network-security/010_1702427047062-9a904161-320a-451f-83df-ba44952c7499.png)
- 其他参数
- ![](../../assets/network-security/011_1702427050451-5b89e2f6-4603-4914-9f55-2f2a21632a2f.png)
- 扫描结果：更详细可以点击项目的右下角view模块，看到爬取的url信息与扫描结果
- ![](../../assets/network-security/012_1702427055220-b31beebf-538e-49f4-983d-bcdc163e5541.png)
- 更详细的模块查看你（Target模块）
- ![](../../assets/network-security/013_1702427058292-04116e57-0e74-40ee-8871-a3c7ff1d09d5.png)
### 4.3 New live task 模块的使用
- 第一个模块：来自代理的实时审计(所有流量)
- 第二个模块：从代理(所有流量)动态被动爬行
- ![](../../assets/network-security/014_1702427066839-6a7ffab3-d59b-4fc9-9fb6-a34e40366515.png)
- 爬取结果：
- ![](../../assets/network-security/015_1702427070186-79e3629e-0dcb-441c-aa67-09978664f2a0.png)
### 4.4 proxy 模块的使用
- （1）proxy是最常用的模块，拦截代理流量进行操作等
	- ![](../../assets/network-security/016_1702427075219-ee3c41f5-05c2-434f-8b14-0abb8008d1df.png)
- （2）proxy----intercept模块详解
	- 可以审计当前的请求，或者存储和发送到其他的页面进行其他的操作等
	- ![](../../assets/network-security/017_1702427079496-568c2915-5e25-4794-ac67-577af18931e9.png)
	- 在其他地方导入其他的请求数据包
	- ![](../../assets/network-security/018_1702427083092-97aba4ec-75b4-4da9-b645-49591e90b2e8.png)
	- 拦截当前数据包的 返回包，可以进行伪造验证等操作，在之后的渗透中会使用到
	- ![](../../assets/network-security/019_1702427086991-5d18a9b4-f3d2-4714-b947-c4662a7ae07d.png)
	- 对当前输入时候的对象进行urlcode编码，一些特殊的符号会自动转换成url编码
	- ![](../../assets/network-security/020_1702427091504-8bab2fd6-7b93-4153-9c42-66db61f43beb.png)
- （3）proxy----http hitsory模块 记录请求日志功能
	- ![](../../assets/network-security/021_1702427108612-95c7cbdd-9d3f-4b56-a6ea-d352b920e586.png)
- （4）proxy----options模块 监听配置
	- 拦截的代理设置，proxy就是拦截当前设置的IP与port
	- ![](../../assets/network-security/022_1702427111953-c573c5c4-0341-4c19-8a2c-7f848048c445.png)
	- 添加请求拦截规则设置模块–intercept client requests
	- 可以设置不拦截某些条件，例如不拦截请求地址后缀为jpg等，proxy会自动放行此数据包
	- ![](../../assets/network-security/023_1702427121924-2379e594-35a5-49b0-89b2-8addfb11c730.png)
	- 设置：只拦截post请求
	- ![](../../assets/network-security/024_1702427125070-a686ee6b-d446-4623-adaf-aa4e960c089b.png)
	- 下面一个模块针对返回包的拦截条件，目前用的不是太多
	- ![](../../assets/network-security/025_1702427128836-26d94e37-f511-4a4a-b803-f154c503a816.png)
	- 自动将请求包的指定内容替换成某些内容—match and replace
	- ![](../../assets/network-security/026_1702427132667-243db349-1c5a-4420-b4fe-c5672684c628.png)
	- 本proxy模块的其他内容没有作太多的使用要求，上面叙述到的都是常使用的，其他内容下面涉及到详解
### 4.5 Target模块使用介绍
- 抓取流量后，本模块起到一个辅助的作用，可以观察捕获的页面内的链接等
- ![](../../assets/network-security/027_1702427139506-eebf1ed9-206e-4c75-8c8e-f9286945d1b0.png)
### 4.6 Repeater模块使用介绍
- 将数据发到sitemap 模块
- ![](../../assets/network-security/028_1702427144682-ede90b4d-d4d6-4ad4-9e1d-fafa84c20776.png)
- 数据的加解密编码等
- ![](../../assets/network-security/029_1702427148670-38e12745-7929-48b0-87b6-768e359f3710.png)
- 数据的hex值修改，常用于渗透绕过等
- ![](../../assets/network-security/030_1702427152902-b3c9f919-88d8-4b53-a351-9c383b1a6760.png)
- 右侧的更改数据包同等选项的使用，涉及到对数据包的字段的增加修改等，不用担心格式问题的错误
- ![](../../assets/network-security/031_1702427157427-c70f7f59-2aa0-4745-9a15-49ffdde7f0c2.png)
### 4.7 intruder模块使用介绍
- 这个模块是经常是使用到的，这里将常用的模块列举出来
- 1.爆破的四种模式
	- Sniper：狙击手单点模式，将数据逐一填充到指定位置
	- Battering ram：将数据同时填充到多个指定位置，例A字典的数据同时填充到两个位置
	- Pitchfork：将每个字典逐一对称匹配，例如A字典的1号位与B字典的1号位匹配，绝不相交匹配
	- Cluster bomb：将每个字典逐一交叉匹配，例如A字典的所有位与B字典的所有位都匹配，
	- ![](../../assets/network-security/032_1702427175341-08b4edbd-0fdd-4fcb-a72b-fb3f79f3b4b8.png)
	- inturder payload 组合破解爆破模式：
	- ![](../../assets/network-security/033_1702427179841-a1539458-c2a1-4b46-9f53-7dcf5f375456.png)
### 4.8 Decoder 加解密模块
  
  ![](../../assets/network-security/034_1702427184089-b519ccda-381d-449f-81e8-3da84aa7a253.png)
  
### 4.9 Comparer 数据对比模块
  
  ![](../../assets/network-security/035_1702427187040-05190d57-77b8-4ce8-86b2-ba3bdcfdccce.png)
-
