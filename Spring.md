Spring理念：使现有的技术更加容易使用，本身是一个大杂烩，挣了现有的技术框架  
# 优点
* Spring是一个开源的免费的框架
* Spring是一个轻量级的、非入侵式的框架
* 控制反转（IOC），面向切面编程（AOP）！
* 支持事务的处理，对框架整合的支持
**总结一句话： Spring就是一个轻量级的控制反转（IOC）和面向切面编程（AOP）的框架！**


Sping容器在初始化时先读取配置文件，根据配置文件或元数据创建与组织对象存入容器中，程序使用时再从IOC容器中取出想要的对象  

## IOC
对于控制反转，我自己的理解是，就是原来是用户有什么需求就给用户写怎么样的接口。现在是程序员给用户几个选择，然后吧每个选择的接口编写好  
说白了就是加一个set方法  

* 依赖注入 Set注入！
* 依赖：bean对象的创建依赖于容器！
* 注入：bean对象中属性的所有属性，由容器来注入！

# Bean的自动装配：
- byName的时候，需要保证所有bean的id唯一，并且这个bean需要和自动注入的属性的set方法的值一致！  
- byType的时候，需要保证所有bean的class唯一，并且这个bean需要和自动注入的属性的类型一致！  

**@Autowired**

直接在属性上使用即可！也可以在set方式上使用！

使用Autowired我们可以不用编写Set方法了，前提是你这个自动装配的属性在IoC（Spring）容器中存在，且符合名字byName！

小结：

@Resource和@Autowired的区别：

- 都是用来自动装配的，都可以放在属性字段上；
- @Autowired通过byType的方式实现，而且必须要求这个对象存在！【常用】
- @Resource默认通过byName的方式实现，如果找不到名字，则通过byType实现！如果两个都找不到的情况下，就报错！

- 执行顺序不同：@Autowired通过byType的方式实现，@Resource默认通过byName的方式实现。

@Component有几个衍生注解，我们在web开发中，会按照mvc三层架构分层！

- dao【@Repository】
- service【@Service】
- controller【@Controller】

这四个注解功能都是一样的，都是代表将某个类注册到Spring中，装配Bean！

# 动态代理
Proxy 生成动态代理实例  
InvocationHandler   调用处理代理实例，并返回结果