# Jetson Nano相关笔记
## 查看jetson nano的系统信息
1. 使用开源软件包[jetson_stats](https://github.com/rbonghi/jetson_stats)  
```text
$ sudo -H pip install -U jetson-stats
$ sudo jtop
```
2. `$ tegrastats`
3. `$ cat /proc/meminfo`
4. `$ jetson_release`

> ***注意：*** 在jetson中，显存就是内存，内存就是显存（4GB）。  

参考：<https://forums.developer.nvidia.com/t/jetson-nano-most-gpu-memory-is-not-available/81063/3>
