# MyBatis
### 1.1  
MyBatis 是一款优秀的**持久层框架**
它支持定制化 SQL、存储过程以及高级映射。  
MyBatis 避免了几乎所有的 JDBC 代码和手动设置参数以及获取结果集。  
MyBatis 可以使用简单的 XML 或注解来配置和映射原生类型、接口和 Java 的 POJO（Plain Old Java Objects，普通老式 Java 对象）为数据库中的记录。

### 1.2持久化
数据持久化  
* 持久化就是讲程序的数据在持久状态和顺势状态转化的过程  
* 内存：**断电即失**
* 数据库（jdbc），io文件持久化。  
* 生活：冷藏，罐头。  
**为什么需要持久化？**  
* 有一些对象，不能让他丢掉。  
* 内存太贵

### 1.3持久层
Dao层，Service层，Controller层  
* 完成持久化工作的代码块
* 层界限十分明显

### 1.4为什么需要Mybatis？
* 帮助程序猿将数据存入到数据库中。
* 方便
* 传统的JDBC代码太复杂了。简化。框架。自动化
* 不用Mybatis也可以。更容易上手。

# 新建项目
1.新建一个普通的maven项目  
2.删除src目录  
3.导入maven依赖  
```
<dependencies>
        <dependency>
            <groupId>mysql</groupId>
            <artifactId>mysql-connector-java</artifactId>
            <version>5.1.47</version>
        </dependency>
        <dependency>
            <groupId>org.mybatis</groupId>
            <artifactId>mybatis</artifactId>
            <version>3.5.2</version>
        </dependency>
        <dependency>
            <groupId>junit</groupId>
            <artifactId>junit</artifactId>
            <version>4.12</version>
        </dependency>
</dependencies>
```
# 2.2创建一个模块
* 编写mybaits的核心配置文件  
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE configuration
         PUBLIC "-//mybatis.org//DTD Config 3.0//EN"
         "http://mybatis.org/dtd/mybatis-3-config.dtd">
<configuration>
    <environments default="development">
        <environment id="development">
            <transactionManager type="JDBC"></transactionManager>
            <dataSource type="POOLED">
                <property name="driver" value="com.mysql.jdbc.Driver"/>
                <property name="url" value="jdbc:mysql://localhost:3306/mybatis?useSSL=true&amp;useUnicode=true&amp;characterEncoding=UTF-8"/>
                <property name="username" value="root"/>
                <property name="password" value="${password}"/>
            </dataSource>
        </environment>
    </environments>
</configuration>
```
* 编写mybatis工具类
```
public class MybatisUtils {
    private static SqlSessionFactory sqlSessionFactory;
    static{
        try {
            //使用mybaits第一步：获取sqlSessionFactory对象
            String resource = "mybatis-config.xml";
            InputStream inputStream = Resources.getResourceAsStream(resource);
            SqlSessionFactory sqlSessionFactory = new SqlSessionFactoryBuilder().build(inputStream);
        } catch (IOException e) {
            e.printStackTrace();
        }
    }


    public static SqlSession getSqlSession(){
        return sqlSessionFactory.openSession();
    }
}
```
# 2.3编写代码
* 实体类 
```
public class User {
    private int id;
    private String name;
    private String pwd;

    public User(){

    }

    public User(int id, String name, String pwd) {
        this.id = id;
        this.name = name;
        this.pwd = pwd;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getPwd() {
        return pwd;
    }

    public void setPwd(String pwd) {
        this.pwd = pwd;
    }

    @Override
    public String toString() {
        return "User{" +
                "id=" + id +
                ", name='" + name + '\'' +
                ", pwd='" + pwd + '\'' +
                '}';
    }
}

```
* Dao接口
```
public interface UserDao {
    List<User> getUserList();
}
```
* 接口实现类由原来的UserDaoImpl转变为一个Mapper
```
<?xml version="1.0" encoding="UTF-8" ?>
<!DOCTYPE mapper
        PUBLIC "-//mybatis.org//DTD Mapper 3.0//EN"
        "http://mybatis.org/dtd/mybatis-3-mapper.dtd">
<!-- namspace=绑定一个对应的Dao/Mapper接口-->
<mapper namespace="com.ljx.dao.UserDao">
    <select id="getUserList" resultType="com.ljx.dao.User">
    select * from Blog where id = #{id}
  </select>
</mapper>
```
# 2.4测试
* junit测试
```
public class UserDaoTest {
    @Test
    public void test(){
        SqlSession sqlSession = MybatisUtils.getSqlSession();
        UserDao userDao = sqlSession.getMapper(UserDao.class);
        List<User> userList = userDao.getUserList();

        for (User user : userList){
            System.out.println(user);
        }

        sqlSession.close();
    }
}
```

# CRUD
### 1. namespcae
namespace中的包名要和Dao/mapper接口的包名一致！  
### 2. select
选择，查询语句;
* id:就是对应的namespcae中的方法名；
* resultType:Sql语句执行的返回值！Class
* parameterType:参数类型

1. 编写接口
```
User getUserById(int id);
```
2. 编写对应的mapper中的sql语句
```
<select id="getUserById" parameterType="int" resultType="com.ljx.pojo.User">
        select  * from  mybatis.user where id = #{id}
    </select>
```
3.测试
```
@Test
    public  void getUserById(){
        SqlSession sqlSession = MybatisUtils.getSqlSession();
        UserDao mapper = sqlSession.getMapper(UserDao.class);
        User user = mapper.getUserById(1);
        System.out.println(user);
        sqlSession.close();
    }
```

# 万能Map
假设，我们实体类，或者数据库中的表，字段或者参数过多，我们应考虑使用Map！
```
int addUser2(Map<String,Object>map);
```
```
<insert id="addUser" parameterType="map">
   insert into mybatis.user(id,pwd) values (#{userid},#{password});
</insert>
```
```
@Test
    public  void getUserById(){
        SqlSession sqlSession = MybatisUtils.getSqlSession();
        UserDao mapper = sqlSession.getMapper(UserDao.class);
       
        Map<String,Object>map = new HashMap<String, Object>();

        map.put("userid",5);
        map.put("passwod","233333");
        mapper.addUser2(map);
        sqlSession.close();
    }
```
Map传递参数，直接在sql中取出key即可！parameterType="map"
对象传递参数，直接在sql中取出对象即可 parameterType="Object"
只有一个基本类型参数的情况下， 可以直接在sql中取到！
多个参数用Map，或者注解！