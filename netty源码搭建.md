# 搭建
修改parent的pom.xml中的compiler
```
<properties>
    <maven.compiler.source>1.8</maven.compiler.source>
    <maven.compiler.target>1.8</maven.compiler.target>
```

注释掉xml中一下test工程
```
    <module>tarball</module>
    <module>transport</module>
<!--    <module>transport-native-unix-common-tests</module>-->
    <module>transport-native-unix-common</module>
    <module>transport-native-epoll</module>
    <module>transport-native-kqueue</module>
    <module>transport-rxtx</module>
    <module>transport-sctp</module>
    <module>transport-udt</module>
    <module>handler</module>
    <module>handler-proxy</module>
    <module>example</module>
<!--    <module>testsuite</module>-->
<!--    <module>testsuite-autobahn</module>-->
<!--    <module>testsuite-http2</module>-->
<!--    <module>testsuite-osgi</module>-->
<!--    <module>testsuite-shading</module>-->
<!--    <module>testsuite-native-image</module>-->
<!--    <module>testsuite-native-image-client</module>-->
<!--    <module>transport-blockhound-tests</module>-->
    <module>microbench</module>
    <module>bom</module>
  </modules>
```

注释一些maven插件
```
<artifactId>maven-checkstyle-plugin</artifactId>
```

<img width="1064" height="1658" alt="image" src="https://github.com/user-attachments/assets/13afb294-1a36-4bed-921a-6b166f077805" />

<img width="1524" height="466" alt="image" src="https://github.com/user-attachments/assets/1c8025b2-8f77-4808-9513-16d5f4aad130" />


控制台执行
```
# 切换对应jdk版本
mvn clean compile -Dmaven.test.skip=true -DskipTests=true -Dmaven.javadoc.skip=true
```

虚拟机参数, jdk8以上需要

```
-Dio.netty.tryReflectionSetAccessible=true --add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.io=ALL-UNNAMED --add-opens java.base/java.math=ALL-UNNAMED --add-opens java.base/java.net=ALL-UNNAMED --add-opens java.base/java.nio=ALL-UNNAMED --add-opens java.base/java.security=ALL-UNNAMED --add-opens java.base/java.text=ALL-UNNAMED --add-opens java.base/java.time=ALL-UNNAMED --add-opens java.base/java.util=ALL-UNNAMED --add-opens java.base/jdk.internal.access=ALL-UNNAMED --add-opens java.base/jdk.internal.misc=ALL-UNNAMED --add-opens java.base/java.lang.reflect=ALL-UNNAMED --add-opens java.base/jdk.internal.perf=ALL-UNNAMED --add-exports java.base/jdk.internal.perf=ALL-UNNAMED --add-opens java.management/sun.management.counter.perf=ALL-UNNAMED --add-opens java.management/sun.management.counter=ALL-UNNAMED --add-exports java.base/jdk.internal.vm=ALL-UNNAMED
```

# 运行

io.netty.example.demo.NettyServer

io.netty.example.demo.NettyClient
