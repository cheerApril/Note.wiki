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

int main() {
	//memoryPri();
	ArrayNew();
	
	return 0;
}