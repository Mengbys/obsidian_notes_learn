# Linux Learn Note

### apt-get卸载软件
sudo apt-get [--purge] remove PACKAGE_NAME  
--purge选项为软件及其配置文件一并删除  
sudo apt autoremove删除多余包  

### 设置国内软件源
sudo vim etc/apt/source.list  
末尾添加  

### /bin是/usr/bin的符号链接

### 源码安装vim
git clone .../vim/vim.git  
cd vim  
./configure -...(./configure -h查看帮助)  
make  
sudo make install  
卸载:  
sudo make uninstall  
清理编译文件:  
make distclean  

### 安装pip
sudo apt-get install python3-pip  

### update-alternatives多版本控制
安装软链:  
sudo update-alternatives --install LINK NAME PATH PRIORITY
显示全部可选软链:  
update-alternatives --display NAME
配置选择的软链:  
update-alternatives --config NAME

### 查看文件的创建时间、修改时间
stat FILENAME  

### 查看软件信息
dpkg -l PACKAGE_NAME  

### 查看软件安装路径
dpkg -L PACKAGE_NAME  
whereis PACKAGE_NAME  
pip show PACKAGE_NAME  

### 查看linux发行版本
opt1: lsb_release -a  
opt2: cat /etc/os-release  

### 添加用户并给予该用户sudo权限、删除用户
sudo adduser USER_NAME  
sudo usermod -aG sudo USER_NAME //将用户添加进sudo组 //执行失败NY  
--*  
su -  
visudo  
add "USER_NAME ALL=(ALL) ALL"  
*--
sudo deluser USER_NAME   

### nohup(执行命令, 无视hangup信号)
nohup jupyter notebook >~/.jupyter.log 2>&1 &  

### 查看端口占用
netstat -nlp | grep 7878  

### 查看显存占用情况
nvidia-smi  

### 根据pid查看进程相关信息
ls -al /proc/PID  
ps -ap PID  

### 查看所有进程
ps -A  

### cuda
cuda查看版本：  
nvcc -V  
cat /usr/local/cuda/version.json  

### cudnn
cudnn查看版本：  
找到cudnn_version.h  

### 安装nvidia显卡驱动
ubuntu-drivers devices  
sudo apt install nvidia-driver-470
或者sudo ubuntu-drivers autoinstall
sudo reboot  
检查安装状态：  
sudo nvidia-smi  

### du查看一级目录占用
du -h --max-depth=1  

### 修改文件/文件夹所属用户
chown USER_NAME FILE_NAME  
chown -R USER_NAME DIR_NAME  

### 查看显卡
lspci | grep VGA  

### 给服务器挂载坚果云
/etc/davfs2/davfs2.conf 最后一行加上ignore_dav_header 1  
/etc/fstab最后一行加上https://dav.jianguoyun.com/dav/ /home/lxh/jianguoyun davfs user, noauto, uid=lxh, file_mode=600, dir_mode=700 0 1  
mount /home/lxh/jianguoyun  

### 修改默认shell
chsh -s /bin/zsh  

### 修改文件所属者、所属组
chown NEW_OWNER FILENAME  
chgrp NEW_GROUP FILENAME  

### apt查看软件源中相关软件的版本
apt-cache show fzf  

### 查看文件夹中的文件数量
ls -l | wc -l

### 同时输出到屏幕和文件
echo "hello" | tee ut.txt

### 查看内核版本
uname -r

### 等待所有后台任务执行结束
```bash
for job in `jobs -p`
do
	wait $job
done
```
wait JOB_PID 等待后台任务执行结束

- - -

### ut

1. Any website you use these days will mostly be running on Linux.