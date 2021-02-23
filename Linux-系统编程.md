copy Form:http://www.woojean.com/2017/08/03/Linux-UNIX%E7%B3%BB%E7%BB%9F%E7%BC%96%E7%A8%8B%E6%89%8B%E5%86%8C/

--第二章《基本概念》:
狭义的操作系统(内核)指管理和分配计算机资源(CPU，RAM和设备)的核心层软件。

内核的职责:
	进程调度：Linux属于抢占式多任务操作系统，多任务指多个进程（即运行中的程序）可以同时驻留于内存，且都能获得对CPU的使用权。抢占指一组规则，这组规则控制着哪些进程获得对CPU的使用以及能使用多长时间。	
	内存管理: Linux采用了虚拟内存管理机制，该技术主要有2个优势：（1）不同进程之间、进程与内核之间彼此隔离，因此一个进程无法读取或者修改内核或者其他进程的内存内容；（2）只需将进程的一部分保持在内存中，降低了进程对内存的需求量且还能在RAM中同时加载更多的进程（因而使得在任意时刻CPU都能够有至少一个进程可以执行，从而使得对CPU资源的利用更加充分）。
	提供了文件系统：创建，获取，更新，删除文件
	创建和终止进程；
	对设备的访问:内核既要为程序访问设备提供简化版的标准接口，同时还要仲裁多个进程对同一个设备的访问
	联网: 内核以用户进程的名义收发网络数据;
	提供系统调用应用编程接口(API);
	为每个用户营造一种抽象：虚拟私有计算机（多用户）


内核态和用户态: 现代处理器架构一般允许CPU至少在两种不同状态下运行：用户态、核心态（监管态）。执行硬件指令可使CPU在两种状态间来回切换。与此对应，可将虚拟内存区域划分为用户空间和内核空间部分，在用户态下运行时CPU只能访问用户空间的内存，试图访问内核空间的内存将会引发硬件异常。当运行于内核态时，CPU既能访问用户空间内存，也能访问内核空间内存。仅当处理器在核心态运行时才能执行某些特定操作，比如关闭系统、访问内存管理硬件、IO设备的初始化等等。

信号的传递和进程间通信事件的触发由内核统一协调，对进程而言随时可能发生。进程本身无法创建出新进程，也不能结束自己。进程也不能与计算机外接的输入输出设备直接通信，进程间所有通信都要通过内核提供的通信机制来完成。

shell是一种具有特殊用户的程序，主要用于读取用户输入的命令，并执行相应的程序以响应命令。对UNIX而言shell只是一个用户进程。bash（Bourne again shell）是由GNU项目对Bourne shell的重新实现，是Linux上应用最广泛的shell。

硬链接跟软链接: unix内核维护者一套单根目录结构，这与windows不同，后者的每个磁盘设备都由各自的目录层级。在目录列表中普通链接是内容为"文件名+指针"的一条记录，而符号链接则是经过特殊标记的文件，内容包含了另一文件的名称。在大多数情况下只要系统调用用到了路径名，内核会自动解除该路径名中符号链接的引用，如果符号链接的目标文件自身是另一个符号链接，那么该解析过程会以递归方式重复下去，不过为了应对可能出现的循环引用，内核对解除引用的次数作了限制。正常链接也称为“硬链接”，符号链接也称为“软链接”。


rwx文件跟目录的执行权限效果: 
	也可对目录进程权限设置，但是其意义与普通文件的权限设置不同：
		读权限允许列出目录内容；
		写权限允许对目录的内容进行修改（添加、修改、删除文件名）
		执行权限允许对目录中的文件进行访问（仍需受文件自身访问权限的约束）；


进程的内存布局:
	文本段： 程序的指令；
	数据段： 程序使用的静态变量；
	堆： 程序可从该区域动态分配额外内存；
	栈: 随函数调用，返回而增减的一片内存，用于为局部变量和函数调用链接信息分配存储空间；


可以使用_exit()系统调用或者向进程传递信号来杀死进程，无论通过何种方式退出，进程都会生成”终止状态“，即一个非负小整数，可提父进程的wait()系统调用检查。惯例是0表示成功，非0表示发生错误。


进程的用户和组标识符
	真实用户ID和组ID：进程所属的用户和组；
	有效用户ID和组ID：进程在访问受保护资源时会使用这两个ID来确定访问权限，一般情况下有效ID和相应的真实ID值相同。改变进程的有效ID实际上是一种机制，用来使进程具有其他用户和组的权限；
	补充组ID：用来标识进程所属的额外组；


超级用户: 特权进程指有效用户ID为0（超级用户）的进程，通常由内核所施加的权限限制对此类进程无效。

init进程: 系统启动时内核会创建一个名为init的进程，即所有进程之父,该进程的程序文件为/sbin/init.系统中所有进程不是有init创建就是由其后代创建。init进程的进程号总是1，而且总是以超级用户身份运行。只有关闭系统才能终止该进程。

内存映射 mmap()系统调用会在虚拟地址空间中创建一个新的内存映射。由某一进程所映射的内存可以与其它进程的映射共享，共享实现的方式主要有2种：（1）两个进程都针对某一文件的相同部分加以映射；（2）由fork()创建的子进程从父进程中继承映射。 多个进程共享的内存页面相同时，进程之一对页面的修改其他进程是否可见取决于创建映射时所传入的标志参数。

静态库和共享库 要使用静态库中的函数需要在创建程序的链接命令中指定相应的库，主程序会对静态库中隶属于各目标模块的不同函数加以引用，链接器在解析了引用情况后会从库中抽取所需目标模块的副本将其复制到最终的可执行文件中，即所谓的静态链接。 对于共享库，链接器不会把库中的目标模块复制到可执行文件中，而是在执行文件中写入一条记录以表明可执行文件在运行时需要使用该共享库。一旦在运行时将可执行文件载入内存，动态链接器程序会确保将可执行文件所需的动态库找到。

linux提供了丰富的进程间通信机制:
	信号,也称软件中断;
	管道;
	套接字；
	文件锁定；
	消息队列；
	信号量；
	共享内存；

--第三章<系统编程概念>

无论何时，只要执行了系统调用或者库函数，检查调用的返回状态以确定调用是否成功，这是一条编程铁律。

系统调用是受控的内核入口，系统调用将处理器从用户态切换到核心态，以便CPU访问收保护的内核内存。系统调用的组成是固定的，每个系统调用都由一个唯一的数字来标识。

**执行系统调用发生的步骤:
	1.应用程序通过体哦啊用C语言函数库中的wrapper函数来发起系统调用;
	2.外壳函数将调用参数复制到寄存器；
	3.外壳函数将系统调用的编号复制到特殊的CPU寄存器（%eax）中，方便内核区分是哪一个系统调用;
	4.外壳函数执行一条中断机器指令，引发处理器从用户态切换到核心态，并执行系统中断的中断矢量所指向的代码;
	5.为响应中断内核会调用system_call()例程来处理本次中断，包括检验系统调用编号的有效性、发现并调用相应系统调用的服务例程并获取执行结果、从内核栈中恢复各寄存器值并将系统调用返回值置于栈中、返回至外壳函数同时将处理器切换回用户态；
	6.若系统调用服务例程的返回值表明调用有误，外壳函数会使用该值来设置全局变量errno，然后外壳函数会返回到调用程序；

与用户空间的函数调用相比哪怕是最简单的系统调用都会产生显著的开销，因为为了执行系统调用系统需要临时性地切换到核心态。此外内核还需要验证系统调用的参数，用户内存和内核内存之间也有数据需要传递。

--第四章<文件I/O: 通用的I/O模型>

文件描述符用于表示的所有类型的已经打开的文件，包括管道，FIFO，socket，终端，设备和普通文件。

文件I/O操作的4个主要系统调用:
	fd = open(pathname, flags, mode) // 如果pathname是一个符号链接，会对其进行解引用
	numread = read(fd, buffer, count)
	numwritten = write(fd, buffer, count)
	status = close(fd)

在使用open（）系统调用创建新文件时，新建文件的访问权限不仅仅依赖于参数mode,而且受到进程umask值和(可能存在的)父目录的默认访问控制列表的影响。

一次read()调用所读取的字节数可以小于请求的字节数，对于普通文件而言这有可能是因为当前读取位置靠近文件尾部。例如默认情况下从终端读取字符，一旦遇到换行符（\n），read()调用就会结束。

对磁盘文件执行I/O操作时，write（）调用成功并不能保证数据已经写入磁盘，因为为了减少磁盘活动量和加快write调用，内核会缓存磁盘的I/O操作。

文件描述符属于有限资源，因此文件描述符关闭失败可能会导致一个进程将文件描述符资源消耗殆尽。

当进程终止时会自动关闭其已打开的所有文件描述符。

对于每个打开的文件，系统内核会记录其当前的文件偏移量，即下一个read()和write()操作的起始位置。

lseek()调用只是调整内核中与文件描述符相关的文件偏移量记录，并没有引起任何对物理设备的访问。

不能将lseek()应用于管道、socket、终端等。

文件空洞:  write()函数可以在文件结尾后的任意位置写入数据。从文件结尾后到新写入数据间的这段空间称为文件空洞。 从编程角度看文件空洞是存在字节的，读取空洞及那个返回以0填充的缓冲区。然而文件空洞不占用任何磁盘空间，直到后续某个时刻在
文件空洞中写入数据，文件系统才会为其分配磁盘块。 空洞的存在意味着一个文件名义上的大小可能要比其占用的磁盘存储空间要大。向空洞中写入字节，内核需要为其分配存储单元。


--第五章<深入探讨文件I/O>
https://blog.csdn.net/qq_28114615/article/details/94590598?utm_medium=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-3.control&depth_1-utm_source=distribute.pc_relevant.none-task-blog-BlogCommendFromMachineLearnPai2-3.control

Linux一切皆文件.

在内核中每一个打开的问价你都需要三种数据结构来维护。
根据文中内容，这三种数据结构分别为：

1. 每个进程对应一张打开文件描述符表，这是进程级数据结构，也就是每个进程都各有这样一个数据结构；
2. 内核维持一张打开文件表，文件表由多个文件表项组成，这是系统级数据结构，也就是说这样的数据结构是针对于整个内核而言的，每个进程都可共享的；
3. 每个打开的文件对应一个inode节点数据结构，由于这是每一个打开文件与之对应的，因此这也是一个系统级数据结构，存在与内核中，非进程所独有。

