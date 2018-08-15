# 1.motan文件导入springboot方式：

java -jar server-1.0-SNAPSHOT.jar --motan.xml=file:server.xml

@ImportResource(locations={"${motan.xml:classpath*:motan*.xml}"})
StringbootStartupMain.class

不用配置文件，用注解Bean的方式代替配置文件。

# 2.motan-service提供者不要使用@ComponentScan

这个注解依赖下边配置，并且启动后会多一个tomcat端口，完全不需要：
<dependency><groupId>org.springframework.boot</groupId><artifactId>spring-boot-starter-web</artifactId></dependency>
