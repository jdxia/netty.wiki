# 搭建
修改parent的pom.xml中的compiler
```
<maven.compiler.source>11</maven.compiler.source>
<maven.compiler.target>11</maven.compiler.target>
```

控制台执行
```
mvn clean compile -Dmaven.test.skip=true -DskipTests=true -Dmaven.javadoc.skip=true
```

# 运行

io.netty.example.demo.NettyServer

io.netty.example.demo.NettyClient
