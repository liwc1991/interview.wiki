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

ftruncate函数把文件的大小改为你希望的共享内存大小。

mmap将一个文件或者其它对象映射进内存。


线程间的通信机制实现起来则相对简单，主要包括互斥锁、条件变量、读写锁和线程信号等。



FAQ5: 进程间通信与线程间通信之间的关系?
答: 因为WINDOWS运行的实体是线程, 狭义上的进程间通信其实是指分属于不同进程的线程之间的通讯.而单个进程之间的线程同步问题可归并为一种特殊的进程通信.它要用到内核支持的系统调用来保持线程之间同步. 通常用到的一些线程同步方法包括:Event, Mutex,信号量Semaphore,临界区资源等.


 

##GDB多线程调试

info threads 显示当前可调试的所有线程，每个线程会有一个GDB为其分配的ID，后面操作线程的时候会用到这个ID。 前面有*的是当前调试的线程。

thread ID 切换当前调试的线程为指定ID的线程。

break thread_test.c:123 thread all 在所有线程中相应的行上设置断点

thread apply ID1 ID2 command 让一个或者多个线程执行GDB命令command。 

thread apply all command 让所有被调试线程执行GDB命令command。

set scheduler-locking off|on|step。在使用step或者continue命令调试当前被调试线程的时候，其他线程也是同时执行的，怎么只让被调试程序执行呢？通过这个命令就可以实现这个需求。 off 不锁定任何线程，也就是所有线程都执行，这是默认值。 on 只有当前被调试程序会执行。 step 在单步的时候，除了next过一个函数的情况(熟悉情况的人可能知道，这其实是一个设置断点然后continue的行为)以外，只有当前线程会执行。

##strcpy和strncpy用法和区别 

1. strcpy函数：顾名思义字符串复制函数：原型：extern char *strcpy(char *dest,char *src); 功能：把从src地址开始且含有NULL结束符的字符串赋值到以dest开始的地址空间，返回dest（地址中存储的为复制后的新值）。