打开文件描述符号，文件表项和i_node结点关系要看下图

对于每个进程内核都提供了一个特殊虚拟目录/dev/fd,该目录包含/dev/fd/n形式的文件名，其中n是进程中打开的文件描述服相应的编号。例如/dev/fd/0就对应与进程的标准输入。


--第六章<进程>

程序是包含一系列信息的文件，这些信息描述了如何在运行时创建一个进程，主要包括以下内容:
	二进程格式标识：用于描述其他可执行文件格式的元信息；
	机器语言指令: 对程序算法进行编码
	程序入口地址： 标识程序开始执行时的起始指令位置；
	数据: 变量初始值和字面常量；
	符号表及重定位表： 描述程序重函数和变量的位置以及名称；
	共享表和动态链接信息；

进程时由内核定义的抽象实体，并为该实体分配用以执行程序的各项系统资源。

从内核角度看，进程由用户空间和一系列内核数据结构组成，其中用户内存空间包含了程序代码以及代码所使用的变量， 而内核数据结构则用于维护进程状态信息。记录在内核数据结构中的信息包括许多与进程相关的标识号、虚拟内存表、打开的文件描述符表、信号传递及处理的有关信息、进程资源使用及限制、当前工作目录和大量的其他信息。

使用pstree命令可以查看系统当前的进程家族树。

如果子进程的父进程终止，则子进程就会变成孤儿，init进程随即会收养该进程，该子进程随后对getpid()的调用将返回1.

每个进程所分配的内存由很多部分组成，通常称之为段（segment）:
	文本段: 程序的机器语言指令，具有只读属性，可以被运行统一程序的所有进程共享；
	初始化数据段：显示初始化的全局变量和静态变量，当程序加载到内存时从可执行文件中读取这些变量的值
	未初始化数据段(BSS段): 未进行显示初始化的全局变量和静态变量，程序启动之前系统会将本段内的所有内存初始化为0;
	栈: 是一个动态增长和收缩的段，由栈帧组成，系统会为每个当前调用的函数分配一个栈帧，其中存储了函数的局部变量，实参，返回值；
	堆: 在运行时动态进行内存分配的一块区域；（堆的顶端成为program break）


在Linux/x86-32中典型的进程内存结构： 看图	

大多数程序都展现了两种类型的局部性:
	空间局部性: 程序倾向于访问在最近访问过的内存地址附近的内存；（指令是顺序执行的，且有时会按顺序处理数据结构）
	时间局部性: 程序倾向于在不久的将来再次访问最近刚访问过的内存地址；(循坏)


《 虚拟内存 》------------start：
https://blog.csdn.net/qq_38410730/article/details/81036768?ops_request_misc=%257B%2522request%255Fid%2522%253A%2522160705350119724818040227%2522%252C%2522scm%2522%253A%252220140713.130102334..%2522%257D&request_id=160705350119724818040227&biz_id=0&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduend~default-3-81036768.first_rank_v2_pc_rank_v29&utm_term=linux%20%E8%99%9A%E6%8B%9F%E5%86%85%E5%AD%98&spm=1018.2118.3001.4449

32位/64位操作系统:
	32位操作系统针对的32位的CPU设计。CPU内部寄存器和寻址总线是32位，指令集可以运行32位数据指令，也就是说一次可以提取32位数据（4个字节，32bit = 4 Byte）。 32位CPU有4G的寻址空间。

总所周知, 为了对内存中的存储单元进行识别，内存中的每一个存储单元都必须有一个确切的地址。而一台计算机的处理器能访问多大的内存空间就取决于处理器的程序计数器，该计数器的字长越大，能访问的空间就越大。

实践和研究都证明： 一个应用程序总是逐段被运行的，而且在一段时间内会稳定运行在某一段程序里。
这也就出现了一个方法：如下图所示，把要运行的那一段程序自辅存复制到内存中来运行，而其他暂时不运行的程序段就让它仍然留在辅存。

定义：在计算机技术中，把内存中的程序段复制回辅存的做法叫做“换出”，而吧辅存中程序段映射到内存的做法叫做"换入"。经过不断有目的的换入和换出，处理器就可以运行一个大于实际物理内存的应用程序了。或者说，处理器似乎是拥有了一个大于实际物理内存的内存空间。于是，这个存储空间叫做虚拟内存空间，而把真正的内存叫做实际物理内存，或简称为物理内存。

可见，如果一个系统采用了虚拟内存技术，那么它就存在着两个内存空间：虚拟内存空间和物理内存空间。虚拟内存空间中的地址叫做“虚拟地址”；而实际物理内存空间中的地址叫做“实际物理地址”或“物理地址”。处理器运算器和应用程序设计人员看到的只是虚拟内存空间和虚拟地址，而处理器片外的地址总线看到的只是物理地址空间和物理地址。

Linux的虚拟内存技术:
	以存储单元为单位来管理显然不现实，因此Linux吧虚存空间分成了若干个大小相等的存储分区，Linux把这样的分区叫做页。为了换入，换出的方便，物理内存也就按大小分成若干块。由于物理内存中的块空间是用来容纳虚存页的容器，所以物理内存中的块叫做页框。

	处理器遇到的地址都是虚拟地址。虚拟地址和物理地址都分成页码（页框码）和偏移值两部分。在由虚拟地址转化成物理地址的过程中，偏移值不变。而页码和页框码之间的映射就在一个映射记录表——页表中。

	请页与交换:
		虚存页面与物理页框的映射叫做页面的加载

		当处理器试图访问一个虚存页面时，首先到页表中去查询该页是否已映射到物理页框中，并记录在页表中。
			如果在，则MMU会把页码转换成页框码，并加上虚拟地址提供的页内偏移量形成物理地址后去访问物理内存；
			如果不在，则意味着该虚存页面还没有被载入内存，这时MMU就会通知操作系统：发生了一个页面访问错误（页面错误），

		接下来系统会启动所谓的“请页”机制，即调用相应的系统操作函数，判断该虚拟地址是否为有效地址。
			如果是有效的地址，就从虚拟内存中将该地址指向的页面读入到内存中的一个空闲页框中，并在页表中添加上相对应的表项，最后处理器将从发生页面错误的地方重新开始运行；
			如果是无效的地址，则表明进程在试图访问一个不存在的虚拟地址，此时操作系统将终止此次访问。

		当然，也存在这样的情况：在请页成功之后，内存中已没有空闲物理页框了。这是，系统必须启动所谓地“交换”机制，即调用相应的内核操作函数，在物理页框中寻找一个当前不再使用或者近期可能不会用到的页面所占据的页框。找到后，就把其中的页移出，以装载新的页面。对移出页面根据两种情况来处理：如果该页未被修改过，则删除它；如果该页曾经被修改过，则系统必须将该页写回辅存。

		多级页表: 页表时操作系统创建的用于内存管理的表格。因此，一个程序在运行时候，其页表也要存放到内存空间。如果一个程序只需要一个页表，则不会有什么问题。但如果，程序的虚拟空间很大的化，就会出现一个比较大的问题
		最好对页表也进行分页存储，在程序运行时只把需要的页复制到内存，而暂时不需要的页就让它留在辅存中。为了管理这些页表页，还要建立一个记录页表页首地址的页目录表，于是单级页表就变成了二级页表

《 虚拟内存 》------------end

每个用户栈主要包含如下信息:
	函数的实参，局部变量，函数在返回时会自动销毁这些变量；
	函数的调用的链接信息: 每个函数调用另一个函数时，会在被调用函数的栈帧中保存寄存器的副本，以便函数返回时能够为函数调用者及那个寄存器恢复原样。


----- 第八章《用户和组》
用户可以隶属于一个或多个组，每个文件都属于某个特定的用户和组，而每个进程也拥有相应的用户ID和组ID，这就决定了进程的所有者以及进程访问文件时所拥有的权限

----- 第九章《进程凭证》
实际用户ID和实际组ID确定了进程所属的用户和组。当进程尝试执行各种操作(即系统调用)时，将结合有效用户ID，有效组ID，连同辅助组ID一起确定授予进程的权限。

有效用户ID为0的进程属于特权级进程，对该进程发起的各种系统调用可免于接受通常所要经历的诸多权限检查。


---- 第十章<时间>
进程时间是进程创建后使用的CPU时间数量,内核把CPU时间分为两部分:
	用户CPU时间是在用户模式下执行所花费的时间数量，对于进程来说是它已经得到的CPU时间；
	系统CPU时间是在内核模式中执行所花费的时间数量，是内核用于执行系统调用或代表程序执行其它任务的时间；

	在执行shell程序时加上time命令，将获得这两个部分的时间。

---- 第十二章《系统和进程信息》
为了提供更为简便的方法来访问内核信息，许多现代UNIX实现都提供了一个/proc虚拟文件系统，其中包含了用于展示各类内核信息的文件，并允许进程通过常规文件I/O系统调用来方便地读取，直至修改。

---- 第十三章<文件I/O缓冲>

read()和write()系统调用在操作磁盘文件时不会直接发起磁盘访问，而是仅仅在用户空间缓冲区与内核缓冲区高速缓存之间复制数据。例如：
write()随即返回。在后续的某个时刻内核会将其缓冲区中的数据写入（刷新至）磁盘，因此可以说系统调用与磁盘操作并不同步。如果在此期间另一进程试图读取文件的这几个字节，内核将自动从缓冲区高速缓存中提供这些数据，而不是从文件中（读取过期的内容）。

总之，如果与文件发生大量的数据传输，通过采用大块空间缓冲数据，以及执行更少的系统调用，可以极大地提高I/O性能。（同样是往磁盘写入1000个字节，每次写1个字节肯定不如一次写1000个字节）

Linux允许应用程序在执行磁盘I/O时绕过缓冲区高速缓存，从用户空间直接将数据传递到文件或者磁盘设备，称为直接I/O或者裸I/O.对于大多数应用而言，使用直接I/O可能会大大降低性能。直接I/O只适用与有特定I/O需求的应用。

