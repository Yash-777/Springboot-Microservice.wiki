
<details><summary>All my Services</summary>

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

</details>

----

<details><summary>Eureka: Service Registry & Discovery</summary>

Eureka is Netflix's service registry that solves: "How do microservices find each other when they're running on different ports/servers?"

<table>
  <tr>
    <th>Eureka Server Setup</th>
    <th>Eureka Client Setup</th>
  </tr>

  <tr>
    <td>
1. Add Dependencies (pom.xml):
      <pre lang="xml">
&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.cloud&lt;/groupId&gt;
    &lt;artifactId&gt;spring-cloud-starter-netflix-eureka-server&lt;/artifactId&gt;
&lt;/dependency&gt;
      </pre>
2. Enable Eureka Server:
      <pre lang="java">
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {
    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}
      </pre>
3. Configure (application.yml):
      <pre lang="yml">
server:
  port: 8761
<br/>
eureka:
  client:
    register-with-eureka: false  # Don't register itself
    fetch-registry: false        # Don't fetch from itself
</pre>
Access: <b>http://localhost:8761 (Dashboard shows all registered services)</b>
    </td>
    <td>
1. Add Dependencies:
      <pre lang="xml">
&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.cloud&lt;/groupId&gt;
    &lt;artifactId&gt;spring-cloud-starter-netflix-eureka-client&lt;/artifactId&gt;
&lt;/dependency&gt;
</pre>
2. Enable Discovery Client:
      <pre lang="java">
@SpringBootApplication
@EnableDiscoveryClient  // or @EnableEurekaClient
public class UserServiceApplication {
    public static void main(String[] args) {
        SpringApplication.run(UserServiceApplication.class, args);
    }
}
</pre>
3. Configure (application.yml):
      <pre lang="yml">
spring:
  application:
    name: user-service  # Service name in registry
<br/>
server:
  port: 8081
<br/>
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/  # Eureka server URL
  instance:
    prefer-ip-address: true
      </pre>
    </td>
  </tr>
</table>

How Services Communicate

<table>
  <tr>
    <th>Using RestTemplate:</th>
    <th>Using OpenFeign (cleaner approach):</th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
@Configuration
public class AppConfig {
    @Bean
    @LoadBalanced  // Enables service name resolution
    public RestTemplate restTemplate() {
        return new RestTemplate();
    }
}
<br/>
@Service
public class OrderService {
    @Autowired
    private RestTemplate restTemplate;
<br/> 
    public User getUser(Long userId) {
        //String url = "http://localhost:8081/users/" + userId;
        // Use SERVICE NAME instead of hardcoded URL
        String url = "http://user-service/users/" + userId;
        return restTemplate.getForObject(url, User.class);
    }
}
</pre>
    </td>
    <td>
      <pre lang="java">
@FeignClient(name = "user-service")
public interface UserClient {
    @GetMapping("/users/{id}")
    User getUserById(@PathVariable Long id);
}
<br/>
@Service
public class OrderService {
    @Autowired
    private UserClient userClient;
<br/>
    public User getUser(Long userId) {
        return userClient.getUserById(userId);
    }
}
      </pre>
    </td>
  </tr>
</table>

<table>
  <tr>
    <th>The Solution: Eureka Server (Registry)</th>
    <th>How It Works</th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
Eureka Server = Phone book for microservices
┌─────────────────────┐
│   Eureka Server     │  ← Central registry
│   (Port 8761)       │
└─────────────────────┘
         ↑
    Register & Discover
         ↓
┌────────┴────────┬─────────┬──────────┐
│  User Service   │ Product │  Order   │
│  :8081, :8082   │ Service │  Service │
└─────────────────┴─────────┴──────────┘
</pre>
When Eureka returns multiple instances like localhost:8081, localhost:8082, the request goes through client-side load balancing.
<br/>(Default Behavior: Round Robin)<br/>@LoadBalanced  // This enables load balancing
    </td>
    <td>
