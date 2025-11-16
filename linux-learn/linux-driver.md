# Linux Driver Programming
## Driver和Module
module是编译好的程序，它可以在linux内核运行时插入到内核中进行运行（`insmod`，`modprobe`命令）。

driver也就是驱动程序，它在内核中进行运行，负责与相对应的硬件设备进行沟通。

**driver可以在编译内核时一同编译到内核中，成为内核的一部分（built statically），也可以编译成module，变成可以动态加载的程序。**

一般的做法是第二种，也就是将driver编译成module，这样能带来更大的灵活性。

### MODULE_DEVICE_TABLE
内核定义的一个宏函数，一般在代码中的最后部分，比如这个[网卡驱动程序](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/net/ethernet/allwinner/sun4i-emac.c?h=v4.9.322)。

它的使用方法是：`MODULE_DEVICE_TABLE(设备类型, 设备表)`

它的作用是：将设备表中的设备添加到内核的设备表中。对于系统中新加入的设备，如果设备名在设备表中，那么执行这个MODULE（也就是这个驱动程序）。

### module_platfrom_driver
也是驱动程序中的一个宏，一般在代码中的最后部分。

它的使用方法：`module_platform_driver(XXX_driver)`

它的作用：注册并加载驱动（不完全对）。

## NY
1. platform相关  
<https://www.kernel.org/doc/Documentation/driver-model/platform.txt>
2. 设备树
<https://elinux.org/Device_Tree_Linux>
3. `net_device`结构体的`base_addr`是设备的IO地址

---
## REF
1. [linux - What is the difference between kernel drivers and kernel modules? - Unix & Linux Stack Exchange](https://unix.stackexchange.com/questions/47208/what-is-the-difference-between-kernel-drivers-and-kernel-modules) 
2. [linux - Hard time in understanding MODULE_DEVICE_TABLE(usb, id_table) usage - Stack Overflow](https://stackoverflow.com/questions/22901282/hard-time-in-understanding-module-device-tableusb-id-table-usage)
3. [Linux 驱动中MODULE_DEVICE_TABLE的理解_EmbededCoder的博客-CSDN博客](https://blog.csdn.net/u012308586/article/details/90750720)
4. [module_platform_driver and module_init - Katastros](https://blog.katastros.com/a?ID=01700-ffe9134d-d393-4a3a-a57c-8a7489179778)