# 现代C++的模板概览
## 1. 5种不同的模板
  在 C++ 中，我们一共可以声明5种不同的模板，分别是：类模板（class template）、函数模板（function template）、变量模板（variable template）、别名模板（alias template）、和概念（concept）。其中概念（concept）是属于C++20的范畴，我们在第6小节单独讨论。
### 1. 类模板
类模板是做常用的模板形式，在stl很多的实现都是类模板，比如是他的std::vector，std::map等,示例如下
```cpp
template<typename T>
class TC_LoopQueue
{
public:
    typedef vector<T> queue_type;

    TC_LoopQueue(size_t iSize)
    {
        ...
    }
    ~TC_LoopQueue()
    {
        free(_p);
        //delete _p;
    }

    bool push_back(const T &t,bool & bEmpty, size_t & iBegin, size_t & iEnd)
    {
        ...
    }
private:
    T * _p;
}
```

使用类模板也比较简单，如std::vector<float> vf;
### 2. 函数模板
函数模板的申明模式如下：
```cpp
template<typename T>
inline static string tostr(const T &t)
{
    ostringstream sBuffer;
    sBuffer << t;
    return sBuffer.str();
}

函数模板的使用模式如下：
int main(int argc, char *argv[])
{
    int const i = 123;
    float const f = 345.33;
    auto s1 = tostr<int>(i);
    auto s2 = tostr<float>(f);
    printf("s1==%s,s2==%s\n",s1.c_str(),s2.c_str());
}

s1==123,s2==345.33
```

### 3. 变量模板（C++14）
变量模板是C++14新引入的模板形式，在语法功能上它相当于一个没有参数但是有返回值的函数模板，相对于后者，变量模板在语法上更清晰，更能反映编程者的意图。
```cpp
#include <iostream>
#include <iomanip>
using namespace std;
// 函数模板
template<class T>
constexpr T pi_fn()
{
    return T(3.1415926535897932385);
}
// 变量模板
template<class T>
constexpr T pi = T(3.1415926535897932385);
 
int main()
{
   cout << pi_fn<int>() << pi<int> << '\n'; // 33
   cout << setprecision(10) << pi<float> << '\n'; // 3.141592741
   cout << setprecision(10) << pi<double> << '\n'; //3.141592654
}
```
### 4. 别名模板（C++11）
    考虑下面例子，我们在实际编程中经常使用到STL中的MAP，我们map的string类型的数据作为map的key，我们想根据STRING类型的KEY映射为一个string,int,long等类型的数据.
```cpp
typedef std::map<std::string, int> map_t;
//...
typedef std::map < std::string, std::string > map_str;
//...
```
   如果需要映射成10种类型的数据，我们就需要利用typedef定义10个具体类型的别名，但是考虑到map的key值始终是不变的，我们是否像下面一样可以用typedef+模板来定义一个别名呢，像这样：
```cpp
template <typename T>
typedef std::map<std::string, T> map;
map<int>  map_i;
map<std::string>  map_str;
```

遗憾的是上述的定义不能通过编译，也就是C++ 98/03并不支持这样的操作，而通常是通过一个包裹类的方式来实现上述的需求：
```cpp
template <typename T>
struct alias_map
{
        typedef std::map<std::string, T> map;
};
 
alias_map<int>::map map_t;
alias_map<int>::map map_str;
```

通过包裹类的方法虽然可以实现上述的需求，但是一看代码就觉得，这个代码可读性差，不就是定义一个变量吗？还需要整一个包裹类来封装下，增加代码里不说，看着都烦，小幸运的是C++11终于让你可以不用通过上述这种臃肿的方式来实现这个需求了。C++11中，新增了一个特性就是可以通过使用using来为一个模板定义别名，比如说上述的需求，使用C++11就可以这样实现：
```cpp
template <typename T>
using alias_map = std::map < std::string, T > ;
 
alias_map<int>  map_t;
alias_map<std::string> map_str;
```

