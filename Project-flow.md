
<table>
  <tr>
    <th>Main Service<br/>Entity & Repository</th>
    <th>Controller & Service</th>
    <th>Dependencies<br/>Properties</th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
@SpringBootApplication
@EnableEurekaClient
public class UserServiceApplication {
	public static void main(String[] args) {
		SpringApplication.run(UserServiceApplication.class, args);
	}
<br/>
	@Bean
	@LoadBalanced
	public RestTemplate restTemplate() {
		return new RestTemplate();
	}
}
	  </pre><hr/>
      <pre lang="java">
@Entity
@Data @AllArgsConstructor @NoArgsConstructor
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long userId;
    private String firstName;
    private String lastName;
    private String email;
    private Long departmentId;
}
@Repository
public interface UserRepository  extends JpaRepository<User,Long> {
    User findByUserId(Long userId);
}
      </pre>
VO - Value Objects
<pre lang="java">
@Data @AllArgsConstructor @NoArgsConstructor
public class Department {
    private Long departmentId;
    private String departmentName;
    private String departmentAddress;
    private String departmentCode;
}
@Data @AllArgsConstructor @NoArgsConstructor
public class ResponseTemplateVO {
    private User user;
    private Department department;
}
</pre>
    </td>
    <td>
      <pre lang="java">
@RestController @RequestMapping("/users")
@Slf4j
public class UserController {
<br/>
    @Autowired
    private UserService userService;
<br/>
    @PostMapping("/")
    public User saveUser(@RequestBody User user) {
        log.info("Inside saveUser of UserController");
        return userService.saveUser(user);
    }
    @GetMapping("/{id}")
    public ResponseTemplateVO getUserWithDepartment(@PathVariable("id") Long userId) {
        log.info("Inside getUserWithDepartment of UserController");
        return userService.getUserWithDepartment(userId);
    }
}
</pre>
<hr/>
      <pre lang="java">
@Service
@Slf4j
public class UserService {
    @Autowired
    private UserRepository userRepository;
    @Autowired
    private RestTemplate restTemplate;
<br/>
    public User saveUser(User user) {
        log.info("Inside saveUser of UserService");
        return userRepository.save(user);
    }
    public ResponseTemplateVO getUserWithDepartment(Long userId) {
        log.info("Inside getUserWithDepartment of UserService");
        ResponseTemplateVO vo = new ResponseTemplateVO();
        User user = userRepository.findByUserId(userId);
        Department department =
                restTemplate.getForObject("http://DEPARTMENT-SERVICE/departments/" + user.getDepartmentId()
                        ,Department.class);
        vo.setUser(user);
        vo.setDepartment(department);
        return  vo;
    }
}
      </pre>
    </td>
	<td>
user-service/pom.xml
	<pre lang="yml">
org.springframework.boot : spring-boot-starter-web
org.springframework.boot : spring-boot-starter-data-jpa
com.h2database : h2
org.projectlombok : lombok
<br/>
org.springframework.cloud : spring-cloud-starter-config
org.springframework.cloud : spring-cloud-starter-sleuth
org.springframework.cloud : spring-cloud-starter-zipkin
org.springframework.cloud : spring-cloud-starter-netflix-eureka-client
</pre><hr/>
user-service/src/main/resources/bootstrap.yml
	  <pre lang="yml">
spring:
  cloud:
    config:
      enabled: true
      uri: http://localhost:9296
</pre>
	  <hr/> user-service/src/main/resources/application.yml
	  <pre lang="yml">
server:
  port: 9002
<br/>
spring:
  application:
    name: USER-SERVICE
  zipkin:
    base-url: http://127.0.0.1:9411/
</pre>
    </td>
  </tr>
  <tr>
    <td>
      <pre lang="java">
@SpringBootApplication
@EnableEurekaClient
public class DepartmentServiceApplication {
	public static void main(String[] args) {
		SpringApplication.run(DepartmentServiceApplication.class, args);
	}
}
      </pre>
      <pre lang="java">
@Entity
@Data @AllArgsConstructor @NoArgsConstructor
public class Department {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Long departmentId;
    private String departmentName;
    private String departmentAddress;
    private String departmentCode;
}
@Repository
public interface DepartmentRepository extends JpaRepository<Department, Long> {
    Department findByDepartmentId(Long departmentId);
}
      </pre>
    </td>
    <td>
      <pre lang="java">
