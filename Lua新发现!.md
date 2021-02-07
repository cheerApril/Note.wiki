------------------------<module 加载>---------------------
1. setmetatble 可以重覆设置一个table 的元表
2. load (chunk [, chunkname [, mode [, env]]])
env 可以 chunk 里面的函数替换里面的chunk
3. require的加载一个模块的时候第三步
第三个查找器用于查找 C 库的加载库。 它使用储存在 package.cpath 中的路径来做查找工作。 同样， 查找过程和函数 package.searchpath 描述的一致。 例如，如果 C 路径是这样一个字符串

     "./?.so;./?.dll;/usr/local/?/init.so"
查找器查找模块 foo 会依次尝试打开文件 ./foo.so，./foo.dll， 以及 /usr/local/foo/init.so。 一旦它找到一个 C 库， 查找器首先使用动态链接机制连接该库。 然后尝试在该库中找到可以用作加载器的 C 函数。 这个 C 函数的名字是 "luaopen_" 紧接模块名的字符串， 其中字符串中所有的下划线都会被替换成点。 此外，如果模块名中有横线， 横线后面的部分（包括横线）都被去掉。 例如，如果模块名为 a.b.c-v2.1， 函数名就是 luaopen_a_b_c。

local skyent = require "block"

package.cpath = "./clib/?.so"

extern "C" int luaopen_block(lua_State* L) 

--------------------- lua跟C++ 交互
lua生成Lua解析器，Lua编译器和Lua链接器的教程
https://blog.csdn.net/qq826364410/article/details/88563408

visual studio 生成项目导入Lua的库
https://blog.csdn.net/talent_jian/article/details/75221082?biz_id=102&utm_term=lua%20%E8%B7%9FC++%E4%BA%A4%E4%BA%92&utm_medium=distribute.pc_search_result.none-task-blog-2~all~sobaiduweb~default-1-75221082&spm=1018.2118.3001.4449
     
slua跟C++交互:
https://blog.csdn.net/qq826364410/article/details/88624824

3.Lua 使用一个 虚拟栈 来和 C 互传值。 栈上的的每个元素都是一个 Lua 值 （nil，数字，字符串，等等）。
无论何时 Lua 调用 C，被调用的函数都得到一个新的栈， 这个栈独立于 C 函数本身的栈，也独立于之前的 Lua 栈。 它里面包含了 Lua 传递给 C 函数的所有参数， 而 C 函数则把要返回的结果放入这个栈以返回给调用者 （参见 lua_CFunction）。

userData: 允许将C中数据保存在lua变量中. 
完全userData::  指一块由lua管理的内存对应的对象
light userData: 简单C指针


lua_call
[-(nargs+1), +nresults, e]
void lua_call (lua_State *L, int nargs, int nresults);
调用一个函数。

要调用一个函数请遵循以下协议： 首先，要调用的函数应该被压入栈； 接着，把需要传递给这个函数的参数按正序压栈； 这是指第一个参数首先压栈。 最后调用一下 lua_call； nargs 是你压入栈的参数个数。 当函数调用完毕后，所有的参数以及函数本身都会出栈。 而函数的返回值这时则被压栈。 返回值的个数将被调整为 nresults 个， 除非 nresults 被设置成 LUA_MULTRET。 在这种情况下，所有的返回值都被压入堆栈中。 Lua 会保证返回值都放入栈空间中。 函数返回值将按正序压栈（第一个返回值首先压栈）， 因此在调用结束后，最后一个返回值将被放在栈顶。

被调用函数内发生的错误将（通过 longjmp ）一直上抛。
  
下面的例子中，这行 Lua 代码等价于在宿主程序中用 C 代码做一些工作：

     a = f("how", t.x, 14)
这里是 C 里的代码：

     lua_getglobal(L, "f");                  /* function to be called */
     lua_pushliteral(L, "how");                       /* 1st argument */
     lua_getglobal(L, "t");                    /* table to be indexed */
     lua_getfield(L, -1, "x");        /* push result of t.x (2nd arg) */
     lua_remove(L, -2);                  /* remove 't' from the stack */
     lua_pushinteger(L, 14);                          /* 3rd argument */
     lua_call(L, 3, 1);     /* call 'f' with 3 arguments and 1 result */
     lua_setglobal(L, "a");                         /* set global 'a' */
注意上面这段代码是 平衡 的： 到了最后，堆栈恢复成原有的配置。 这是一种良好的编程习惯。