## 2. 模板形参以及类型
### 1. 什么是模板形参
    模板形参是指模板申明中，<>中间的参数，它们以","为分隔符。比如
//例子1：
```cpp
template<typename T,int MAXSIZE> class List{
      private:
         T elems[MAXSIZE];  
      public:
         Print(){ cout<<"The maxsize of list is"<<MAXSIZE; }
}
List<int,5> list;
list.Print();//打印"The maxsize of list is 5"
```
在上面例子中，有2个模板形参，第一个是typename T,第二个是 int MAXSIZE。
### 2. 模板形参类型
  在模板中，我们可以声明三种类型的 形参（Parameters），分别是：非类型模板形参（Non-type Template Parameters）、类型模板形参（Type Template Parameters）和模板模板形参（Template Template Parameters）。
-     类型模板形参
    类型模板形参是最常见的形参，它是以typename为开头，表示typename修饰的变量（T）是一个类型参数。如上例中：List<int,5> list; 编译期间参数T会被替换成int。  
-     非类型模板形参
    非类型的形参接受一个确定类型的常量作为实参（Arguments），例如在上面的例子中，模板 List 接受一个 int 类型的常量MAXSIZE。更一般地，非类型模板形参必须是 结构化类型（structural type） 的，主要包括：
  - 整型，如 int, char, long
  - enum 类型
  - 指针和引用类型
  - 浮点数类型和字面量类型（C++20后）
要注意的是，非类型模板实参必须是常量，因为模板是在编译期被展开的，在这个阶段只有常量，没有变量。
```cpp
template <float &f>
void foo() { std::cout << f << std::endl; }

template <int i>
void bar() { std::cout << i << std::endl; }

int main() {
  static float f1 = 0.1f;
  float f2 = 0.2f;
  foo<f1>();  // output: 0.1
  foo<f2>();  // error: no matching function for call to 'foo', invalid explicitly-specified argument.

  int i1 = 1;
  int const i2 = 2;
  bar<i1>();  // error: no matching function for call to 'bar',
              // the value of 'i' is not usable in a constant expression.
  bar<i2>();  // output: 2
}
```
-     模板模板形参
    顾名思义，模板模板形参就是指模板的形参是一个模板，而且这个形参只能是类模板或者类的别名模板。实参模板的形参列表必须要与形参模板的形参列表匹配。
```cpp
template <template <typename T> typename Tmpl>
struct S {};

template <typename T>             void foo() {}
template <typename T>             struct Bar1 {};
template <typename T, typename U> struct Bar2 {};

S<foo>();   // error: template argument for template template parameter
            // must be a class template or type alias template
S<Bar1>();  // ok
S<Bar2>();  // error: template template argument has different template
            // parameters than its corresponding template template parameter
```

        下面这个例子更能说明模板模板形参的实用性：
template<typename T> class my_array {};
 // 两个类型模板形参和一个模板模板形参：
template<typename K, typename V, template<typename> typename C = my_array>
class Map{
    C<K> key;
    C<V> value;
};

  首先Map是一个类模板，它有3个模板形参：两个类型模板形参K和V，一个模板模板形参C，C的默认值是my_array，当然C也可以换成其他的任意XXX模板，只要其他的模板长得像template<typename T> class XXX{}就好。
## 3. 模板的一些骚操作
### 1. 模板特化
我们以下面这个类模板和函数模板为例展开讨论
```cpp
// 类模板
template <class T1, class T2>
class A{
    T1 data1;
    T2 data2;
};

// 函数模板
template <class T>
T max(const T lhs, const T rhs){   
    return lhs > rhs ? lhs : rhs;
}

 - 模板全特化
    通过全特化一个模板，可以对一个特定参数集合自定义当前模板，类模板和函数模板都可以全特化。 全特化的模板参数列表应当是空的，并且应当给出"模板实参"列表：
// 全特化类模板
template <>
class A<int, double>{
    int data1;
    double data2;
};

// 函数模板
template <>
int max(const int lhs, const int rhs){   
    return lhs > rhs ? lhs : rhs;
}

- 模板偏特化
    类似于全特化，偏特化也是为了给自定义一个参数集合的模板，但偏特化后的模板需要进一步的实例化才能形成确定的签名。 值得注意的是函数模板不允许偏特化。下面就是对类模板 class A的偏特化。
template <class T2>
class A<int, T2>{
    ...
};
```

