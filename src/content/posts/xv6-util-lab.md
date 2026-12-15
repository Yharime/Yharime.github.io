---
title: xv6-util-lab
description: xv6
date: 2026-12-15T21:05:00+08:00
tags: ['xv6','lab']
---
# 前言
本篇是用来记录本人在 xv6 操作系统实验的总结报告，可能有纰漏，欢迎联系我指出，在做该实验前也可以去阅读 CSAPP 第 10 章，也有相关知识，应该会有所帮助

# 检验方法
这里以 `sleep` 作为示例  

在 Makefile 文件中的 `UPROGS` 的里面加一行 `$U/_sleep\` 保证   `sleep.c` 会被编译，`sleep.c` 需要自己在 `users` 文件夹中创建。  
`make qemu` 后输入 `sleep 10` 即可   

也可以运行该指令 `./grade-lab-util sleep`
# sleep
### 要求： 让当前进程停止 n 个 tick ，一个 tick 大概十分之一秒
在进行代码书写前最好**知道命令行参数解析后的字符数组是什么情况**，方便你理解代码中的部分书写

从命令参数得到相关信息，注意处理错误信息，往 stderr 里打印错误信息  

这里注意**命令参数里的数字是字符**，所以要用 `atoi()` 将其转换为 `int` 类型 
### 代码如下：
```
#include "kernel/types.h"
#include "kernel/stat.h"
#include "kernel/fcntl.h"
#include "user/user.h"     
int main(int argc,char *argv[]){
    /* 处理错误信息 */
    if (argc != 2)
    {
        fprintf(2,"usage:sleep time\n");
        exit(1);
    }
    else 
    {   
        /* 睡眠对应时间 */
        sleep(atoi(argv[1]));
    }
    exit(0);
}
```

# pingpong
### 要求：用两个管道在两个进程间来回传送一个字节
期望输出：
```
4: received ping
3: received pong
```
这关的关键就是用管道将父进程与子进程相互连接，**注意这里要求让父进程后输出**，所以为保证顺序正确我们会用到 `wait(0)` 来**保证父进程在子进程结束后才运行**  

**在写完后注意关闭写端，否则对应管道的读端会一直阻塞**  

这里要获取进程的 `pid` 与 shell-lab 中相同，用 `getpid` 直接获取即可  

**注意不要误关了需要的标准输入和标准输出**

### 代码如下：
```
#include "kernel/types.h"
#include "kernel/stat.h"
#include "kernel/fcntl.h"
#include "user/user.h"

int p1[2], p2[2];
int main(int argc,char *argv[]){
    /* 创建两个管道用于双向传递信息 */
    pipe(p1);
    pipe(p2);
    /* 创建子进程 */
    if (fork() == 0)
    {   
        char t;
        /* 处理读写端的情况 */
        close(0);
        close(p1[1]);
        close(p2[0]);
        dup(p1[0]);
        /* 从父进程读，并输出相关内容 */
        if (read(0,&t,1))
        {
            int pid;
            pid = getpid();
            printf("%d: received ping\n",pid);
        }
        else
        /* 报错信息 */
        {
            fprintf(2,"pingpong wrong\n");
            exit(1);
        }
        /* 向父进程中回写 */
        t = '0';
        write(p2[1],&t,1);
        /* 关闭管道 */
        close(p2[1]);
        close(p1[0]);
        exit(0);
    }
    else{
        char t;
        t = '1';
        /* 处理管道读写 */
        close(0);
        close(p2[1]);
        close(p1[0]);
        dup(p2[0]);
        write(p1[1],&t,1);
        /* 等待子进程结束，保证输出的顺序正确 */
        wait(0);
        if (read(0,&t,1))
        {
            int pid;
            pid = getpid();
            printf("%d: received pong\n",pid);
        }
        /* 报错信息 */
        else{
            fprintf(2,"pingpong wrong\n");
            exit(1);
        }
        /* 关闭剩余的管道的读写端 */
        close(p1[1]);
        close(p2[0]);
    }
    exit(0);
}
```

# primes
### 要求： 用管道实现并发的素数筛,输出 0 到 269 的全部素数   

就是新建子进程，剩余的第一个数会是素数，然后将后面会被该数整除的数全部去掉，再新开一个进程，直到最后一个进程一个数也没有   

这里我采取的是**递归**书写

每个递归函数中得到的是**上一个函数创建的管道的读端，连接两个进程**，然后就是**注意管道要关干净，不要有残余的管道没关**否则read将会阻塞     

这里 `printf` 输出时要加 '\n' ，如果题目没要求要加 `fflush()` 刷新缓冲区

### 代码如下：
```
#include "kernel/types.h"
#include "kernel/stat.h"
#include "kernel/fcntl.h"
#include "user/user.h"

int p[2];
/* 传输的是一个读端，用来读取上一进程新传入的数 */
void stream(int pi);

int main(int argc,char *argv[]){
    pipe(p);
    /* 创建子进程 */
    if (fork() == 0)
    {   
        close(p[1]);
        stream(p[0]);
        exit(0);
    }
    /* 父进程进行传数 */
    else
    {   
        close(p[0]);
        for (int i=2;i<=269;i++)
        {   
            write(p[1],&i,sizeof(i));
        }
        close(p[1]);
    }
    /* 等待素数筛结束 */
    wait(0);
    exit(0);
}

