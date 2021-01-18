#include<iostream>
#include<complex>

// C++ memory primitives
void memoryPri() {
	void* p1 = malloc(512); // 512 bytes
	free(p1);

	std::complex<int>* p2 = new std::complex<int>; // one object
	delete p2;

	void* p3 = ::operator new(512); // 512 bytes
	::operator delete(p3);

	// 分配7个ints
	void* p4 = std::allocator<int>().allocate(7);
	std::allocator<int>().deallocate((int*)p4, 7);

}

// array new 
void ArrayNew() {
	int* a = new int[3];
	
	//delete a;  这种方法是错误的因为这种方法只会调用一次析构函数
	delete[] a; 
}

// placement new placement new 允许我们将object建构于allocated memory中。没有所谓placement delete,因为的placement
// new 根本就没分配memory

#include<string>
void replacementNew() {
	char* buf = new char(sizeof(std::string) * 3);
	std::string* s = new(buf)std::string("H", "1");
	
		
	delete[] buf;

}

// override operator new
namespace test1 {
	class Foo {
	public:
		int _id;
		long _data;
		std::string _str;

	public:
		Foo() : _id(0) {
			std::cout << "default ctor.this=" << this << " id= " << _id << "\n";
		}
		Foo(int i) : _id(i) {
			std::cout << "ctor.this" << this << " id= " << _id << "\n";
		}
		
		~Foo() {
			std::cout << "dctor.this= " << this << " id= " << _id << "\n";
		}

		// virtual 
		/*
			new 对应的函数第一个参数的必须是size_t，其余参数以new所指定的placement arguments 为初值
			出现于new(...)小括号内的就是placement arguments
			delete 跟new的function一定要的对应
		*/
		static void* operator new(size_t size);
		static void* operator new(size_t size, void* start);
		static void* operator new(size_t size, long extra);
		static void operator delete(void* pdead, size_t size);
		static void operator delete(void* pdead, void* start);
		static void operator delete(void* pdead, long extra);
		static void* operator new[](size_t size);
		static void operator delete[](void* pdead, size_t size);
	};

	void* Foo::operator new(size_t size) {
		Foo* p = (Foo*)malloc(size);

		std::cout << "Foo operator new " << "\n";

		return p;
	}

	void* Foo::operator new(size_t size, void* start) {
		return start;
	}

	void* Foo::operator new(size_t size, long extra) {
		return malloc(size + extra);
	}

	void Foo::operator delete(void* pdead, size_t size){
		std::cout << "Foo::operator delete" << "\n";
	}

	void Foo::operator delete(void* pdead, void* start) {
		std::cout << "Foo::operator delete(void* pdead, void* start)" << "\n";
	}

	void Foo::operator delete(void* pdead, long extra) {
		std::cout << "Foo::operator delete(void* pdead, long extra)" << "\n";
	}
	void* Foo::operator new[](size_t size) {
		Foo* p = (Foo*)malloc(size);

		std::cout << "Foo operator new[] " << "\n";

		return p;
	}

	void Foo::operator delete[](void* pdead, size_t size) {
		std::cout << "Foo::operator delete[]" << "\n";
	}

	
	void Test() {
	/*	Foo* p = new Foo();
		delete p;
		Foo* pArray = new Foo[5];
		delete[] pArray;*/


		// global operator new & operator delete
		Foo* p1 = ::new Foo(7);
		::delete p1;
		Foo* pArray1 = new Foo[5];
		::delete[] pArray1;
	}
}


// pre-class allocator -> 内存池管理内存
namespace test2 {
	class Airplane {
	private:
		struct AirplaneRep {
			unsigned long miles;
			char type;
		};

	private:
		union {
			AirplaneRep rep; // 针对使用中的objects
			Airplane* next;  // 针对free list 上的objects
		};

	public:
		unsigned long getMiles() { return rep.miles; }
		char getType() { return rep.type; }
		void set(unsigned long m, char t) {
			rep.miles = m;
			rep.type = t;
		}
	public:
		static void* operator new(size_t size);
		static void operator delete(void* deadObject, size_t size);
	private:
		static const int BLOCK_SIZE;
		static Airplane* headOfFreeList;
	};

	const int Airplane::BLOCK_SIZE = 512;
	Airplane* Airplane::headOfFreeList;

	void* Airplane::operator new(size_t size) {
		// 如果大小有误 转交给::operator new 继承的时候
		if (size != sizeof(Airplane))
			return ::operator new(size);

		Airplane* p = headOfFreeList;
		if (p)
			headOfFreeList = p->next;
		else {
			Airplane* newBlock = static_cast<Airplane*>(::operator new(BLOCK_SIZE * sizeof(Airplane)));

			for (int i = 1; i < BLOCK_SIZE - 1; i++) {
				newBlock[i].next = &newBlock[i + 1];
			}
			newBlock[BLOCK_SIZE - 1].next = 0;

			p = newBlock;
			headOfFreeList = &newBlock[1];
		}
		return p;
	}

	void Airplane::operator delete(void* deadObject, size_t size)
	{
		if (deadObject == 0) return;
		if (size != sizeof(Airplane)) {
			::operator delete(deadObject);
			return;
		}

		Airplane* carcass = static_cast<Airplane*>(deadObject);

		// 交还list
		carcass->next = headOfFreeList;
		headOfFreeList = carcass;
	}

	void Test() {
		std::cout << "sizeof(Airplace)=" << sizeof(Airplane) << std::endl;
		size_t const N = 100;
		Airplane* p[N];
		
		for (int i = 0; i < N; ++i)
			p[i] = new Airplane;

		p[1]->set(2, '2');
		p[3]->set(3, '2');

		for (int i = 0; i < 10; i++)
			std::cout << "p[i] = " << p[i] << std::endl;


		for (int i = 0; i < N; i++)
			delete p[i];
	}
}

int main() {
	//memoryPri();
	//ArrayNew();
	//replacementNew();
	//test1::Test();
	test2::Test();

	return 0;
}