---- 第十四章<系统编程概念>
在内核中每种设备类型都有与之相对应的设备驱动程序，用来处理设备的所有I/O请求。 每个设备驱动程序所提供的接口一致，从而隐藏了每个设备在操作方面的差异，满足了I/O操作的通用性。

可将设备划分为一下两种类型:
	字符设备: 基于每个字符来处理数据，终端和键盘都属于字符型设备；
	块设备: 每次处理一块数据，块的大小取决于设备类型，但通常为512字节的倍数。磁盘和磁带设备都属于块设备。

文件系统是对常规文件和目录的组织集合，Linux的强项之一便是支持种类繁多的文件系统。

文件系统由以下及部分组成:
	引导块：不为文件系统所用，只是包含用来引导操作系统的信息；
	超级块：包含与文件系统有关的参数信息，比如i节点表容量、文件系统中逻辑块的大小等等；
	i节点表：同一文件系统中的每个文件或目录在i节点表中都对应着唯一一条记录，登记了有关文件的各种信息；
	数据块：文件系统的大部分空间都用于存放数据，以构成驻留于文件系统之上的文件和目录； 驻留于同一物理设备上的不同文件系统，其类型、大小及参数设置都可以有所不同，这也是将一块磁盘划分为多个分区的原因之一。



-------------------------------《LINUX系统编程》
------------------------- 系统调用相关API:
-- chapter Two: 文件I/O
open()系统调用
#include<sys/types.h>
#include<sys/stat.h>
#include <fcntl.h>

int open(const char* name, int flags)
int open(const char* name, int flags, mode_t mode)
open()系统调用用于将路径名称name所指定的文件映射至一个文件描述符，并于映射成功后返回该文件描述符。 文件位置会被设为零，而且会根据flags所指定的标志打开该文件以便进行访问
flags参数必须是O_RDONLY, O_WRONLY 或O_RDWR其中之一。这些标志值可分别让所打开的文件用于读取，写入和读写操作
	O_CREAT: 如果name所指定的文件尚不存在，则内核将会创建它；如果该文件已经存在，除非同时指定了O_EXCL，否则此标志将毫无作用。
	O_TRUNC: 如果文件存在，是常规文件，而且所指定的标志允许进行写入操作，则文件将被截短成零长度。对FIFO或终端设备使用O_TRUNC会被忽略。其他类型文件的用法也未被定义，同时指定O_RDONLY与O_TRUNC的用法也未被定义，因为你需要对文件进行写入操作以便截段它。
mode 可用来为新创建的文件设定使用权限。

-- eg:
int fd;
fd = open("/addr", O_WRONLY | O_TRUNC);

if (fd == -1){
	// handle error
}

-- creat()系统调用 -- 确实是create 少了个e
#include<sys/types.h>
#include<sys/stat.h>
#include<fcntl.h>

int creat(const char* name, mode_t mode); ==> open(const char* name, O_WRONLY | O_CREAT | O_TRUNC);

-- eg:
int fd;
fd = creat("fileName", 0644)
// fd = open("fileName", O_WRONLY | O_CREAT | O_TRUNC)
if (fd == -1) {
	// handle error
}

-- 以 read() 进行读取操作
#include<unistd.h>
ssize_t read(int fd, void *buf, size_t len);

#小知识: ssize_t是有符号的整形，size_t是无符号的整形
ssize_t read(int fd, void* buf, size_t len);
每次read() 就会从fd参数所引用文件的当前文件位置读取len个字节到buf. 执行成功后会返回写入buf的字节数目，执行失败时则返回-1并设定errno.
read()的字节数量限制在ssize_t上，ssize_t的最大长度是SSIZE_MAX，所以如果read一个很大的文件的时候可能需要
if(len > SSIZE_MAX)
	len = SSIZE_MAX

-- eg:
unsigned long word;
ssize_t nr;

/* 从'fd'读取字节到'word' */
nr = read(fd, &word, sizeof(unsigned long));
if (nr == -1){
	// handle error
}

read()调用的结果有许多种可能性:
1. 此调用的返回值等于len.所读取的len个字节都存放到buf中。这是预期的结果
2. 此调用的返回值小于len，但是大于0.所读取的字节会被存放到buf中。发生此情况的原因可能是
	A.读取操作进行期间因收到信号而中断，读取操作进行期间发生了一个错误，可供读取的字节数目大于零但小于len
	B.或者读取到len个字节之前先到达文件末端。重新进行read()调用(在buf和len的值根据前一次的进度做过更新的情况下)可把剩余字节读取进剩余缓冲区或指出问题原因。
3. 此调用值返回为0,表示到达EOF(文件末端)。没有数据可读
4. 此调用被阻挡，因为可供读取的数据目前尚未出现。在非阻挡模式中并不会发生此情况。
5. 此调用的返回值为-1，而且errno被设为EINTR.这表示在任何字节被读取之前收到了一个信号。你可以再次进行此调用
6. 此调用的返回值为-1，而且errno被设为EAGAIN.这表示读取操作被阻挡，因为可供读取的数据目前尚未的出现，而且稍后应该再次进行此调用。此情况只发生在非阻挡模式中
7. 此调用的返回值为-1，而且errno被设为EINTR或EAGAIN以外的其他值。这表示一个更严重的错误。

ssize_t ret;
while(len !=0 && (ret = read(fd, buf, len)) != 0)
{
	if (ret == -1){
		if (errno == EINTR)
			continue;
		perror("read");
		break;
	}

	len -= ret;
	buf += ret;
}

-- 以write() 进行写入操作
#include<unistd.h>
ssize_t write(int fd, const void *buf, size_t count);

进行write() 调用，就会从buf开始将count个字节写入fd所指定文件的当前文件位置。如果文件背后的对象不支持查找位置的功能(例如字符设备)，则总是会从头开始写起。
执行成功时，会返回所写入的字节数目，并以同样的方式更新文件位置。发生错误时，会返回-1并且为errno设定适当的值。进行write()调用有可能会返回0这个值，但是这个返回值并没有任何意义，它仅意味着被写入了0个字节。

unsigned long word = 1720;
size_t count;
ssize_t ret;

count = sizeof(word);
ret = write(fd, &word, count);
// write不一定需要跟read一样looper来读取数据，但是也可以looper读取
if(nr == -1)
	/* 错误，检查errno*/
else if(nr != count)
	/* 可能发生错误，但是未设定errno*/

写回(write back)：事实上，如果用户空间应用程序发出write（）系统调用，Linux内核会先进行若干检查，接着将数据复制进缓冲区。稍后， 内核会在后台收集所有"脏"(有数据写入)缓冲区（内容跟相应磁盘块不同的所有缓冲区），
将它们安排成最佳顺序，接着写进磁盘，此过程称为写回,writeback.

-- 同步化I/O
#include<unistd.h>
int fsync(int fd);
调用fsync()可确保文件描述符fd所映射的文件中所有脏数据会被写回磁盘。文件描述符fd必须被打开以备写入。此调用会写回数据和元数据，例如文件创建的时间戳以及inode中所包含的其他属性。此调用会一直等到硬盘汇报数据与元数据已经写回磁盘才返回。

#include<unistd.h>
int fdatasync(int fd)
此系统调用和fsync()的行为一样，但是它只会刷新数据（flush data）。此调用无法保证元数据与磁盘是同步的，因此速度可能会更快。

这两个函数均无法保证包含文件的目录项如果有任何变动都能够与磁盘同步化。这意味着它打开的是一个文件链接，只保证文件数据写入到磁盘。为了确保目录项的任何变动也能够写回磁盘，必须针对目录本身（打开目录以便取得它的文件描述符）调用fsync().

#include<unistd.h>
void sync(void);

此函数不需要参数也没有返回值。它总是能成功并且返回，所有的缓冲区（包括数据和元数据）保证都会写回磁盘。

O_SYNC标志: 将O_SYNC标志位递给open()表示文件的所有I/O都需要同步化。O_SYNC的功能是：每次write() 调用之后以及从调用返回之前隐式调用fsync()。然而，Linux内核所实现的o_SYNC的效率更高一点。
int fd;
fd = open(file, O_WRONLY | O_SYNC);
if (fd == -1) {
	perror("open");
	return -1;
}
读取请求通常需要同步化，否则将无法得知缓冲区中供读取的数据是否正确。然而write()以为内核写回操作等原因不需要同步，从此调用返回与数据是否已提交给磁盘并无关系。O_SYNC标志可用来建立此关系，确保write()调用会执行I/O的同步化。

O_DSYNC标志位: 指定每次写入操作之后只有一般数据需要同步化,不包括元数据。你可以把它想成这会导致每次写入请求之后隐式调用fdatasync().

O_RSYNC标志指定读取请求以及写入请求需要同步化。它必须从O_SYNC或O_DSYNC择一使用。

-- 关闭文件
#include<unistd.h>
int close(int fd);

当从程序用完文件描述符之后，它可以经close() 系统调用取消文件描述符与相关联文件的映射关系,以及让进程与相关联文件分离。

-- eg:
if (close(fd) == -1)
	perror("close"); // 无论汇报的是何种错误，只要文件描述符是有效的，它总是会被关闭，而且相应的数据结构也会被释放。

-- 使用lseek()查找文件位置
lseek()系统调用，通过它可将一个文件描述符的文件位置设定为指定的值。除了改变文件的位置，它不会执行其他动作，也不会启动任何I/O;
#include<sys/types.h>
#include<unistd.h>

off_t lseek(int fd, off_t pos, int origin);
lseek()的行为取决于origin参数，此参数可以是下面的其他值:
SEEK_CUR:
	fd的当前文件位置会被设定为它的当前值加上pos（其值可以是负数，零或正数）。pos的值为零时，返回的是当前文件位置值。
SEEK_END:
	fd的当前文件位置会被设定为它的当前长度加上pos（其值可以是负数，零或正数）。pos的值为零时，返回的是当前文件末端。
SEEK_SET:
	fd的当前文件位置会被设定为pos（其值可以是负数，零或正数）。pos的值为零时，返回的是当前文件开头。

此调用执行成功时,会返回新的文件位置；

-- eg:
off_t ret;
// 设定位置位置到1993
ret = lseek(fd, (off_t)1993, SEEK_SET);
if (ret == (off_t) -1)
	// handle error

