开发中遇到的一些坑，总结在这里

### 使用spring data rest, 创建user调用save(User user), 返回的response里不包含id，怎么解决？
答案：这是spring data rest的默认做法，其实id已经包含再links里了，所以社区认为没有必要再包含id。比如：
{
  "userName": "miran7",
  "passWord": "passWord",
  "email": "example7@example.com",
  "profilePicture": "profilePicture",
  "introduction": "introduction",
  "outDate": "2019-09-18",
  "validataCode": "123456",
  "backgroundPicture": "backgroundPicture",
  "createTime": 1568773909740,
  "lastModifyTime": 1568773909740,
  "_links": {
    "self": {
      "href": "http://127.0.0.1:8092/user/10"
    },
    "user": {
      "href": "http://127.0.0.1:8092/user/10"
    }
  }
}

不过实际业务里，可能是需要返回id，继续做其他逻辑的，那可以通过以下方式设置暴露id：
`@Configuration
public class UserRepositoryConfig extends RepositoryRestConfigurerAdapter {

    @Override
    public void configureRepositoryRestConfiguration(RepositoryRestConfiguration config) {
        config.exposeIdsFor(User.class);
    }
}`

然后就可以拿到id了，如下：
{
  "id": 10,
  "userName": "miran7",
  "passWord": "passWord",
  "email": "example7@example.com",
  "profilePicture": "profilePicture",
  "introduction": "introduction",
  "outDate": "2019-09-18",
  "validataCode": "123456",
  "backgroundPicture": "backgroundPicture",
  "createTime": 1568773909740,
  "lastModifyTime": 1568773909740,
  "_links": {
    "self": {
      "href": "http://127.0.0.1:8092/user/10"
    },
    "user": {
      "href": "http://127.0.0.1:8092/user/10"
    }
  }
}