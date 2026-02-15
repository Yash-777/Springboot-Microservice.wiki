
`bootstrap.yml` read while bootstrap the application. Then ApplicationContext is started and reads `application.yml`.
`application.yml` is used by the `ApplicationContext`


```yml
# bootstrap.yml
spring:
  cloud:
    config:
      enabled: true
      uri: http://localhost:9296
```

application.yml
```yml
server:
  port: 9001

spring:
  application:
    name: DEPARTMENT-SERVICE
  zipkin:
    base-url: http://127.0.0.1:9411/

limits-service:
  minimum: 99
  maximum: 999

# Eureka-Client config connect to Eureka-Server details Moved to Config Server Git-Repo
eureka:
  client:
    register-with-eureka: true
    fetch-registry: true
    service-url:
      defaultZone: http://localhost:8761/eureka/
  instance:
    hostname: localhost
```

----

cloud-config-server

<table>
  <tr>
    <th>/pom.xml</th>
    <th>/src/main/resources/application.yml</th>
    <th>/src/main/java/com/../CloudConfigServerApplication.java</th>
  </tr>

  <tr>
    <td>
      <pre lang="xml">
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-config-server</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
      </pre>
    </td>
    <td>
      <pre lang="yml">
server:
  port: 9296

spring:
  application:
    name: CONFIG-SERVER
  cloud:
    config:
      server:
        git:
          uri: https://github.com/shabbirdwd53/config-server
          clone-on-start: true
      </pre>
    </td>
    <td>
      <pre lang="java">
@SpringBootApplication
@EnableEurekaClient
@EnableConfigServer
public class CloudConfigServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(CloudConfigServerApplication.class, args);
    }
}
      </pre>
    </td>
  </tr>
</table>

----

