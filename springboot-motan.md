1.motan文件导入springboot方式：

java -jar server-1.0-SNAPSHOT.jar --motan.xml=file:server.xml

@ImportResource(locations={"${motan.xml:classpath*:motan*.xml}"})
StringbootStartupMain.class