### 2. 模板函数重载
函数模板虽然不能偏特化，但是可以重载（Overloading），并且可以与普通的函数一起重载。在 C++ 中，所有的函数和函数模板，只要它们拥有不同的签名（Signature），就可以在程序中共存。下列的所有函数和函数模板foo，都被认为是重载，而非重定义：
```cpp
template <typename T> void foo(T) {}    // #1
template <typename T> void foo(T*) {}   // #2
template <typename T> int foo(T) {}     // #3
template <typename T, typename U> void foo(T) {}    // #4
template <typename T, typename U> void foo(T, U) {} // #5
template <typename T, typename U> void foo(U, T) {} // #6
void foo(int) {}         // #7
void foo(float, int) {}  // #8
```
但是要注意，虽然上述 #5 和 #6 两个模板不是重定义，但在调用的时候仍有可能触发一个歧义错误，编译器有时无法决定两个函数模板哪个的重载优先级更高。
```cpp
foo(1);           // call #7
foo(new int(1));  // call #2
foo(1.0f, 1);     // call #8
foo<int, float>(1, 1.0f);  // call #5
foo(1, 1.0f);              // error: ambiguous
```

### 3. 模板的显式实例化（C++ 11）
    模板的实例化分为两种：按需（或隐式）实例化（on-demand (or implicit) instantiation） 和 显示实例化（explicit instantiation），其中隐式的实例化是我们平时最常用的实例化方式。隐式实例化，或者说按需实例化，是当我们要用这个模板生成实体的时候，要创建具体对象的时候，才做的实例化。而显式实例化是告诉编译器，你帮我去实例化一个模板，但我现在还不用它创建对象，将来再用。
```cpp
template<class T> //函数模板实现
void swap(T &a, T &b)
{
    T temp;
    temp = a;
    a = b;
    b = temp;
}
```

为什么要显式实例化模板呢？提高编译速度：如果仅在头文件上完全定义一个模板，则包含该头的每个编译单元最终都会针对所使用的每种不同的模板参数，编译其自己的模板的隐式副本。
这意味着大量无用的磁盘使用和编译时间。


### 4. 可变长模板参数（C++ 11）
    一个模板可以声明多个形参，更一般地，可以声明一个变长的形参列表，称为 "template parameter pack"，这个变长形参列表可以接受 0 个或多个非类型常量、类型、或模板作为模板实参。变长形参列表必须出现在所有模板形参的最后。
```cpp
template <typename T, typename U> struct TemplateWithTwoParameters {};

// variadic template, "Args" is called template parameter pack
template <int... Args>                            struct VariadicTemplate1 {};
template <int, typename... Args>                  struct VariadicTemplate2 {};
template <template <typename T> typename... Args> struct VariadicTemplate3 {};

VariadicTemplate1<1, 2, 3>();
VariadicTemplate2<1, int>();
VariadicTemplate3<>();
```
    例子：可变长参数模板中，变长参数包无法如同一般参数在类或函数中使用； 因此典型的手法是以递归的方法取出可用参数：

    printf 会不断地递归调用自身：函数参数包 args... 在调用时， 会被模板类别匹配分离为 T value和 Args... args。 直到 args... 变为空参数，则会与简单的 printf(const char *s) 形成匹配，退出递归。
## 4. 如何读懂有模板的代码
  ### 1. 先看模板是那种模板
-     类模板:<>后面接class 或者struct
-     函数模板:<>后面接函数名
-     变量模板:<>后面接constexpr
-     别名模板：<>后面接 using
  ### 2. 搞清楚<>里面的形参类型
-     类型模板形参:形参以typename开头
-     非类型模板形参：形参以类型名开头，如int
-     模板模板形参：形参以template开头
  ### 3. 该模板是否是某个模板的特化
