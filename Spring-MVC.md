M Model
V View
C Controller  

### springMVC接收客户请求流程（非注解）
先找到Dispatchservlet，再到Dispatchservlet绑定的配置文件，配置文件中由处理器映射器映射返回对应的类，再由处理器适配器去找对应的Controller文件来处理，Controller处理相应的业务，返回相应的视图，交给视图解析器去做，（视图解析器作用就是显示哪个视图）

* @RestController 就不会被视图解析器解析，会直接返回字符串
* @Controller 处理请求并且返回一个模型与视图对象
* @RequstMapping 用于映射url到控制器类或一个特定的处理程序方法。可用于类或方法上，用于类上，表示类中的所有相应请求的方法都是以改地址作为父路径。
* @PathVariable 路径变量
* @ResponseBody 它就不会走视图解析器，会直接返回一个字符串


* 只要改了JAVA代码就要reload一下
* 如果改了配置文件，就要重新发布tomcat  
* 前端的只要刷新一下就好了

