-----GNU GCC(C++)-----
Copy From : http://c.biancheng.net/view/7933.html

GCC: GNU Compiler Collection编译器套件


gcc和g++的区别:
	1. GCC支持编译的程序代码，都可以使用gcc命令完成编译。可以这样理解， gcc是GCC编译器的通用编译指令，因为根据程序文件的后缀名，gcc指令可以自行判断出当前程序所用编程语言的类型。 但g++指令，无论目标文件的后缀名是什么，该指令一律按照编译C++代码编译该文件。

	-- 加入定义文件没有后缀名 就是没有.cpp 啥的
	gcc -x[语言类型] [无后缀文件名]    <===>  gcc -xc++ test  

	2. g++在编译 C++ 程序时可以链接必要的 C++ 标准库，但gcc不会


	如果想使用 gcc 指令来编译执行 C++ 程序，需要在使用 gcc 指令时，手动为其添加 -lstdc++ -shared-libgcc 选项，表示 gcc 在编译 C++ 程序时可以链接必要的 C++ 标准库。

	gcc -xc++ -lstdc++ -shared-libgcc test.cpp  <=等价于=> g++ test.cpp



--查看C++ 跟GNU 版本
https://blog.csdn.net/kevin_darkelf/article/details/84849494?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522160731212419195265111611%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=160731212419195265111611&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~baidu_landing_v2~default-1-84849494.first_rank_v2_pc_rank_v29&utm_term=%E6%9F%A5%E7%9C%8BC++%E7%89%88%E6%9C%AC&spm=1018.2118.3001.4449

#include<iostream>

int main()
{
	std::cout << __cplusplus << std::endl;
}


gcc/g++ 编译的时候指定对应的版本
gcc/g++ -std=编译标准

 -o 选项用于指定要生成的文件名，例如 -o test.exe 即表示将生成的文件名设为 test.exe。
g++ -std=c++14 test.cpp -o test.exe


gcc的工作流程:
1. 预处理
	(1) 宏替换 （2） 头文件展开 （3）注析去掉
2. 编译
编译是整个程序构建的核心部分，也是最复杂的部分之一。所谓编译，简单理解就是将预处理得到的程序代码，经过一系列的词法分析、语法分析、语义分析以及优化，加工为当前机器支持的汇编代码。
3. 汇编
简单地理解，汇编其实就是将汇编代码转换成可以执行的机器指令。大部分汇编语句对应一条机器指令，有的汇编语句对应多条机器指令。相对于编译操作，汇编过程会简单很多，它并没有复杂的语法，也没有语义，也不需要做指令优化，只需要根据汇编语句和机器指令的对照表一一翻译即可。
4. 链接
库文件只是一个统称，代指的是一类压缩包，它们都包含有功能实用的目标文件。要知道，虽然库文件用于程序的链接阶段，但编译器提供有 2 种实现链接的方式，分别称为静态链接方式和动态链接方式，其中采用静态链接方式实现链接操作的库文件，称为静态链接库；采用动态链接方式实现链接操作的库文件，称为动态链接库。

使用静态库文件实现程序的链接操作，既有优势也有劣势：
优势是，生成的可执行文件不再需要任何静态库文件的支持就可以独立运行（可移植性强）；
劣势是，如果程序文件中多次调用库中的同一功能模块，则该模块代码势必就会被复制多次，生成的可执行文件中会包含多段完全相同的代码，造成代码的冗余。

采用动态链接库实现程序的连接操作，其优势和劣势恰好和静态链接库相反：
优势是，由于可执行文件中记录的是功能模块的地址，真正的实现代码会在程序运行时被载入内存，这意味着，即便功能模块被调用多次，使用的都是同一份实现代码（这也是将动态链接库称为共享链接库的原因）。
劣势是，此方式生成的可执行文件无法独立运行，必须借助相应的库文件（可移植性差）。

但需要注意的是，并非任何一个源文件都可以被加工成静态链接库，其至少需要满足以下 2 个条件：
源文件中只提供可以重复使用的代码，例如函数、设计好的类等，不能包含 main 主函数；
源文件在实现具备模块功能的同时，还要提供访问它的接口，也就是包含各个功能模块声明部分的头文件。

----- 预处理阶段
-- -E(大写) 预处理指定的源文件，不进行编译  linux系统中通常用".i"作为C语言程序预处理后所得文件的后缀名。
gcc/g++ -E test.cpp -o test.i

