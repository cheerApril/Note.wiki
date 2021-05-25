本文章里面是 https://github.com/xiaoweiChen/CPP-17-STL-cookbook 相应的笔记
1.C++ 17 容器相关特性
	1. 使用结构化绑定来解包绑定的返回值
	结构化绑定以以下方式进行应用：
	auto [var1, var2, ...] = <pair, tuple, struct, or array expression>;
	var1, var2, ...表示一个变量列表，其变量数量必须匹配表达式所对应的结构。
	<pair, tuple, struct, or array expression>必须是下面的其中一种：
	一个std::pair实例。
	一个std::tuple实例。
	一个结构体实例。其所有成员都必须是非静态成员，每个成员以基础类定义。结构体中的第一个声明成员赋予第一个变量的值，第二个声明的编程赋予第二个变量的值，依次类推。
	固定长度的数组。
	auto部分，也就是var的类型，可以是auto,const auto,const auto&和auto&&。
	Note:不仅为了性能，还必须确保在适当的时刻使用引用，尽量减少不必要的副本。
	std::pair<int, int> divide_remainder(int dividend, int divisor) {
		int a = dividend / divisor;
		int b = dividend % divisor;
		std::pair<int, int> result(a, b);
		return result;
	}
	auto [fraction, remainder] = divide_remainder(16, 3);
	2.将变量作用域限制在if和switch区域内
	将变量的生命周期尽可能的限制在指定区域内，是一种非常好的代码风格。有时我们需要在满足某些条件时获得某个值，然后对这个值进行操作。

	为了让这个过程更简单，C++17中为if和switch配备了初始化区域。

	bool conditionA = 10 > 11;
	bool conditionB = 2 > 1;
	if (auto var(22); conditionA) {
		// condition A. var is accessible
		std::cout << "conditionA is true var: " << var << std::endl;
	}
	else {
		// condition B . var is accessible
		std::cout << "conditionB is false var:" << var << std::endl;
	}

	int init_value = 3;
	switch (auto var(init_value); 1) {
	case 1: std::cout << "case 1 var: " << var << std::endl; break;
	case 2: std::cout << "case 2 var: " << var << std::endl; break;
	}

	3.新的括号初始化规则
	C++11引入了新的括号初始化语法{}。其不仅允许集合式初始化，而且还是对常规构造函数的调用。
	遗憾的是，当与auto类型变量结合时，这种方式就很容易出现错误。
	C++17将会增强这一系列初始化规则。本节中，我们将了解到如何使用C++17语法正确的初始化变量。

	std::vector就提供了一个特定的非聚合构造函数，其会使用任意个相同的数值填充vector容器：std::vector<int> v(N, value)。
	当写成std::vector<int> v{N, value}时，就选择使用initializer_list的构造函数进行初始化，
	其会将vector初始化成只有N和value两个元素的变量。这个“陷阱”大家应该都知道。

	{}与()调用构造函数初始化的方式，不同点在于{}没有类型的隐式转换，
	比如int x(1.2);和int x = 1.2;通过静默的对浮点值进行向下取整，然后将其转换为整型，从而将x的值初始化为1。
	相反的，int x{1.2};将会遇到编译错误，初始化列表中的初始值，需要与变量声明的类型完全匹配。

	Note:使用C++11/C++14模式的编译器解决这个问题时，有些编译器会将auto x{123};的类型推导成整型，而另外一些则会推导成 std::initializer_list<int>。
	所以，这里需要特别注意，编写这样的代码，可能会导致有关可移植性的问题！

	5.构造函数自动推导模板的类型
	C++中很多类都需要指定类型，其实这个类型可以从用户所调用的构造函数中推导出来。
	不过，在C++17之前，这是一个未标准化的特性。C++17能让编译器自动的从所调用的构造函数，推导出模板类型。

	template <typename T>
	class addable
	{
	public:
		T val;
		addable(T v) :val{v} {};
		template <typename U>
		T add(U x) const {
			if constexpr (std::is_same < T, std::vector<U>>::value) {
				auto copy(val);
				for (auto& n : copy) {
					n += x;
					std::cout << "vector add n: " << n << std::endl;
				}
				return copy;
			}
			else {
				return val + x;
			}
		}
	};

	int main() {
		addable<int> a(1);
		int c = a.add(2);
		std::cout << "a(1).add(2): " << c << std::endl;
		std::vector<std::string> sv{ "a", "b", "c" };
		addable<std::vector<std::string>> {sv}.add(std::string("z"));
	}

	新特性constexpr-if的工作机制与传统的if-else类似。不同点就在于前者在编译时进行判断，后者在运行时进行判断。

	6.只有头文件的库中启用内联变量
	这种库在声明函数时，始终是内联，C++17中允许声明内联变量。C++17之前只能使用其他变通的方法实现内联变量，新标准的支持让实现只有头文件的库更加的容易。

	对于这样例子，inline关键字就能解决不同的模块中使用同一符号采用不同实现的方式。
	当连接器找到多个具有相同签名的符号时，这些函数定义使用inline进行声明，链接器就会选择首先找到的那个实现，然后认为其他符号使用的是相同的定义。
	所有使用inline定义的符号都是完全相同的，对于开发者来说这应该是常识。
	传统的inline关键字还有另外一种功能。其会告诉编译器，可以通过实现直接放在调用它的地方来消除函数调用的过程。

	7.使用折叠表达式实现辅助函数
	这里只是简单的对参数集进行简单的递归，然后应用二元操作符+将每个参数加在一起。这称为折叠操作。
	C++17中添加了折叠表达式，其能用更少的代码量，达到相同的结果。
	其中有种称为一元折叠的表达式。C++17中的折叠参数包支持如下二元操作符：+ - * / % ^ & | = < > << >> += -= *= /= %= ^= &= |= <<= >>= == != <= >= && || , .* ->*。
	这样的话，在我们的例子中表达式(ts+...)和(...+ts)等价。不过，对于某些其他的例子，这就所有不同了——当...在操作符右侧时，称为有“右折叠”；当...在操作符左侧时，称为”左折叠“。
	我们sum例子中，一元左折叠的扩展表达式为1+(2+(3+(4+5)))，一元右折叠的扩展表达式为(((1+2)+3)+4)+5。根据操作符的使用，我们就能看出差别。当用来进行整数相加，那么就没有区别。
	template <typename ... T>
	auto sum(T ... val) {
		return (val + ...);
	}

	如果在调用sum函数的时候没有传入参数，那么可变参数包中就没有可以被折叠的参数。
	对于大多数操作来说，这将导致错误(对于一些例子来说，可能会是另外一种情况，我们后面就能看到)。
	这时我们就需要决定，这时一个错误，还是返回一个特定的值。如果是特定值，显而易见应该是0。
	template <typename ... T>
	auto sum1(T ... val) {
		return (val + ... + 0);
	}

	template <typename R, typename ... Ts>
	auto matches(const R& range, Ts ...ts) {
		return (std::count(std::begin(range), std::end(range), ts) + ...);
	}

	int main() {
		int sumVal = sum(1, 2, 3, 4, 5);
		printf("sumVal: %d \n", sumVal);
		int sumVal1 = sum1();
		printf("sumVal1: %d \n", sumVal1);

		std::vector<int> v{ 1, 2, 3, 4, 5 };
		std::cout << "matches(v, 2, 5) :" << matches(v, 2, 5) << std::endl;
	}