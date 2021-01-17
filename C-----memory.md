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
int main() {
	//memoryPri();
	//ArrayNew();
	replacementNew();

	return 0;
}