我们可以为 gcc 指令再添加一个 -C 选项，阻止 GCC  在生成的test.i文件中删除源文件和头文件中的注释
gcc/g++ -E -C test.cpp -o test.i

------- 编译阶段  -S 选项的功能是令 GCC 编译器将指定文件处理至编译阶段结束。这也就意味着
	A.gcc -S 指令可以操作预处理后的 .i 文件，
	B.也可以操作源代码文件： 这种会先预处理再编译
gcc -S指令 , 经过执行gcc -S 指令，其生成了一个名为demo.s的文件，这就是经过编译的汇编代码文件。默认情况下，编译系统会自行新建一个文件名和指定文件相同，后缀名为.s的文件。并将编译的结果保存在该文件中。

g++/gcc -S test.i -o test.s  -- 这种只是编译
g++/gcc -S test.cpp -o test.ss  -- 这种就是预处理 + 编译

------ 汇编阶段:

-c 指令添加 -c 选项（注意是小写字母 c），即可让 GCC 编译器将指定文件加工至汇编阶段，并生成相应的目标文件

需要强调的一点是，和 gcc -S 类似，gcc -c 选项并非只能用于加工 .s 文件。事实上，-c 选项只是令 GCC 编译器将指定文件加工至汇编阶段，但不执行链接操作.
g++/gcc -c test.s -o test.o
g++/gcc -c test.i -o test.o
g++/gcc -c test.pp -o test.o


得到生成目标文件之后，接下来就可以直接使用 gcc 指令继续执行链接操作，例如：
g++ test.o -o test.exe

GCC -l选项：手动添加链接库（暂时没有想到应用的地方 或者lualib这时候要生成一下）

-save-temps 完成所有工作流程的同时，保留预处理，编译，汇编等相关操作的中间文件
g++ test.cpp -o test.exe -save-temps 


#gcc指令可以一次处理多个文件


#使用静态库
#使用动态库
动态链接库的调用方式有 2 种，分别是：
隐式调用（静态调用）：将动态链接库和其它源程序文件（或者目标文件）一起参与链接；
显式调用（动态调用）：手动调用动态链接库中包含的资源，同时用完后要手动将资源释放。

显示调用流程:
但与此同时，程序中需要引入另一个头文件，即 <dlfcn.h> 头文件，因为要显式调用动态链接库，需要使用该头文件提供的一些函数。
1) 类似于读写文件前必须先打开文件，要想显示调用某个动态链接库提供的资源，首先要做的就是打开该库文件。
打开动态库文件，需要借助 dlopen() 函数，其语法格式为：
void *dlopen (const char *filename, int flag);

2) 借助 dlsym() 函数可以获得指定函数在内存中的位置，其语法格式为：
void *dlsym(void *handle, char *symbol);
其中，hanle 参数表示指向已打开库文件的指针；symbol 参数用于指定目标函数的函数名。
如果 dlsym() 函数成功找到指定函数，会返回一个指向该函数的指针；反之如果查找失败，函数会返回 NULL。

3) 和 dlopen() 相对地，借助 dlclose() 函数可以关闭已打开的动态链接库。该函数的语法格式如下：
int dlclose (void *handle);

-----------------------------关键字extern 跟 static 的区别
extern
(1): extern "C" void func(); //则编译器在编译fun这个函数名时按C的规则去翻译相应的函数名而不是C++的。
(2): extern int a;它的作用就是声明函数或变量的作用范围的关键字，其声明的函数和变量可以在本编译单元或其他编译单元中使用。

https://blog.csdn.net/xingjiarong/article/details/47656339
C语言中的extern关键字:
利用extren，可以在一个文件中引用另一个文件中定义的变量或者函数
eg:
#include<stdio.h>

void func();
int main(){
        func();
        extern int num;
        printf("num: %d \n", num);
        return 0;
}

int num = 3;

void func(){
        printf("func num = %d \n", num);
}

static:(这里之说定义跟生命，类的定义没说出来)
static跟extern不能同时存在
static修饰的全局变量的声明与定义同时进行，即当你在头文件中使用static声明了全局变量，同时它也被定义了。 statci定义的声明只能由一个。


