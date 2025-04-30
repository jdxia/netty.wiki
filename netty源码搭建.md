# 搭建
修改parent的pom.xml中的compiler
```
<maven.compiler.source>1.8</maven.compiler.source>
<maven.compiler.target>1.8</maven.compiler.target>
```

控制台执行
```
mvn clean install -DskipTests
```

# 运行

io.netty.example.demo.NettyServer

io.netty.example.demo.NettyClient
