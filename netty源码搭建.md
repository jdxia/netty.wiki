# 搭建
修改parent的pom.xml中的compiler
```
<properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
```

控制台执行
```
mvn clean compile -Dmaven.test.skip=true -DskipTests=true -Dmaven.javadoc.skip=true
```

# 运行

io.netty.example.demo.NettyServer

io.netty.example.demo.NettyClient