---------------------------memcpy函数,strcpy函数
void *memcpy(void *dest, const void *src, size_t n);
memcpy函数的功能是从源src所指的内存地址的起始位置开始拷贝n个字节到目标dest所指的内存地址的起始位置中。函数返回指向dest的指针。

// 从src地址开始且含有null结束符的字符串复制到以dest地址开始的字符串中，并返回指向dest的指针。
char *strcpy(char *dest,const char *src)
char* dest[20];
std::string s = std::string("hello World");
strcpy(dest, s.c_str()) //const char *c_str();

strcpy和memcpy主要有以下3方面的区别。
1、复制的内容不同。strcpy只能复制字符串，而memcpy可以复制任意内容，例如字符数组、整型、结构体、类等。
2、复制的方法不同。strcpy不需要指定长度，它遇到被复制字符的串结束符"\0"才结束，所以容易溢出。memcpy则是根据其第3个参数决定复制的长度。
3、用途不同。通常在复制字符串时用strcpy，而需要复制其他类型数据时则一般用memcpy。

--------------------------C++ 中的关键字inline的用法---------------------
https://blog.csdn.net/qq_43152052/article/details/95720573?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522161164710116780266239889%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=161164710116780266239889&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-1-95720573.first_rank_v2_pc_rank_v29&utm_term=C++%20inline
1. 引入inline关键字的原因:
	在c/C++中，为了解决一些频繁调用的小函数大量消耗栈空间(栈内存)的问题，特别引入inline修饰符，表示为内联函数。
	栈空间就是放置程序的局部数据（也就是函数内数据）的内存空间，这样就避免了频繁调用函数对栈内存重复开辟所带来的消耗
2. inline使用限制：
	inline的使用有所限制，inline只适合函数体内代码简单的函数使用，不能包含复杂的结构控制语句while,switch，并且不能递归自身。
3. inline仅是一个对编译器的建议，所以最后能否正真正内联，看编译器的心情，它如果认为函数不复杂，能在调用点展开。
4. inline是一种“用于实现的关键字”， 必须与函数定义体放在一起才能使函数成为内联，仅将inline放在函数生命不起任何作用。
	inline void print(); // error 这是声明不是定义
	inline void print(){ // inline function
		printf("Hello world");
	}
5. 慎用inline, 内联是以 代码膨胀（复制）为代价，仅仅省去了函数调用的开销，从而提高函数的执行效率。如果执行函数体内代码的事件，相比于函数调用的开销大，那么收获会很少


-------------------C++中std::function----------------------
https://blog.csdn.net/p942005405/article/details/84760715?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522161164907316780271595566%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=161164907316780271595566&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~baidu_landing_v2~default-1-84760715.first_rank_v2_pc_rank_v29&utm_term=C++%20std::function&spm=1018.2226.3001.4187

类模板std::function是一种通用，多态的函数封装。 通过std::function对C++各种可调用实体(普通函数，Lambda表示式，函数指针，以及其他函数对象等)的封装，形成一个新的可调用的std::function对象；让我们不再纠结那么多的可调用实体。

std::function包含于头文件#incldue<functional>中，可将各种可调用实体进行封装统一，包括
1、普通函数
2、lambda表达式
3、函数指针
4、仿函数（functor 重载括号运算符实现）
5、类成员函数
6、静态成员函数

#include<functional>
#include<stdio.h>
#include<iostream>
std::function<bool(int, int)> func;
//普通函数
bool compare_com(int a, int b){
        return a > b;
}

//lambad表达式
auto compare_lambda = [](int a, int b){return a > b;};

// 仿函数
class compare_class
{
public:
        bool operator()(int a, int b)
        {
                return a > b;
        }
};

// 成员函数
class compare
{
public:
        bool compare_member(int a, int b)
        {
                return a > b;
        }

        static bool compare_static_number(int a, int b)
        {
                return a > b;
        }

};

int main()
{
        bool result;
        func = compare_com;
        result = func(1, 2);
        std::cout << "普通函数输出结果： result is : " << result << std::endl;


        func = compare_lambda;
        result = func(1, 2);
        std::cout << "lambda函数输出结果： result is: " << result << std::endl;

        func = compare_class();
        result = func(1, 2);
        std::cout << "functior 仿函数输出结果: result is " << result << std::endl;


        func = compare::compare_static_number;
        result = func(1, 2);
        std::cout << "类静态成员函数输出, result is " << result << std::endl;

        compare temp;
        func = std::bind(&compare::compare_member, temp, std::placeholders::_1, std::placeholders::_2);
        result = func(10, 1);
        std::cout << "类成员函数输出 result is " << result << std::endl;
}



