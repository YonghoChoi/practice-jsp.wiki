# Issue

* 자바 1.7 이상의 버전을 사용하려면 tomcat 8 이상의 버전을 사용해야 한다. 자바 8의 경우에는 tomcat 9에서만 지원하고 있는데 이 버전은 아직 안정화되지 않은 버전이므로 주의해야 한다.

* response 데이터에 한글이 포함된 경우 브라우저에서 깨져보이는 경우가 있는데 이를 위해 tomcat 설정 파일 중 server.xml에 URIEncoding 설정을 해주어야 한다.
```
<Connector port="8080" protocol="HTTP/1.1"
               connectionTimeout="20000"
               redirectPort="8443"
               URIEncoding="UTF-8"/>
```