<ul>
<li>Startup: User Service starts and registers with Eureka Server
<br/>Sends: "I'm user-service at localhost:8081"
<li>Heartbeat: Every 30 seconds, sends "I'm still alive"
<li>Discovery: Order Service needs User Service
<br/>Asks Eureka: "Where is user-service?"
<br/>Gets: "localhost:8081, localhost:8082" (if multiple instances)
<li>Load Balancing: Ribbon automatically distributes requests across instances
<li>Self-Preservation: If &lt;85% services send heartbeats, Eureka stops evicting services (assumes network issue, not service failure)
</ul>
    </td>
  </tr>
</table>

</details>

----

<details><summary>Spring Cloud Gateway is an API Gateway that provides a single entry point for all microservices. It routes requests, handles cross-cutting concerns, and acts as a reverse proxy.</summary>

<table>
  <tr>
    <th>Without Gateway:</th>
    <th>With Gateway:</th>
  </tr>

  <tr>
    <td>
      <pre lang="java">
Mobile App → User Service (localhost:8081)
          → Product Service (localhost:8082)
          → Order Service (localhost:8083)
          → Payment Service (localhost:8084)
<br/>
Problems:
- Client knows all service URLs
- CORS on every service
- Authentication duplicated everywhere
- No centralized logging/monitoring
</pre>
    </td>
    <td>
      <pre lang="java">
Mobile App → Gateway (localhost:8080) → Routes to correct service based on path's
                ↓
        ┌───────┼───────┬────────┐
        ↓       ↓       ↓        ↓
     User   Product   Order   Payment
    Service Service Service Service
</pre>   </td>
  </tr>
</table>

Spring Cloud Gateway Setup
<table>
  <tr>
    <th>Dependencies</th>
    <th>Route Configuration</th>
  </tr>

  <tr>
    <td>
1. Dependencies (pom.xml):
      <pre lang="xml">
&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.cloud&lt;/groupId&gt;
    &lt;artifactId&gt;spring-cloud-starter-gateway&lt;/artifactId&gt;
&lt;/dependency&gt;
&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.cloud&lt;/groupId&gt;
    &lt;artifactId&gt;spring-cloud-starter-netflix-eureka-client&lt;/artifactId&gt;
&lt;/dependency&gt;
</pre><hr/>
2. Main Application:
<pre lang="java">
@SpringBootApplication
@EnableDiscoveryClient
public class GatewayApplication {
    public static void main(String[] args) {
        SpringApplication.run(GatewayApplication.class, args);
    }
}
</pre>
    </td>
    <td>
Route Configuration (application.yml):
      <pre lang="yml">
server:
  port: 8080
