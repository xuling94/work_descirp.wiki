# 1 Makefile 更多功能：
## 1.1 在Makefile中使用变量：
如果在我们的工程中，.o文件的字符串被重复了多次，当需要加入一个新的[.o]文件时，makefile将变得很复杂，就有可能会忘掉一个需要加入的地方，而导致编译失败。所以，为了makefile的易维护，在makefile中我们可以使用变量。makefile的变量也就是一个字符串，理解成C语言中的宏可能会更好。  

比如，在makefile开始处声明一个变量objects，表示obj文件。  

    objects = main.o kbd.o command.o display.o /     # /表示换行符
    insert.o search.o files.o utils.o
    edit : $(objects)
        cc -o edit $(objects)

## 1.2 引用其他Makefile：
    include filename1 filename2 ...  
make命令开始时，会找出include所指出的其它Makefile，并把其内容安置在当前的位置。  
如果文件都没有指定绝对路径或是相对路径的话，make会在当前目录下首先寻找，如果当前目录下没有找到，那么，make还会在下面的几个目录下找：  
（1）如果make执行时，有“-I”或“--include-dir”选项，那么make就会在这个参数所指定的目录下去寻找。  
（2）如果目录<prefix>/include（一般是：/usr/local/bin或/usr/include）存在的话，make也会去找。  

## 1.3 文件搜索：
Makefile文件中的特殊变量“VPATH”就是完成这个功能的，如果没有指明这个变量，make只会在当前的目录中去找寻依赖文件和目标文件。如果定义了这个变量，那么，make就会在当前目录找不到的情况下，到所指定的目录中去找寻文件了。如：  

    VPATH = src:../headers    #定义指定两个目录，“src”和“../headers”，以：分割

也可以使用匹配模式，如：  

    vpath %.c foo:bar         #先在“foo”目录寻找以.c结尾的文件，然后是“bar”

## 1.4 伪目标：
为避免与已有文件同名，使用一个特殊的标记“.PHONY”来显示地指明一个目标是“伪目标”，如：  

    .PHONY: clean
    clean:
    rm *.o temp

伪目标一般没有依赖的文件。但是，我们也可以为伪目标指定所依赖的文件。伪目标同样可以作为“默认目标”，只要将其放在第一个。  
伪目标同样也可成为依赖。  
## 1.5 多目标合并：
    bigoutput littleoutput : text.g
    generate text.g -$(subst output,,$@) > $@

上述规则等价于：  

    bigoutput : text.g
    generate text.g -big > bigoutput
    littleoutput : text.g
    generate text.g -little > littleoutput

## 1.6 静态模式：
    objects = foo.o bar.o

    all: $(objects)

    $(objects): %.o: %.c
    $(CC) -c $(CFLAGS) $< -o $@


上例指明了我们的目标从$object中获取，“%.o”表明要所有以“.o”结尾的目标，也就是“foo.o bar.o”，也就是变量$object集合的模式，而依赖模式“%.c”则取模式“%.o”的“%”，也就是“foo bar”，并为其加下“.c”的后缀，于是，我们的依赖目标就是“foo.c bar.c”。  
而命令中的“$<”和“$@”则是自动化变量，“$<”表示所有的依赖目标集（也就是“foo.c bar.c”），“$@”表示目标集（也就是“foo.o bar.o”）。  

    files = foo.elc bar.o lose.o

    $(filter %.o,$(files)): %.o: %.c
    $(CC) -c $(CFLAGS) $< -o $@
    $(filter %.elc,$(files)): %.elc: %.el
    emacs -f batch-byte-compile $<

$(filter %.o,$(files))表示调用Makefile的filter函数，过滤“$filter”集，只要其中模式为“%.o”的内容。  
## 1.7 自动生成依赖关系：
C/C++编译器都支持一个“-M”的选项，即自动找寻源文件中包含的头文件，并生成一个依赖关系。例如，如果我们执行下面的命令：

    cc -M main.c

其输出是：  

    main.o : main.c defs.h
PS！！GNU的编译器“-M”参数会把一些标准库的头文件也包含进来，改为“-MM”即可。

# 2 书写规则：
## 2.1 显示规则：
当我们用“@”字符在命令行前，那么，这个命令将不被make显示出来。  
## 2.2 命令执行：
如果你要让上一条命令的结果应用在下一条命令时，你应该使用分号分隔这两条命令。
## 2.3 命令出错：
命令行前加一个减号“-”（在Tab键之后），标记为不管命令出不出错都认为是成功的。如：

    clean:
    -rm -f *.o

还有一个全局的办法是，给make加上“-i”或是“--ignore-errors”参数，那么，Makefile中所有命令都会忽略错误。  
还有一个make的参数是“-k”或是“--keep-going”，如果某规则中的命令出错了，那么就终目该规则的执行，但继续执行其它规则。  
## 2.4 嵌套执行：
例如，我们有一个子目录叫subdir，这个目录下有个Makefile文件，来指明了这个目录下文件的编译规则。那么我们总控的Makefile可以这样书写：  

    subsystem:
    cd subdir && $(MAKE)

其等价于：  

    subsystem:
    $(MAKE) -C subdir

如果要传递变量到下级Makefile中，那么可以这样声明：

    export <variable ...>

