# Windows Learn Notes

### 1. 查看某一个端口是否被占用

```
netstat -ano | findstr "端口号"
```

### 2. 根据进程号查看进程相关信息

```
tasklist | findstr "进程ID"
```

### 3. 杀死进程

```
taskkill /F /PID 进程ID
```

### 4. 打开文件或文件夹

```
ii ut.txt
ii .
```