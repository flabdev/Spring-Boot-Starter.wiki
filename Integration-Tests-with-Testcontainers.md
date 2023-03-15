<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-68b38aad-7fff-79d4-af42-063fee9d87bc"><p dir="ltr" style="line-height:1.68;text-align: center;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:26pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Integration Tests with Testcontainers</span></p><br /><p dir="ltr" style="line-height:1.7999999999999998;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:0pt 0pt 23pt 0pt;"><span style="font-size:12pt;font-family:Arial;color:#0a0a23;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">TestContainers is a library that helps you run module-specific Docker containers to simplify Integration Testing.</span></p><p dir="ltr" style="line-height:1.7999999999999998;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:0pt 0pt 23pt 0pt;"><span style="font-size:12pt;font-family:Arial;color:#0a0a23;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">These Docker containers are lightweight, and once the tests are finished the containers get destroyed.</span></p><h3 dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:25pt;padding:-7pt 0pt 0pt 0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#434343;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">How does it work?</span></h3><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Test containers is a Java library that provides functionality to handle a docker container. We can start any container by using the </span><a href="https://www.testcontainers.org/features/creating_container/" style="text-decoration:none;"><span style="font-size:12pt;font-family:Arial;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">GenericContainer</span></a><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> with any docker image, one of the specialized containers (e.g PostgreSqlContainer) provided by a module, or by programmatically creating our own image on the fly.</span></p></li></ul><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">To bind the container to the lifecycle of our JUnit tests, we can use the provided integration. Test containers also ensure that the application inside the container is started and ready to use, by providing a WaitStrategy.</span></p></li></ul><br /><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">TestContainers downloads the MySQL, Postgres, Kafka, and Redis images and runs in a container. The MySQL container will run a MySQL Database in a container and the test cases can connect to it on the local machine. Once the execution is over the Database will be gone – it just deletes from the machine. In the test cases, we can start as many container images as we want.</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:25pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">TestContainers supports JUnit 4, JUnit 5, and Spock</span></p></li></ul><br /><h3 dir="ltr" style="line-height:1.92;background-color:#ffffff;margin-top:0pt;margin-bottom:25pt;padding:16pt 0pt 0pt 0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#434343;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Benefits of Testcontainers</span></h3><ul style="margin-top:0;margin-bottom:0;padding-inline-start:48px;"><li dir="ltr" style="list-style-type:disc;font-size:12pt;font-family:Arial;color:#0a0a23;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.92;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#0a0a23;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Integration tests will point to the same version of the database as it&rsquo;s in production. So we can tie our TestContainer Database Image to the same version running on production.</span></p></li><li dir="ltr" style="list-style-type:disc;font-size:12pt;font-family:Arial;color:#0a0a23;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;" aria-level="1"><p dir="ltr" style="line-height:1.92;background-color:#ffffff;margin-top:0pt;margin-bottom:33pt;" role="presentation"><span style="font-size:12pt;font-family:Arial;color:#0a0a23;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Integration tests are a lot more reliable because both applications and tests are using the same database type and version and there won't be any compatibility issues in test cases.</span></p></li></ul><h2 dir="ltr" style="line-height:1.7999999999999998;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:0pt 0pt 8pt 0pt;"><span style="font-size:17pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Project Setup</span></h2><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">We are setting up the template project by using Java 17, Spring Data JPA, PostgreSQL, and Gradle/Maven. and we are using </span><a href="https://junit.org/junit5/" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">JUnit 5</span></a><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">, </span><a href="https://www.testcontainers.org/" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Testcontainers</span></a><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">, and </span><a href="https://rest-assured.io/" style="text-decoration:none;"><span style="font-size:11pt;font-family:Arial;color:#1155cc;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:underline;-webkit-text-decoration-skip:none;text-decoration-skip-ink:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">RestAssured</span></a><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"> for testing.</span></p><h3 dir="ltr" style="line-height:1.5;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:18pt 0pt 12pt 0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#24292f;background-color:#ffffff;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Test Dependencies</span></h3><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:0pt 0pt 12pt 0pt;"><span style="font-size:12pt;font-family:Arial;color:#24292f;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Following are the Test containers and RestAssured dependencies:</span></p><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:12pt;"><span style="font-size:12pt;font-family:Arial;color:#24292f;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">build.gradle</span></p><div dir="ltr" style="margin-left:0pt;" align="left">

