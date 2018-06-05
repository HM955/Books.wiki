静态存储时期：在程序执行期间将一直存在。  
如果未显式初始化静态变量，它们会被初始化为0。  
`static int stay = 1;`  
静态变量和外部变量在程序被载入内存时已经执行完毕。  
文件作用域：具有文件作用域的变量从它定义处到包含该定义的文件结尾处都是可见的。
***
  

如果不得已要使用与外部变量同名的局部变量，可以在局部变量的声明中使用auto存储类别说明符明确表达这种意图。  
`auto int plot;`  
***


外部变量和自动变量类似，也可以被显式初始化。与自动变量不同的是，如果未初始化外部变量，它们会被自动初始化为0。  
与自动变量的情况不同，只能使用常量表达式初始化文件作用域变量。  
***


```
int tern = 1; /* tern 被 定义 */ 
main() 
{ 
    extern int tern; /* 使用 在别处 定义 的 tern */
}
```
关键字extern表明该声明不是定义，因为它指示编译器去别处查询其定义。
***

外部变量只能初始化一次，且必须在定义该变量时进行。  

不能获取寄存器变量的地址。  

遇到文件结尾（scanf返回值是EOF)。  

malloc可能分配不到所需的内存，函数返回空指针。  

***

变长数组中的“变”并不表示在创建数组后，你可以修改其大小。变长数组的大小在创建后就是保持不变的，其维大小可以用变量来指定。  

***

限定指针指向的值为const  
`const float * pf;`  
限定指针本身为const  
`float * const pt;`  

***

`float const * pfc; // 与 const float * pfc;`  
 简而言之， const放在* 左侧任意位置， 限定了指针指向的数据不能改变；const放在* 的右侧， 限定了指针本身不能改变。

***
const限定符限定数据在程序运行时不能改变。对指针使用const时，可限定指针本身不能改变或指针指向的数据不能改变，这取决于const在指针声中的位置。volatile限定符表明，限定的数据除了被当前程序修改外还可以被其他进程修改。该限定符的目的是警告编译器不要进行假定的优化。restrict限定符也是为了方便编译器设置优化方案。restrict限定的指针是访问它所指向数据的唯一途径。

***

如果main()在一个递归程序中，exit()仍然会终止程序，但是return只会把控制权交给上一级递归，直至最初的一级，然后return结束程序。  
return和exit()的另一个区别是，即使在其他函数中(除main()以外)调用exit()也能结束整个程序。

***
如果磁盘已满、移动硬盘被移除或出现I/O错误，都会导致调用fclose()函数失败。  
文件I/O函数第一个参数必须是一个文件指针。  
字符串的大小指该字符串占用多少空间，字符串的长度指该字符串的字符个数。 
***
 
```
#include <stdio.h>
#define STLEN 10
int main(void)
{
    char words[STLEN];
    
    puts("Enter strings (empty line to quit):");
    while (fgets(words, STLEN, stdin) != NULL && words[0] != '\n')
        fputs(words, stdout);
    puts("Done.");
    
    return 0;
}
```
在用户按下return键之前，输入都被储存在缓冲区，按下return就在输入中增加了一个换行符，并把整行输入发送给fgets(),先读取STLEN-1个字符，然后继续读取，直到遇到换行符或读到文件结尾。
***

fopen()函数执行失败就会返回NULL指针。  

fseek()的第一个参数是FILE指针，指向待查找的文件，fopen()应该已打开该文件，第二个参数是偏移量，第三个参数是模式，该参数确定的起始点。  
一切正常fseek()的返回值为0，如果出现错误，其返回值为-1  
***

带伸缩型数组成员的结构确实有一些特殊的处理要求。  
第一，不能用结构进行赋值或拷贝，这样做只能拷贝除伸缩型数组成员以外的其他成员。  
第二，不要以按值方式把这种结构传递给结构。要把结构的地址传递给函数。  
第三，不要使用带伸缩型数组成员的结构作为数组成员或列一个结构的成员。  
***

`fread(&library[count], size, 1, pbooks) == 1)`  
将pbooks文件中的结构读到&library[count]的结构数组中

***
```
typedef char * STRING;
STRING name, sign;
相当于
char * name, * sign;

#define STRING char *;
STRING name, sign;
相当于
char * name, sign;
```
***

```
int (* uof[3])[4];//声明一个内含3个指针元素的数组，其中每个指针都指向一个内含4个int类型元素的数组
```
***

```
void ToUpper( char *); 
void ToLower( char *); 
void (*pf)( char *); 
char mis[] = "Nina Metier"; 
pf = ToUpper; 
(*pf)(mis); // 把ToUpper作用于（语法1） 
pf = ToLower; 
pf(mis); // 把ToLower作用于（语法2）

```
上面是两种操蛋的函数指针访问函数。很操蛋的语法  

b ^ 0 = b  
b ^ 1 改变了b的值  
右移运算符对于无符号类型，用0填充空出的位置；对于有符号类型，其结果取决于机器。  
number << n number乘以2的n次幂  
number >> n 如果number为非负，则用number除以2的n次幂  
***

联合初始化的规则：  
1. 把一个联合初始化为同样类型的另一个联合  
2. 可以初始化联合的第一个元素  
3. 按照c99标准，可以使用一个指定初始化项目  
```
union hold {
    int digit;
    double bigfl;
    char letter;
};
union hold valA;
valA.letter = 'R';
union hold valB = valA;    //把一个联合初始化为另一个联合
union hold valC = {88};    //初始化联合的第一个元素
union hold valD = {.bigfl = 118.2};    //指定初始化项目
```
***

`++i * ++i`在C标准中，对该表达式求值的这种情况称为未定义行为。  

***
```
#include <stdio.h>    查找系统目录
#include "hot.h"      查找当前工作目录
#include "/usr/biff/p.h"  查找/usr/biff目录
```
***

函数作为参数时即是指向该函数的指针。