
Monolythic convertion to Microservice
 * sync RestTemplate(7.10 removed)-Calls, assync (active-mq,kafka message queue broker eventdriven), API service time out (circuit brkaker  resulence4j RateLimit/TImeLimit/FallBackMethod) - Retry once on failure, Kafka message queues.
 - LogMonitoring (TraceId, SpanId) -> Zipkin, `slueth(removed in springBoot3)`/Micrometer sb-4
 - zool api gateway, Spring-cloud-starter-gateway
 - Eureka dicover server & registry name
while converting initial we follwed follwing steps:
 - Identify the services that need to saperated as individual/independent service. Functionally (order, order-item, order-volume, order-status) (advisor, advisor-placed-order, advisor-demo-order) (...)
 - Data prospective - if we are using any joins in b/w the identified services. those joins are repaced with unique-id of that perticular record. replace sql joins with rest-api calls.
 - Microservice communication like order to get advisor. Order has to make api call to advisor-service to get the the required information. 
   * these has to be sync calls with time out or any retry, order will wait/blocked untill the advisor request it processed and got the response.
   * Assync call kafka with fire the event to getthe details. the conumer will read and save it to db.  (question provide some example how it response back to callable feature?)
 - before development we need to finalize the endpoints that each services are using. develop swagger-documented api to check the services independently.
 - genereate the service (registry & dicovery) eureka. so that all the servcises are onnected to cented eureka server so that when some services are scaled up multiple they are loadbanced and the domain and port those services we no need wory based on the applicaiton name we have to hit the order and advisor servcises.
 - we need make sure to serve all the servcises are exposed outside with only one domain and they are connected only internally with applicaiton-names.
 - common config are maintained and used spring-cloud-config here we maintain the eureka server-details that all the micro services need to connect, log config ... . these cloud config the add at boot-level ex: bootstart.xml file. when their is change in common config we will change in single file.
 - logs to identify the status/processingtime/failed-service details form treace-id per request and span-id per service.

----

when each service is maintaining its own database. how you handle the db-Transactions. how do you make data-consistency over.
  ex: item x coint = 10.
  once we receive item place req of 1. then we to reduce the count and go for payment 
   * if payment success no problem in item count.
   * if payment fails we have to sure the count is 10
  saga with compensating transaction (saga big transaction bereak into multiple local transactions when one fails try to revert/revertdata)
  
Db passwords of prod must not be hard coded in yml file
```
 1. spring.database.password=${DB_Password}   - Environment variable
 2. spring-cloud-config  - externalize config
```
-----

order, payment, report
 - when order is placed or canceled thosed need to published with topic in kafaka so that report-service will get those details
 - when payment of an order is suceess or failed thosed need to published with topic in kafaka so that report-service will get those details as well
 - report servie will maintain its own db for the report by avoiding tight coupling.

-------

Rest apis versioning over all your microservices.
 - if we are migrating the version of rest-api or db-migration. we will go with
  URL-Versioning * old existing version with path /v1 it any using old app then it will point to /v1 with its depreated popup go with newer version
                 * new version /v2. here /v1 will be depocated will be removed in upcoming releases so go with the updated version of app
  EX: Jira UI change
On DB-migration as we migrated graph-db(orietdb) to RDBMS(mysql) once the test is done we have maintained both the servers with /v1 for orient and /v2 for mysql to check the functionality work on line we are processed the same requests into /v2 to check the functionality. if everything is fine then /v1 will marked as depricated. gradually /v1 support will be removed at some time /v1 itself removed. Route to `/v2 by default = /v1 → 302 redirect → /v2` (if user is enabled)

Idempotent in restfull api.

-------------------------------------------------------------------------------------------

> Spring profiles
```
applicaiton-profileName.yml
applicaiton-dev.yml
applicaiton-qa.yml
applicaiton-uat.yml

sping.profiles.active=dev
```
-------------------------------------------------------------------------------------------
> Some request hit's tomany times and taking time to response
```
@EnableCache  - Time to live in cache

@Cacheable(value="product", key="#id")
public Product getProduct(Long id} {  return dbcall(); } - First time makes db call, from second time onwords retun from cache

@CachePut(value="product", key="#pro.id") // update the prodcut with id in the cache
public Product update(Product pro} {  return dbcallToUpdate(); }

@CacheEvict(value="product", key="#id") // remove the prodcut with id in the cache
public Product delete(Long id} {  return dbcallTodelete(); }

cache holds data if the request happens from the applicaiton. if it takes places form sql workbench that latest data will be in the cache. 
```


-----------------------
Project sql query taking time
 - By adding index to sql where clause columns
 - Reduce joins if present to get only required columns of data

 
---------------------------
> faulttollarance to encuse the failue of one service doesnt impact the others

 1. time out
 2. retry (@Transactions) - retry attempts= 3 and delay-in-req/wait-duration next retry = 1000ms
 3. circuit breacker (service overload/shutdown) -  (continuous heartbeat on failure response circuit will break)
 4. fall back response (return safe response)

-----
> Stream API
```
second Highest:
List<Integer> list = Arrays.asList(3, 2, 5, 5, 4);
list.stream().distinct().sort( (a, b) -> b-a ).skip(1).findFirst().orElse(null) :: Integer
```

> Memory Model of Java8
```
HeapMemory
     Young Generation: Newly created objects - Frequently G.C
       old Generation: When used freq
	   Permenent Generation: Permenent
```

String Immutable - how to create it and its purpose

----

 * Ckecked Exception: program force to handle it.
 * Runtime/unchecked Exception: NullPointerException - String s = null;  s.length(); - Complitime it doesnt know unckecked, runtime leads to exception	   

Exception Handling in Spring
 * Global Level: @ContorllerAdvice @ExceptonHandler
 * Method Level

----

```
Authentication - Who you are
Autherizaition - you have permission to access
401 - UnAuth
403 - Forbiden
404
429 - 
```

------------------------
java21 - vertual-thread

------

Tech Stack you have and Tools used as of now