ret = lseek(fd, 0, SEEK_END);
// 设置到文件末端
if (ret == (off_t) -1)
	// error

int pos;
// 返回fd的当前文件位置
pos = lseek(fd, 0, SEEK_CUR);
if (pos == (off_t) -1)
	// error
else
	// pos 是fd当前的文件位置


-- 稀疏文件
查找文件末端之后的位置
int ret;
ret = lseek(fd, (off_t) 1688, SEEK_END);
if (ret == (off_t) -1)
	// error

就其本身而言，将文件指针推进到文件末端之后的位置事实上什么也没做--对刚创建的文件位置进行读取操作将返回EOF.然而， 如果随后对此位置进行写入操作，则会在文件的旧长度与新长度之间创建新的空间，而且会以零来填补它。
这个用零填补的空间称为空洞(hole).在UNIX风格的文件系统中，空洞并不占用任何物理磁盘空间。具有空洞的文件称为稀疏文件。稀疏文件可以节省非常可观的空间并增强性能，因为操作空洞并不需要启动任何实体的I/O.

-- 针对特定位置的读取与写入

#define _XOPEN_SOURCE 500 ?
#include <unistd.h>
ssize_t pread(int fd, void* buf, size_t count, off_t pos);
此调用会从文件描述符fd的文件位置pos开始读取count个字节到buf.

#define _XOPEN_SOURCE 500
#include <unistd.h>
ssize_t pwrite(int fd, const void* buf, size_t count, off_t pos);
此调用会将count个字节从buf写入文件描述符fd的文件位置pos;

pread()跟pwrite()与read()跟write()不同点:
1. 这个两个调用更容易使用，特别是在进行需要技巧的操作时， 就是读取相关
2. 它们在完成工作后不会改变文件指针。
3. 它们可以避免lseek()时可能造成的竞争条件。如果有多个线程共享文件描述符，当第一个线程调用lseek()之后，在它进行读取或写入操作之前，同一个程序中的另一个线程可能会改变文件的位置。使用pread()和pwrite()可避免此类竞争条件。

-- 截短文件
下面可以系统调用都会将指定文件截短成len所指定的长度。而且都不会改变当前文件的位置。
#include<unistd.h>
#include<sys/types.h>
int ftruncate(int fd, off_t len);
ftruncate()系统调用可用于处理fd所指定的文件描述符,而且该文件描述符必须被打开以备写入。

#include<unistd.h>
#include<sys/types.h>
int truncate(const char *path, off_t len);
truncate()系统调用可用于操作path所指定的文件，而且该文件必须是可写入的

--eg:
#include<unistd.h>
#include<stdio.h>
int main()
{
	int ret;
	ret = truncate("./priate.txt", 45)
	if (ret == -1)
	{
		perror("truncate");
		return -1;
	}
	return 0;
}

-- 多任务式I/O
多任务式I/O 让一个应用程序可以同时服务多个文件描述符，以及在其中又任何一个就绪可进行读取或写入时收到通知而不会收到阻挡。

select() 系统调用可提供一个可用于实现多任务式同步I/O的机制,调用select()将受到阻挡，必须等到指定的文件描述符就绪可进行I/O，或者等到一个可指定的时间限额过去。
#include<sys/time.h>
#include<sys/types.h>
#include<unistd.h>

int select(int n,
		fd_set *readfds,
		fd_set *writefds,
		fd_set *exceptfds,
		struct timeval *timeout);

#readfds: 用于查看是否额又数据可供读取（读取操作是否可以完成而不会受到阻挡）
#writefds: 用于查看写入操作是否可以完成而不会收到阻挡.
#exceptfds: 用于查看是否有异常发生，或者是否有紧急数据.
n: 第一个参数n等于任何分组中最高编号的文件描述符的值加1. 因此select()调用者负责检查指定的文件描述符是否为最高值，以及将该值加1作为第一个参数
time out: 是一个指向timeval结构的指针，
#include<sys/time.h>
struct timeval {
	long tv_sec; /* seconds 秒*/
	long tv_usec; /* microsecinds 微秒*/ 
}

FD_CLR(int fd, fd_set *set); #可用来从所指定的分组移除一个文件描述符
FD_ISSET(int fd, fd_set *set); #可用来测试某个文件描述符是否为指定分组的一部分
FD_SET(int fd, fd_set *set); #可用来将一个文件描述符来加入指定的分组
FD_ZERO(fd_set *set); #可从特定的分组移除所有的文件描述符

eg: 此范例会等候stdin的输入数据5秒的时间。它只会检查单一文件描述符，因此它所进行的并非多任务式I/O, 但是这样可明确表示此系统调用的用法:

#include<stdio.h>
#include<sys/time.h>
#include<sys/types.h>
#include<unistd.h>

#define TIMEOUT 5 /* select的等候时间，以秒为单位*/
#define BUF_LEN 1024 /*读取缓冲区,以字节为单位*/

int main(void) {
	// 等候时间五秒
	struct timeval tv;
	tv.tv_sec = TIMEOUT;
	tv.tv_usec = 0;

	// 等候stdin的输入数据
	fd_set readfds;
	FD_ZERO(&readfds);
	FD_SET(STDIN_FILENO, &readfds);

	select(m, readfds, NULL, NULL, &tv)
	int ret = select(
		STDIN_FILENO + 1,
		readfds, 
		NULL,
		NULL,
		&tv
	);

	if (ret == -1){
		perror("select");
		return 1;
	}else if (!ret) { // 加了timeOut 返回值是0
		printf("%d seconds elapsed.\n", TIMEOUT);
		return 0;
	}

	if (FD_ISSET(STDIN_FILEFO, &readfds))}{
		char buf[BUF_LEN+1];
		int len;
		len = read(STDIN_FILEFO, buf, BUF_LEN);
		if (len == -1){
			perror("read");
			return 1;
		}
		
		if (len) {
			buf[len] = '\o';
			printf("read: %s\n", buf);
		}

		return 0
	}

	return 1;
}

eg: 休眠500微妙
struct timeval tv;
tv.tv_sec = 0;
tv.tv_usec = 500;
select(0, NULL, NULL, NULL, &tv);

-- pselect: pselect()的结果并不会改变timeout参数的值。因此，后续的调用并不需要重新对参数进初始化。
#define _XOPEN_SOURCE 600
#include<sys/select.h>
int pselect(
	int n,
	fd_set *readfds,
	fd_set *writefds,
	fd_set *exceptfds,
	const struct timespec *timeout,
	const sigset_t *sigmask #增加sigmask参数，其目的是解决等待文件描述符与信号处理之间的竞争关系·
);

timeout: 
#include <sys/time.h>
struct timespec {
	long tv_sec;  //秒
	long tc_nsec;  // 纳秒
}

-- poll() 不同于使用效率低下的三个基于位掩码的文件描述符分组，poll()使用的是nfds个由fds指向的pollfd结构所组成的单一数组。
#include<sys/poll.h>
int poll(struct pollfd *fds, unsigned int nfds, int timeout)

#include<sys/poll.h>
struct pollfd{
	int fd;				/* 文件描述符 */
	short events;		/* 所要查看的事件的位掩码 */
	short revents;		/* 内核返回所目击的事件的位掩码 */
}

timeout（毫秒为单位）: 为非零正整数,用来指定等不到有任何就绪的I/O而要返回之前所需等待的事件。如果为负数就表示无限等待下去，如果为0，表示立即返回以及列出已就绪的可进行I/O的任何文件描述符，但是不会等待任何进一步的事件。

eg:
#define TIMEOUT 5

int main (void)
{
        struct pollfd fds[2];
        int ret;

        // 查看stdin的输入
        fds[0].fd = STDIN_FILENO;
        fds[0].events = POLLIN;


        // 查看stdout 是否可供写入
        fds[1].fd = STDOUT_FILENO;
        fds[1].events = POLLOUT;

        ret = poll(fds, 2, TIMEOUT);
        if (ret == -1)
        {
                perror("poll");
                return 1;
        }

        if (ret == 0){
                printf("%d seconds elapsed.\n", TIMEOUT);
                return 0;
        }

        if (fds[0].revents & POLLIN)
                printf("stdin is readable \n");

        if (fds[1].revents & POLLOUT)
                printf("stdout is writeable\n");

        return 0;
}

---- ppoll()
#define _DNU_SOURCE
#include<sys/poll.h>
int ppoll(struct pollfd* fds,
		nfds_t nfds,
		const struct timespec* timeout,
		const sigset_t* sigmask
	)

<poll() 与 select() 比较>
poll() 优于select()，这主要是因为:
	1.poll() 并不需要用户计算并传递作为参数的最高编号的文件描述符的值加1,
	2.poll() 的效率优于采用最大值的文件描述符的做法。 因为你以select()来查看单一文件描述符的最大值为900--内核必须为每个分组检查900个位的设定状态
	3.select() 的文件描述符分组的大小是固定的。这导致太少了select()可查看的文件描述符数目太少；太大，就会没效率。
	4.select() 会在返回时重新构建文件描述符分组，所以每个随后的调用都要重新初始化。

但是select() 有以下优点:
	1.select()具有可移植性，因为有些Unix系统并不支持poll()
	2.select()提供了较佳的timeout分辨率；可以精确到微妙。

-- 内核的三个主要子系统
1. 虚拟文件系统
	虚拟文件系统(VFS), 是一个抽象机制,它让linux内核在调用文件系统函数以及操作文件系统数据的时候，不需要知道甚至关心所使用的何种文件系统。

2. 页面缓存
	页面缓存是一块内存存储区，用来临时存放最近从磁盘文件系统上访问的数据。
	页面缓存利用了事件局限性的概念, 这是一种引用局部性，是指一个资源被访问后，在不久的将来再次被访问的概率很高，使用内存缓存第一次访问到的数据是值得的，因为这可以避免日后代价昂贵的磁盘访问。

3. 页面写回
	当一个进程送出写入请求时，数据会被复制到一个缓冲区,该缓冲区会被标记成"dirty",这意味这内存中的副本比磁盘上的副本新。接着就会从写入请求返回.如果有另一个写入请求针对相同文件的同一个数据团,则缓冲区
	会被新数据所改变，如果写入请求是针对相同文件的其他地方，则会产生新的缓冲区。


