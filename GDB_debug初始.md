from:http://c.biancheng.net/view/8123.html 
1. GDB是什么?

总的来说，借助 GDB 调试器可以实现以下几个功能：
1. 程序启动时，可以按照我们自定义的要求运行程序，例如设置参数和环境变量；
2. 可使被调试程序在指定代码处暂停运行，并查看当前程序的运行状态（例如当前变量的值，函数的执行结果等），即支持断点调试；
3. 程序执行过程中，可以改变某个变量的值，还可以改变代码的执行顺序，从而尝试修改程序中出现的逻辑错误。

2. GDB的安装
A. 判断当前 Linux 发行版是否安装有 GDB 的方法也很简单，就是在命令行窗口中执行 gdb -v 命令。以本机安装的 CentOS 系统为例：
[root@localhost C++]# gdb -v   (安装成功)
GNU gdb (GDB) Red Hat Enterprise Linux 7.6.1-120.el7
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-redhat-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.


B. 对于 RedHat 系列的 Linux 发行版，通过在命令行窗口中执行sudo yum -y install gdb指令，即可实现 GDB 调试器的安装。这里以 CentOS 为例，执行该指令的过程为：
[root@bogon ~]# gdb -v
bash: gdb: command not found                                               <--当前系统中没有GDB 
[root@bogon ~]# sudo yum -y install gdb                              <--安装 GDB


3. GDB调试C/C++程序
A.需要注意的是，仅使用 gcc（或 g++）命令编译生成的可执行文件，是无法借助 GDB 进行调试的。
那么，如何生成符合 GDB 调试要求的可执行文件呢？很简单，只需要使用 gcc -g 选项编译源文件，即可生成满足 GDB 要求的可执行文件。
[root@localhost C++]# g++ test.cpp -o test.exe -g

B. 启动GDB调试器
[root@bogon demo]# gdb main.exe

4. gdb run（r）命令：启动程序
根据不同场景的需要，GDB 调试器提供了多种方式来启动目标程序，其中最常用的就是 run 指令，其次为 start 指令。也就是说，run 和 start 指令都可以用来在 GDB 调试器中启动程序，它们之间的区别是：
默认情况下，run 指令会一直执行程序，直到执行结束。如果程序中手动设置有断点，则 run 指令会执行程序至第一个断点处；
start 指令会执行程序至 main() 主函数的起始位置，即在 main() 函数的第一行语句处停止执行（该行代码尚未执行）。


1) 首先，对于已启动的 GDB 调试器，我们可以先通过 l （小写的 L）指令验证其是否已找到指定的目标程序文件：
[root@localhost light_engine]# gdb
GNU gdb (GDB) Red Hat Enterprise Linux 7.6.1-120.el7
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-redhat-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
(gdb) l
No symbol table is loaded.  Use the "file" command.
(gdb) 

2)可以看到，通过借助 file 命令，则无需重启 GDB 调试器也能指定要调试的目标程序文件。
(gdb) file evpt 
Reading symbols from /root/project/p1_server/light_engine/evpt...done.


5. GDB break（b）：设置断点

6. GDB watch命令：监控变量值的变化
使用 GDB 调试程序的过程中，借助观察断点可以监控程序中某个变量或者表达式的值，只要发生改变，程序就会停止执行。相比普通断点，观察断点不需要我们预测变量（表达式）值发生改变的具体位置。
对于监控 C、C++ 程序中某变量或表达式的值是否发生改变，watch 命令的语法非常简单，如下所示：
(gdb) watch cond

其中，conde 指的就是要监控的变量或表达式。

强调一下，watch 命令的功能是：只有当被监控变量（表达式）的值发生改变，程序才会停止运行。