2. strncpy函数：多个n代表可以指定字符个数进行赋值。原型：char * strncpy(char *dest, char *src, size_tn);  功能：将字符串src中最多n个字符复制到字符数组dest中(它并不像strcpy一样遇到NULL才停止复制，而是等凑够n个字符才开始复制），返回指向dest的指针。要求：如果n > dest串长度，dest栈空间溢出产生崩溃异常。

##STL中vector的实现原理 

vector维护的是一个连续线性空间，所以vector支持随机存取。 

vector的数据安排以及操作方式，与array非常相似。两者的唯一区别在于空间的运用的灵活性。array是静态空间，一旦配置了就不能改变；要换个大（或小）一点的房子，可以，一切琐细都得由客户端自己来：首先配置一块新空间，然后将元素从旧址一一搬往新址，再把原来的空间释还给系统。vector是动态空间，随着元素的加入，它的内部机制会自行扩充空间以容纳新元素。因此，vector的运用对于内存的合理利用与运用的灵活性有很大的帮助，我们再也不必因为害怕空间不足而一开始要求一个大块头的array了，我们可以安心使用array，吃多少用多少。  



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


##python多线程中要响应Ctrl+C的信号以杀死整个进程，需要：

1.把所有子线程设为Daemon；
2.使用isAlive()函数判断所有子线程是否完成，而不是在主线程中用join()函数等待完成；
3.写一个响应Ctrl+C信号的函数，修改全局变量，使得各子线程能够检测到，并正常退出。

#进程调度

进程调度有以下两种基本方式：

非剥夺方式

     分派程序一旦把处理机分配给某进程后便让它一直运行下去，直到进程完成或发生某事件而阻塞时，才把处理机分配给另一个进程。 
剥夺方式

     当一个进程正在运行时，系统可以基于某种原则，剥夺已分配给它的处理机，将之分配给其它进程。剥夺原则有：优先权原则、短进程、优先原则、时间片原则。 

#JAVA多线程实现

JAVA多线程实现方式主要有三种：继承Thread类、实现Runnable接口、使用ExecutorService、Callable、Future实现有返回结果的多线程。其中前两种方式线程执行完后都没有返回值，只有最后一种是带返回值的。
```
public class MyThread extends Thread {
　　public void run() {
　　 System.out.println("MyThread.run()");
　　}
}
在合适的地方启动线程如下：
MyThread myThread1 = new MyThread();
myThread1.start();
```
```
public class MyThread extends OtherClass implements Runnable {  
　　public void run() {  
　　 System.out.println("MyThread.run()");  
　　}  
}  
public class MyThread extends OtherClass implements Runnable {
　　public void run() {
　　 System.out.println("MyThread.run()");
　　}
}

为了启动MyThread，需要首先实例化一个Thread，并传入自己的MyThread实例：

MyThread myThread = new MyThread();  
Thread thread = new Thread(myThread);  
thread.start();  
```

##Java socket通信

（1） 创建Socket；

（2） 打开连接到Socket的输入/出流；

（3） 按照一定的协议对Socket进行读/写操作；

（4） 关闭Socket.

客户端
```
Socket client=new Socket("127.0.0.1",4700);
//建立连接后就可以往服务端写数据了   
Writer writer = new OutputStreamWriter(client.getOutputStream());   
writer.write("Hello Server.");   
writer.flush();//写完后要记得flush
```
服务器端
```
ServerSocket server = new ServerSocket(port);   
//server尝试接收其他Socket的连接请求，server的accept方法是阻塞式的   
Socket socket = server.accept();   
//跟客户端建立好连接之后，我们就可以获取socket的InputStream，并从中读取客户端发过来的信息了。   
Reader reader = new InputStreamReader(socket.getInputStream());   
len=reader.read(chars);
reader.close();   
socket.close();   
server.close(); 
```

##linux c socket通信

分TCP/UDP协议。

TCP协议
```
//客户端
/*创建客户端套接字--IPv4协议，面向连接通信，TCP协议*/  
client_sockfd=socket(PF_INET,SOCK_STREAM,0)；
/*将套接字绑定到服务器的网络地址上*/  
connect(client_sockfd,(struct sockaddr *)&remote_addr,sizeof(struct sockaddr))；
send(client_sockfd,buf,strlen(buf),0);  
close(client_sockfd);//关闭套接字  
``` 

```
//服务器端
server_sockfd=socket(PF_INET,SOCK_DGRAM,0));
bind(server_sockfd,(struct sockaddr *)&my_addr,sizeof(struct sockaddr));
len=recvfrom(server_sockfd,buf,BUFSIZ,0,(struct sockaddr *)&remote_addr,&sin_size);
close(server_sockfd);    
``` 

UDP协议
```
//客户端
/*创建客户端套接字--IPv4协议，面向连接通信，TCP协议*/  
client_sockfd=socket(PF_INET,SOCK_STREAM,0)；
len=sendto(client_sockfd,buf,strlen(buf),0,(struct sockaddr *)&remote_addr,sizeof(struct sockaddr)); 
close(client_sockfd);//关闭套接字  
``` 

```
//服务器端
server_sockfd=socket(PF_INET,SOCK_DGRAM,0));
bind(server_sockfd,(struct sockaddr *)&my_addr,sizeof(struct sockaddr));
len=recvfrom(server_sockfd,buf,BUFSIZ,0,(struct sockaddr *)&remote_addr,&sin_size);
close(server_sockfd);    
``` 




##JAVA多线程同步
1.同步方法 
   即有synchronized关键字修饰的方法。 
   由于java的每个对象都有一个内置锁，当用此关键字修饰方法时， 内置锁会保护整个方法。在调用该方法前，需要获得内置锁，否则就处于阻塞状态。
 
 
   代码如： 
   public synchronized void save(){}

2.使用特殊域变量(volatile)实现线程同步
 
    a.volatile关键字为域变量的访问提供了一种免锁机制， 

    b.使用volatile修饰域相当于告诉虚拟机该域可能会被其他线程更新，
 
    c.因此每次使用该域就要重新计算，而不是使用寄存器中的值 

    d.volatile不会提供任何原子操作，它也不能用来修饰final类型的变量

3.使用重入锁实现线程同步
 
    在JavaSE5.0中新增了一个java.util.concurrent包来支持同步。 
    ReentrantLock类是可重入、互斥、实现了Lock接口的锁， 
    它与使用synchronized方法和快具有相同的基本行为和语义，并且扩展了其能力
 
 
    ReenreantLock类的常用方法有：
 
        ReentrantLock() : 创建一个ReentrantLock实例 

        lock() : 获得锁 

        unlock() : 释放锁 

    注：ReentrantLock()还有一个可以创建公平锁的构造方法，但由于能大幅度降低程序运行效率，

4.使用局部变量实现线程同步 

    如果使用ThreadLocal管理变量，则每一个使用该变量的线程都获得该变量的副本， 
    副本之间相互独立，这样每一个线程都可以随意修改自己的变量副本，而不会对其他线程产生影响。

#c++多线程同步

1. 互斥锁 

int pthread_mutex_lock(pthread_mutex_t *mutex) 

int pthread_mutex_unlock(pthread_mutex_t *mutex) 

2. 条件变量

3. 信号量

int sem_post(sem_t * sem) 

int sem_wait(sem_t * sem) 


#TCP和UDP的区别

1、TCP面向连接UDP是无连接的，即发送数据之前不需要建立连接

2、TCP提供可靠的服务。也就是说，通过TCP连接传送的数据，无差错，不丢失，不重复，且按序到达;UDP尽最大努力交付，即不保证可靠交付

3、TCP面向字节流，实际上是TCP把数据看成一连串无结构的字节流，TCP有一个缓冲，当应用程序传送的数据块太长，TCP就可以把它划分短一些再传送。如果应用程序一次只发送一个字节，TCP也可以等待积累有足够多的字节后再构成报文段发送出去。

UDP是面向报文的，发送方的UDP对应用程序交下来的报文，在添加首部后就向下交付给IP层。既不拆分，也不合并，而是保留这些报文的边界，因此，应用程序需要选择合适的报文大小。


4、UDP没有拥塞控制，因此网络出现拥塞不会使源主机的发送速率降低（对实时应用很有用，如IP电话，实时视频会议等）
对系统资源的要求（TCP较多，UDP少）；


5、每一条TCP连接只能是点到点的;UDP支持一对一，一对多，多对一和多对多的交互通信

6、TCP首部开销20字节;UDP的首部开销小，只有8个字节

7、TCP的逻辑通信信道是全双工的可靠信道，UDP则是不可靠信道



#TCP协议如何来保证传输的可靠性

TCP提供一种面向连接的、可靠的字节流服务。 

面向连接：意味着两个使用TCP的应用（通常是一个客户和一个服务器）在彼此交换数据之前必须先建立一个TCP连接。
在一个TCP连接中，仅有两方进行彼此通信。广播和多播不能用于TCP。 

TCP通过下列方式来提供可靠性：

1、应用数据被分割成TCP认为最适合发送的数据块。这和UDP完全不同，应用程序产生的数据报长度将保持不变。                        (将数据截断为合理的长度)

2、当TCP发出一个段后，它启动一个定时器，等待目的端确认收到这个报文段。如果不能及时收到一个确认，将重发这个报文段。
(超时重发)

3、当TCP收到发自TCP连接另一端的数据，它将发送一个确认。这个确认不是立即发送，通常将推迟几分之一秒 。                                                              
(对于收到的请求，给出确认响应)
(之所以推迟，可能是要对包做完整校验)

4、 TCP将保持它首部和数据的检验和。这是一个端到端的检验和，目的是检测数据在传输过程中的任何变化。
如果收到段的检验和有差错，TCP将丢弃这个报文段和不确认收到此报文段（希望发端超时并重发）。     
(校验出包有错，丢弃报文段，不给出响应，TCP发送数据端，超时时会重发数据)

5、既然TCP报文段作为IP数据报来传输，而IP数据报的到达可能会失序，因此TCP报文段的到达也可能会失序。
如果必要，TCP将对收到的数据进行重新排序，将收到的数据以正确的顺序交给应用层。 
(对失序数据进行重新排序，然后才交给应用层)

6、既然IP数据报会发生重复，TCP的接收端必须丢弃重复的数据。
(对于重复数据，能够丢弃重复数据)

7、TCP还能提供流量控制。 
 
##TCP怎么保证报文按序到达

TCP连接是可靠的，而且保证了传送数据包的顺序，保证顺序是用一个序号来保证的。序列号32bit。


#各个报文封装

1、MAC
```
typedef struct _MAC_FRAME_HEADER
{
 char m_cDstMacAddress[6];    //目的mac地址
 char m_cSrcMacAddress[6];    //源mac地址
 short m_cType;       　　　　　//上一层协议类型，如0x0800代表上一层是IP协议，0x0806为arp
}
```
2.IP
```
typedef struct _IP_HEADER 
{
 char m_cVersionAndHeaderLen;     　　//版本信息(前4位)，头长度(后4位)
 char m_cTypeOfService;      　　　　　 // 服务类型8位
 short m_sTotalLenOfPacket;    　　　　//数据包长度
 short m_sPacketID;      　　　　　　　 //数据包标识
 short m_sSliceinfo;      　　　　　　　  //分片使用
 char m_cTTL;        　　　　　　　　　　//存活时间
 char m_cTypeOfProtocol;    　　　　　 //协议类型
 short m_sCheckSum;      　　　　　　 //校验和
 unsigned int m_uiSourIp;     　　　　　//源ip
 unsigned int m_uiDestIp;     　　　　　//目的ip
} 
```

3.TCP
```
typedef struct _TCP_HEADER 
{
 short m_sSourPort;        　　　　　　// 源端口号16bit
 short m_sDestPort;       　　　　　　 // 目的端口号16bit
 unsigned int m_uiSequNum;       　　// 序列号32bit
 unsigned int m_uiAcknowledgeNum;  // 确认号32bit
 short m_sHeaderLenAndFlag;      　　// 前4位：TCP头长度；中6位：保留；后6位：标志位
 short m_sWindowSize;       　　　　　// 窗口大小16bit
 short m_sCheckSum;        　　　　　 // 检验和16bit
 short m_surgentPointer;      　　　　 // 紧急数据偏移量16bit
}
```

4.UDP
```
typedef struct _UDP_HEADER 
{
 unsigned short m_usSourPort;    　　　// 源端口号16bit
 unsigned short m_usDestPort;    　　　// 目的端口号16bit
 unsigned short m_usLength;    　　　　// 数据包长度16bit
 unsigned short m_usCheckSum;    　　// 校验和16bit
}
```

5.HTTP

HTTP请求报文由请求行（request line）、请求头部（header）、空行和请求数据4个部分组成，下图给出了请求报文的一般格式。

＜request-line＞

＜headers＞

＜blank line＞

[＜request-body＞


请求行由请求方法字段、URL字段和HTTP协议版本字段3个字段组成，它们用空格分隔。例如，GET /index.html HTTP/1.1。

Cookie头由客户端发送，包含在HTTP请求的头部中。



HTTP响应报文也由三个部分组成，分别是：状态行、消息报头、响应正文。

如下所示，HTTP响应的格式与请求的格式十分类似：

＜status-line＞

＜headers＞

＜blank line＞

[＜response-body＞]

 正如你所见，在响应中唯一真正的区别在于第一行中用状态信息代替了请求信息。状态行（status line）通过提供一个状态码来说明所请求的资源情况。

状态代码由三位数字组成，第一个数字定义了响应的类别，且有五种可能取值。

•1xx：指示信息--表示请求已接收，继续处理。

•2xx：成功--表示请求已被成功接收、理解、接受。

•3xx：重定向--要完成请求必须进行更进一步的操作。

•4xx：客户端错误--请求有语法错误或请求无法实现。

•5xx：服务器端错误--服务器未能实现合法的请求。

常见状态代码、状态描述的说明如下。

•200 OK：客户端请求成功。

•400 Bad Request：客户端请求有语法错误，不能被服务器所理解。

•401 Unauthorized：请求未经授权，这个状态代码必须和WWW-Authenticate报头域一起使用。

•403 Forbidden：服务器收到请求，但是拒绝提供服务。

•404 Not Found：请求资源不存在，举个例子：输入了错误的URL。

•500 Internal Server Error：服务器发生不可预期的错误。

•503 Server Unavailable：服务器当前不能处理客户端的请求，一段时间后可能恢复正常，举个例子：HTTP/1.1 200 OK（CRLF）。


##内存碎片
内存分配有静态分配和动态分配两种。

静态分配在程序编译链接时分配的大小和使用寿命就已经确定，而应用上要求操作系统可以提供给进程运行时申请和释放任意大小内存的功能，这就是内存的动态分配。

实际上这些空闲内存碎片存在的方式有两种：a.内部碎片 b.外部碎片 。

内部碎片的产生：因为所有的内存分配必须起始于可被 4、8 或 16 整除（视处理器体系结构而定）的地址或者因为MMU的分页机制的限制，决定内存分配算法仅能把预定大小的内存块分配给客户。假设当某个客户请求一个 43 字节的内存块时，因为没有适合大小的内存，所以它可能会获得 44字节、48字节等稍大一点的字节，因此由所需大小四舍五入而产生的多余空间就叫内部碎片。

外部碎片的产生： 频繁的分配与回收物理页面会导致大量的、连续且小的页面块夹杂在已分配的页面中间，就会产生外部碎片。假设有一块一共有100个单位的连续空闲内存空间，范围是0~99。如果你从中申请一块内存，如10个单位，那么申请出来的内存块就为0~9区间。这时候你继续申请一块内存，比如说5个单位大，第二块得到的内存块就应该为10~14区间。如果你把第一块内存块释放，然后再申请一块大于10个单位的内存块，比如说20个单位。因为刚被释放的内存块不能满足新的请求，所以只能从15开始分配出20个单位的内存块。现在整个内存空间的状态是0~9空闲，10~14被占用，15~24被占用，25~99空闲。其中0~9就是一个内存碎片了。如果10~14一直被占用，而以后申请的空间都大于10个单位，那么0~9就永远用不上了，变成外部碎片。


如何解决内存碎片：
采用Slab Allocation机制：整理内存以便重复使用

最近的memcached默认情况下采用了名为Slab Allocator的机制分配、管理内存。在该机制出现以前，内存的分配是通过对所有记录简单地进行malloc和free来进行的。但是，这种方式会导致内存碎片，加重操作系统内存管理器的负担，最坏的情况下，会导致操作系统比memcached进程本身还慢。Slab Allocator就是为解决该问题而诞生的。

Slab Allocator的基本原理是按照预先规定的大小，将分配的内存分割成特定长度的块，以完全解决内存碎片问题。分配到的内存不会释放，而是重复利用。


##Java之运行时异常与编译时异常区别

编译时异常： 程序正确，但因为外在的环境条件不满足引发。例如：用户错误及I/O问题----程序试图打开一个并不存在的远程Socket端口。这不是程序本身的逻辑错误，而很可能是远程机器名字错误(用户拼写错误)。对商用软件系统，程序开发者必须考虑并处理这个问题。Java编译器强制要求处理这类异常，如果不捕获这类异常，程序将不能被编译。
FileNotFoundException 


运行期异常： 这意味着程序存在bug，如数组越界，0被除，入参不满足规范.....这类异常需要更改程序来避免，Java编译器强制要求处理这类异常。
NullPointerException 、
ClassCastException 、
IndexOutOfBoundsException 



错误： 一般很少见，也很难通过程序解决。它可能源于程序的bug，但一般更可能源于环境问题，如内存耗尽。错误在程序中无须处理，而有运行环境处理。

NullPointerException 
ClassCastException 
IndexOutOfBoundsException 


##java选择题

##hashmap hashtable

HashMap和Hashtable都实现了Map接口

1.HashTable的方法是同步的，HashMap未经同步，所以在多线程场合要手动同步HashMap这个区别就像Vector和ArrayList一样。 

2.HashTable不允许null值(key和value都不可以),HashMap允许null值(key和value都可以)。 

3.HashTable有一个contains(Object value)，功能和containsValue(Object value)功能一样。 

4.HashTable使用Enumeration，HashMap使用Iterator。 我们看到，通过迭代来遍历比枚举要多花尽一倍的时间。所以建议大家最好通过枚举类来遍历Hashtable哦。
 
5.HashTable中hash数组默认大小是11，增加的方式是 old*2+1。HashMap中hash数组的默认大小是16，而且一定是2的指数。 

6.哈希值的使用不同，Hashtable直接使用对象的hashCode，HashMap重新计算hash值，而且用与代替求模

HashMap实际上是一个“链表散列”的数据结构，使用链地址法解决哈希冲突
 
##反射

通的java对象是通过new关键字把对应类的字节码文件加载到内存，然后创建该对象的。
反射是通过一个名为Class的特殊类，用Class.forName("className");得到类的字节码对象，然后用newInstance()方法在虚拟机内部构造这个对象（针对无参构造函数）。
也就是说反射机制让我们可以先拿到java类对应的字节码对象，然后动态的进行任何可能的操作，
包括
在运行时判断任意一个对象所属的类
在运行时构造任意一个类的对象
在运行时判断任意一个类所具有的成员变量和方法
在运行时调用任意一个对象的方法
这些都是反射的功能。
使用反射的主要作用是方便程序的扩展。


其中涉及：静态初始化代码块、构造代码块、构造方法

当涉及到继承时，按照如下顺序执行：

1、执行父类的静态代码块 
```
static {
        System.out.println("static A");
    }
```
输出:static A

2、执行子类的静态代码块
```
static {
        System.out.println("static B");
    }
```
输出:static B

3、执行父类的构造代码块
```
{
        System.out.println("I’m A class");
    }
```
输出:I'm A class

4、执行父类的构造函数
```
public HelloA() {
    }
```
输出：无

5、执行子类的构造代码块
```
{
        System.out.println("I’m B class");
    }
```
输出:I'm B class

6、执行子类的构造函数
```
public HelloB() {
    }
```
输出：无

Java还实现了真数组，避免了覆盖数据的可能。
注意，是避免数据覆盖的可能，而不是数据覆盖类型 

在JDK中针对各种基本类型分别定义相应的引用类型–称为封装类 
Boolean Byte Character Short Integer Long Float Double

Java程序的种类有：
（a）内嵌于Web文件中，由浏览器来观看的_Applet
（b）可独立运行的 Application
（c）服务器端的 Servlets


##final

final修饰类、方法、属性！不能修饰抽象类，因为抽象类一般都是需要被继承的，final修饰后就不能继承了。

final修饰的方法不能被重写而不是重载！



##TCP三次握手
发送序列是自己发送报文的序列号，当前发送序列号是上一次发送序列号+1

确认序列号是从对方接收到的发送序列号+1

客户端：发送X

服务端：发送Y， 确认X+1 

客户端：发送X+1（1000），确认Y+1（2000）

第一次握手：建立连接时，客户端发送syn包（syn=j）到服务器，并进入SYN_SENT状态，等待服务器确认；SYN：同步序列编号（Synchronize Sequence Numbers）。

第二次握手：服务器收到syn包，必须确认客户的SYN（ack=j+1），同时自己也发送一个SYN包（syn=k），即SYN+ACK包，此时服务器进入SYN_RECV状态；

第三次握手：客户端收到服务器的SYN+ACK包，向服务器发送确认包ACK(ack=k+1），此包发送完毕，客户端和服务器进入ESTABLISHED（TCP连接成功）状态，完成三次握手。

##java内存管理

方法区在JVM中也是一个非常重要的区域，它与堆一样，是被 线程共享 的区域。 在方法区中，存储了每个类的信息（包括类的名称、方法信息、字段信息）、静态变量、常量以及编译器编译后的代码等。

程序计数器是一个比较小的内存区域，用于指示当前线程所执行的字节码执行到了第几行，是线程隔离的。

Java方法执行内存模型，用于存储局部变量，操作数栈，动态链接，方法出口等信息，是线程隔离的。

##shell中单引号和双引号的区别
单引号中完全是保持字符串的原型输出，而双引号进行了命令替换。

##Java垃圾回收机制
Java的垃圾回收器要负责完成3件任务：分配内存、确保被引用的对象的内存不被错误回收以及回收不再被引用的对象的内存空间。垃圾回收是一个复杂而且耗时的操作。如果JVM花费过多的时间在垃圾回收上，则势必会影响应用的运行性能。一般情况下，当垃圾回收器在进行回收操作的时候，整个应用的执行是被暂时中止（stop-the-world）的。这是因为垃圾回收器需要更新应用中所有对象引用的实际内存地址。不同的硬件平台所能支持的垃圾回收方式也不同。比如在多CPU的平台上，就可以通过并行的方式来回收垃圾。而单CPU平台则只能串行进行。不同的应用所期望的垃圾回收方式也会有所不同。服务器端应用可能希望在应用的整个运行时间中，花在垃圾回收上的时间总数越小越好。而对于与用户交互的应用来说，则可能希望所垃圾回收所带来的应用停顿的时间间隔越小越好。对于这种情况，JVM中提供了多种垃圾回收方法以及对应的性能调优参数，应用可以根据需要来进行定制。

Java 垃圾回收机制最基本的做法是分代回收。内存中的区域被划分成不同的世代，对象根据其存活的时间被保存在对应世代的区域中。一般的实现是划分成3个世代：年轻、年老和永久。内存的分配是发生在年轻世代中的。当一个对象存活时间足够长的时候，它就会被复制到年老世代中。对于不同的世代可以使用不同的垃圾回收算法。进行世代划分的出发点是对应用中对象存活时间进行研究之后得出的统计规律。一般来说，一个应用中的大部分对象的存活时间都很短。比如局部变量的存活时间就只在方法的执行过程中。基于这一点，对于年轻世代的垃圾回收算法就可以很有针对性。

年轻世代的内存区域被进一步划分成伊甸园（Eden）和两个存活区（survivor space）。伊甸园是进行内存分配的地方，是一块连续的空闲内存区域。在上面进行内存分配速度非常快，因为不需要进行可用内存块的查找。两个存活区中始终有一个是空白的。在进行垃圾回收的时候，伊甸园和其中一个非空存活区中还存活的对象根据其存活时间被复制到当前空白的存活区或年老世代中。经过这一次的复制之后，之前非空的存活区中包含了当前还存活的对象，而伊甸园和另一个存活区中的内容已经不再需要了，只需要简单地把这两个区域清空即可。下一次垃圾回收的时候，这两个存活区的角色就发生了交换。一般来说，年轻世代区域较小，而且大部分对象都已经不再存活，因此在其中查找存活对象的效率较高。

而对于年老和永久世代的内存区域，则采用的是不同的回收算法，称为“标记-清除-压缩（Mark-Sweep-Compact）”。标记的过程是找出当前还存活的对象，并进行标记；清除则遍历整个内存区域，找出其中需要进行回收的区域；而压缩则把存活对象的内存移动到整个内存区域的一端，使得另一端是一块连续的空闲区域，方便进行内存分配和复制。

JDK 5中提供了4种不同的垃圾回收机制。最常用的是串行回收方式，即使用单个CPU回收年轻和年老世代的内存。在回收的过程中，应用程序被暂时中止。回收方式使用的是上面提到的最基本的分代回收。串行回收方式适合于一般的单CPU桌面平台。如果是多CPU的平台，则适合的是并行回收方式。这种方式在对年轻世代进行回收的时候，会使用多个CPU来并行处理，可以提升回收的性能。并发标记-清除回收方式适合于对应用的响应时间要求比较 高的情况，即需要减少垃圾回收所带来的应用暂时中止的时间。这种做法的优点在于可以在应用运行的同时标记存活对象与回收垃圾，而只需要暂时中止应用比较短的时间。

通过JDK中提供的JConsole可以很容易的查看当前应用的内存使用情况。在JVM启动的时候添加参数 -verbose:gc 可以查看垃圾回收器的运行结果。

##Java引用类型

强引用。 Date date = new Date()，强引用的存在限制了对象在内存中的存活时间。假如对象A中包含了一个对象B的强引用，那么一般情况下，对象B的存活时间就不会短于对象A。如果对象A没有显式的把对象B的引用设为null的话，就只有当对象A被垃圾回收之后，对象B才不再有引用指向它，才可能获得被垃圾回收的机会。

软引用。它的作用是告诉垃圾回收器，程序中的哪些对象是不那么重要，当内存不足的时候是可以被暂时回收的。当JVM中的内存不足的时候，垃圾回收器会释放那些只被软引用所指向的对象。如果全部释放完这些对象之后，内存还不足，才会抛出OutOfMemory错误。软引用非常适合于创建缓存。当系统内存不足的时候，缓存中的内容是可以被释放的。在通过get方法来获取软引用所实际指向的对象的时候，总是要检查该对象是否还存活。
```
private SoftReference<byte[]> dataRef;
 public byte[] getData() {
        byte[] dataArray = dataRef.get();
        if (dataArray == null || dataArray.length == 0) {
            dataArray = readImage();
            dataRef = new SoftReference<byte[]>(dataArray);
        }
        return dataArray;
    }
```

弱引用。在垃圾回收器运行的时候，如果一个对象的所有引用都是弱引用的话，该对象会被回收。弱引用的作用在于解决强引用所带来的对象之间在存活时间上的耦合关系。

幽灵引用。引用队列。





##尽量防止内存泄露

1、内部封装

可以将分配和释放的过程封装到一个类中，即在构造的时候申请内存，析构的时候释放内存，从而保证没有内存泄露。

2、增加引用计数

对要使用的内存维护一个计数器，记录当前有多少指针指向这块内存。当有指针指向这块内存时，计数器加1；反之，当指向这块内存指针销毁时，计数器减1。当这块内存的计数器为0时，才允许删除这块内存。

自己写拷贝构造函数

主要是解决编译器缺省添加的拷贝构造函数不足！缺省的拷贝构造函数采用位拷贝,

如下代码:
Point x;
Point y(x);
这样会导致两个Point对象 x,y的 m_color指向同一个"Red"字符串;
当某个对象释放后，另外一个对象的 m_color变成悬空指针,从而导致程序异常;

3、基类的析构函数定义为虚函数

知识点：1> 如果不是虚函数，则释放基类指针不会调用派生类的析构函数，即使它指向一个派生类对象;
2> 不管是不是虚函数，释放派生类指针均会调用基类的析构函数，且调用顺序不变;
3> 如果为虚函数，则释放基类指针且该指针指向一个派生类，则会先调用派生类的析构函数，再调用基内的析构函数!


##拷贝构造函数 浅拷贝 深拷贝

浅拷贝：仅仅逐个成员拷贝，而不拷贝资源的方式；浅拷贝是指源对象与拷贝对象共用一份实体，仅仅是引用的变量不同（名称不同）。对其中任何一个对象的改动都会影响另外一个对象。

深拷贝：既拷贝成员，又拷贝资源的方式。深拷贝是指源对象与拷贝对象互相独立，其中任何一个对象的改动都不会对另外一个对象造成影响。


##防止拷贝构造函数被调用

用private

在C++中，下面三种对象需要拷贝的情况。因此，拷贝构造函数将会被调用。
1) 一个对象以值传递的方式传入函数体
2) 一个对象以值传递的方式从函数返回
3) 一个对象需要通过另外一个对象进行初始化搜索

