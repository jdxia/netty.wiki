# 搭建
修改parent的pom.xml中的compiler
```
<properties>
    <maven.compiler.source>17</maven.compiler.source>
    <maven.compiler.target>17</maven.compiler.target>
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

<img width="1568" height="780" alt="image" src="https://github.com/user-attachments/assets/3fff48bc-3880-4b09-885c-d4282fd1d10b" />

<img width="1128" height="1348" alt="image" src="https://github.com/user-attachments/assets/3aca0dc7-6a2d-45eb-bc4f-2a43b7c80713" />


控制台执行
```
mvn clean compile -Dmaven.test.skip=true -DskipTests=true -Dmaven.javadoc.skip=true
```

虚拟机参数

```
-Dio.netty.tryReflectionSetAccessible=true --add-opens java.base/java.lang=ALL-UNNAMED --add-opens java.base/java.io=ALL-UNNAMED --add-opens java.base/java.math=ALL-UNNAMED --add-opens java.base/java.net=ALL-UNNAMED --add-opens java.base/java.nio=ALL-UNNAMED --add-opens java.base/java.security=ALL-UNNAMED --add-opens java.base/java.text=ALL-UNNAMED --add-opens java.base/java.time=ALL-UNNAMED --add-opens java.base/java.util=ALL-UNNAMED --add-opens java.base/jdk.internal.access=ALL-UNNAMED --add-opens java.base/jdk.internal.misc=ALL-UNNAMED --add-opens java.base/java.lang.reflect=ALL-UNNAMED --add-opens java.base/jdk.internal.perf=ALL-UNNAMED --add-exports java.base/jdk.internal.perf=ALL-UNNAMED --add-opens java.management/sun.management.counter.perf=ALL-UNNAMED --add-opens java.management/sun.management.counter=ALL-UNNAMED --add-exports java.base/jdk.internal.vm=ALL-UNNAMED
```

# 运行

io.netty.example.demo.NettyServer

io.netty.example.demo.NettyClient