----- 《缓冲式I/O》
块: Linux文件系统是Linux系统的心脏部分，提供了层次结构的目录和文件。文件系统将磁盘空间划分位每1024个字节一组（也有用512字节为一块），称为块。编号从0到整个磁盘的最大块数。
	全部块划分为四个部分，
		块0称为引导块，文件系统不用该块;
		块1称为专用块，专用块含有许多信息，其中有磁盘大小和全部块的其他两部分的大小。
		从块2开始是i节点表，1节点表中含有i节点，表的块数是可变的，
		i节点表之后是空闲存储块（数据存储块），可用于存放文件内容
	文件的逻辑结构和物理结构是十分不同的，逻辑结构是用户敲入cat命令后所看到的文件，用户可得到表示文件内容的字符流。
	物理结构是文件实际上如何存放在磁盘上的存储格式。 当用户存取文件时,Linux文件系统将以正确的顺序取出各块，给用户提供文件的逻辑结构。


 所有的磁盘操作都会按照块来进行，因此，若所送出的I/O要求其对齐块边界为实际块大小的整数倍，则可以优化I/O的性能。
 读取操作需要机型的系统调用次数增加时也会导致性能变差。

-- 标准I/O
标准C链接库所提供的标准I/O链接库(常简写为stdio)会提供一个于平台无关的用户缓冲方案。

文件指针: 标准I/O例程不会直接操作的文件描述符，而会使用它们自己的标识符，称为"文件指针"(file pointer).在C链接库之内，文件指针会映射至一个文件描述符。文件指针会被指示成一个typedef所定义的FILE结构的指针
在标准I/O用于中，一个已打开的文件称为"流"(stream)。流可能会被打开以供读写。

-- 打开文件
#include<stdio.h>
FILE* fopen(cosnt char* path, const char* mode) 此函数会根据指定的模式打开文件path,并将它关联一个新的流。
mode:
	r: 打开文件以备读取.流位于文件开端。
	r+: 打开文件以备读取和写入.流位于文件开端。
	w:打开文件以备写入.如果文件已存在，它会被截断成零长度；如果不存在，则会被创建，流位于文件开端。
	w+:打开文件以备读取和写入.如果文件已存在，它会被截断成零长度；如果不存在，则会被创建，流位于文件开端。
	a:打开文件以备写入并且进入附加模式.如果不存在，则会被创建，流位于文件末端。所写入的数据会被附加到文件末端。
	a+:打开文件以备读取和写入并且进入附加模式.如果不存在，则会被创建，流位于文件末端。所写入的数据会被附加到文件末端。

eg:打开/etc/manifest 以备读取并将它关联到stream;
FILE* stream;
stream = fopen("/etc/manifest", "r")
if(!stream)
	/*handle error*/

-- 经文件描述符打开流
#include <stdio.h>
FILE* fdopen(int fd, const char* mode)
注意！！！: mode应该参数的可能值必须兼容于最初打开文件描述符时所使用的模式。 文件描述符被转换成流后，不应该再直接以文件描述符来进行I/O.文件描述符并未重覆，只是关联到一个新的流，关闭流同时也会关闭文件描述符。

eg:
int main(void){
        FILE* file;
        int fd;

        fd = open("/home/zcw/C++/test.txt", O_RDONLY);
        if(fd == -1)
                perror("open");

        file = fdopen(fd, "r");
        if(!file)
                perror("fdopen");

        printf("open fd \n");

}

-- 关闭流 fclose()
#include<stdio.h>
int fclose(FILE *stream);

任何经缓冲而尚未写入磁盘的文件首先会被刷新(flush)至磁盘。 执行成功，fclose()会返回0;

-- 关闭所有流
fcloseall() 函数用于关闭关联到当前所有进程所有流，包括标准输入，标准输入以及标准错误
#define _GNU_SOURCE
#include <stdio.h>
int fcloseall(void);
关闭之前，所有流会被刷新至磁盘。此函数通常会返回0.

-- 从流中读取分为三种： 注意: 为了从流中读取，必须以设当的模式打开一个输入流，就是w或a除外的任何有效的模式。
-- 1.一次读取一个字符
#include<stdio.h>
int fgetc(FILE* stream); 
此函数会从stream读取下一个字符，把它从unsigned char转型成int并返回。转型的目的时提供足够的空间给end-of-file或错误通知；fgetc()的返回必须存放在int变量中。将它存放在char变量中是一种常见但危险的错误。

将字符放回: 标准I/O 提供了一个函数来将一个字符退回流
#include<stdio.h>
int ungetc(int c, FILE* stream);
调用此函数就可以把c（会被转型成unsigned ）推回stream. 执行成功时会返回c,执行失败时会返回EOF.

--eg:
#include<stdio.h>

int main(void){
        printf("EOF==%d\n", EOF);

        FILE* stream;
        int c;
        stream = fopen("/home/zcw/C++/test.txt", "r");
        if(!stream)
                perror("fopen");

        c = fgetc(stream);
        if(c==EOF)
                perror("fgetc");
        else
                printf("c = %c\n", (char) c);

        c = ungetc(c, stream);
        if(c==EOF)
                perror("ungetc");
        else
                printf("ungetc c= %c\n", (char) c);

        //read again
         c = fgetc(stream);
        if(c==EOF)
                perror("fgetc");
        else
                printf("c = %c\n", (char) c);


}

-- 2. 读取一整行
#include<stdio.h>
char* fgets(char* str, int size, FILE* stream);
此函数会从stream读取size-1个字节并且将结果存在str.

eg:
#include<sys/types.h>
#include<sys/stat.h>
#include<fcntl.h>
#include<stdio.h>
#include<unistd.h>
#include<limits.h> // 它是POSIX行操作接口所能处理的输入行的最大尺寸。 linux的C链接库并无此类类限制--输入行可以是任何尺寸。：
int main()
{
        off_t fileSize;
        FILE* stream;
        int fd;
        char buf[LINE_MAX];

        fd = open("/home/zcw/C++/test.txt", O_RDONLY);
        if(fd == -1)
                perror("open fd error");

        fileSize = lseek(fd, (off_t)0, SEEK_END);
        if (fileSize == (off_t) -1)
                perror("lseek error");

        if ( lseek(fd, (off_t) 0, SEEK_SET) == (off_t) -1 )
                perror("lseek  SEEK_SET error");

        printf("fileSize = %d\n", (int) fileSize);

        stream = fdopen(fd, "r");
        if(!stream)
                perror("fdopen error");

        printf("LINE_MAX = %d\n", LINE_MAX);

        // 注意!!! fgets 读取到一个EOF或一个newline字符后，便会停止读取的动作。
        if(!fgets(buf, LINE_MAX, stream))
                perror("fgets error");

        for(int i = 0; i < (int) fileSize; i++)
                printf("buf[i] = %c\n", buf[i]);

        return 0;
}


--3. 读取二进制数据
#include<stdio.h>
size_t fread(void* buf, size_t size, size_t nr, FILE* stream);
fread() 可从stream将数据读取到buf所指向的缓冲区，所读取的字节数目由size*nr来决定（数据中共有nr个元素, 每个元素具有size个字节）。文件指针会前进实际所读取到字节数。
执行成功时，fread()会返回所读取到的元素数目（而不是字节数目）。执行失败时，它会返回一个小于nr的值，指出发生了错误或EOF。

-- 
因为变量大小，对齐，补白以及字节顺序的不同，一个应用程序缩写如的二进制数据未必可以被不同的应用程序所读取，或者未必可以被不同机器上的相同应用程序所读取。

对齐问题：所有机器架构都会有数据对齐的需求。程序设计者往往会把内存想成一个由字节所构成的数组。然而。我们的处理器对内存进行读写操作时并不会使用字节大小的块。事实上，处理器会使用特定的粒度，例如以2，4
8字节来访问内存。由于每个进程的地址空间均以地址0开始，进程必须从其值为粒度整数倍的地址开始访问。 ！访问未对齐的数据将付出各种代价。这取决于机器的架构
 
---- 和读取操作一样，标准C链接库定义了许多函数用于写入一个已打开的流。
---三种基本的写入操作: 写入单一字符，写入一个字符串，以及写入二进制数据。

--1. 写入单一字符:
#include<stdio.h>
int fputc(int c, FILE* stream);
fputc()函数会将参数c(转型成unsighed char)写入stream所指向的流。执行成功时，它会返回c;执行失败时，它会返回EOF并且为errno设定适当的值。
#include<stdio.h>

int main()
{
        FILE* stream;
        stream = fopen("/home/zcw/C++/test.txt", "w");
        if(!stream)
                perror("fopen error");

        if(!fputc('a', stream))
                perror("fputc error");


        return 0;
}

--2. 写入一个字符串
#include<stdio.h>
int fputs(cosnt char* str, FILE* stream);
函数fputs() 可用于将一个字符串写入所指定的流，fputs()会将参数str所指以null分隔的字符串全都写入参数stream所指向的流。 
执行成功时,fputs()会返回一个非负值;执行失败时，它会返回EOF.

eg:
#include<stdio.h>

int main()
{
        FILE* stream;
        int ret;
        stream = fopen("/home/zcw/C++/test.txt", "a");
        if(!stream)
                perror("fopen error");
        
        ret = fputs("hello cheer, nice to meet you\n", stream);
        if(!ret)
                perror("fputs error");

        // flush dirty data
        ret = fclose(stream);
        if(ret == EOF)
                perror("fclose error");

}

-- 3.写入二进制数据
#include<stdio.h>
size_t fwrite(void* buf, size_t size, size_t nr, FILE* stream);
fwrite()可将参数buf所指向的数据写入参数的stream所指向的流，所写入的字节数目由size*nr来决定(数据中共有nr个元素，每个元素由size个字节)。文件指针会前进实际所写入的字节数目。
执行成功时，fwrite()会返回所写入的元素数目（而不是字节数目）;执行失败时，它会返回一个小于nr的值，指出发生了错误。

--------- 使用缓冲式I/O的简单程序 
-- 此外，请牢记，因为变量太少，对齐等差异，一个应用程序所写入的二进制数据未必可以被其他应用程序读取。也就是说，不同应用程序甚至不同机器上的相同的应用程序，未必能够正确读回fwrite()所写入的数据。
#include<stdio.h>

