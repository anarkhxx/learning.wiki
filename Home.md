# CMD常用命令
1. 盘符切换 F:
1. 常看当前目录下的所有文件 dir
1. 切换目录 cd /d D:\...\...
1. 返回上一级 cd .. 
1. 清理屏幕 cls(clean screen)
1. 退出终端 exit
1. 查看电脑ip ipconfig
1. 计算器 calc
1. 记事本 notepad
1. ping命令 ping www.baidu.com


# supr注意点:
1. super调用父类的构造方法,必须在构造方法的第一个
2. super必须只能出现在子类的方法或者构造方法中!
3. super.和this不能同时调用构造方法

## Vs this:
###  代表的对象不同:
 this:本身调用者这个对象
###  前提:
 super:代表父类对象的应用
 this:没哟继承也可以使用
 super:只能在继承条件才可以使用
###  构造方法:
 this();本类的构造
 super():父类的构造