<br/>
spring:
  application:
    name: api-gateway
  cloud:
    gateway:
      routes:
        - id: user-service
          uri: lb://user-service  # lb = load balanced from Eureka
          predicates:
            - Path=/users/**
          filters:
            - StripPrefix=0
        - id: product-service
          uri: lb://product-service
          predicates:
            - Path=/products/**    
        - id: order-service
          uri: lb://order-service
          predicates:
            - Path=/orders/**
<br/>
eureka:
  client:
    service-url:
      defaultZone: http://localhost:8761/eureka/
</pre>   </td>
  </tr>
</table>

</details>

<details><summary>Hystrix Dashboard (❌ DEPRECATED) - Circuit Breaker Monitoring, <code>New (Current) - Resilience4j</code></summary>

Hystrix is Netflix's **fault tolerance library** that implements the **Circuit Breaker pattern**. The Hystrix Dashboard visualizes real-time health and metrics of your services.

What is Circuit Breaker?
<ul>When a service fails repeatedly, the circuit breaker:
<li>Opens - Stops calling the failing service
<li>Returns fallback - Executes backup method immediately
<li>Half-Open - Periodically retries to check if service recovered
<li>Closes - Resumes normal operation if service is healthy
</ul>

```
Normal → Failures → Circuit Opens → Fallback → Retry → Recovered
(Closed)  (Errors)   (Open)         (Fast Fail)  (Half-Open) (Closed)
```

Hystrix Dependencies - Important Update ⚠️

These dependencies are DEPRECATED and NO LONGER AVAILABLE in recent Spring Cloud versions.
```xml
<!-- ❌ These don't work in newer Spring Boot versions -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-hystrix</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-hystrix-dashboard</artifactId>
</dependency>
```

</details>

----

<details><summary>Spring Cloud Config Server - Centralized Configuration Management</summary>

Spring Cloud Config Server provides centralized external configuration for all microservices. Change config in one place, all services get updated.

Why Config Server?
<table>
  <tr>
    <th>Without Config Server:</th>
    <th>With Config Server:</th>
  </tr>

  <tr>
    <td>
      <pre lang="xml">
user-service/application.yml
product-service/application.yml
order-service/application.yml
payment-service/application.yml
</br>
Problem: 
- Database URL changes → update in 10+ services
- Feature flag changes → redeploy all services
- Environment-specific configs scattered everywhere
</pre>
    </td>
    <td>
      <pre lang="yml">
Config Server (Single Source of Truth)
        ↓
    Git Repository
        ↓
  ┌─────┴──────┬──────────┬──────────┐
  ↓            ↓          ↓          ↓
User       Product     Order      Payment
Service    Service    Service    Service
</pre>   </td>
  </tr>
</table>

<table>
  <tr>
    <th>/pom.xml</th>
    <th>/src/main/resources/application.yml</th>
    <th>/src/main/java/com/../CloudConfigServerApplication.java</th>
  </tr>

  <tr>
    <td>
      <pre lang="xml">
&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.cloud&lt;/groupId&gt;
    &lt;artifactId&gt;spring-cloud-config-server&lt;/artifactId&gt;
&lt;/dependency&gt;
&lt;dependency&gt;
    &lt;groupId&gt;org.springframework.cloud&lt;/groupId&gt;
    &lt;artifactId&gt;spring-cloud-starter-netflix-eureka-client&lt;/artifactId&gt;
&lt;/dependency&gt;
      </pre>
    </td>
    <td>
      <pre lang="yml">
server:
  port: 9296
<br/>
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

> Configure Microservices (Config Clients)
```xml
<!-- Config Clients -->
<dependency>
   <groupId>org.springframework.cloud</groupId>
   <artifactId>spring-cloud-starter-config</artifactId>
</dependency>
```
Create bootstrap.yml (loads before application.yml)
```yml
# bootstrap.yml
spring:
  cloud:
    config:
      enabled: true
      uri: http://localhost:9296
```

</details>

<details><summary>Distributed Logging & Tracing in Microservices</summary>

Problem: In microservices, a single user request flows through multiple services. How do you trace it?
```
User Request → Gateway → User Service → Order Service → Payment Service
                                    ↓
                              Product Service

Which service failed? How long did each take?
```
Solution: Distributed tracing with Sleuth (trace IDs) + Zipkin (visualization)

Key Concepts: 
<ul>Trace ID & Span ID
<li>Trace ID: Unique identifier for entire request flow
<li>Span ID: Unique identifier for each service call
</ul>
Example:

```
[Gateway]     Trace: abc123, Span: 1
    ↓
[User Service]    Trace: abc123, Span: 2
    ↓
[Order Service]   Trace: abc123, Span: 3
    ↓
[Payment Service] Trace: abc123, Span: 4

Same Trace ID = Same user request
Different Span IDs = Different services
```

Setup Zipkin Server

Setup Zipkin cleint: add below dependencies in my-services (user, order, department)

Old Way (Deprecated):
```xml
<!-- ❌ Don't use - Sleuth deprecated -->
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-sleuth</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-zipkin</artifactId>
</dependency>
```

</details>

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



----