int main(){
        FILE *in, *out;
        struct pirate {
                char name[100]; //真实姓名
                unsigned long booty; // 以英镑为单位
                unsigned int beard_len; // 以英寸为单位
        } p, black_beard = {"Edward Teach", 100 , 10000};

        out = fopen("data", "w");
        if(!out)
        {
                perror("fopen out error");
                return 1;
        }

        if(!fwrite(&black_beard, sizeof(struct pirate), 1, out))
        {
                perror("fwrite error");
                return 1;

        }

        // fclose 失败的时候返回0
        if(fclose(out)){
                perror("fclose out error");
                return 1;
        }

        in = fopen("data", "r");
        if(!in){
                perror("fopen in error");
                return 1;
        }

        if(!fread(&p, sizeof(struct pirate), 1, in)){
                perror("fread error");
                return 1;
        }

        if(fclose(in)){
                perror("fclose in error");
                return 1;
        }

        printf("name = %s, booty = %lu, beard_len = %u \n", p.name, p.booty, p.beard_len);


        return 0;
}

-- 查找一个流
#include<stdio.h>
int fseek(FILE* stream, long offset, int whence);
whence:
如果whence的值被设为SEEK_SET, 则文件位置会被设成offset;
如果whence的值被设为SEEK_CUR, 则文件位置会被设成当前位置加上offset;
如果whence的值被设为SEEK_END, 则文件位置会被设成文件末端加上offset.
执行成功时，fseek()会返回0，清楚EOF指示器并取消ungetc()所造成的影响（如果有的话）； 发生错误时，它会返回-1 并且将errno设定为适当的值。

#include<stdio.h>
int fsetpos(FILE* stream, fpos_t* pos);
此函数会将stream的流位置设成pos，它的功能如同将whence参数设为SEEK_SET的fseek(). 执行成功时，它会返回0; 否则，它会返回-1并且将errno设定成适当的值。
！！ 之所以提供此函数, 只是因为的其他(非Unix)的平台具有复杂的数据类型可以表示流的位置。在其他平台上，如果C的long数据类型不够使用，此函数是将流位置设成任意值的唯一方法。如果想让你的Linux应用程序
移植到所有可能的平台上， 就不应该让它们使用此接口。

#include<stdio.h>
void rewind(FILE* stream);
会将位置重新定成流的开头。注意， rewind()没有返回值，因此无法直接传达错误的情况。想要确定发生错误的调用者，调用此函数之前应该先清除errno,以便事后检查变量是否为非零值。
error = 0;
rewind(stream);
if(errno)
	//handle error

-- 取得当前流位置
#include<stdio.h>
long ftell(FILE* stream);
执行成功，返回stream的当前流位置;执行错误时，它会返回-1并且将errno设定为适当的值。

#include<stdioh.h>
int fgetpos(FILE* stream, fpos_t* pos);
执行成功时，fgetpos()会返回0并且将stream的当前流位置放于pos; 执行失败时,它会返回-1 并且将errno设定成适当的值。

-- 刷新一个流:
#inclde<stdio.h>
int fflush(FILE* stream)
用于将用户缓冲区写出到内核，以确保经write()写入至流所有数据可以被刷新
如果stream为NULL, 则进程中所打开的所有输入流均会被刷新。执行成功时，fflush会返回0;执行失败时，它会返回EOF并且将errno设定成适当的值。

fflush()仅会将用户缓冲式数据写出值内核缓冲区。如果不使用用户缓冲机制而直接使用write()，效果是一样的。这并不会保证数据会被实际提交给任何存储媒介。最有可能的做法是，你会想再调用fflush()之后紧接着调用fsync(); 
也就是先将用户缓冲区写出至内核，再将内核的缓冲区写出至磁盘。

-- 错误与EOF
有些标准I/O接口，无法有效地将执行失败的情况传达给调用者，因为它们没有提供任何机制用于区分错误与EOF。

#include<stdio.h>
int ferror(FILE* stream);
用于测试stream之上是否设定了错误指示器, 错误指示器由其他标准I/O接口所设定，用于反映错误状态。如果设定了指示器，则此函数会返回一个非零值，否则返回0

#include<stdio.h>
int feof(FILE* stream);
用于测试stream之上是否设定了EOF指示器，EOF由其他标准I/O接口所设定，于反映文件的末端。如果设定了指示器，则此函数会返回一个非零值，否则返回0

#include<stdio.h>
void clearerr(FILE* stream)
用于清除stream之上的错误与EOF指示器。此函数没有返回值，而且也不会失败。你应该再检查错误与EOF指示器之后调用clearerr(), 因为你无法在是否挽回被清除的指示器。

eg:
#include<stdio.h>
int main()
{
        FILE* stream;
        stream = fopen("data", "w");
        if(!stream){
                perror("fopen error");
                return 1;
        }

        if(ferror(stream))
                printf("stream set error \n ");

        if(feof(stream))
                printf("stream set EOF\n");

        clearerr(stream);

        if(ferror(stream))
                printf("stream set error \n ");

        if(feof(stream))
                printf("stream set EOF\n");

        return 0;
}


-- 取得相应的文件描述符
#include<stdio.h>
int fileno(FILE* stream)
可以用此函数获得支持流的文件描述符fd, 执行成功时，fileno()会返回与stream相关联的文件描述符；执行失败时，它会返回-1.

-- 控制与缓冲机制
标准I/O链接库实现了三种用户缓冲机制，并且提供了一个接口让开发者可以控制缓冲区的类型和大小。
#include<stdio.h>
int setvbuf(FILE* stream, char* buf, int mode, size_t size);

mode:
	_IONBF（未经缓冲）：
		未执行用户缓冲机制。数据会被直接提交给内核。由于这是执行用户缓冲机制的对立面，所以不常被用到。标准错误在默认情况下是未经缓冲的。
	_IOLBF (经行缓冲):
		所执行的缓冲机制以行为基础。每遇到一个newline字符，缓冲区就会被提交给内存。行缓冲机制适用于输出至屏幕的流。
	_IOFBF(经块缓冲)：
		所执行的缓冲机制以块为基础。适用于文件。

_IONBF(在此情况下会忽略buf与size)除外，buf会指向一个大小为size字节的缓冲区，而标准I/O将以此作为特定流的缓冲区。如果buf的值为NULL,则glibc会自动分配一个缓冲区。

！！！如果提供了缓冲区,关闭流的当时它必须存在。


-- 线程安全
标准I/O, 本来就具备线程安全。在内部，它们会关联到一个锁(lock)以及一个锁定行数（lock count）,而且每个已打开流会被关联到一个拥有线程(owning thread).任何线程在发出任何I/O请求之前必须先取得"锁"，成为拥有线程。

#include<stdio.h>
void flockfile(FILE* stream)；
会等到stream不再被锁定后取得流的锁，递增锁定计数，成为流的拥有线程，然后返回。

#include<stdio.h>
void funlockfile(FILE* stream);
如果锁定计数变为零，当前线程会放弃流的所有权，另一个线程则可以取得该流的锁。

#include<stdio.h>
int ftrylockfile(FILE* stream);
ftrylockfile()函数是flockfile的不受阻挡的版本: 如果stream目前已被锁定，则ftrylockfile()什么事也不会做，而立即返回一个非零值。如果stream目前未被锁定，则它会取得流的锁，递增锁定计数，成为stream拥有者,然后返回0.

--eg:
#include<stdio.h>

int main()
{

        FILE* stream;
        stream = fopen("test.txt", "w");

        if(!stream){
                perror("fopen error");
                return 1;
        }

        flockfile(stream);

        fputs("List of treasure\n", stream);
        fputs(" (1) 500 gold coins \n", stream);
        fputs(" (2) Wonderfully ornate dishware\n", stream);

        funlockfile(stream);

        return 0;
}

-- 不会锁定的流操作
#define _GNU_SOURCE
#include <stdio.h>

int fgetc_unlocked(FILE* stream);
char* fgets_unlocked(char* str, int size, FILE* stream);
size_t fread_unlocked(void* buf, size_t size, size_t nr, FILE* stream);
int fputc_unlocked(int c, FILE* stream);
int fputs_unlocked(cosnt char* str, FILE* stream);
size_t fwrite_unlocked(void* buf, size_t size, size_t nr, FILE* stream);
int fflush_unlocked(FILE* stream)
int ferror_unlocked(FILE* stream);
int feof_unlocked(FILE* stream);
void clearerr_unlocked(FILE* stream)
int fileno_unlocked(FILE* stream)

-- 标准I/O的缺陷
标准I/O最大的问题在于性能收到两次复制的影响。读取数据时，标准I/O会对内核进行read()系统调用，从内核复制数据到标准I/o缓冲区。如果有一个应用程序接着通过标准I/O送出一个读取请求，则数据又会被复制一次，这次会从标准I/O缓冲区被
复制到锁提供的缓冲区。 写入请求则会逆向运作。

一种实现可避免两次复制，方法是由每个读取请求返回一个指针指向标准I/O缓冲区。于是可以直接读取标准I/O缓冲区里面的数据，而不需要额外的复制动作。