[root@localhost C++]# gdb test.exe 
GNU gdb (GDB) Red Hat Enterprise Linux 7.6.1-120.el7
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-redhat-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>...
Reading symbols from /root/C++/test.exe...done.
(gdb) file test.exe 
Load new symbol table from "/root/C++/test.exe"? (y or n) l^H
Please answer y or n.
Load new symbol table from "/root/C++/test.exe"? (y or n) y
Reading symbols from /root/C++/test.exe...done.
(gdb) l
1       #include<stdio.h>
2
3       int main()
4       {
5               int num = 1;
6               while(num <= 100)
7               {
8                       num *= 2;
9               }
10
(gdb) watch num
No symbol "num" in current context.
(gdb) run 
Starting program: /root/C++/test.exe 
num:128 
[Inferior 1 (process 7688) exited normally]
Missing separate debuginfos, use: debuginfo-install glibc-2.17-324.el7_9.x86_64 libgcc-4.8.5-44.el7.x86_64 libstdc++-4.8.5-44.el7.x86_64
(gdb) b 4
Breakpoint 1 at 0x400565: file test.cpp, line 4.
(gdb) run
Starting program: /root/C++/test.exe 

Breakpoint 1, main () at test.cpp:5
5               int num = 1;
(gdb) watch num
Hardware watchpoint 2: num
(gdb) n
6               while(num <= 100)
(gdb) n
8                       num *= 2;
(gdb) n
6               while(num <= 100)
(gdb) n
8                       num *= 2;
(gdb) n
6               while(num <= 100)
(gdb) n
8                       num *= 2;
(gdb) n
6               while(num <= 100)
(gdb) n
8                       num *= 2;
(gdb) p
The history is empty.
(gdb) p num
$1 = 8
(gdb) n
6               while(num <= 100)
(gdb) p num

watch命令的实现原理：
watch 命令实现监控机制的方式有 2 种，一种是为目标变量（表达式）设置硬件观察点，另一种是为目标变量（表达式）设置软件观察点。
所谓软件观点（software watchpoint），即用 watch 命令监控目标变量（表达式）后，GDB 调试器会以单步执行的方式运行程序，并且每行代码执行完毕后，都会检测该目标变量（表达式）的值是否发生改变，如果改变则程序执行停止。

可想而知，这种“实时”的判别方式，一定程度上会影响程序的执行效率。但从另一个角度看，调试程序的目的并非是为了获得运行结果，而是查找导致程序异常或 Bug 的代码，因此即便软件观察点会影响执行效率，一定程度上也是可以接受的。

所谓硬件观察点（Hardware watchpoint），和前者最大的不同是，它在实现监控机制的同时不影响程序的执行效率。简单的理解，系统会为 GDB 调试器提供少量的寄存器（例如 32 位的 Intel x86 处理器提供有 4 个调试寄存器），每个寄存器都可以作为一个观察点协助 GDB 完成监控任务。

需要注意的是，基于寄存器个数的限制，如果调试环境中设立的硬件观察点太多，则有些可能会失去作用，

7) GDB单步调试程序
根据实际场景的需要，GDB 调试器共提供了 3 种可实现单步调试程序的方法，即使用 next、step 和 until 命令。换句话说，这 3 个命令都可以控制 GDB 调试器每次仅执行 1 行代码，但除此之外，它们各自还有不同的功能。

A) next 是最常用来进行单步调试的命令，其最大的特点是当遇到包含调用函数的语句时，无论函数内部包含多少行代码，next 指令都会一步执行完。也就是说，对于调用的函数来说，next 命令只会将其视作一行代码。