-------------------------------------rand() and MT19937随机算法---------------------
https://blog.csdn.net/yang_123_chen/article/details/100575258?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522161173329916780264095332%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=161173329916780264095332&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~baidu_landing_v2~default-1-100575258.first_rank_v2_pc_rank_v29&utm_term=C%2B%2B+mt19937&spm=1018.2226.3001.4187

https://blog.csdn.net/qq_42780289/article/details/91348748?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522161173329916780264095332%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=161173329916780264095332&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~baidu_landing_v2~default-2-91348748.first_rank_v2_pc_rank_v29&utm_term=C%2B%2B+mt19937

mt19937是C++11新特性，它是一种随机数算法，用法于rand()函数类似，但是mt19937具有速度快，周期长的特点
rand() 在windows下生成的数据范围为0~32726
此时的mt19937所生成的数据范围大概为(-maxInt, +maxInt)（maxInt整型int最大值的缩写）

#include<iostream>
#include<ctime>
#include<random>

void testRand()
{
        srand(unsigned(time(0)));
        int count = rand() % 3 + 1;  // 范围1~3
        int count1 = rand() % 3;     // 范围0~2
        std::cout << "count: " << count << " count1: " << count1 << std::endl;
}

// 生成随机值
class Random{
public:
        // 随机种子
        Random() : _gen_(std::random_device{}()) {}
        ~Random() {}
        // int ~ max 范围内生成某个int
        int rint(int min, int max){
                std::uniform_int_distribution<int> dist(min, max);
                return dist(_gen_);
        }
        // a~b 范围内生成某个double
        double rdouble(double a, double b)
        {
                std::uniform_real_distribution<double> dist(a, b);
                return dist(_gen_);
        }

private:
        std::mt19937 _gen_;
};

int main()
{
        testRand();
        Random r = Random();
        std::cout << "r.rint(): " << r.rint(1, 11) << std::endl;
        std::cout << "r.rdouble(): " << r.rdouble(1.1, 7.7) << std::endl;
        return 0;
}


-------------------------------type conversions 类型转换--------------------------------------------------------
http://www.cplusplus.com/doc/tutorial/typecasting/

对于非基本类型，数组和函数隐式转换为指针，并且指针通常允许进行以下传唤:
1. 空指针可以转换为任何类型的指针
2. 任何类型的指针都可以转唤为void指针
3. 指针向上转换： 可以将指向派生类的指针转换为可访问而且明确的基类的指针，而无需修改其const或volatile资格。

无限制的显示类型转换将允许任何指针转换为任何其他指针类型，而与它们指向的类型无关。随后对成员的调用result将产生运行时错误或其他一些意外结果。
为了控制这些类型的类之间的转换，我们有四个具体的转换符：dynamic_cast, reinterpret_cast, static_cast和const_cast,其格式应遵循尖括号(<>)之间以及括号的表达式
之后的新类型。

# dynamic_cast
dynamic_cast 只能与指针和对类的引用(或与一起使用void*)一起使用，其目的是确保类型转换的结果指向目标指针类型的有效完整对象。
这自然包括指针向上转换(从指针到派生的转换到指针到基数的转换)

兼容性说明: 这种类型dynamic_cast需要运行时类型信息(RTTI)来跟踪动态类型。一些编译器将此功能作为选项支持，默认情况下处于禁用状态。需要启用此功能以进行运行时类型检查，dynamic_cast以便与这些类型正确配合使用。

eg:
// dynamic_cast
#include <iostream>
#include <exception>
using namespace std;

class Base { virtual void dummy() {} };
class Derived: public Base { int a; };

int main () {
  try {
    Base * pba = new Derived;
    Base * pbb = new Base;
    Derived * pd;

    pd = dynamic_cast<Derived*>(pba);
    if (pd==0) cout << "Null pointer on first type-cast.\n";

    pd = dynamic_cast<Derived*>(pbb);
    if (pd==0) cout << "Null pointer on second type-cast.\n";

  } catch (exception& e) {cout << "Exception: " << e.what();}
  return 0;
}