## 2.5 定义命令包：
如果Makefile中出现一些相同命令序列，那么可以为这些相同的命令序列定义一个变量。如：

   define run-yacc            #“run-yacc”是这个命令包的名字，不要和Makefile中的变量重名
   yacc $(firstword $^)
   mv y.tab.c $@
   endef

# 3 使用变量：
## 3.1 变量中的变量

使用“:=”操作符，前面的变量不能使用后面的变量，只能使用前面已定义好了的变量。如：  

    x := foo
    y := $(x) bar
    x := later

其等价于：  

    y := foo bar
    x := later

还有一个比较有用的操作符是“?=”，如：  

    FOO ?= bar

其含义是，如果FOO没有被定义过，那么变量FOO的值就是“bar”，如果FOO先前被定义过，那么这条语将什么也不做。  
## 3.2 追加变量：
我们可以使用“+=”操作符给变量追加值，如：  

    objects = main.o foo.o bar.o utils.o
    objects += another.o 

## 3.3 override指示符：
如果有变量是通常make的命令行参数设置的，那么Makefile中对这个变量的赋值会被忽略。  
如果想在Makefile中设置这类参数的值，那么，你可以使用“override”指示符。其语法是：

    override <variable> = <value>

    override <variable> := <value>

    override <variable> += <more text>       #追加

对于多行的变量定义，我在define指示符前，也同样可以使用ovveride指示符，如：

    override define foo
    bar
    endef

## 3.4 目标变量：
    prog : CFLAGS = -g
    prog : prog.o foo.o bar.o
    $(CC) $(CFLAGS) prog.o foo.o bar.o

    prog.o : prog.c
    $(CC) $(CFLAGS) prog.c

    foo.o : foo.c
    $(CC) $(CFLAGS) foo.c

    bar.o : bar.c
    $(CC) $(CFLAGS) bar.c

在这个示例中，不管全局的$(CFLAGS)的值是什么，在prog目标及其所引发的所有规则中（prog.o foo.o bar.o的规则），$(CFLAGS)的值都是“-g”  
## 3.5 模式变量:
给定一种“模式”，可以把变量定义在符合这种模式的所有目标上,例如，给所有以[.o]结尾的目标定义目标变量：

    %.o : CFLAGS = -O

#4 使用函数：
## 4.1 替代函数：
    $(subst <from>,<to>,<text> )   

名称：字符串替换函数——subst。  
功能：把字串<text>中的<from>字符串替换成<to>。  
返回：函数返回被替换过后的字符串。  

    $(patsubst <pattern>,<replacement>,<text> ) 

名称：模式字符串替换函数——patsubst。  
功能：查找<text>中的单词（单词以“空格”、“Tab”或“回车”“换行”分隔）是否符合模式<pattern>，如果匹配的话，则以<replacement>替换。这里，<pattern>可以包括通配符“%”，表示任意长度的字串。如果<replacement>中也包含“%”，那么，<replacement>中的这个“%”将是<pattern>中的那个“%”所代表的字串。（可以用“/”来转义，以“/%”来表示真实含义的“%”字符）  
返回：函数返回被替换过后的字符串。  
##4.2 取出空格函数：
   $(strip <string> )

名称：去空格函数——strip。  
功能：去掉<string>字串中开头和结尾的空字符。  
返回：返回被去掉空格的字符串值。 
## 4.3 查找函数：
    $(findstring <find>,<in> )

名称：查找字符串函数——findstring。  
功能：在字串<in>中查找<find>字串。  
返回：如果找到，那么返回<find>，否则返回空字符串。  
## 4.4 过滤函数：
    $(filter <pattern...>,<text> )

名称：过滤函数——filter。  
功能：以<pattern>模式过滤<text>字符串中的单词，保留符合模式<pattern>的单词。可以有多个模式。  
返回：返回符合模式<pattern>的字串。  

    $(filter-out <pattern...>,<text> )

名称：反过滤函数——filter-out。  
功能：以<pattern>模式过滤<text>字符串中的单词，去除符合模式<pattern>的单词。可以有多个模式。  
返回：返回不符合模式<pattern>的字串。  
## 4.5 过滤函数：
    $(sort <list> )

名称：排序函数——sort。  
功能：给字符串<list>中的单词排序（升序）。  
返回：返回排序后的字符串。  
## 4.6 取单词函数：
    $(word <n>,<text> )

名称：取单词函数——word。  
功能：取字符串<text>中第<n>个单词。（从一开始）  
返回：返回字符串<text>中第<n>个单词。如果<n>比<text>中的单词数要大，那么返回空字符串。  

    $(wordlist <s>,<e>,<text> ) 

名称：取单词串函数——wordlist。  
功能：从字符串\<text>中取从\<s>开始到\<e>的单词串。\<s>和\<e>是一个数字。  
返回：返回字符串\<text>中从\<s>到\<e>的单词字串。  
      如果\<s>比\<text>中的单词数要大，那么返回空字符串。如果\<e>大于\<text>的单词数，那么返回从\<s>开始，到\<text>结束的单词串。  

    $(firstword <text> )

名称：首单词函数——firstword。  
功能：取字符串<text>中的第一个单词。  
返回：返回字符串<text>的第一个单词。  