explicit构造函数。普通构造函数能够被隐式调用。而explicit构造函数只能被显示调用。

##红黑树

C++ STL中的：map,multimap,multiset
Java中的java.util.TreeMap,java.util.TreeSet

##成员列表的初始化顺序
##构造函数括号体内初始化和成员列表初始化有什么不同

构造类时，会先构造其父类，然后创建类成员，最后调用本身的构造函数。

1、设想你有一个类成员，它本身是一个类或者结构，而且只有一个带一个参数的构造函数。必须使用成员初始化列表初始化它。

2、基类无默认构造函数，只有有参的构造函数

3、类中有const、reference成员变量

##寻址范围

1、某计算机字长为32位,其存储容量为16MB,若按双字编址,它的寻址范围是多少?

2、某机字长为32位,存储容量为64MB,若按字节编址.它的寻址范围是多少?

16MB=2^24B  16MB/8B=2^21  0~2^21-1

64MB=2^16B   64MB/1B=2^16  0~2^16-1

##java中try catch finally

至少有两种情况下finally语句是不会被执行的：

（1）try语句没有被执行到，如在try语句之前就返回了，这样finally语句就不会执行，这也说明了finally语句被执行的必要而非充分条件是：相应的try语句一定被执行到。

（2）在try块中有System.exit(0);这样的语句，System.exit(0);是终止Java虚拟机JVM的，连JVM都停止了，所有都结束了，当然finally语句也不会被执行到。


