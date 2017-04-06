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

## 1.3 
