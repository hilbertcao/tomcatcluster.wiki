 1.  原理 
原理就是继承tomcat的manager接口，接管session的持久化工作
 2.  使用
   *   使用的时候就是打包，放到tomcat的lib里面
   *   用法实例,修改tomcat的conf文件夹里面的context.xml

        `<Manager className="com.nxworker.tomcatcluster.ClusterSessionManager"
         host="127.0.0.1" 
         port="1234"
         database="0"/>`

 3.  自定义部分
如果自己想定义存储的话，可以继承代码里面的SessionRepository接口，然后在ClusterSessionManager的initRepository方法里面做修改

 4.  使用注意
放到session里面的对象需要实现序列化接口,
分布式session的使用与tomcat默认的session使用有所不同，比如session有一个对象a,默认tomcat里面，你可以获取a，然后直接对a里面的属性进行修改，另外一个地方可以看到修改，但是在分布式session里面，你修改了a里面的属性之后,必须手动的调用session的setAttribute方法，才能同步到你的存储里面，因为分布式session的应用可能不在同一个jvm上面