finally块的语句在try或catch中的return语句执行之后返回之前执行且finally里的修改语句可能影响也可能不影响try或catch中 return已经确定的返回值，若finally里也有return语句则覆盖try或catch中的return语句直接返回。

finally可以没有，也可以只有一个。无论有没有发生异常，它总会在这个异常处理结构的最后运行。即使你在try块内用return返回了，在返回前，finally总是要执行，这以便让你有机会能够在异常处理最后做一些清理工作。如关闭数据库连接等等。
注意：如果没有catch语句块，那么finally块就是必须的。

##java封装类

在JDK中针对各种基本类型分别定义相应的引用类型–称为封装类 
Boolean Byte Short Integer Long Float Double Character 


##Java程序的种类有： 

（a）内嵌于Web文件中，由浏览器来观看的_Applet 

（b）可独立运行的 Application 

（c）服务器端的 Servlets 


##JAVA的垃圾回收机制
程序可明确地标识某个局部变量的引用不再被使用

##JAVA内存管理

方法区在JVM中也是一个非常重要的区域，它与堆一样，是被 线程共享 的区域。 在方法区中，存储了每个类的信息（包括类的名称、方法信息、字段信息）、静态变量、常量以及编译器编译后的代码等。

##qsort

编译器函数库自带的快速排序函数。