void stream(int pi){
    int num;
    /* 检查是否还有数 */
    if (read(pi,&num,sizeof(num)) != sizeof(num))
    {   
        close(pi);
        exit(0);
    }
    /* 输出传进的第一个数（一定为素数） */
    printf("prime %d\n",num);
    int num1;
    int p[2];
    /* 新建一个管道连接该进程和下一个进程 */
    pipe(p);
    if (fork() == 0)
    {   
        close(p[1]);
        close(pi);
        stream(p[0]);
        exit(0);
    }
    close(p[0]);
    /* 将不会被本次进程得到的素数筛掉的数传入下一进程 */
    while (read(pi,&num1,sizeof(num1)) == sizeof(num1))
    {
        if (num1%num != 0)
        {
            write(p[1],&num1,sizeof(num1));
        }
    }
    /* 注意关闭管道 */
    close(p[1]);
    close(pi);
    /* 等待后续进程输出完毕 */
    wait(0);
    exit(0);
}
```

# find
### 要求： 递归遍历目录数，得到所有文件名为 name 的文件   

注意了解文件描述符的作用  

这里的**文件名末尾是没有 '\0' 的，需要我们手动加上，否则在使用 `printf` 时会输出乱码**

递归的逻辑是先顺着路径进入对应的文件后得到相关的信息，然后用 `strcmp` 来比较，如果符合条件就输出。如果是文件夹就继续递归，用 `memmove` 将该文件名字拼接到原先的路径上

这里我们得**采用中间的局部变量 `buf` 来周转，避免修改我们上一次调用的路径字符串**，我们用 `strcpy` 来进行副本的拷贝

注意文件夹过长的问题，注意进行报错警告   

**文件描述符注意及时关闭**，xv6 中一个进程的文件描述符的上限是 16   

这里没有末尾 '\0' 的保证，所以文件名的长度都是默认的 `DIRSIZ`  

### 代码如下：
```
#include "kernel/types.h"
#include "kernel/stat.h"
#include "kernel/fcntl.h"
#include "user/user.h"    
#include "kernel/fs.h"

void seek(const char *path, const char *target);

int main(int argc, char *argv[]){
    if (argc != 3) 
    {
        fprintf(2,"find path name\n");
        exit(1);
    }
    seek(argv[1],argv[2]);
    exit(0);
}
/*find函数*/
void seek (const char *path, const char *target)
{   
    char buf[512], *p;
    struct dirent de;
    struct stat st;
    int fd;
    /*处理报错信息*/
    if ((fd = open(path, O_RDONLY)) < 0)
    {   
        fprintf(2, "find wrong\n");
        exit(1);
    }
    /*获取文件夹状态*/
    if (fstat(fd,&st) < 0)
    {
        fprintf(2, "find wrong\n");
        exit(1);
    }
    /*判断路径是否过深*/
    if (strlen(path) + DIRSIZ + 1 + 1 > sizeof(buf))
    {
        fprintf(2, "too deep\n");
        exit(1);
    }
    /*初始化文件路径*/
    strcpy(buf,path);
    p = buf + strlen(buf);
    *p = '/';
    /*读取当前文件夹的文件*/
    while (read(fd,&de,sizeof(de)) == sizeof(de))
    {   
        /*处理字符串末尾无 0 的问题*/
        char name[DIRSIZ+1];
        memmove(name,de.name,DIRSIZ);
        name[DIRSIZ] = '\0';
        /*去除文件无效的情况*/
        if (strcmp(name,".") == 0||strcmp(name,"..") == 0)    continue;
        if (de.inum == 0)   continue;
        /*拼接新的路径*/
        memmove(p+1,name,DIRSIZ);
        *(p + DIRSIZ + 1) = '\0';
        if (stat(buf,&st) < 0)   continue;
        /*处理不同的文件类型*/
        if (st.type == T_FILE)
        {   
            if (strcmp(name,target) == 0)
            {
                printf("%s\n",buf);
            }
        }
        else if (st.type == T_DIR)
        {
            seek(buf,target);
        }
    }
    /*关闭文件描述符*/
    close(fd);
    return;
}
```

# xargs
### 要求：实现简化的 `xargs` ，从标准输入逐行读，将每行读到的参数追加给后面的指令

首先处理命令参数，**将开头的 'xargs' 跳过，处理成普通的指令**，方便用 `exec` 来调用

**这里采取 1 字节 1 字节地读，读到了换行就进行一次处理**，，接下来**的处理和命令行解析类似，将得到的数据转换为与命令行参数相同的形式**

创建一个子进程来执行指令，**父进程要等待每行的命令结束了才继续解析**，这里因为**命令的前面部分是相同的**，所以在还原时直接将指针调回公共部分的末尾

### 代码如下：
```
#include "kernel/types.h"
#include "user/user.h"
#include<stddef.h>

int main(int argc,char *argv[])
{   
    char *v[256];
    int ac;
    if (argc < 2)
    {
        fprintf(2, "usage: xargs command [args...]\n");
        exit(1);
    }
    /*预处理参数信息*/
    ac = argc - 1;
    for (int i=0; i<argc-1; i++)
    {
        v[i] = argv[i+1];
    }

    char buf[512], *p, t;
    
    p = buf;
    /* 读取上一命令传入的输入 */
    while (read(0,&t,1) == 1)
    {
        if (t == '\n')
        {   
            *p = '\0';
            v[ac] = NULL;
            if (fork() == 0)
            {
                exec(v[0],v);
                exit(0);
            }
            wait(0);
            ac = argc - 1;
            p = buf;
        }
        else if (t == ' '||t == '\t')
        {   
            if (*(p-1) == '\0' || p == buf) continue;
            *p = '\0';
            p++;
            v[ac] = p;
            ac++;
        }
        else if(p == buf){
            v[ac] = p;
            *p = t;
            p++;
            ac++;
        }
        else{
            *p = t;
            p++;
        }
    }
    exit(0);
}
```

# 总结：  
大致了解的管道的用法，文件的读取，以及数据传输，但仍停留在用户层面，后续实验会扩展到内核层面

