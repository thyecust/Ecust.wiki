### 注释

C语言中的注释是
```
/* test
next line*/
```
C++增加了单行注释
```
// test in one line
```

### 输入输出

C++支持使用`scanf()`和`printf()`进行输入输出。

新增了使用`cin`和`cout`的输入输出流，使用前嵌入头文件`iostream`。

`cin`支持连续输入，将键盘输入的基本数据类型数据依次存入对应的变量中。之间用Space、Tab或Enter分隔开。
```
cin >> a >> b >> c;
```

`cout`支持输出一连串数据，也支持输出表达式的值,可以用`endl`换行
```
cout << a+b << c << endl;
```

输入输出时可以转换基数
```
int x = 25;
cout << hex << x <<' ';
cout << dec << x <<' ';
cout << oct << x <<'\n';
\\ 19 25 31
```

### 局部变量说明

与C不同，可以在任何地方说明局部变量。

### 结构、联合和枚举名直接作为类型名

例如
```
enum Bool {FALSE,TRUE};
struct String{
    char * ptr;
    int length;
};
```
在定义变量时可以说明为
```
Bool done;
String str;
```

### const 修饰符

C语言的`#define`具有不安全性，如
```
int a = 1;
#define T1 a + a
#define T2 T1 - T1
cout << T2;
// 2
```
这是因为C++解释为`cout << a + a - a + a;`。

而使用`const`修饰符就可以避免这个问题
```
int a = 1;
const T1 = a + a;
const T2 = T1 - T1;
cout << T2;
// 0
```
这里 T1 和 T2 的数据类型默认为 int。

函数的形参也可以用`const`修饰。

`const`修饰指针有三种情况：常指针、指向常量的指针、指向常量的常指针。

```
char * const name1 = "chen"; // 常指针
const char* name2 = "chen"; // 指向常量的指针
const char* const name3 = "chen"; // 指向常量的常指针
```