使用qsort()排序并用 bsearch()搜索是一个比较常用的组合，使用方便快捷。

qsort 的函数原型是
```
void qsort(void*base,size_t num,size_t width,int(__cdecl*compare)(const void*,const void*));

intcomp(const void*a,const void*b) 
{ 
return *(int*)a-*(int*)b; 
} 
```

上面是由小到大排序，return *(int *)b - *(int *)a; 为由大到小排序。

各参数：1 待排序数组首地址 2 数组中待排序元素数量 3 各元素的占用空间大小 4 指向函数的指针

##push_heap  pop_heap

push_heap()：新添加一个元素在末尾，然后重新调整堆序。也就是把元素添加在底层vector的end()处。

该算法必须是在一个已经满足堆序的条件下，添加元素。该函数接受两个随机迭代器，分别表示first,end,区间范围。

pop_heap()这个算法跟push_heap类似，参数一样。不同的是我们把堆顶元素取出来，放到了数组或者是vector的末尾，用原来末尾元素去替代.

1. 建堆时，使用cmp函数控制大顶堆还是小顶堆，若不指明，则默认堆顶为最大值：

make_heap (v.begin(),v.end(), cmp);   less<int>() 大根堆  greater<int>() 小根堆

2. 提取堆顶最大(最小)值时：

