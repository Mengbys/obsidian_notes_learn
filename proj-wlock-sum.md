# 项目：wlock技术总结

## 线程的使用 —— pthread

1. 新建线程  
```cpp

void *routine2(void *ptr) {...}
void *routine2(void *ptr) {...}

pthread_t thread1, thread2;
pthread_create(&thread1, NULL, routine1, NULL);
pthread_create(&thread2, NULL, routine2, NULL);
```
2. 启动线程  
```c
pthread_join(thread1, NULL);
pthread_join(thread2, NULL);
```
3. 终止线程  
```c
pthread_exit(0); // Put inside routine function.
```
4. 更多的资料  
[POSIX Thread Tutorial](https://www.cs.cmu.edu/afs/cs/academic/class/15492-f07/www/pthreads.html)  

## 终端输出的控制 —— \033

1. 终端清屏  
```c
printf("\033[H\033[J");
```
2. 移动光标位置  
```c
printf("\033[%d;%dH", y, x);
```
3. 清除光标位置到行末  
```c
printf("\033[K")
```
4. 更多的资料  
[简单易懂的教会你：echo输出带颜色的内容](https://blog.csdn.net/weixin_44297303/article/details/88206636)

## 设置终端属性

```c
#include <termios.h>

struct termios old_term;
struct termios new_term;

// setup terminal
tcgetattr(STDIN_FILENO, &old_term);
new_term = old_term;
new_term.c_lflag &= ~(ECHO | ISIG);
tcsetattr(STDIN_FILENO, TCSANOW, &new_term);

// restore terminal
tcsetattr(STDIN_FILENO, TCSANOW, &old_term);
```

## 屏蔽其他程序sent的信号

```c
#include <signal.h>

struct sigaction sa;

/* Ignore some signals. */
sigemptyset(&(sa.sa_mask));
sa.sa_flags = SA_RESTART;
sa.sa_handler = SIG_IGN;
sigaction(SIGINT, &sa, NULL);
sigaction(SIGQUIT, &sa, NULL);
sigaction(SIGTSTP, &sa, NULL);

```

## 获取终端窗口的长度和宽度

```c
#include <sys/ioctl.h>

struct winsize w;
ioctl(0, TIOCGWINSZ, &w);
int length = w.ws_row;
int width = w.ws_col;
```

## 显示unicode字符

```c
#include <stdio.h>
#include <wchar.h>
#include <locale.h>

int main() {
    setlocale(LC_CTYPE, "");
    wchar_t ang = L'';
    wprintf(L"%lc\n", ang);
}
```

## 结构体对象的初始化

```c
struct pam_conv pamc =
{
    .conv = conversation,
    .appdata_ptr = timeout,
};
```

## malloc and free

```c
char *str = malloc(100);
str[0] = 'h';
str[1] = 'e';
str[2] = 'l';
str[3] = 'l';
str[4] = 'o';
str[5] = '\0';
free(str);
```

## sizeof

```cpp
int sz;
struct apple *ptr = NULL;
ptr = malloc(sizeof *ptr);
sz = sizeof *ptr;
sz = sizeof(int);
free(ptr);
```

## 获取系统时间

```c
/* Get current time 1 */
time_t seconds;
seconds = time(NULL);
printf("Seconds since January 1, 1970: %ld\n", seconds);

/* Get current time 2 */
time_t rawtime;
struct tm* timeinfo = NULL;
time(&rawtime);
// rawtime = time(NULL);  // same
timeinfo = localtime(&rawtime);
printf("Current date and time: \n");
printf("%d-%02d-%02d %02d:%02d:%02d\n",
        timeinfo->tm_year + 1900,
        timeinfo->tm_mon + 1,
        timeinfo->tm_mday,
        timeinfo->tm_hour,
        timeinfo->tm_min,
        timeinfo->tm_sec);
```

---

## 项目难点

1. Linux PAM，全称是：Pluggable Authentication Modules for Linux，关键API：`pam_start()` `pam_authenticate()` `pam_end()`
2. 屏蔽`Ctrl-C`发送的信号和其他程序发送的kill信号
3. 控制程序在较低的CPU利用率
4. 居中显示字符串