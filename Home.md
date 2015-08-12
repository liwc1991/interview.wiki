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

##STL中vector的实现原理 

      vector的数据安排以及操作方式，与array非常相似。两者的唯一区别在于空间的运用的灵活性。array是静态空间，一旦配置了就不能改变；要换个大（或小）一点的房子，可以，一切琐细都得由客户端自己来：首先配置一块新空间，然后将元素从旧址一一搬往新址，再把原来的空间释还给系统。vector是动态空间，随着元素的加入，它的内部机制会自行扩充空间以容纳新元素。因此，vector的运用对于内存的合理利用与运用的灵活性有很大的帮助，我们再也不必因为害怕空间不足而一开始要求一个大块头的array了，我们可以安心使用array，吃多少用多少。 
      vector的实现技术，关键在于其对大小的控制以及重新配置时的数据移动效率。一旦vector的旧有空间满载，如果客户端每新增一个元素，vector的内部只是扩充一个元素的空间，实为不智。因为所谓扩充空间（不论多大），一如稍早所说，是”  配置新空间/数据移动/释还旧空间  “的大工程，时间成本很高，应该加入某种未雨绸缪的考虑。稍后我们便可看到SGI vector的空间配置策略了。 
      另外，由于vector维护的是一个连续线性空间，所以vector支持随机存取  。 
      注意：vector动态增加大小时，并不是在原空间之后持续新空间（因为无法保证原空间之后尚有可供配置的空间），而是以原大小的两倍另外配置一块较大的空间，然后将原内容拷贝过来，然后才开始在原内容之后构造新元素，并释放原空间。因此，  对vector的任何操作，一旦引起空间重新配置，指向原vector的所有迭代器就都失效了  。这是程序员易犯的一个错误，务需小心。 

##STL中map的实现原理 

1、STL的map底层是用红黑树实现的，查找时间复杂度是log(n)；

2、STL的hash_map底层是用hash表存储的，查询时间复杂度是O(1)；

##linux下 ps aux 对系统进程进行监测

USER       PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND

root         1  0.0  0.0  10368   676 ?        Ss   Nov02   0:00 init [3]                  

root         2  0.0  0.0      0     0 ?        S<   Nov02   0:01 [migration/0]

root         3  0.0  0.0      0     0 ?        SN   Nov02   0:00 [ksoftirqd/0]

ps工具标识进程的5种状态码: 

D 不可中断 uninterruptible sleep (usually IO) 

R 运行 runnable (on run queue) 

S 中断 sleeping 

T 停止 traced or stopped 

Z 僵死 a defunct (”zombie”) process 