lua_next:
int lua_next(lua_State *L, int index);
从栈顶弹出一个键，然后把索引指定的表中的一个键值对压栈(弹出的键之后的"下一"对)。如果表中以无更多元素，那么lua_next将返回0(什么也不压栈)

eg:
/* 表放在索引't'处*/
lua_pushnil(L);  /*第一个键*/
while(lua_next(L, t))
{
  /*使用'键'(在索引-2处) 和键（在索引-1处）*/
  printf("%s - %s \n", lua_typename(L, lua_type(L, -2)), lua_typename(L, lua_type(L, -1)));
  /*移除'值'; 保留'键'做下一次迭代*/
  lua_pop(L, 1);  
}


> print(string.len("zhang潮为阿达"))    ： 17

> print(string.byte("zhang潮为阿达"))    : 122

-- 小小插曲
----------------《编码》--------------------------
-- 这个B作者是 stack OverFlow的创造人
https://www.joelonsoftware.com/2003/10/08/the-absolute-minimum-every-software-developer-absolutely-positively-must-know-about-unicode-and-character-sets-no-excuses/

ASCII:
32~127:   ASCII which was able to represent every character using a number between 32 and 127. 
0~32:     Codes below 32 were called unprintable and were used for cussing. Just kidding. They were used for control characters, 

Unicode:Some people are under the misconception that Unicode is simply a 16-bit code where each character takes 16 bits and therefore there are 65,536 possible characters. This is not, actually, correct.
unicode 就是每个字符占据16位

code point:  Every platonic letter in every alphabet is assigned a magic number by the Unicode consortium which is written like this: U+0639.  This magic number is called a code point. 

Little endian 和 Big endian: 
     上一节已经提到，UCS-2 格式可以存储 Unicode 码（码点不超过0xFFFF）。以汉字严为例，Unicode 码是4E25，需要用两个字节存储，一个字节是4E，另一个字节是25。存储的时候，4E在前，25在后，这就是 Big endian 方式；25在前，4E在后，这是 Little endian 方式。
     这两个古怪的名称来自英国作家斯威夫特的《格列佛游记》。在该书中，小人国里爆发了内战，战争起因是人们争论，吃鸡蛋时究竟是从大头(Big-endian)敲开还是从小头(Little-endian)敲开。为了这件事情，前后爆发了六次战争，一个皇帝送了命，另一个皇帝丢了王位。 
     第一个字节在前，就是"大头方式"（Big endian），第二个字节在前就是"小头方式"（Little endian）。
     那么很自然的，就会出现一个问题：计算机怎么知道某一个文件到底采用哪一种方式编码？
     Unicode 规范定义，每一个文件的最前面分别加入一个表示编码顺序的字符，这个字符的名字叫做"零宽度非换行空格"（zero width no-break space），用FEFF表示。这正好是两个字节，而且FF比FE大1。
     如果一个文本文件的头两个字节是FE FF，就表示该文件采用大头方式；如果头两个字节是FF FE，就表示该文件采用小头方式。

--UTF-8: 因为每个unicode都需要保存16的字符，但是英文这些根本就不需要这么多，所以utf-8就诞生了。
UTF-8 was another system for storing your string of Unicode code points, those magic U+ numbers, in memory using 8 bit bytes. In UTF-8, every code point from 0-127 is stored in a single byte. Only code points 128 and above are stored using 2, 3, in fact, up to 6 bytes.


utf8理论上可以编码6个字节长度，1个字节 = 8位， utf8可以表示6*8=48的数据
UTF-8编码规则：
如果只有一个字节则其最高二进制位为0；
	如果是多字节，其第一个字节从最高位开始，连续的二进制位值为1的个数决定了其编码的字节数，其余各字节均以10开头。


The Single Most Important Fact About Encodings:
     It does not make sense to have a string without knowing what encoding it uses.

编码处理:
string.len(str) --> 返回对应字符串字节长度

这个截取的是对应长度的字符串
string.sub (s, i [, j]) -> 
 
string.byte (s [, i [, j]]) -> 返回对应字符串对应的数字编码          print(string.byte("张"))  ->  220
 
print("string.len", string.len("张潮伟"))  ---> 9
print("string.sub('张潮伟')", string.sub("张潮伟", 1, 3)) -> 张
print("string.byte(string.sub('张潮伟'))", string.byte(string.sub("张潮伟", 1, 3))) -> 229
print("string.byte('张')", string.byte("张")) -> 229