---- 第四章<高级文件I/O>
--分散-聚集I/OL
	让单一调用可以同时对多个缓冲区进行数据的读取或写入操作。可用于将各个数据结构的字段聚集成单次I/O操作。
	这种方式的输入和输出又称为向量I/O

	1. 分散-聚集I/O有以下的优点:
		A. 更自然的I/O操作；如果你的数据原本就是分段的(segmented),例如头文件中的预定义的字段，向量I/O可对其进行直观操作
		B. 效率: 单次向量I/O操作可以取代多次线性I/O操作。
		C. 性能: 比较于线性I/O的实现，向量I/O的实现除了可以减少系统调用的次数，还可以经内部的优化提供性能的改善。
		D. 原子性: 不同于多次线性I/O操作，一个进程可以执行单词向量I/O操作，不会有与另一个进程的操作交叉在一起的风险。

	2. 方法
		#include<sys/uio.h>
			ssize_t readv(int fd, const struct iovec* iov, int count);
		readv()函数会把count个段从文件描述符fd读进iov所描述的缓冲区。

		#include<sys/uio.h>
			ssize_t writev(int fd, const struce iovec* iov, int count);
		writev函数最多把count个字段从iov所描述的缓冲区写入至文件描述符fd;

		每个iovec结构可用来描述一个独立的缓冲区。这又成为一个段
		#include<sys/uio.h>
		struct iovec{
			void *iov_base;	// pointer to start of buffer
			size_t iov_len; // size of buffer in bytes
		}
		一组段又称为向量.向量里的每个段描述了内存中应该读取或写入缓冲区的地址和长度。readv()函数在着手处理下一个缓冲区之前，会先填满当前长度iov_len个字节的缓冲区。writev()函数在着手于处理下一个缓冲区之前，通常会先把
		iov_len个字节全部写出。这两个函数总是会依次操作各个段，从iov[0]开始，然后是iov[1]等等，直到iov[count-1].

	3. 返回值
		执行成功，readv()和writev()会分别返回所读取或写入的字节数目。此数目应该是count个iov_len值的总和。
		发生错误时，系统调用会返回-1并且将errno设定成适当的值。这个两个系统调用可以体验read()和write()系统调用可能遇到的任何错误，而且会在收到此类错误时设定相同的errno代码。此外，标准还定义了两种其他的错误状态。
			A. 因为返回值类型为ssize_t，如果count个iov_len的值的总和大于SSIZE_MAX,则数据将不会被传送的，此时会返回-1并且将errno设定成EINVAL.
			B. POSIX规定count必须大于零以及小于或等于IOV_MAX, 此项限制定义于<limits.h>。 在Linux中，IOV_MAX目前是1024.
				如果count为0，这两个系统调用会返回0. 如果count大于IOV_MAX，则数据将不会被传送，此时会返回-1并且将errno设定为EINVAL.

	4. 优化count
		向量I/O操作期间，Linux内核必须分配内部的数据结构以表示每个区段。一般情况下，这种分配是动态进行，而且以count参数的大小为基础。然后如果count的值够小，不需要动态的分配段，则可以进行优化。于是Linux内核会在它
		所使用堆段上为段创建一个小型的数组，因此性能多少会有一点改善。此优化的阈值目前是8（2021 年不知道是什么）

	5.eg:
	A. writev()范例程序
		#include<sys/types.h>
		#include<sys/stat.h>
		#include<fcntl.h>
		#include<sys/uio.h>
		#include<unistd.h>
		#include<stdio.h>
		#include<string.h>

		int main(){
		        int fd;
		        struct iovec iov[3];
		        ssize_t nr;
		        char *buf[] = {
		                "hello.\n",
		                "world.\n",
		                "cheer!\n"
		        };

		        fd = open("test.txt", O_WRONLY);
		        if(fd == -1)
		        {
		                perror("open error");
		                return 1;
		        }

		        for(int i = 0; i < 3; i++)
		        {
		                iov[i].iov_base = buf[i];
		                iov[i].iov_len = strlen(buf[i]);
		        }

		        nr = writev(fd, iov, 3);
		        if(nr == -1){
		                perror("writev error");
		                return 1;
		        }

		        printf("writev buf nr = %d\n", nr);

		        if(close(fd))
		        {
		                perror("close error");
		                return 1;
		        }

		        return 0;
		}

		B. readv的实例程序
		#include<sys/types.h>
		#include<sys/stat.h>
		#include<fcntl.h>
		#include<sys/uio.h>
		#include<stdio.h>
		#include<unistd.h>

		int main()
		{
		        int fd;
		        ssize_t nr;
		        struct iovec iov[3];
		        char foo[7], bar[7];

		        fd = open("test.txt", O_RDONLY);
		        if(fd==-1){
		                perror("open err: ");
		                return 1;
		        }

		        iov[0].iov_base = foo;
		        iov[0].iov_len = sizeof(foo);
		        iov[1].iov_base = bar;
		        iov[1].iov_len = sizeof(bar);

		        nr = readv(fd, iov, 2);
		        if(nr == -1)
		        {
		                perror("readv error");
		                return 1;
		        }

		        for(int i = 0; i < 2; i++){
		                printf("%d: %s \n", i, iov[i].iov_base);
		        }

		        if(close(fd)){
		                perror("close error");
		                return 1;
		        }

		        return 0;
		}


--事件轮询接口
	用于改善poll()以及select()系统调用。若单一程序中必须轮询上百个文件描述符，则可以使用事件轮询接口。

	1. epoll() 就是让事件监视器的注册与实际的事件监视工作脱钩。一个系统调用用于初始化epoll的上下文(context)，另一个系统调用用于将所要查看的文件描述符加入上下文或从上下文中移除文件描述符，第三个系统调用则实际执行事件等待。

	2. 创建一个新的epoll实例
		#include<sys/epoll.h>
		int epoll_create(int size); 
		size参数用于提示内核要监视的文件描述符数目，此值并非最大数目。设定得当将可获得较佳的性能。

		执行成功时，epoll_create()会创建一个新的epoll实例，并且返回一个与实例相关联的文件描述符。发生错误时，此调用会返回-1病区将errno设定成下面的其中一个值:
		EINVAL:
			size参数不是一个正数。
		ENFILE:
			系统已经到达所能打开文件数目的上限。
		ENOMEM:
			可用内存不足以完成此项操作。

		eg:#include<sys/epoll.h>
		#include<stdio.h>
		#include<unistd.h>

		int main(){
		        int epfd;
		        epfd = epoll_create(100);
		        if(epfd == -1)
		        {
		                perror("error");
		                return 1;
		        }

		        printf("epfd = %d \n", epfd);
		        if(close(epfd))
		        {
		                perror("close error");
		                return 1;
		        }
		        return 0;
		}

	3. 控制epoll
		epoll_ctl()系统调用可将文件描述符加入指定的epoll上下文,或者从指定的epoll上下文中移除文件描述符:
		#include<sys/epoll.h>
		int epoll_ctrl(int epfd, int op, int fd, struct epoll_event *event);
			1. 头文件<sys/epoll.h>将epoll_event结构定义成:
				struct epoll_event {
					 uint32_t events;  // epoll 事件
   					 epoll_data data;  // 用户数据
				}

				epoll_event结构中的events字段用于列出在给定文件描述符上要监视那些事件。多个事件值可以使用bitwise-OR(按位OR逻辑运算的方式组合在一起。)
					EPOLLERR: 文件出现了一个错误状态。此事件通常会被监视，即使它未被指定。
					EPOLLET: 文件的监视器启用边缘触发行为。默认行为是电平触发。
					EPOLLHUP: 文件出现了一个挂起状态。此事件通常会被监视，即使它未被指定。
					EPOLLIN: 文件可供读取而且不会遭到阻挡
					EPOLLONESHOT: 一个事件产生与被读取之后，自动停止监视相应的文件。欲重新启用监视功能，必须经EPOLL_CTL_MOD指定一个新的事件掩码。
					EPOLLOUT: 文件可供写入而且不会遭到阻挡
					EPILLPRI: 有紧急(out-of-band)数据可供读取

				data:epoll_event结构中的data字段供用户私人使用。收到请求的事件后，此字段的内容会返回给用户。

				typedef union epoll_data {
				    void *ptr;    // 用户自定义数据的指针
				    int fd;       // 文件描述符
				    uint32_t u32; // 32位整型
				    uint64_t u64; // 64位整型
				} epoll_data_t;

			2. 参数op用于指定如何操作与fd相关联的文件。
				EPOLL_CTL_ADD: 根据event所定义的事件，将特定文件(关联于文件描述符fd)上的一个监视器加入epoll实例（关联于epfd）
				EPOLL_CTL_DEL: 从epoll实例(关联于epfd)移除特定文件(关联于文件描述符fd)上的一个事件监视器。
				EPOLL_CTL_MOD: 以event所指定的新事件来修改fd上的一个现有事件监视器。


		执行成功时，epoll_ctl()会返回0 ;执行失败时，它会返回-1并且将errno设定成下面的其中一个值:
			EBADF: epfd是一个无效的epoll实例，或者fd是一个无效的文件描述符。
			EEXIST: op为EPOLL_CTL_ADD，但是fd已经关联到epfd.
			EINVAL: epfd不是一个epoll实例,epfd如同fd或者op无效。
			ENOENT: op为EPOLL_CTL_MOD或EPOLL_CTL_DEL, 但是fd并未被关联到epfd.
			ENOME: 内存不足以处理此请求
			EPERM: fd不支持epoll.	
		eg:
			#include<sys/types.h>
			#include<sys/stat.h>
			#include<fcntl.h>
			#include<sys/epoll.h>
			#include<unistd.h>
			#include<stdio.h>

			int main(){

			        int fd, epfd, ret;
			        // 注意！！！！！ epoll 不支持普通文件的fd 所以这里其实没撒的调用
			        fd = open("test.txt", O_RDWR);
			        if (fd == -1)
			                perror("open fd error");

			        epfd = epoll_create(1024);
			        if(epfd == -1)
			                perror("epoll_create error");

			        struct epoll_event event;

			        event.data.fd = fd;
			        event.events = EPOLLIN | EPOLLOUT;

			        //根据event所定义的事件，将特定文件(关联于文件描述符fd)上的一个监视器加入epoll实例
			        ret = epoll_ctl(epfd, EPOLL_CTL_ADD, fd, &event);
			        if(ret)
			                perror("epoll_ctrl add error");

			        struct epoll_event event1;
			        event1.data.fd = fd;
			        event1.events = EPOLLIN;

			        // 以event所指定的新事件来修改fd上一个现有事件监视器a
			        ret = epoll_ctl(epfd, EPOLL_CTL_MOD, fd, &event1);
			        if(ret)
			                perror("epoll_ctrl update fd event");

			        struct epoll_event event3;
			        // 从epoll实例(关联于epfd)移除特定文件上的一个事件监视器
			        ret = epoll_ctl(epfd, EPOLL_CTL_DEL, fd, &event3);
			        if(ret)
			                perror("epoll_ctl del fd _event");

			        if(close(fd))
			                perror("open fd close error");

			        if(close(epfd))
			                perror("epoll_Create epfd close error");

			        return 0;
			}

		4. 系统调用epoll_wait() 用于等待与指定epoll实例相关联的文件上的特定事件:
			#include<sys/epoll.h>
			int epoll_wait(int epfd, struct epoll_event *event, int maxevents, int timeout);

			epoll_wait()最多可以与特定epoll实例相关联的文件上的特定事件等待timeout毫秒的时间。执行成功时，events会指向的包含epoll_events结构(用于描述每个事件，最多可以包含maxevents个事件)的内存, 返回值为事件的数目;
			发生错误时，返回值为-1并且会把errno设定成下面的其中一个值: （看文档吧 不想写了）

			timeout: 如果timeout为0，改调用会立即返回，即使尚未出现可用事件，在此情况下会返回0；
					 如果timeout为-1，则该调用会等到事件可用才返回

			eg:
				#include<stdio.h>
				#include<sys/epoll.h>

				#define MAX_EVENTS 64

				int main(){
				        
				        struct epoll_event *events;
				        int nr_events, i, epfd;
				          
				        events = malloc(sizeof(struct epoll_event) * MAX_EVENTS);
				        if(!events)
				        {
				                perror("malloc");
				                return 1;
				        }       

				        // epfd 没有创建出来所以会报错
				        nr_events = epoll_wait(epfd, events, MAX_EVENTS, -1);   
				        if(nr_events)
				        {
				                perror("epoll_wait");
				                free(events);
				                return 1;
				        }

				        for(i = 0; i < nr_events; i++)
				        {
				                printf("event=%ld on fd = %d \n", events[i].events, events[i].data.fd);
				        }
				        
				        free(events);
				        return 0;
				}

		5. 边缘触发事件与电平触发事件， 电平触发是epoll_ctl默认的触发事件

			下面是生产者与消费者之间通过unix管道通信时所发生的事件:
			1. 生产这者将1KB的数据写入管道；
			2. 消费者对管道调用epoll_wait(), 等待管道送来数据并因此而可供读取。

			使用电平触发的事件监视器时，此调用在步骤2时立即会返回，这显示管道已经可供读取。
			使用边缘触发的事件监视器时，此调用会等到步骤1发生之后才返回。也就是说,即使管道在epoll_wait() 被调用时已经可供读取，epoll_wait()也不会返回，除非有数据被写入管道。

