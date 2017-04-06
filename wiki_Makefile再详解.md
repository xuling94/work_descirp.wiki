# 1 Makefile 更多功能：
## 1.1 Makefile中使用变量：
如果在我们的工程中，.o文件的字符串被重复了多次，当需要加入一个新的[.o]文件时，makefile将变得很复杂，就有可能会忘掉一个需要加入的地方，而导致编译失败。所以，为了makefile的易维护，在makefile中我们可以使用变量。makefile的变量也就是一个字符串，理解成C语言中的宏可能会更好。  

比如，在makefile开始处声明一个变量objects，表示obj文件。  

    objects = main.o kbd.o command.o display.o /     # /表示换行符
    insert.o search.o files.o utils.o
    edit : $(objects)
        cc -o edit $(objects)

## 1.2 

# 2 Makefile 详细示例：