@RestController @RequestMapping("/departments")
@Slf4j
public class DepartmentController {
    @Autowired
    private DepartmentService departmentService;
<br/>
    @PostMapping("/")
    public Department saveDepartment(@RequestBody Department department) {
        log.info("Inside saveDepartment method of DepartmentController");
        return  departmentService.saveDepartment(department);
    }
<br/>
    @GetMapping("/{id}")
    public Department findDepartmentById(@PathVariable("id") Long departmentId) {
        log.info("Inside findDepartmentById method of DepartmentController");
        return departmentService.findDepartmentById(departmentId);
    }
}
      </pre><hr/>
	  <pre lang="java">
@Service
@Slf4j
public class DepartmentService {
    @Autowired
    private DepartmentRepository departmentRepository;
<br/>
    public Department saveDepartment(Department department) {
        log.info("Inside saveDepartment of DepartmentService");
        return departmentRepository.save(department);
    }
</br>
    public Department findDepartmentById(Long departmentId) {
        log.info("Inside saveDepartment of DepartmentService");
        return departmentRepository.findByDepartmentId(departmentId);
    }
}
	  </pre>
    </td>
	<td>
department-service/pom.xml
	<pre lang="yml">
org.springframework.boot : spring-boot-starter-web
org.springframework.boot : spring-boot-starter-data-jpa
com.h2database : h2
org.projectlombok : lombok
<br/>
org.springframework.cloud : spring-cloud-starter-config
org.springframework.cloud : spring-cloud-starter-sleuth
org.springframework.cloud : spring-cloud-starter-zipkin
org.springframework.cloud : spring-cloud-starter-netflix-eureka-client
</pre><hr/>
department-service/src/main/resources/bootstrap.yml
	  <pre lang="yml">
spring:
  cloud:
    config:
      enabled: true
      uri: http://localhost:9296
</pre>
	  <hr/> department-service/src/main/resources/application.yml
	  <pre lang="yml">
server:
  port: 9001
<br/>
spring:
  application:
    name: DEPARTMENT-SERVICE
  zipkin:
    base-url: http://127.0.0.1:9411/
</pre>
    </td>
  </tr>
</table>

----

> Communication Between Services

 * REST (using RestTemplate or WebClient)
 * Feign Client (declarative REST client)
 * Messaging (Kafka, RabbitMQ)




----

> What is a Microservice?

A microservice is an **architectural style** where an application is built as a collection of small, independent, loosely coupled services.

Each microservice:
 * Focuses on one specific business capability
 * Has its own database (ideally)
 * Can be developed, deployed, and scaled independently
 * Communicates with other services via APIs (usually HTTP/REST or messaging queues)

Instead of building one large monolithic application, you split it into multiple small services.

<table>
  <tr>
    <th>Why Use Microservices?</th>
    <th>Example</th>
  </tr>

  <tr>
    <td>
<ul>
<li>Faster Team Development: Different teams can work on different services independently.
<li>Independent Deployment: Each service can be updated and deployed without affecting others.
<br/>Example: Update the payment service without redeploying the entire system.
<li>Scalability: Scale only what is needed.
<br/>High traffic on order service? <b>Scale only that service.</b>
<li>Fault Isolation: If one service fails, others can still function.
<li>Technology Flexibility: Different services can use different technologies (Java, Node.js, Python, etc.).
</ul>
    </td>
    <td>
Simple Analogy:
Instead of one restaurant kitchen doing everything, you have specialized food trucks: one for pizza, one for tacos, one for desserts. Each operates independently, has its own staff and equipment, but they work together to serve customers.
      <pre lang="java">
Monolithic App:          Microservices:
┌─────────────┐         ┌───────┐ ┌─────────┐ ┌─────────┐
│   Users     │         │Users  │ │Products │ │Orders   │
│   Products  │   →     │Service│ │Service  │ │Service  │
│   Orders    │         └───────┘ └─────────┘ └─────────┘
│   Payments  │            ↕          ↕           ↕
└─────────────┘         [DB-1]    [DB-2]      [DB-3]
      </pre>
    </td>
  </tr>
</table>

Why Spring Boot for Microservices?
 * Spring Boot simplifies microservice development by:
 * Embedded server (Tomcat) – no need for external server setup
 * Auto-configuration
 * Production-ready features (health checks, metrics)
 * Easy REST API creation

----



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

