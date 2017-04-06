# 1 make命令概述：  
make命令是linux里使用最频繁的命令之一。管理员常用make通过命令行来编译和安装很多开源的工具，程序员用它来管理他们大型复杂的项目编译问题。  
# 2 make命令详解：  
## 2.1 Makefile说明：  
当 make 命令第一次执行时，需要一个 Makefile 文件，以告诉make命令怎么样的去编译和链接程序。  

Makefile的书写规则是：  
（1）如果这个工程没有编译过，那么我们的所有C文件都要编译并被链接。  
（2）如果这个工程的某几个C文件被修改，那么我们只编译被修改的C文件，并链接目标程序。  
（3）如果这个工程的头文件被改变了，那么我们需要编译引用了这几个头文件的C文件，并链接目标程序。  
 
以下为Makefile的示例内容：  


    all: test  

    #test：目标文件，可以是Object File，也可以是执行文件，还可以是一个标签
    #test.o anotherTest.o：要生成目标文件所需要的文件或是目标
    #gcc -Wall test.o anotherTest.o -o test：make需要执行的任意shell命令

    test: test.o anotherTest.o                    
        gcc -Wall test.o anotherTest.o -o test

    test.o: test.c 
        gcc -c -Wall test.c 

    anotherTest.o: anotherTest.c 
        gcc -c -Wall anotherTest.c 

    clean: 
         rm -rf *.o test

## 2.2 make工作原理：
（1）make会在当前目录下找名字叫“Makefile”或“makefile”的文件。  
（2）如果找到，它会找文件中的第一个目标文件，在上面的示例中，他会找到“test”这个文件，并把这个文件作为最终的目标文件。  
（3）如果test文件不存在，或是test所依赖的后面的 .o 文件的修改时间要比test新，那么就会执行后面所定义的命令来生成test这个文件。  
（4）如果test所依赖的.o文件也不存在，那么make会在当前文件中找目标为.o文件的依赖，如果找到则再根据那个文件生成.o文件。  
（5）C文件和H文件是必须存在的，于是make会生成 .o 文件，然后再用 .o 文件执行文件test了。  

## 2.3 make使用说明：
（1）一般：  
编译整个工程时，可以单独使用make命令，也可以后接上目标all  

    $ make 
    gcc -c -Wall test.c 
    gcc -c -Wall anotherTest.c 
    gcc -Wall test.o anotherTest.o -o test


（2）选项：  

    -B：默认情况下，make 命令不会编译那些自上次编译之后就没有更改的文件，但是如果想无条件编译所有文件，可以使用 -B 选项。
    -d：打印调试信息。
    -C：想运行的 make 命令的 Makefile 文件保存在另一个目录下，可以用-C切换目录。
    -f：将其他文件看作Makefile。
    ...

更多内容可以通过man make命令查看。
