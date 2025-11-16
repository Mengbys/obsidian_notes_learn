# Linux Network Learn Note

## 物理层与链路层

### PHY

linux网络中物理层对应的设备。T7板子上的PHY是DP83867。是设备就需要有驱动程序。驱动程序的代码可以在`...\linux-4.9\drivers\net\phy`找到。

### MAC

linux网络中链路层对应的设备。T7板子上的MAC是不自带PHY的MAC，具体型号没查到。是设备就有驱动。驱动程序的代码可以在`...\linux-4.9\drivers\net\ethernet`找到。

### MII(Media Independent Interface)

MII是MAC与PHY通信的桥梁，~~是一组软件接口~~（不止是一组软件接口！因为后面提到的mdio总线是MII的子模块）。从代码的位置来看，MII并不属于MAC驱动程序的一部分。MII有许多变种比如RMII（精简MII）、GMII（千兆MII）、RGMII（精简的千兆MII）等。

MII通过它的子模块mdc/mdio控制PHY。mdio是一条MAC与PHY之间的总线，用于传输MAC与PHY之间的控制信息。

## 网络相关命令

### 1. ifconfig

配置ip地址：
```
ifconfig eth0 192.168.3.87
```
启动/禁用网卡：
```
ifconfig etho up/down
```

### 2. 检查网络是否连通

```
ping -c www.baidu.com
curl -I www.baidu.com
```

### 3. iperf3

tcp查看最大带宽：
```
(server) iperf3 -s
(client) iperf3 -c SERVER_IP_ADDRESS
```
udp查看丢包率：
```
(server) iperf3 -s
(client) iperf3 -c SERVER_IP_ADDRESS -u -b 1000M -t 60
```

## 路由

### 路由表

#### 如何查看路由表？

- linux下：`route -n` `ip route` `netstat -rn`
- windows下：`route PRINT`

#### 路由表例子

|网络目标|掩码|网关|网络接口|metric|
|:-:|:-:|:-:|:-:|:-:|
|0.0.0.0|0.0.0.0|192.168.0.1|eth0|10|
|127.0.0.0|255.0.0.0|127.0.0.1|lo|1|

**解释：**

路由表存在于你的电脑、路由器（？）的内存中。

网关（gateway）：离你的电脑最近的路由器。
网络接口（interface）：你的网卡。
掩码（mask）：和常用的子网掩码一样，用于与ip做按位与（&）运算。

怎么路由？
如果你的发包的目标ip与网络目标（dest）满足`ip & mask == dest & mask`，那么选用这个网卡进行发包。先发给这个网卡的路由器，再由这个路由器往前发。如果由多个网卡符合要求，则选用代价（metric）最小的路由路线。


### 静态路由

由用户配置，写死在路由表中的路由。上述例子中的两条路由记录就都是静态路由。

### 动态路由

动态路由是怎么添加进来的？当网络状况发生变化时（比如有一个路由器节点坏了），会添加或更新动态路由。动态路由的目的是为了传递数据包时，选择最优的路由路线。这个“最优”由路由器使用的路由算法决定，一般会考虑以下因素：路径所包含路由器节点数、网络传输费用、带宽、延迟、最大传输单元等。

动态路由在打印出来的路由表中会带有‘D’标志（Dynamic）。动态路由一般出现在连接多个路由器的情况下，也就是说，一般在路由器的路由表中动态路由比较多。

- - -
## REF
1. [Media-independent interface - Wikipedia](https://en.wikipedia.org/wiki/Media-independent_interface)
2. [Routing table - Wikipedia](https://en.wikipedia.org/wiki/Routing_table)
3. [动态路由_百度百科 (baidu.com)](https://baike.baidu.com/item/%E5%8A%A8%E6%80%81%E8%B7%AF%E7%94%B1/100533?fr=aladdin)