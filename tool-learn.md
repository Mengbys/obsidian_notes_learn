[TOC]

# Usage of some tools

### multipass
```text
multipass find                             | 找可用镜像
multipass launch ubuntu                    | 普通创建虚拟机
multipass launch -n INSTANCE_NAME          | 指定名字创建
multipass launch -n NAME -c 2 -m 2G -d 20G | 指定cpu个数, 内存大小, 外存大小创建
multipass list                             | 列出可用虚拟机
multipass start/stop INSTANCE_NAME         | 启动/停止虚拟机
multipass info INSTANCE_NAME               | 查看虚拟机运行情况
multipass delete INSTANCE_NAME             | 删除虚拟
multipass purge                            | 释放被删除的虚拟机的空间
multipass shell INSTANCE_NAME              | 连接指定的虚拟机
multipass transfer <source> <destination>  | 虚拟机与主机之间传输文件\
                                           | 例子: multipass transfer amazing-rabbit:/home/ubuntu/test.txt D:\下载\test.txt
```
  
### fzf
```text
fzf     | 在当前目录下找文件  
fzfp    | 在当前目录下找文件，并显示预览  
CTRL+T  | 查找粘贴目录下的文件或目录到命令行  
CTRL+R  | 找历史命令  
ALT+C   | 在当前目录下找目录入  
**<TAB> | 命令行补全  
```
  
### fff
```text
fff  | 在当前目录打开文件管理器，q退出  
fffq | 在当前目录打开文件管理器，q退出并进入所选目录  
hjkl | 移动  
~    | 返回  
\-   | 来回切换目录  
.    | 查看隐藏文件  
x    | 查看文件或目录的属性  
t    | 到回收站  
f    | 新建文件  
n    | 新建目录  
r    | 重命名  
y    | 标记复制  
m    | 标记移动  
d    | 标记删除  
b    | 标记重命名  
p    | 对被标记的文件执行相关操作  
c    | 清除全部标记  
```
  
### pip 
```text
pip install PACKAGE_NAME                                           | 安装包
pip uninstall PACKAGE_NAME                                         | 卸载包
pip list                                                           | 查看已安装的包
pip show PACKAGE_NAME                                              | 查看包的详细信息(安装路径)
pip install PACKAGE_NAME -i https://mirrors.aliyun.com/pypi/simple | 使用阿里镜像源（临时）
```
  
### git
查看代理：  
```
git config --global --get http.proxy  
git config --global --get https.proxy  
```
关闭代理：  
```
git config --global --unset http.proxy  
git config --global --unset https.proxy  
```
提交修改到远程仓库:  
```
git clone https://.../xxx.git  
cd xxx  
做出修改...
git add.  
git commit -m "MESSAGE"  
git push origin main (git push <远程主机名> <本地分支名>:<远程分支名>)  
```
添加远程主机:  
```
git remote add origin https://.../xxx.git  
```
上传本地项目:  
```
git init  
git add --all  
git commit -m 'first commit'  
到github上创建仓库..
git remote add origin https://.../xxx.git  
git branch -M main  
git push -u origin main  
```
取消上一次commit：
```
git reset HEAD~1
```
创建新分支并切换到新分支：
```
git branch BRANCH_NAME
git checkout BRANCH_NAME

或者直接：
git checkout -b BRANCH_NAME
```
在远程创建新分支：
```
git checkout NEW_BRANCH
git push origin NEW_BRANCH # 会在远程仓库创建新分支
```
删除一个分支：
```
# 本地删除
git branch -d BRANCH_NAME
# 远端删除
git push origin --delete BRANCH_NAME
```
克隆仓库的某一个分支
```
git clone -b BRANH_NAME XXX.git
```
合并分支到主分支
```
git checkout MASTER_BRANCH_NAME
git merge BRANCH_NAME
```
  
### anaconda
安装anaconda:  
到官网下载.sh文件，然后运行，然后执行conda init  
卸载anaconda:  
删除anaconda3文件夹，并恢复.bashrc  
```text
conda create --name python39 python=3.9     | 创建环境
conda info -e                               | 列出所有环境
conda activate python39                     | 激活环境
conda deactivate                            | 退出环境
conda config --set auto_activate_base false | 不自动执行base环境
conda remove -n python39 --all              | 删除环境
```
  
### wget
获取单个文件
```
wget URL  
```
  
### curl
获取单个文件
```
curl -O URL 
```
  
### docker (NY!!!)
```text
docker search IMAGE_NAME                        | 查找镜像
docker pull IMAGE_NAME                          | 下载镜像
docker images                                   | 查看所有镜像  
docker ps -a                                    | 查看所有容器  
docker run -it --name CONTAINER_NAME IMAGE_NAME | 从镜像创建容器
dokcer start ubuntu1204                         | 启动容器
dokcer stop ubuntu1204                          | 关闭容器
docker attach ubuntu1204                        | 连接容器终端，退出终端后容器关闭  
docker exec -it ubuntu1204 /bin/bash            | 连接容器终端，退出终端后容器不关闭
docker rm CONTAINER_NAME                        | 删除容器
docker cp ./FILENAME CONTAINIER_NAME:/PATH      | 从本地传文件到容器
docker cp CONTAINIER_NAME:/PATH/FILENAME ./     | 从容器传文件到本地
```
  
### scp
下载和上传  
```text
scp luoxiaohong@49.123.124.215:/home/luoxiaohong/sql.l .  
scp ./text.txt luoxiaohong@49.123.124.215:/home/luoxiaohong/  
```