[root@localhost C++]# gdb
GNU gdb (GDB) Red Hat Enterprise Linux 7.6.1-120.el7
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-redhat-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
(gdb) file test.exe 
Reading symbols from /root/C++/test.exe...done.
(gdb) l
10              while(i <= num){
11                      sum += print(i);
12                      i++;
13              }
14
15              return sum;
16      }
17
18      int main(){
19              int num = 0;
(gdb) b 19
Breakpoint 1 at 0x4005f4: file test.cpp, line 19.
(gdb) run 
Starting program: /root/C++/test.exe 

Breakpoint 1, main () at test.cpp:19
19              int num = 0;
Missing separate debuginfos, use: debuginfo-install glibc-2.17-324.el7_9.x86_64 libgcc-4.8.5-44.el7.x86_64 libstdc++-4.8.5-44.el7.x86_64
(gdb) next 2
12
22              int result = myfunc(num);
(gdb) n
24              printf("%d \n", result);
(gdb) n
650 
25              return 0;
(gdb) n
26      }
(gdb) n
0x00007ffff720f555 in __libc_start_main () from /lib64/libc.so.6

B)通常情况下，step 命令和 next 命令的功能相同，都是单步执行程序。不同之处在于，当 step 命令所执行的代码行中包含函数时，会进入该函数内部，并在函数第一行代码处停止执行。
[root@localhost C++]# gdb test.exe 
GNU gdb (GDB) Red Hat Enterprise Linux 7.6.1-120.el7
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-redhat-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>...
Reading symbols from /root/C++/test.exe...done.
(gdb) l
10              while(i <= num){
11                      sum += print(i);
12                      i++;
13              }
14
15              return sum;
16      }
17
18      int main(){
19              int num = 0;
(gdb) l 
20              scanf("%d", &num);
21
22              int result = myfunc(num);
23
24              printf("%d \n", result);
25              return 0;
26      }
(gdb) b 21
Breakpoint 1 at 0x400611: file test.cpp, line 21.
(gdb) run
Starting program: /root/C++/test.exe 
1

Breakpoint 1, main () at test.cpp:22
22              int result = myfunc(num);
Missing separate debuginfos, use: debuginfo-install glibc-2.17-324.el7_9.x86_64 libgcc-4.8.5-44.el7.x86_64 libstdc++-4.8.5-44.el7.x86_64
(gdb) step
myfunc (num=1) at test.cpp:8
8               int i = 1;
(gdb) step
9               int sum = 0;
(gdb) step
10              while(i <= num){
(gdb) step
11                      sum += print(i);
(gdb) step
print (num=1) at test.cpp:3
3               int ret = num * num;
(gdb) step
4               return ret;
(gdb) r
The program being debugged has been started already.

C) until 命令可以简写为 u 命令，有 2 种语法格式，如下所示：
1、(gdb) until 可以使 GDB 调试器快速运行完当前的循环体，并运行至循环体外停止。注意，until 命令并非任何情况下都会发挥这个作用，只有当执行至循环体尾部（最后一行代码）时，until 命令才会发生此作用；反之，until 命令和 next 命令的功能一样，只是单步执行程序。
[root@localhost C++]# gdb test.exe 
GNU gdb (GDB) Red Hat Enterprise Linux 7.6.1-120.el7
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-redhat-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>...
Reading symbols from /root/C++/test.exe...done.
(gdb) l
10              while(i <= num){
11                      sum += print(i);
12                      i++;
13              }
14
15              return sum;
16      }
17
18      int main(){
19              int num = 0;
(gdb) l
20              scanf("%d", &num);
21
22              int result = myfunc(num);
23
24              printf("%d \n", result);
25              return 0;
26      }
(gdb) b 21
Breakpoint 1 at 0x400611: file test.cpp, line 21.
(gdb) run 
Starting program: /root/C++/test.exe 
1

