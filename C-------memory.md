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
		static void* operator new(size_t size);
		static void operator delete(void* pdead, size_t size);
		static void* operator new[](size_t size);
		static void operator delete[](void* pdead, size_t size);
	};

	void* Foo::operator new(size_t size) {
		Foo* p = (Foo*)malloc(size);

		std::cout << "Foo operator new " << "\n";

		return p;
	}

	void Foo::operator delete(void* pdead, size_t size){
		std::cout << "Foo::operator delete" << "\n";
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


int main() {
	//memoryPri();
	//ArrayNew();
	//replacementNew();
	test1::Test();

	return 0;
}