--内存映射I/O
	将一个文件映射至内存，让文件的I/O可以通过简单的内存操纵来进行。可用于某些类型的I/O.

	标准文件I/O还有另一个选项，内核提供了一个接口，让应用程序可以将一个文件映射至(map into)内存，这意味着内存上的一个地址与文件中的一个字之间存在一对一的对应关系。于是程序设计者可以直接通过内存来访问文件，如同将数据存放在内存的任何其他块--
	甚至可以让对特定内存区域所进行的写入操作自动映射回磁盘上的文件。

	#include<sys/mman.h>
	void* mmap(void *addr, size_t len, int prot, int flags, int fd, off_t offset);
	调用mmap() 可要求内核将文件描述符fd所代表的对象映射至内存。
	len: 代表对象中有多少个字节将被映射至内存
	offset： 代表从对象中的何处开始映射，
	addr: 参数可用于建议内核，内存中何处是映射文件的理想位置。这只是一个提示，此调用会返回内存中开始进行此项映射的实际地址。
	prot: 参数用于描述关于此项映射你所期望的内存的保护方式
		此参数的至可以是：
			PROT_NONE: 代表此项映射无法被访问
			PROT_READ: 页面可以被读取
			PROT_WRITE: 页面可以被写入
			PROT_EXEC: 页面可以被执行
		注意: 你所期望的内存保存方式不可以与文件的打开模式相冲突。举例来说，如果程序所打开的是只读文件，则不得将prot指定成PROT_WRITE
	flags:  参数用于描述映射的类型以及它有那些行为.此参数的值也可以是下列各值: (按位OR逻辑运算的结果):
		MAP_FIEXD: 要求mmap()将addr视为必要条件，而非仅是一个提示。如果内核无法将映射放在指定的地址上，则此调用会执行失败。
		MAP_PRIVATE: 不与其他进程共享此映射。文件的映射采用的是copy-on-write（写入时才复制）操作方式，因而此进程在内存上所做的任何改变并不会反映在实际的文件中或其他进程的映射中。
		MAP_SHARED: 与映射相同文件的所有其他进程共享此映射。写入此映射等效于写入相应的文件。读取此映射将反映出其他进程所作的改变
	mmap()会返回映射的位置；执行失败时，它会返回MAP_FAILED并且将errno设定成设当的值。mmap()绝对不会返回0

	页面:
		页面是内存能够具有独特权限和行为的最小单位。 mmap()系统调用可运作在页面之上.addr与offset参数的值必须对齐一个页面大小的边界,也就是说它们必须是页面大小的整数倍，
		因此，映射是页面的整数倍。
		取得页面大小的方法:
			1/ sysconf()是取得页面大小的标准POSIX方法，可用于取得系统调用的信息
				#include<unistd.h>
				long sysconf(int name)

				调用sysconf() 可返回name的配置项(configuration item)的值，如果name为无效值则会返回-1。发生错误时，此调用会将errno设定成EINVAL 因为对某些项(例如limits,返回-1)代表无限制，
				-1可能是有效值，调用之前先清除errno并于调用之后检查其值可能是明智之举。

				POSIX将_SC_PAGESIZE(以及它的别名_SC_PAGE_SIZE)定义成一个页面大小(以字节为单位)。因此页面的大小可以轻易取得:
					long page_size = sysconf(_SC_PAGESIZE);
					
			2. getpagesize()
				#include<unistd.h>
				int getpagesize(void);
				getpagesize()同样也会返回一个页面的大小(以字节为单位) ， 并非所有UNix系统都支持此函数.


				#include<stdio.h>
				#include<unistd.h>

				int main(){
				        long page_size = sysconf(_SC_PAGESIZE);
				        printf("page_size: %ld \n", page_size);

				        long page_size1 = sysconf(_SC_PAGE_SIZE);
				        printf("page_size1 : %ld \n", page_size1);

				        int page_size2 = getpagesize();
				        printf("page_size2 : %d \n", page_size2);
				}

	munmap():
		#include<sys/mman.h>	
		int munmap(void* addr, size_t len);
		调用munmap()可移除任何的内存映射。一旦移除映射，先前与其相关联的内存区域不再有效。
			参数addr（它的值必须与页面对齐）用来指定所要移除的映射所包含的页面始于进程地址空间中的哪个位置。
			参数len 用来指定要从映射中移除多少字节。
		执行成功时，munmap() 会返回0；执行失败时，它会返回-1并且将errno设定为

	usag: ./linuxcode.exe test.txt 打开test.txt的fd， 并且将打开的文件映射到内存中， 读取文件内容并关闭fd跟移除对应的内存映射。
	eg: 
		#include<stdio.h>
		#include<sys/types.h>
		#include<sys/stat.h>
		#include<fcntl.h>
		#include<sys/mman.h>
		#include<unistd.h>

		//C编译器允许main()函数没有参数，或者有两个参数(也有可能更多，是对标准的扩展)
		其中argc，代表命令行中字符串个数(系统以空格作为一个字符串结束时的标志)
		*argv[] 是一个字符指针组成的数组或者是一个指向字符串的指针数组
		int main(int argc, char* argv[])
		{
		        struct stat sb;
		        off_t len;
		        char *p;
		        int fd;


		        if(argc < 2)
		        {
		                fprintf(stderr, "usage :%s <file> \n", argv[0]);
		                return 1;
		        }

		        fd = open(argv[1], O_RDONLY);
		        if(fd == -1)
		        {
		                perror("open");
		                return 1;
		        }

		        if(fstat(fd, &sb) == -1)
		        {
		                perror("fstat");
		                return 1;
		        }

		        if(!S_ISREG(sb.st_mode))
		        {
		                fprintf(stderr, "%s is not a file \n", argv[1]);
		                return 1;
		        }

		        // prot要跟fd打开的方式一样
		        p = mmap(0, sb.st_size, PROT_READ, MAP_SHARED, fd, 0);
		        if(p == MAP_FAILED){
		                perror("mmap");
		                return 1;
		        }

		        if(close(fd) == -1)
		        {
		                perror("close");
		                return 1;
		        }

		        for(len = 0; len < sb.st_size; len++)
		                putchar(p[len]);

		        if(munmap(p, sb.st_size) == -1)
		        {
		                perror("munmap");
		                return 1;
		        }

		        return 0;
		}

	mmap()的优点:
		相比较于标准的read() 和 write()系统调用，经mmap()来操作文件有以下优点:
			1. 对内存映射文件进行读取和写入操作，可避免使用read()或write() 系统调用时所产生的无关副本(数据必须被复制到一个用户空间缓冲区， 并从用户空间缓冲区复制回来)
			2. 除了任何可能的页面失误(page fault), 对内存映射文件进行读取和写入操作不会产生任何系统调用或操作环境切换的开销。进行简单的内存操作即可。
			3. 当有多个进程将同一个对象映射至内存时候，数据由这些进程所共享。对类型为read-only以及shared的可写入映射而言，所共享的是它们的全部；对类型为private的可写入映射而言，所共享的是它们尚未被"写入时复制"的页面
			4. 映射的查找仅设计很少的指针操作，不需要使用lseek()系统调用。
	mmap()的缺点:
		1. 内存映射往往时页面大小的整数倍。因此，支持文件的大小与页面大小的整数倍的差值就浪费掉了，成为闲置空间。以小文件来说，映射中会有很大的比例被浪费掉。
		2. 内存映射必须适合放入进程的地址空间。
		3. 创建和维护内存映射以及内核内部相关的数据结构是要付出代价的。此开销通常会与所省去的双重副本开销相抵消，尤其是较大型及被频繁访问的文件而言。
	因此，当所映射的大型文件(因此所浪费的空间占整个映射相当小的比例)或所映射文件大小是页面大小的整数倍（因此没有浪费任何空间），将可从mmap()的优点获得最大的好处。

--文件建议
	允许进程提示内核自己的使用情况，可以改善I/O的性能。

--异步I/O:
	允许进程的送出I/O请求而不需要等待它们的完成。可以不适用线程的情况下操作沉重的I/O工作量。