Breakpoint 1, main () at test.cpp:22
22              int result = myfunc(num);
Missing separate debuginfos, use: debuginfo-install glibc-2.17-324.el7_9.x86_64 libgcc-4.8.5-44.el7.x86_64 libstdc++-4.8.5-44.el7.x86_64
(gdb) step
myfunc (num=1) at test.cpp:8
8               int i = 1;
(gdb) step
9               int sum = 0;
(gdb) step
10              while(i <= num){
(gdb) until
11                      sum += print(i);
(gdb) until
12                      i++;
(gdb) until
10              while(i <= num){
(gdb) until
15              return sum;
(gdb) until
16      }
(gdb) until
main () at test.cpp:24
24              printf("%d \n", result);
(gdb) 

2、(gdb) until location until 命令还可以后跟某行代码的行号，以指示 GDB 调试器直接执行至指定位置后停止。举个例子：
[root@localhost C++]# gdb test.exe 
GNU gdb (GDB) Red Hat Enterprise Linux 7.6.1-120.el7
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-redhat-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>...
Reading symbols from /root/C++/test.exe...done.
(gdb) l
10              while(i <= num){
11                      sum += print(i);
12                      i++;
13              }
14
15              return sum;
16      }
17
18      int main(){
19              int num = 0;
(gdb) until 22
The program is not being run.
(gdb) run 
Starting program: /root/C++/test.exe 
1
1 
[Inferior 1 (process 7770) exited normally]
Missing separate debuginfos, use: debuginfo-install glibc-2.17-324.el7_9.x86_64 libgcc-4.8.5-44.el7.x86_64 libstdc++-4.8.5-44.el7.x86_64
(gdb) until
The program is not being run.
(gdb) start
Temporary breakpoint 1 at 0x4005f4: file test.cpp, line 19.
Starting program: /root/C++/test.exe 

Temporary breakpoint 1, main () at test.cpp:19
19              int num = 0;
(gdb) until 23
1
main () at test.cpp:24
24              printf("%d \n", result);
(gdb) step
1 
25              return 0;

GDB print和display命令：查看变量的值

A)前面章节中，我们已经多次接触并使用了 print 命令，它的功能就是在 GDB 调试程序的过程中，输出或者修改指定变量或者表达式的值。
所谓表达式，简单理解就是由多个变量构成的式子。例如 a、b、c 为单个变量，a+b、a+b*c 即为表达式。

print 命令可以缩写为 p，最常用的语法格式如下所示：
(gdb) print num
(gdb) p num

B) GDB display命令
和 print 命令一样，display 命令也用于调试阶段查看某个变量或表达式的值，它们的区别是，使用 display 命令查看变量或表达式的值，每当程序暂停执行（例如单步执行）时，GDB 调试器都会自动帮我们打印出来，而 print 命令则不会。

也就是说，使用 1 次 print 命令只能查看 1 次某个变量或表达式的值，而同样使用 1 次 display 命令，每次程序暂停执行时都会自动打印出目标变量或表达式的值。因此，当我们想频繁查看某个变量或表达式的值从而观察它的变化情况时，使用 display 命令可以一劳永逸。

display 命令没有缩写形式，常用的语法格式如下 2 种：
(gdb) display expr
(gdb) display/fmt expr

GDB frame和backtrace命令：查看栈信息

(gdb) info frame
该命令会依次打印出当前栈帧的如下信息：
当前栈帧的编号，以及栈帧的地址；
当前栈帧对应函数的存储地址，以及该函数被调用时的代码存储的地址
当前函数的调用者，对应的栈帧的地址；
编写此栈帧所用的编程语言；
函数参数的存储地址以及值；
函数中局部变量的存储地址；
栈帧中存储的寄存器变量，例如指令寄存器（64位环境中用 rip 表示，32为环境中用 eip 表示）、堆栈基指针寄存器（64位环境用 rbp 表示，32位环境用 ebp 表示）等。
除此之外，还可以使用info args命令查看当前函数各个参数的值；使用info locals命令查看当前函数中各局部变量的值。

backtrace 命令用于打印当前调试环境中所有栈帧的信息，常用的语法格式如下：
(gdb) backtrace [-full] [n]
其中，用 [ ] 括起来的参数为可选项，它们的含义分别为：
n：一个整数值，当为正整数时，表示打印最里层的 n 个栈帧的信息；n 为负整数时，那么表示打印最外层 n 个栈帧的信息；
-full：打印栈帧信息的同时，打印出局部变量的值。

