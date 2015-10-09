## 字符串拷贝函数strcpy
```
char *strcpy(char *dest, const char *src);
{
    assert((dest!=NULL) && (src !=NULL)); // 2分
    char *address = dest; // 2分
    while( (*dest++ = *src++) != ‘\0’ ) // 2分
    NULL ;
    return address ; // 2分
}

#include <assert.h>
void assert( int expression );
```
assert的作用是现计算表达式 expression ，如果其值为假（即为0），那么它先向stderr打印一条出错信息，然后通过调用 abort 来终止程序运行。

## C++中四种类型转换方式

1.static_cast

最常用的类型转换符，在正常状况下的类型转换，如把int转换为float，如：int i；float f； f=（float）i；或者f=static_cast<float>(i);

2.const_cast

用于取出const属性，把const类型的指针变为非const类型的指针，如：const int *fun(int x,int y){}　　int *ptr=const_cast<int *>(fun(2.3))

3.dynamic_cast

该操作符用于运行时检查该转换是否类型安全，但只在多态类型时合法，即该类至少具有一个虚拟方法。dynamic_cast与static_cast具有相同的基本语法，dynamic_cast主要用于类层次间的上行转换和下行转换，还可以用于类之间的交叉转换。在类层次间进行上行转换时，dynamic_cast和static_cast的效果是一样的；在进行下行转换时，dynamic_cast具有类型检查的功能，比static_cast更安全。如：

4.reinterpret_cast

interpret是解释的意思，reinterpret即为重新解释，此标识符的意思即为数据的二进制形式重新解释，但是不改变其值。如：int i; char *ptr="hello freind!"; i=reinterpret_cast<int>(ptr);这个转换方式很少使用。

## 虚函数表里面内存如何分配

虚函数按照其声明顺序放于表中,父类的虚函数在子类的虚函数前面。

覆盖的f()函数被放到了虚表中原来父类虚函数的位置,没有被覆盖的函数依旧。


## 迭代器删除元素
序列性容器::(vector)

erase迭代器不仅使所有指向被删元素的迭代器失效，而且使被删元素之后的所有迭代器失效，所以不能使用erase(iter++)的方式，但是erase的返回值为下一个有效的迭代器，所以正确方法为:
``` 
  for( iter = c.begin(); iter != c.end(); )
            iter = c.erase(iter);
```
关联性容器::(map)。erase迭代器只是被删元素的迭代器失效，但是返回值为void，所以要采用erase(iter++)的方式删除迭代器，正确方法为:
```
    for( iter = c.begin(); iter != c.end(); )  
                c.erase(iter++);
```
Tips:其实对于list两种方式都可以正常工作

## HashMap与ConcurrentHashMap的区别

从ConcurrentHashMap代码中可以看出，它引入了一个“分段锁”的概念，具体可以理解为把一个大的Map拆分成N个小的HashTable，根据key.hashCode()来决定把key放到哪个HashTable中。
在ConcurrentHashMap中，就是把Map分成了N个Segment，put和get的时候，都是现根据key.hashCode()算出放到哪个Segment中：每个segment中有lock()和unlock()。