ext {    set('testcontainersVersion', "1.17.6")}dependencies {    ...    ...    testImplementation 'org.testcontainers:junit-jupiter'    testImplementation 'org.testcontainers:postgresql'    testImplementation 'io.rest-assured:rest-assured'}dependencyManagement {    imports {        mavenBom "org.testcontainers:testcontainers-bom:${testcontainersVersion}"    }}
--


</div><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:0pt 0pt 12pt 0pt;"><br /></p><h3 dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:4pt 0pt 18pt 0pt;"><span style="font-size:13.999999999999998pt;font-family:Arial;color:#434343;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Results</span></h3><p dir="ltr" style="line-height:1.38;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:11pt;font-family:Arial;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:275px;"><img src="https://lh4.googleusercontent.com/2gfk3ZEWazLXpaICDq7aiC0DM-Hje3i6VRwQ7U00Q8mvEwhChvcmOTTD3bsuiMdGFyp-KoeSvGJ4-zYRbarJp0t8vHYuq-qKVmatlzhpdjvy_CulrjFNaN3S94-8v-NAAB0o2CgqVOmjCMDR3UEPp5E" width="624" height="275" style="margin-left:0px;margin-top:0px;" /></span></span></p><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:0pt;padding:0pt 0pt 18pt 0pt;"><span style="font-size:12pt;font-family:Arial;color:#24292f;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"><span style="border:none;display:inline-block;overflow:hidden;width:624px;height:356px;"><img src="https://lh6.googleusercontent.com/POsnBIMNsVVXxWGBiBNnQSl45l_A8DakXVnGYW77xFk2qd24FFFjc-ek29rRt9jRfyz34WgFONCDEBvDqEDUmUJN_bvEVnYGjZhzsyrpV-pZ9vjLyfVcbGrTwMruJBrdht33MhneLtjEwanMjWPevIg" width="624" height="356" style="margin-left:0px;margin-top:0px;" /></span></span></p><p dir="ltr" style="line-height:1.38;background-color:#ffffff;margin-top:0pt;margin-bottom:18pt;"><span style="font-size:12pt;font-family:Arial;color:#24292f;background-color:#ffffff;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Testcontainers enable using the real dependencies services like SQL databases, NoSQL datastores, and message brokers or any containerized services for that matter. This approach allows us to create reliable test suites improving confidence in our code.</span></p></b><br class="Apple-interchange-newline">Integration Tests with Testcontainers