### rename
将所有的`.txt`文件改为`.md`文件：
```
rename 's/txt/md/' *.txt
```

### dpkg
```
dpkg -l              | 列出所有软件包
dpkg -l PACKAGE_NAME | 列出名字匹配的软件包
dpkg -L PACKAGE_NAME | 查看软件包安装位置
dpkg -r PACKAGE_NAME | 删除软件包（不包括配置文件）
dpkg -P PACKAGE_NAME | 删除软件包（包括配置文件）
```

### apt
列出所有安装了的软件包
```
apt list --installed 
```

### du
查看一级目录占用：
```
du -h --max-depth=1  
```
查看包括文件的目录占用：
```
du -ah --max-depth=1
```

## NEW ARRANGEMENT

### find —— 文件搜索

By default, find will search hidden files.

```shell
find ~ -name '*jpg'
find ~ -iname '*jpg'  # case-insensitive
find ~ -iname '*jpg' -type f  # only look for file. "f" normal file, "d" directory
find ~ -iname '*jpg' -o '*jpeg' -type f  # -o stand for "or"
find ~ -iname '*jpg' -type f -mtime -7  # "-" less than, "+" more than. "-mtime" modification time, "-atime" access time, "-ctime" change time
find /var/log -size +1G  # size more than 1G
find /data -owner bob  # specify owner
find ~ -empty  # search empty file and directory
find ~ -empty -ipath '*zsh*'  # use pattern in path (-path for case-sensitive)
find ~ -not -empty  # use -not to reverse
find ~ -exec file {} \;  # execute command with the result
find ~ -iname '*json' -exec vim {} +  # use vim to edit multi json files
vim $(find ~ -iname '*json')  # same behavior

find ~ -empty -delete # delete empty file and directory
find ~ -empth -exec rm -rf {} +  # ditto

... and more ...
```

### grep —— 文本搜索

By default, grep will search hidden files and binary files.

```shell
grep 'word' filename
grep -i 'word' filename  # case-insensitive
grep -r 'httpd' .  # search recursively
grep -c 'std::cout' main.cpp  # outpur the cunter number
grep -nr 'word' .  # print linenumber
grep -hr 'word' .  # suppress filename
grep -inr --include='*.cpp' 'std::cout' .  # only search in .cpp files
grep -F 'fn write(' test.rst  # search fixed string instead of regex
grep -w 'apple' filename  # search for whole word
grep -v '^root' /etc/passwd  # reverse
grep -B 3 "#define" a.cpp  # print 3 lines before
grep -A 3 "#endif" a.cpp  # print 3 lines after
grep -C 3 "foo();" a.cpp  # print 3 lines before and 3 lines after
grep -rl 'main' .  # only print filename
grep --color=always -inr --include='*.cpp' 'std::cout' .  # with color

grep -E # NY
```

### fd —— 文件搜索

fd uses smart case. The search is case-insensitive by default. It switches to case-sensitive if the pattern contains a uppercase character.

```shell
fd apple
fd '{regex}'
fd passwd /etc  # specify a directory
fd -e md  # specify file extension
fd -e rs mod
fd -g libc.so /usr  # search for a particular filename
fd --hidden pre-commit  # search hidden file, -H for short
fd --full-path '**/.git/config'  # match the full path, -p for short
fd -g 'test_*.py' -X vim  # find files and open with vim
fd -e cpp -e cxx -e h -e hpp -X rg 'std::cout'  # combine with rg
fd -E /mnt/external-drive  # exclude a specific directory
fd -E '*.bak'  # exclude specific files
fd -g {glob pattern}  # use glob pattern, --glob the same
fd --type d  # only search for directories
```

### ripgrep (rg) —— 文本搜素

By default, ripgrep will ignore binary files, hidden files and the `.gitignore`/`.ignore`/`.rgignore` files. Automatic filtering can be disable with `rg -uuu`.

```shell
# basic
rg fast README.md  # search in a single file
rg -i 'fast' README.md  # ignore case
rg 'fast\w*' README.md  # use regular expression
rg 'fn write\('  # recursively search in a current directory
rg -F 'fn write('  # search literal string instead of regular expression
rg 'fn write\(' ./codes  # specify a directory to search
# filter
rg --hidden  # search hidden files (-. for short)
rg 'clap' -g "*.toml"  # search files which filename match given glob pattern
rg -tc 'int main'  # search c files, including .c, .h
rg --type c  'int main'  # ditto
rg -Trust clap  # exclude .rust file
rg --type-not rust clap  # ditto
rg --type-list | rg '^make:'  # to see the globs make up a type
# replacement
rg fast README.md --replace FAST  # replace 'fast' with 'FAST', -r for short
rg fast README.md --only-matching --replace FAST  # replace match line with 'FAST', -or for short
rg '{regex}' README.md -r '{regex}'  # use regular expression
rg -B 3 "#define" a.cpp  # print 3 lines before
rg -A 3 "#endif" a.cpp  # print 3 lines after
rg -C 3 "foo();" a.cpp  # print 3 lines before and 3 lines after
rg -l 'TODO'  # only show filenames matching pattern
```

An example combine `fd` and `rg`: `fd '\.arxml' | rg 'position'`

### zip & unzip

#### zip

```shell
zip -r {filename.zip} {folder list}/{file list}
```

#### unzip

```shell
unzip -l XXX.zip  # 浏览zip文件中的内容
unzip -d DIR XXX.zip  # 将zip文件解压到指定目录
```