使用pop_heap把最大值放到最后，并重新修正最大值。使用pop_back把最后一个值取出来。

3. 向堆中插入新的值时：

使用push_back把新值放到最后的位置，使用push_heap把最后一位新值调整到堆中的合适位置








##回溯法
回溯法（探索与回溯法）是一种选优搜索法，又称为试探法，按选优条件向前搜索，以达到目标。但当探索到某一步时，发现原先选择并不优或达不到目标，就退回一步重新选择，这种走不通就退回再走的技术为回溯法，而满足回溯条件的某个状态的点称为“回溯点”。

##初始化string

string s4(n,"c");    //s4初始化,赋值为n个'c'

s.substr(pos,n);//返回s中从pos开始的n个字符组成的串

s.append(args);    //将args串接在s的后面,返回s的引用


##工厂模式
分3种：简单工厂模式（静态工厂模式）、工厂方法模式、抽象工厂模式。

简单工厂模式：工厂实现、产品接口、产品实现

工厂方法模式：工厂接口、工厂实现、产品接口、产品实现

工厂方法模式工厂方法模式去掉了简单工厂模式中工厂方法的静态属性,使得它可以被子类继承。这 样在简单工厂模式里集中在工厂方法上的压力可以由工厂方法模式里不同的工厂子类来分担。