TestContainers is a library that helps you run module-specific Docker containers to simplify Integration Testing.
These Docker containers are lightweight, and once the tests are finished the containers get destroyed.
How does it work?
Test containers is a Java library that provides functionality to handle a docker container. We can start any container by using the [GenericContainer](https://www.testcontainers.org/features/creating_container/) with any docker image, one of the specialized containers (e.g PostgreSqlContainer) provided by a module, or by programmatically creating our own image on the fly.

To bind the container to the lifecycle of our JUnit tests, we can use the provided integration. Test containers also ensure that the application inside the container is started and ready to use, by providing a WaitStrategy.

TestContainers downloads the MySQL, Postgres, Kafka, and Redis images and runs in a container. The MySQL container will run a MySQL Database in a container and the test cases can connect to it on the local machine. Once the execution is over the Database will be gone – it just deletes from the machine. In the test cases, we can start as many container images as we want.
TestContainers supports JUnit 4, JUnit 5, and Spock

Benefits of Testcontainers
Integration tests will point to the same version of the database as it’s in production. So we can tie our TestContainer Database Image to the same version running on production.
Integration tests are a lot more reliable because both applications and tests are using the same database type and version and there won't be any compatibility issues in test cases.
Project Setup
We are setting up the template project by using Java 17, Spring Data JPA, PostgreSQL, and Gradle/Maven. and we are using [JUnit 5](https://junit.org/junit5/), [Testcontainers](https://www.testcontainers.org/), and [RestAssured](https://rest-assured.io/) for testing.
Test Dependencies
Following are the Test containers and RestAssured dependencies:
build.gradle
ext {
    set('testcontainersVersion', "1.17.6")
}

dependencies {
    ...
    ...
    testImplementation 'org.testcontainers:junit-jupiter'
    testImplementation 'org.testcontainers:postgresql'
    testImplementation 'io.rest-assured:rest-assured'
}

dependencyManagement {
    imports {
        mavenBom "org.testcontainers:testcontainers-bom:${testcontainersVersion}"
    }
}





**How to use Testcontainers?**
Testcontainers library can be used to spin up desired services as docker containers and run tests against those services. We can use our testing library lifecycle hooks to start/stop containers using Testcontainers API.

@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
public class TodoControllerTests {
    @LocalServerPort
    private Integer port;

    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:14-alpine");

    @BeforeAll
    static void beforeAll() {
        postgres.start();
    }

    @AfterAll
    static void afterAll() {
        postgres.stop();
    }

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }

    @Autowired
    TodoRepository todoRepository;

    @BeforeEach
    void setUp() {
        todoRepository.deleteAll();
        RestAssured.baseURI = "http://localhost:" + port;
    }

    @Test
    void shouldGetAllTodos() {
        List<Todo> todos = List.of(
                new Todo(null, "Todo Item 1", false, 1),
                new Todo(null, "Todo Item 2", false, 2)
        );
        todoRepository.saveAll(todos);

        given()
                .contentType(ContentType.JSON)
                .when()
                .get("/todos")
                .then()
                .statusCode(200)
                .body(".", hasSize(2));
    }
}




Here we have defined a PostgreSQLContainer instance, started the container before executing tests and stopped it after executing all the tests using JUnit 5 test lifecycle hook methods.
The Postgresql container port (5432) will be mapped to a random available port on the host. This helps to avoid port conflicts and allows running tests in parallel. Then we are using SpringBoot's dynamic property registration support to add/override the datasource properties obtained from the Postgres container.
@DynamicPropertySource
static void configureProperties(DynamicPropertyRegistry registry) {
    registry.add("spring.datasource.url", postgres::getJdbcUrl);
    registry.add("spring.datasource.username", postgres::getUsername);
    registry.add("spring.datasource.password", postgres::getPassword);
}



In shouldGetAllTodos() test we are saving two Todo entities into the database using TodoRepository and testing GET /todos API endpoint to fetch todos using RestAssured.
We can run the tests directly from IDE or using the command ./gradlew test from the terminal.
Using Testcontainers JUnit 5 Extension
Instead of implementing JUnit 5 lifecycle callback methods to start and stop the Postgres container, we can use [Testcontainers JUnit 5 Extension annotations](https://www.testcontainers.org/quickstart/junit_5_quickstart/) to manage the container lifecycle as follows:
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@Testcontainers
public class TodoControllerTests {
    @Container
    static PostgreSQLContainer<?> postgres = new PostgreSQLContainer<>("postgres:14-alpine");

    @DynamicPropertySource
    static void configureProperties(DynamicPropertyRegistry registry) {
        registry.add("spring.datasource.url", postgres::getJdbcUrl);
        registry.add("spring.datasource.username", postgres::getUsername);
        registry.add("spring.datasource.password", postgres::getPassword);
    }
}



The Testcontainers JUnit 5 Extension will take care of starting the container before tests and stopping it after tests. If the container is a static field then it will be started once before all the tests and stopped after all the tests. If it is a non-static field then the container will be started before each test and stopped after each test.
Even if we don't stop the containers explicitly, Testcontainers will take care of removing the containers, using ryuk container behind the scenes, once all the tests are done. But it is recommended to clean up the containers as soon as possible.
Using Testcontainers JDBC URL
Testcontainers provides [special jdbc url support](https://www.testcontainers.org/modules/databases/jdbc/) which automatically spins up the configured database as a container.
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
@TestPropertySource(properties = {
    "spring.datasource.url=jdbc:tc:postgresql:14-alpine:///todos"
})
class ApplicationTests {

    @Test
    void contextLoads() {
    }
}



By setting the datasource url to jdbc:tc:postgresql:14-alpine:///todos (notice the special :tc prefix), Testcontainers automatically spin up the Postgres database using postgresql:14-alpine docker image. 
For more information on Testcontainers JDBC Support refer https://www.testcontainers.org/modules/databases/jdbc/
Verify the test cases by using 
$ ./gradlew test



Results


Testcontainers enable using the real dependencies services like SQL databases, NoSQL datastores, and message brokers or any containerized services for that matter. This approach allows us to create reliable test suites improving confidence in our code.