-     全特化：<>什么都没有：template <>，全特化类名后面带有尖括号，尖括号里面的参数与原模板类相同：class A<int, double>
-     偏特化类：template <class T2> class A<int, T2>{...};
  ### 4. 了解模板元编程     
## 5. 模板元编程（TMP）的概念
### 1. 元函数的要素 
* 元函数：一个接受类型并返回类型的“函数”。
* 通过实例化（Instantiation）来“调用”模板。
* 通过特化（Specialization）和重载（Overloading）来实现分支选择。
* 通过递归来实现循环逻辑。
* 所有过程发生在编译期间，由编译器驱动。
* 操作对象是类型和常量，没有变量
### 2. 最简单的元编程例子
```cpp
template<typename T>
class Vector
{
public:
 using value_type = T;//这是一个大多数元编程者遵循的套路
};

template<typename C>
using Element_type = typename C::value_type;

template<typename Container>
void algo(Container& c)
{
 Vector<Element_type<Container>> vec;
 std::cout << "hello" << std::endl;
}
int main()
{
 std::vector<int> v1;
 std::map<int, int> m1;
 algo(v1);
 algo(m1);
}
```

### 3. 用模板元编程提高运行时效率
```cpp
#include<iostream>
#include<time.h>
#include<windows.h>
/*
 斐波那契数列
 H(1)=H(0)=1;
 H(N)= H(N-1)+H(N-2);
*/
using namespace std;
/* 普通版普通版 */
 using _int = long ; //使用别名
_int feibona(_int ac) {
 if (ac == 0||ac==1) return 1;
 return feibona(ac-1) +feibona(ac-2);
}
 template <_int N>
 struct data {
 //采用枚举
 enum { res = data<N - 1>::res + data<N - 2>::res };
 };
template <>
struct data<1> {
 //采用枚举
 enum { res = 1L };
};
template <>
struct data<0> {
 //采用枚举
 enum { res = 1L };
};
int main(int argc, char * args[]) {
    time_t  a ,b;
    a = clock(); //开始记录时间
    cout << data<45L>::res << endl;
    b = clock(); //开始记录时间
    system("echo 采用元编程所消耗的时间");
    cout << (double)(b - a) / CLK_TCK<<"ms"<<endl;
    a = clock();
    cout << feibona(45L) << endl;
    b = clock();
    system("echo 采用普通的算法所消耗的时间");
    cout << (double)(b - a) / CLK_TCK << "ms" << endl;
    cin.get();
    return 0;
}
```

![image](https://user-images.githubusercontent.com/5734402/163972370-1435c3ce-4158-4d7f-b4e0-0bf0043b8ccd.png)


从程序的运行结果上看，第一种方式所消耗的时间几乎为0

### 4. 用模板元编程进行类型运算
```cpp
#include <iostream>
 
template<bool c, typename Then, typename Else> 
class 
IF_ {};    
//基础类模版
 
template<typename Then, typename Else>
class IF_<true, Then, Else> { 
public
: typedef Then reType; };        
//类模版的偏特化; 如果第一个模版非类型参数为true，IF_<true, Then, Else>::reType的值为模版的第二个类型参数Then
 
template<typename Then, typename Else>
class IF_<false,Then, Else> { 
public: 
    typedef Else reType; 
};         
//类模版的偏特化
int 
main()
{
    
const 
int len = 4;   
// 定义一个指定字节数的类型  
typedef IF_<sizeof(short)==len, short,
        IF_<sizeof(int)==len, int,      
        IF_<sizeof(long)==len, long,        
        IF_<sizeof(long long)==len, long long,
        void>::reType>::reType>::reType>::reType int_my;  
        std::cout << sizeof(int_my) << '\n';
}
 
/*分析最里面的一层：
* IF_<sizeof(long long)==len, long long, void>::reType
 
* 如果sizeof(long long) == 4, 上面的表达式返回long long, 否则返回void
程序输出结果：4。
*/
```