#static_cast
static_cast 可以在指向相关类的指针之间执行转换， 不仅转换(从指针到派生的指针到基址的指针), 还向下转换(从指针到基址的指针到派生的指针)。 运行时不会执行任何检查，以确保要转换的对象实际上是目标类型的完整对象。
因此,程序员必须确保转换是安全的。 另一方面，它不会产生类型安全检查的开销dynamic_cast.
因此, 不仅static_cast可以使用指向类的指针来执行隐式允许的转换,还可以执行指向它们的相反转换.

eg:
#include<iostream>
#include<exception>

class Base {
public:
        virtual void Print(){
                std::cout << "Base Print" << std::endl;
        }
};
class Derived: public Base {
public:
        void Print() override {
                std::cout << "Print " << std::endl;
        }
};

int main()
{
        Base* a = new Base;
        a->Print();
        Derived *b = static_cast<Derived*>(a);
        b->Print();
        Derived *b1 = new Derived;
        b1->Print();
        delete a;
        return 0;
}

#reinterpret_cast
reinterpret_cast将任何指针类型转换为任何其他指针类型, 即使是不相关的类也是如此.运算结果是从一个指针到另一个指针的值的简单二进制副本.允许所有指针转换,既不检查指向的内容也不检查指针类型本身.
它还可以将指针转换为整数类型或从整数类型转换.该整数值表示指针的格式都是特定于平台. 唯一的保证是,将指针强制转换为足够大以完全包含整数的整数类型,可以保证将其强制转换为有效指针.

#const_cast
这种类型的转换可操纵要设置或要删除的指针所指向的对象的常数.


-------------tuple and pair--------------------------
http://www.cplusplus.com/reference/tuple/tuple/tuple/
-- tuple constructors

// tuple constructors
#include <iostream>     // std::cout
#include <utility>      // std::make_pair
#include <tuple>        // std::tuple, std::make_tuple, std::get

int main ()
{
  std::tuple<int,char> first;                             // default
  std::tuple<int,char> second (first);                    // copy
  std::tuple<int,char> third (std::make_tuple(20,'b'));   // move
  std::tuple<long,char> fourth (third);                   // implicit conversion
  std::tuple<int,char> fifth (10,'a');                    // initialization
  std::tuple<int,char> sixth (std::make_pair(30,'c'));    // from pair / move

  std::cout << "sixth contains: " << std::get<0>(sixth);
  std::cout << " and " << std::get<1>(sixth) << '\n';

  return 0;
}

// tuple assignments
#include <iostream>     // std::cout
#include <utility>      // std::pair
#include <tuple>        // std::tuple, std::make_tuple, std::get

int main ()
{
  std::pair<int,char> mypair (0,' ');

  std::tuple<int,char> a (10,'x');
  std::tuple<long,char> b, c;

  b = a;                                // copy assignment
  c = std::make_tuple (100L,'Y');       // move assignment
  a = c;                                // conversion assignment
  c = std::make_tuple (100,'z');        // conversion / move assignment
  a = mypair;                           // from pair assignment
  a = std::make_pair (2,'b');           // form pair /move assignment

  std::cout << "c contains: " << std::get<0>(c);
  std::cout << " and " << std::get<1>(c) << '\n';

  return 0;
}

//
// tuple_size
#include <iostream>     // std::cout
#include <tuple>        // std::tuple, std::tuple_size

int main ()
{
  std::tuple<int,char,double> mytuple (10,'a',3.14);

  std::cout << "mytuple has ";
  // std::tuple_size<decltype(std::tuple<int> a)>::value ;
  std::cout << std::tuple_size<decltype(mytuple)>::value;
  std::cout << " elements." << '\n';

  return 0;
}

// tuple_element
#include <iostream>     // std::cout
#include <tuple>        // std::tuple, std::make_tuple, std::tuple_element, std::get

int main ()
{
  auto mytuple = std::make_tuple (10,'a');

  std::tuple_element<0,decltype(mytuple)>::type first = std::get<0>(mytuple);
  std::tuple_element<1,decltype(mytuple)>::type second = std::get<1>(mytuple);
  // 官网之后的是'\n'  但是有警告 我就改成"\n"
  std::cout << "mytuple contains: " << first << " and " << second << "\n";

  return 0;
}

--pairs
// pair::pair example
#include <utility>      // std::pair, std::make_pair
#include <string>       // std::string
#include <iostream>     // std::cout

