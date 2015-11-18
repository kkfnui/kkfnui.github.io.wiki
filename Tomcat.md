# Tomcat


**设置URL解析编码**

修改`conf/server.xml`, 如下

```
  <Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               URIEncoding="UTF-8"
               redirectPort="8443" />
```

添加`URIEncodeing="UTF-8`.