GNU gdb (GDB) Red Hat Enterprise Linux 7.6.1-120.el7
Copyright (C) 2013 Free Software Foundation, Inc.
License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
This is free software: you are free to change and redistribute it.
There is NO WARRANTY, to the extent permitted by law.  Type "show copying"
and "show warranty" for details.
This GDB was configured as "x86_64-redhat-linux-gnu".
For bug reporting instructions, please see:
<http://www.gnu.org/software/gdb/bugs/>.
(gdb) file test.exe 
Reading symbols from /root/C++/test.exe...done.
(gdb) l
2       int func(int num){
3               if(num==1){
4                       return 1;
5               }else{
6                       return num*func(num-1);
7               }
8       }
9
10      int main(){
11              int n = 5;
(gdb) b 3
Breakpoint 1 at 0x400568: file test.cpp, line 3.
(gdb) r
Starting program: /root/C++/test.exe 

Breakpoint 1, func (num=5) at test.cpp:3
3               if(num==1){
Missing separate debuginfos, use: debuginfo-install glibc-2.17-324.el7_9.x86_64 libgcc-4.8.5-44.el7.x86_64 libstdc++-4.8.5-44.el7.x86_64
(gdb) p num
$1 = 5
(gdb) backtrace 
#0  func (num=5) at test.cpp:3
#1  0x00000000004005a1 in main () at test.cpp:12
(gdb) backtrace -full
No symbol "full" in current context.
(gdb) backtrace full
#0  func (num=5) at test.cpp:3
No locals.
#1  0x00000000004005a1 in main () at test.cpp:12
        n = 5
        result = 0
(gdb) info frame
Stack level 1, frame at 0x7fffffffe4f0:
 rip = 0x4005a1 in main (test.cpp:12); saved rip 0x7ffff720f555
 caller of frame at 0x7fffffffe4d0
 source language c++.
 Arglist at 0x7fffffffe4e0, args: 
 Locals at 0x7fffffffe4e0, Previous frame's sp is 0x7fffffffe4f0
 Saved registers:
  rbp at 0x7fffffffe4e0, rip at 0x7fffffffe4e8
(gdb) frame 1
#1  0x00000000004005a1 in main () at test.cpp:12
12              int result = func(n);
(gdb) info frame
Stack level 1, frame at 0x7fffffffe4f0:
 rip = 0x4005a1 in main (test.cpp:12); saved rip 0x7ffff720f555
 caller of frame at 0x7fffffffe4d0
 source language c++.
 Arglist at 0x7fffffffe4e0, args: 
 Locals at 0x7fffffffe4e0, Previous frame's sp is 0x7fffffffe4f0
 Saved registers:
  rbp at 0x7fffffffe4e0, rip at 0x7fffffffe4e8
(gdb) up
Initial frame selected; you cannot go up.
(gdb) down 1
#0  func (num=5) at test.cpp:3
3               if(num==1){
(gdb) info frame
Stack level 0, frame at 0x7fffffffe4d0:
 rip = 0x400568 in func (test.cpp:3); saved rip 0x4005a1
 called by frame at 0x7fffffffe4f0
 source language c++.
 Arglist at 0x7fffffffe4c0, args: num=5
 Locals at 0x7fffffffe4c0, Previous frame's sp is 0x7fffffffe4d0
 Saved registers:
  rbp at 0x7fffffffe4c0, rip at 0x7fffffffe4c8
(gdb) info args
num = 5
(gdb) info locals
No locals.
(gdb) 


10) GDB编辑和搜索源码
在 GDB 中编辑源文件中使用 edit 命令，该命令的语法格式如下：
(gdb) edit [location]
(gdb) edit [filename] : [location]

GDB search命令：搜索文件
search 命令的语法格式为：
search <regexp>
reverse-search <regexp>