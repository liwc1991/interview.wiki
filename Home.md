最小堆插入与删除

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