--- 打印table的方法
function printTbl(Tbl, depth, indexName)
     assert(type(Tbl) == "table")

     depth = depth or 1
     local beforeValueStr = ""
     for i = 1, depth do
          beforeValueStr = beforeValueStr.." "
     end

     local kuohaoStr = ""
     if depth > 1 then
          for i = 1, depth - 1 do
               kuohaoStr = kuohaoStr.." "
          end
     end

     if indexName then
          print(kuohaoStr..indexName.."= {")
     else
          print(kuohaoStr.."{")
     end

     for index, value in pairs(Tbl) do
          if type(value) == "table" then

          printTbl(value, depth + 1, "['"..index.."'']")
          else
               if type(value) == "boolean" then
                    value = value and "True" or "False"
               end

               print(beforeValueStr.."['"..tostring(index).."'] = "..value)
          end
     end

     print(kuohaoStr.."}")

     return 
end

-- 去除换行符等字符操作
string.gsub(str, "[\b\f\n\r\t ]", "")

--------------------------------------------时间库的使用
os.time ([table]) 当
不传参数时，返回当前时刻。

os.date ([format [, time]])
返回一个包含日期及时刻的字符串或表。 格式化方法取决于所给字符串 format。
如果提供了 time 参数， 格式化这个时间 （这个值的含义参见 os.time 函数）。 否则，date 格式化当前时间。

如果 format 以 '!' 打头， 日期以协调世界时格式化。 在这个可选字符项之后， 如果 format 为字符串 "*t"， date 返回有后续域的表： year （四位数字），month （1–12），day （1–31）， hour （0–23），min （0–59），sec （0–61）， wday （星期几，星期天为 1 ）， yday （当年的第几天）， 以及 isdst （夏令时标记，一个布尔量）。 对于最后一个域，如果该信息不提供的话就不存在。

local atime = os.time()   ----------------返回的是秒数

print("atime: ", atime)

-- os.time(table)如果传入一张表，就返回由这张表表示的时刻。 这张表必须包含域 year，month，及 day； 可以包含有　hour （默认为 12 ）， min （默认为 0）， sec （默认为 0），以及 isdst （默认为 nil）。 关于这些域的详细描述，参见 os.date 函数。

local btime = os.time({ -- 必加字段
        year = 2020, 
        month = 11,
        day = 29,
})

print("btime: ", btime)

print("os.date()", os.date())

print("os.date(atime)", os.date(atime))

print("os.date('!'), atime", os.date('!', atime)) --这个暂时由问题

print("os.date('*t'), atime", os.date('*t', atime))

for key, value in pairs(os.date('*t', atime)) do
        print("os.date('*t', atime) key: ", key , "value: ", value)
end

print("os.date(btime)", os.date(btime))

print("os.date('*t'), btime", os.date('*t', btime))

for key, value in pairs(os.date('*t', btime)) do
        print("os.date('*t', btime) key: ", key , "value: ", value)
end

------------------------------------------ 文件读取方法
local file = io.open("test.txt") // 打开文件
assert(file, "file can not open or not exist")

print("io.open(file)", file)

-- 按照每行去读取对应文件
for value in file:lines() do
     print(value)
end

// 设置及获取基于文件开头处计算出的位置。 设置的位置由 offset 和 whence 字符串 whence 指定的基点决定。基点可以是：
local fileLen = file:seek("end")
file:seek("set")

print("file:read('n')", file:read("n")) -- 读取一个number ，没有返回, 默认是读取一行

print("fileLen", fileLen)
for i = 1, fileLen do
    print("file:read(i)", file:read(1))

    if not file:seek("set", i) then
      print("file:seek return nil i: ", i)
    end
end

file:close()


--------------------------------------------------------- protobuff
https://developers.google.cn/protocol-buffers/docs/overview
Protobuf: Protobuf是Protocol Buffers的简称，它是Google公司开发的一种数据描述语言，用于描述一种轻便高效的结构化数据存储格式，并于2008年对外开源。Protobuf可以用于结构化数据串行化，或者说序列化。
message 是protobuf 最少的消息类型
message itemInfo {
  required int32 x = 1;
  required string name = 2;
  optional bool hasGetReward = 3; 
}

message s_user_info {
  required int32 x  = 1;  // int32 负数效率不高
  optional int32 y  = 2 [defalut = 10]; // optional可以不指出具体的值，所以可以给定它的默认值，如果没有default, 读取对应类型的默认值(特殊的是 enum 是第一个enum的值)
  enum ItemType {
    OTHER = 1;      // 这里没有指出指定的值 默认就是other了
    EQUIP = 2;
  },
  required Itemtype itemType = 3;
  enum ItemKind = {
    option allow_alias = true, // 允许跟ItemType枚举重名，不定义就会报错
    OTHER = 1;
    EQUIP = 2;
  }
  required IterKind itemKind = 4;
  required ItemInfo itemInfo = 5; // 这里引用其他message 只能用在同一个 .proto文件里面
}