主要优点：使代码结构清晰，有效地封装变化。降低耦合度。符合迪米特法则。

优点：

在工厂方法中，用户只需要知道所要产品的具体工厂，无须关系具体的创建过程，甚至不需要具体产品类的类名。

在系统增加新的产品时，我们只需要添加一个具体产品类和对应的实现工厂，无需对原工厂进行任何修改，很好地符合了“开闭原则”（open-close）。

缺点：

每次增加一个产品时，都需要增加一个具体类和对象实现工厂，是的系统中类的个数成倍增加，在一定程度上增加了系统的复杂度，同时也增加了系统具体类的依赖。这并不是什么好事。


##高内聚低耦合

是软件工程中的概念，是判断设计好坏的标准。

高内聚是指一个软件模块是由相关性很强的代码组成，只负责一项任务。

对于低耦合，粗浅的理解是：一个完整的系统，模块与模块之间，尽可能的使其独立存在。模块与模块之间的接口，尽量的少而简单。

##sort,unique

使用unique将重复的元素折叠缩编，使成唯一。遇到这个问题通常会这么做str.erase(unique(str.begin(), str.end()), str.end());unique()函数的返回值是源字符串中去除相邻之间相同字符后剩下的字符串中的最后一个字符的下一个位置，举例说明："acttacct"有8个字符，相邻之间重复的有两个，"acttacct"被unique()后的字符串面貌是"actactXX"，X代表的是不确定的字符。unique函数的返回值是一个迭代器类型，指向的是第一个X所处的位置。STL中的参数区间都是左闭右开的，str.end()返回的迭代器指向第二个X位置的后面一个位置，所以调用str.erase()后就把后两个不确定的字符XX删除掉了。最后得到的就是我们最开始想要的结果了"actact"。


##java wait()
wait() 方法要以 try/catch 包覆，或是掷出 InterruptedException 才行   

