int main () {
  std::pair <std::string,double> product1;                     // default constructor
  std::pair <std::string,double> product2 ("tomatoes",2.30);   // value init
  std::pair <std::string,double> product3 (product2);          // copy constructor

  product1 = std::make_pair(std::string("lightbulbs"),0.99);   // using make_pair (move)

  product2.first = "shoes";                  // the type of first is string
  product2.second = 39.90;                   // the type of second is double

  std::cout << "The price of " << product1.first << " is $" << product1.second << '\n';
  std::cout << "The price of " << product2.first << " is $" << product2.second << '\n';
  std::cout << "The price of " << product3.first << " is $" << product3.second << '\n';
  return 0;
}

// pair::operator= example
#include <utility>      // std::pair, std::make_pair
#include <string>       // std::string
#include <iostream>     // std::cout

int main () {
  std::pair <std::string,int> planet, homeplanet;

  planet = std::make_pair("Earth",6371);

  homeplanet = planet;

  std::cout << "Home planet: " << homeplanet.first << '\n';
  std::cout << "Planet size: " << homeplanet.second << '\n';
  return 0;
}

// make_pair example
#include <utility>      // std::pair
#include <iostream>     // std::cout

int main () {
  std::pair <int,int> foo;
  std::pair <int,int> bar;

  foo = std::make_pair (10,20);
  bar = std::make_pair (10.5,'A'); // ok: implicit conversion from pair<double,char>

  std::cout << "foo: " << foo.first << ", " << foo.second << '\n';
  std::cout << "bar: " << bar.first << ", " << bar.second << '\n';

  return 0;
}


--------------------------map
// constructing maps
#include <iostream>
#include <map>

bool fncomp (char lhs, char rhs) {return lhs<rhs;}

struct classcomp {
  bool operator() (const char& lhs, const char& rhs) const
  {return lhs<rhs;}
};

int main ()
{
  std::map<char,int> first;

  first['a']=10;
  first['b']=30;
  first['c']=50;
  first['d']=70;

  std::map<char,int> second (first.begin(),first.end());

  std::map<char,int> third (second);

  std::map<char,int,classcomp> fourth;                 // class as Compare

  bool(*fn_pt)(char,char) = fncomp;
  std::map<char,int,bool(*)(char,char)> fifth (fn_pt); // function pointer as Compare

  return 0;
}

unorderMap
// map::find
#include <iostream>
#include <map>

int main ()
{
  std::map<char,int> mymap;
  std::map<char,int>::iterator it;

  mymap['a']=50;
  mymap['b']=100;
  mymap['c']=150;
  mymap['d']=200;

  it = mymap.find('b');
  if (it != mymap.end())
    mymap.erase (it);

  // print content:
  std::cout << "elements in mymap:" << '\n';
  std::cout << "a => " << mymap.find('a')->second << '\n';
  std::cout << "c => " << mymap.find('c')->second << '\n';
  std::cout << "d => " << mymap.find('d')->second << '\n';

  return 0;
}

------------- map insert
#include<map>
#include<utility>
#include<iostream>

int main()
{
        std::map<char, int> mymap;
        //first insert function version(single parameter)
        mymap.insert(std::pair<char, int>('z', 1));
        mymap.insert(std::pair<char, int>('c', 2));
        mymap.insert(std::pair<char, int>('w', 3));

        std::pair<std::map<char, int>::iterator, bool> ret;
        ret = mymap.insert(std::pair<char, int>('z', 4));
        if(ret.second == false){
                std::cout << "eleent z already existed";
                std::cout << "with a value of " << ret.first->second << "\n";
        }

        //second insert function version (with hint position)
        std::map<char, int>::iterator it = mymap.begin();
        mymap.insert(it, std::pair<char, int>('x', 2));
        mymap.insert(it, std::pair<char, int>('l', 3));

        //third insert function version(range insertion)
        std::map<char, int> anothermap;
        anothermap.insert(mymap.begin(), mymap.find('w'));

        // show content
        for(auto value : mymap)
        {
                std::cout << "mymap key: " << value.first << " value : " << value.second << std::endl;
        }

        //initializar_list
        std::map<char, int> initmap;
        initmap.insert({{'o', 2}, {'p', 3}});

        std::map<char, int> amap({{'1', 1}, {'2', 2}});
        return 0;
}