Assigning Field Numbers:
id 不能重覆使用； id的范围是1~ 536870911, 19000 到 19999的不能使用，因为这些是被Protocol Buffers实施预留的

Specifying Field Rules:
required : 必须包含而且最多最有一个
optional: 可以不包含  最多也最有一个
repeated: 可以有0个或者多个，重复值的顺序将保留。

reserved 保留字段

import "myproject/other_protos.proto"; 导入非同一个.proto文件里面的message 来用

-- Nested Types
message level1 {
  message Level2 {
    required uint32 x = 1;
    required float y = 2;
    optional fixed32 = 3;
    reserve xxx;//保留字段
  }
  repeated Level2 level 2 = 1;
}

-- extensions
message Foo {
  // ...
  extensions 100 to 199;  //保留 100 - 199 用与第三方扩展
}

extend Foo {
  optional int32 bar = 126;
}

--- one of 
message test_oneof {
  oneof mes {
    string name = 1;
    int32 itemType = 2;
  }
}

不支持extend , 不支持repeated

-- map
message test_Map {
  map<int, Foo>  foo = 1; -- > 不支持extend , 不可以required, repeated, optional
}

------------------------------------ table
function b()
--return nil 
end

--b() 要在function 里面return nil 才会返回值
table.insert({}, b())

table.insert({}, nil) -- 可以


======================================== collectgarbage
collectgarbage([opt], [, arg])
这个函数是垃圾收集器的通用接口： 通过opt它提供了一组不同的功能:
  "collect": 做一次完整的垃圾收集循坏，（默认选项）
  "stop": 停止垃圾收集器的运行。在调用重启前，收集器只会显示的调用运行。
  "count": 以K字节数为单位返回Lua使用的总内存数。这个值有小数部分，所以只需要乘上 1024 就能得到 Lua 使用的准确字节数（除非溢出）。

Lua中的垃圾收集器(GC)可以以两种模式工作：增量模式和分代模式。

增量模式:
  在增量模式下，每个GC周期在与程序执行交错的小步中执行标记清楚扫描。在此模式下，收集器使用三个数字来控制其垃圾收集周期:the garbage-collector pause（垃圾收集器暂停）, the garbage-collector step multiplier(垃圾收集器步骤乘数), and the garbage-collector step size(垃圾收集器步骤大小).

垃圾收集器暂停控制着收集器在案开始新循坏之前要等待多长时间。当内存使用量达到前一次收集后的使用量的n%时，收集器将开始一个新的周期，值越大，收集器的攻击行越少。等于或小于100的值表示收集器将不等待开始新的循坏。值200表示收集器在开始新的循环之前等待使用的总内存增加一倍。预设值为200；最大值为1000.

垃圾收集器步骤乘数控制收集器相对于内存分配的速度，即它为分配的每千个字节内标记或清除多少个元素。较大的值使收集器更具有攻击性，但也会增加每个增量步骤的大小。您不应使用100的值，因为它们会使收集器速度太慢，并可能导致收集器永远无法完成循坏。预设置为100；最大值为1000.

垃圾收集步骤的大小控制每个增量步骤的大小，特别是解析器在执行步骤之前分配多少字节。此参数是对数的：N值表示解析器将在步骤之间分配2^n个字节，并在该步骤中执行等效的工作。较大的值（例如）使收集器称为的停止运行的（非增量）收集器。默认值为13，这意味这大约8KB的字长。

分代模式:
  在分代模式下，收集器频繁执行次要收集，仅遍历最近创建的对象。如果在次要收集之后对内存的使用仍然超出限制，则收集器将进行一次世界停止的主要收集，该遍历将遍历所有对象。分代模式使用两个参数：次要乘数和主要乘数。

次要乘数控制次要收集的频率。对于次要乘数x,当内存增长到前一个主要集合之后使用的内存大x%时，将进行新的次要集合。例如，对于20的乘数，当内存使用量比上一个主要收集之后的使用量大20%时，收集器将进行次要收集。默认值为20；最大值为200.

主乘数控制主集合的频率。对于主乘数x,当内存增长到前一个主集合之后使用的内存大x%时,将进行新的主集合。例如，对于100的乘数，当内存使用量比上一个主要收集之后的使用量一倍时，收集器将进行主收集。默认值为100；最大值为1000.