##最小堆插入与删除

插入

```
int* insert(int a[],int length,int num)
{
int b=new int[length+1];
//赋值a的数组到b
b[length]=num;
int parent=0;
for(int i=length;i>=0;i=parent)
{
parent=(length-1)/2;
if(parent>=0&&b[parent]>b[i])
   swap(b[parent],b[i]);
else
   break;
}
}

int* deletenode(int a[],int length,int num)
{
a[0]=a[length-1];
int child;
for(int i=0;i<length-1;i=child)
{
child=2*i+1;
if((child+1)<=(length-2)&&b[child+1]<b[child]);
   child=child+1;
if(child<=length-2&&b[child]<b[i])
   swap(b[child],b[i]);
else
   break;
}

}

```


##进程与线程的联系与区别

进程，是并发执行的程序在执行过程中分配和管理资源的基本单位。每一个进程都有一个自己的地址空间，即进程空间。

线程，是进程的一部分，一个没有线程的进程可以被看作是单线程的。线程有时又被称为轻量级进程，也是 CPU 调度的一个基本单位。

进程拥有一个完整的虚拟地址空间，不依赖于线程而独立存在；反之，线程是进程的一部分，没有自己的地址空间，与进程内的其他线程一起共享分配给该进程的所有资源。

##进程栈和线程栈的区别

1. 调度

由于线程共享同一个进程地址空间，因此在进程的线程之间做进程切换，并不会引起进程地址空间的切换，从而避免了昂贵的进程切换。

2. 拥有资源

进程是操作系统中拥有资源的独立单位，在创建和撤销进程时，操作系统都会为进程分配和回收资源，资源包括地址空间，文件，IO，页表等。但是由于线程是依附与创建进程的，线程的代码段，数据段，打开文件，IO资源，地址空间，页表等都是共享的。单线程只有一个栈，多线程则为每个线程都分配一个栈，并且这些栈的地址不同。



##进程间如何通信

进程间通信（IPC）

Linux中的进程间通信（IPC，InterProcess Communication）方法有管道、系统IPC（消息队列、信号、共享内存）、套接口等。

共享内存：通常由一个进程创建，其余进程对这块内存区进行读写。得到共享内存有两种方式：映射/dev/mem设备和内存映像文件。前一种方式不给系统带来额外的开销，但在现实中并不常用，因为它控制存取的是实际的物理内存；常用的方式是通过shmXXX函数族来实现共享内存：
int shmget(key_t key, int size, int flag);　/* 获得一个共享存储标识符*/


线程间的通信机制实现起来则相对简单，主要包括互斥锁、条件变量、读写锁和线程信号等。



FAQ5: 进程间通信与线程间通信之间的关系?
答: 因为WINDOWS运行的实体是线程, 狭义上的进程间通信其实是指分属于不同进程的线程之间的通讯.而单个进程之间的线程同步问题可归并为一种特殊的进程通信.它要用到内核支持的系统调用来保持线程之间同步. 通常用到的一些线程同步方法包括:Event, Mutex,信号量Semaphore,临界区资源等.


##strcpy和strncpy用法和区别 

1. strcpy函数：顾名思义字符串复制函数：原型：extern char *strcpy(char *dest,char *src); 功能：把从src地址开始且含有NULL结束符的字符串赋值到以dest开始的地址空间，返回dest（地址中存储的为复制后的新值）。

2. strncpy函数：多个n代表可以指定字符个数进行赋值。原型：char * strncpy(char *dest, char *src, size_tn);  功能：将字符串src中最多n个字符复制到字符数组dest中(它并不像strcpy一样遇到NULL才停止复制，而是等凑够n个字符才开始复制），返回指向dest的指针。要求：如果n > dest串长度，dest栈空间溢出产生崩溃异常。
