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


# 重写:需要有继承关系,子类重写父类的方法!
1. 方法名必须相同
1. 参数列表必须相同
1. 修饰符:范围可以扩大但不能缩小 public>protected>Default>private
1. 抛出的异常:范围,可以被缩小,但不能扩大:ClassNotFoundException --> Exception(大)

重写,子类的方法和父类一定要一致,但方法体不同!  

为什么要重写:  
父类的功能,子类不一定需要或者不一定满足

# 多态
即同一方法可以根据发送对象的不同而采用多种不同的行为方式.
一个对象的实际类型是确定的,但可以指向对象的引用的类型有很多

多态存在的条件:
有继承关系
子类重写父类的方法
父类引用指向子类的对象

# 父类的引用指向子类:
1、java 中父类引用指向子类对象时动态绑定针对的只是子类重写的成员方法；

2、父类引用指向子类对象时，子类如果重写了父类的可重写方法(非private、非 final 方法)，那么这个对象调用该方法时默认调用的时子类重写的方法，而不是父类的方法；

3、对于java当中的方法而言，除了final，static，private 修饰的方法和构造方法是前期绑定外，其他的方法全部为动态绑定；（编译看左边,运行看右边）

4、父类型,可以指向子类,但是不能调用子类独有的方法

# 异常
* 处理运行时异常时,采用逻辑去合理规避同时辅助try-catch处理
* 在多重catch块后面,可以加一个catch(Exception)来处理可能会被遗漏的异常
* 对于不确定的代码,也可以加上try-catch,处理潜在的异常
* 尽量去处理异常,切忌只是简单地调用printStackTrace()去打印输出
* 具体如何处理异常,要根据不同的业务需求和异常类型去决定
* 尽量添加finally语句块去释放占用的资源

# 内置注解
## @Override: 
定义在java.lang.Override中,此注释只适用于修辞方法,表示一个方法声明打算重写超类中的另一个方法声明
## @Deprecated:
定义在java.lang.Deprecated中,此注释可以用于修辞方法,属性,类,表示不鼓励程序员使用这样的元素,通常是因为它很危险或者存在更好的选择
## @SuppressWarnings:
定义在java.lang.Suppresswarnings中,用来抑制编译时的警告信息口
与前两个注释有所不同,你需要添加一个参数才能正确使用,这些参数都是已经定义好了的,我们选择性的使用就好了  
@Suppresswarnings ("all")  
@Suppresswarnings("unchecked")  
@Suppresswarnings(value={"unchecked","deprecation"})

# 元注解
元注解的作用就是负责注解其他注解,Java定义了4个标准的meta-annotation类型,他们被用来提供对其他annotation类型作说明  
这些类型和它们所支持的类在java.lang.annotation包中可以找到.  
@Taeget:用于描述注解的使用范围(即:被描述的注解可以用在什么地方)  
@Retention:表示需要什在什么级别保存该注解信息,用于描述注解的生命周期(SOURCE<CLASS<RUNTIME)

# 自定义注解
使用@interface自定义注解时,自动继承了java.lang.Annotation接口