# How to Master Java: The Complete 2027 Roadmap

**How to master Java** in 2027, from your first `main` method to virtual threads, Spring Boot, JVM tuning and production-grade design: this free roadmap lays out what to learn, in what order, how long each stage takes, the best free and paid Java courses and books, the tools Java teams actually use, projects to build, and answers to the questions people most often search for when they learn Java.

> Last reviewed: December 2026. Current long-term support (LTS) release: **Java 25** (September 2025). Latest feature release: **Java 27** (September 2026). The next LTS is expected to be Java 29 in September 2027, following the two-year LTS cadence. Check [dev.java](https://dev.java/) and the [JEP index](https://openjdk.org/jeps/0) for the latest.

## Table of Contents

- [Who This Roadmap Is For](#who-this-roadmap-is-for)
- [Java in 2027: What Changed](#java-in-2027-what-changed)
- [The Roadmap at a Glance](#the-roadmap-at-a-glance)
- [Stage 1: Setup and Programming Basics](#stage-1-setup-and-programming-basics)
- [Stage 2: Object-Oriented Java and Core APIs](#stage-2-object-oriented-java-and-core-apis)
- [Stage 3: Modern Java (Records, Sealed Types, Patterns, Streams)](#stage-3-modern-java-records-sealed-types-patterns-streams)
- [Stage 4: Tools, Testing and Build Systems](#stage-4-tools-testing-and-build-systems)
- [Stage 5: Concurrency and Virtual Threads](#stage-5-concurrency-and-virtual-threads)
- [Stage 6: Backend Development with Spring Boot (or Quarkus)](#stage-6-backend-development-with-spring-boot-or-quarkus)
- [Stage 7: The JVM, Performance and Mastery](#stage-7-the-jvm-performance-and-mastery)
- [Which JDK Should I Install?](#which-jdk-should-i-install)
- [Best Java Resources Compared](#best-java-resources-compared)
- [Books](#books)
- [Courses, Videos and Practice](#courses-videos-and-practice)
- [Tooling Cheat Sheet](#tooling-cheat-sheet)
- [Projects to Build, by Level](#projects-to-build-by-level)
- [Common Mistakes and How to Avoid Them](#common-mistakes-and-how-to-avoid-them)
- [How to Know You Have Mastered Java](#how-to-know-you-have-mastered-java)
- [FAQ](#faq)
- [Where to Go Next](#where-to-go-next)
- [Contributing](#contributing)

## Who This Roadmap Is For

- **Complete beginners** who picked Java as a first language (school, university, or job market reasons).
- **Developers from Python, JavaScript or C#** who need to work in a Java codebase.
- **Java developers stuck on Java 8 habits** who want to write modern Java (records, pattern matching, virtual threads).
- **Backend engineers** aiming for senior roles that require JVM, concurrency and performance knowledge.

Time estimates assume about **8-10 focused hours per week**.

## Java in 2027: What Changed

If your Java knowledge stops at Java 8 or 11, here is what you missed. All of these are final (not preview) features in Java 25 LTS:

| Feature | Version final | Why it matters |
|---|---|---|
| `var` for local variables | 10 | Less noise for obvious types |
| Switch expressions | 14 | `switch` returns a value, no fall-through bugs |
| Text blocks (`"""`) | 15 | Multi-line strings for JSON, SQL, HTML |
| Records | 16 | One-line immutable data classes |
| Pattern matching for `instanceof` | 16 | `if (o instanceof String s)` |
| Sealed classes and interfaces | 17 | Closed hierarchies the compiler can check |
| Virtual threads | 21 | Millions of cheap threads for blocking I/O code |
| Pattern matching for `switch` and record patterns | 21 | Algebraic-data-type style code in Java |
| Sequenced collections | 21 | `getFirst()`, `getLast()`, `reversed()` on lists, deques, sets and maps |
| Unnamed variables and patterns (`_`) | 22 | Ignore values you do not need |
| Stream gatherers | 24 | Custom intermediate stream operations |
| Compact source files and instance `main` methods | 25 | `void main() { IO.println("Hi"); }` with no class boilerplate |
| Module import declarations | 25 | `import module java.base;` |
| Flexible constructor bodies | 25 | Validate arguments before calling `super(...)` |
| Scoped values | 25 | Safer, cheaper alternative to `ThreadLocal` for virtual threads |

Still in preview or incubation as of Java 27 include structured concurrency, primitive types in patterns, and the Vector API; Project Valhalla's value classes are being targeted at later releases. Preview features need `--enable-preview` and can change, so learn them but do not depend on them in production.

**Practical takeaway:** learn Java 25 as your baseline. It is the LTS most new projects and frameworks target, and almost everything you learn applies to Java 21 codebases too.

## The Roadmap at a Glance

| Stage | Focus | Time | You can now... |
|---|---|---|---|
| 1 | Setup and basics | 3-5 weeks | Write programs with variables, loops, methods, arrays |
| 2 | OOP and core APIs | 4-6 weeks | Design classes, use collections, handle exceptions and files |
| 3 | Modern Java | 3-4 weeks | Use records, sealed types, pattern matching, lambdas and streams |
| 4 | Tools and testing | 2-3 weeks | Build with Maven or Gradle, test with JUnit, debug in an IDE |
| 5 | Concurrency | 4-6 weeks | Write correct multi-threaded code; use virtual threads |
| 6 | Backend with Spring Boot | 8-12 weeks | Ship a REST API with a database, security and tests |
| 7 | JVM and mastery | ongoing | Profile, tune GC, read bytecode, design large systems |

From zero, expect about **9-12 months** to be job-ready as a Java backend developer. An experienced programmer from another language can reach productive modern Java in **2-3 months**.

## Stage 1: Setup and Programming Basics

**Time:** 3-5 weeks (1-2 weeks if you already program).

**Set up:**
- Install a JDK 25 build (see [Which JDK Should I Install?](#which-jdk-should-i-install)). [SDKMAN!](https://sdkman.io/) makes switching versions easy on macOS and Linux.
- Install an IDE: [IntelliJ IDEA](https://www.jetbrains.com/idea/) (free Community features, paid Ultimate), [VS Code with the Java extensions](https://code.visualstudio.com/docs/languages/java), or [Eclipse](https://eclipseide.org/).
- Try snippets instantly in **JShell**, the Java REPL (`jshell` in your terminal).

**Learn:**
- Compact source files: since Java 25, a whole program can be

  ```java
  void main() {
      IO.println("Hello, Java!");
  }
  ```

  and run with `java Hello.java` with no compile step.
- Primitive types (`int`, `long`, `double`, `boolean`, `char`) vs reference types
- Strings, `StringBuilder`, string formatting
- Operators, `if`/`else`, loops, `switch` expressions
- Methods, parameters, return values, overloading
- Arrays and basic algorithms (search, sort, sum, max)
- Reading input and printing output
- Basic debugging with an IDE debugger

**Best free resources:**
- [Java Programming MOOC](https://java-programming.mooc.fi/) (University of Helsinki): free, hundreds of auto-graded exercises. One of the best free programming courses in any language.
- [dev.java Learn](https://dev.java/learn/): the official Java tutorials from the Java team at Oracle.
- [Think Java, 2nd edition](https://greenteapress.com/wp/think-java-2e/) by Allen Downey and Chris Mayfield: free book for beginners.

**Milestone:** you can write a number-guessing game, a grade calculator and a word counter without help.

## Stage 2: Object-Oriented Java and Core APIs

**Time:** 4-6 weeks.

**Learn:**
- Classes, objects, constructors, `this`, `static`
- Encapsulation, access modifiers (`private`, package-private, `protected`, `public`)
- Inheritance, `super`, method overriding, `@Override`
- Interfaces (with `default` and `static` methods), abstract classes
- Polymorphism and dynamic dispatch
- `equals`, `hashCode`, `toString` contracts (and why records generate them for you)
- **Collections Framework:** `List`/`ArrayList`, `Set`/`HashSet`/`TreeSet`, `Map`/`HashMap`/`TreeMap`, `Deque`/`ArrayDeque`, `Collections` and `List.of(...)` immutables
- Generics: type parameters, bounded types, wildcards (`? extends`, `? super`)
- Exceptions: checked vs unchecked, `try`/`catch`/`finally`, try-with-resources, custom exceptions
- Files and I/O with `java.nio.file` (`Path`, `Files.readAllLines`, `Files.writeString`)
- `java.time` for dates and times (never `java.util.Date` in new code)
- Packages and the classpath; a first look at modules

**Resources:**
- [Java Programming MOOC](https://java-programming.mooc.fi/) Part II.
- [Introduction to Programming Using Java](https://math.hws.edu/javanotes/) by David J. Eck: a free, long-running online textbook.
- [dev.java: Getting to Know the Language](https://dev.java/learn/) and the [Collections Framework tutorial](https://dev.java/learn/api/collections-framework/).

**Exercises:**
- Model a library system (books, members, loans) with classes and interfaces.
- Implement your own `ArrayList`-like dynamic array and a linked list, then compare with the JDK versions.
- Read a CSV file of transactions and print totals per category with a `Map`.

**Milestone:** you can design a small domain model and explain when to use `List` vs `Set` vs `Map`, and checked vs unchecked exceptions.

## Stage 3: Modern Java (Records, Sealed Types, Patterns, Streams)

**Time:** 3-4 weeks. This is what separates "Java 8 developers" from modern Java developers.

**Learn:**
- **Lambdas and functional interfaces:** `Function`, `Predicate`, `Supplier`, `Consumer`, method references
- **Streams:** `map`, `filter`, `flatMap`, `collect`, `Collectors.groupingBy`, `toList()`, and when a plain loop is clearer
- **`Optional`:** for return values that may be absent (not for fields or parameters)
- **Records:** immutable data carriers with compact constructors for validation
- **Sealed interfaces** plus **records** plus **pattern matching `switch`** = data-oriented programming
- **Text blocks**, `var`, switch expressions, unnamed variables (`_`)
- **Sequenced collections** (`getFirst`, `getLast`, `reversed`)
- **Stream gatherers** (Java 24+) for custom stream steps

```java
sealed interface Shape permits Circle, Rect {}
record Circle(double radius) implements Shape {}
record Rect(double w, double h) implements Shape {}

static double area(Shape s) {
    return switch (s) {
        case Circle(double r) -> Math.PI * r * r;
        case Rect(double w, double h) -> w * h;
        // no default needed: the compiler knows the hierarchy is complete
    };
}
```

**Resources:**
- [dev.java tutorials on records, pattern matching and lambdas](https://dev.java/learn/).
- [Inside Java](https://inside.java/): articles, podcasts and newsletters from the Java team.
- [Java YouTube channel](https://www.youtube.com/@java): official channel with the "JEP Café" and Newscast series explaining new features.
- *Modern Java in Action* (Manning, paid) for a deep treatment of lambdas and streams.

**Exercises:**
- Rewrite a Java 8-style codebase (getter/setter POJOs, `instanceof` chains) with records, sealed types and pattern matching.
- Process a large CSV with streams: top-N, grouping, averages. Then write the same thing with loops and compare readability.

**Milestone:** you reach for records and sealed interfaces naturally, and you can explain why a `switch` over a sealed type needs no `default`.

## Stage 4: Tools, Testing and Build Systems

**Time:** 2-3 weeks.

**Learn:**
- **Build tools:** [Maven](https://maven.apache.org/) (XML, convention-heavy, most common in enterprises) and [Gradle](https://gradle.org/) (Kotlin or Groovy DSL, flexible, standard for Android). Learn one well and be able to read the other.
- Dependency management, Maven Central, semantic versions, dependency trees (`mvn dependency:tree`, `gradle dependencies`)
- **Testing:** [JUnit](https://junit.org/) (JUnit 6 is the current generation; JUnit 5 is still everywhere), [AssertJ](https://assertj.github.io/doc/) for readable assertions, [Mockito](https://site.mockito.org/) for mocks, [Testcontainers](https://testcontainers.com/) for real databases in tests
- **Code quality:** [Checkstyle](https://checkstyle.org/), [SpotBugs](https://spotbugs.github.io/), [Error Prone](https://errorprone.info/), [PMD](https://pmd.github.io/), formatters such as [google-java-format](https://github.com/google/google-java-format) or [Spotless](https://github.com/diffplug/spotless)
- **Debugging:** breakpoints, conditional breakpoints, evaluate expression, stepping into library code
- **Logging:** SLF4J with Logback or Log4j 2
- Git and a CI pipeline that runs your tests on every push

**Best pick:** Maven if you are joining enterprise or Spring teams (most Spring Boot guides offer both); Gradle if you are heading to Android or want faster incremental builds. Use the wrapper scripts (`mvnw`, `gradlew`) so builds are reproducible.

**Milestone:** your projects build from a clean clone with one command, and every feature has unit tests.

## Stage 5: Concurrency and Virtual Threads

**Time:** 4-6 weeks. Concurrency bugs are the most expensive Java bugs; take this stage seriously.

**Learn:**
- Threads, `Runnable`, `Callable`, thread lifecycle
- Race conditions, visibility, the **Java Memory Model** and happens-before
- `synchronized`, `volatile`, `java.util.concurrent.locks`
- Atomic classes (`AtomicInteger`, `LongAdder`)
- Concurrent collections (`ConcurrentHashMap`, `CopyOnWriteArrayList`, `BlockingQueue`)
- **Executors** and thread pools, `ExecutorService`, `Future`
- `CompletableFuture` for async composition
- **Virtual threads** (Java 21+): `Executors.newVirtualThreadPerTaskExecutor()`, `Thread.ofVirtual()`; when they help (blocking I/O) and when they do not (CPU-bound work)
- **Scoped values** (final in Java 25) and **structured concurrency** (preview)
- Deadlocks, livelocks, starvation; reading thread dumps (`jcmd <pid> Thread.print`)

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    List<Future<String>> results = urls.stream()
        .map(url -> executor.submit(() -> fetch(url)))   // one cheap thread per request
        .toList();
    for (var f : results) IO.println(f.get());
}
```

**Resources:**
- *Java Concurrency in Practice* by Brian Goetz et al. (paid, 2006): still the definitive explanation of the memory model and safe publication. Pair it with modern docs for newer APIs.
- [dev.java: Virtual Threads](https://dev.java/learn/new-features/virtual-threads/) and [JEP 444: Virtual Threads](https://openjdk.org/jeps/444).
- [JEP 506: Scoped Values](https://openjdk.org/jeps/506).

**Exercises:**
- Build a web crawler that fetches 1,000 URLs with platform threads, then with virtual threads; measure and explain the difference.
- Implement a bounded producer-consumer queue with `wait`/`notify`, then with `BlockingQueue`.
- Write a thread-safe in-memory cache with expiry and test it under load.

**Milestone:** you can explain happens-before, find a data race in code review, and choose between a thread pool, virtual threads and `CompletableFuture`.

## Stage 6: Backend Development with Spring Boot (or Quarkus)

**Time:** 8-12 weeks, mostly building. Most Java jobs are backend jobs, and most of those use Spring.

**Learn:**
- HTTP, REST, JSON (Jackson), status codes, idempotency
- **[Spring Boot](https://spring.io/projects/spring-boot):** dependency injection, auto-configuration, `@RestController`, validation, configuration properties, profiles
- **Data access:** SQL first, then JDBC, Spring Data JPA / Hibernate (entities, relationships, the N+1 problem, transactions), or jOOQ for SQL-first code
- **Database migrations:** [Flyway](https://documentation.red-gate.com/flyway) or [Liquibase](https://www.liquibase.com/)
- **Security:** Spring Security, password hashing, sessions vs JWT, OAuth2/OIDC login
- **Testing:** `@SpringBootTest`, slice tests (`@WebMvcTest`, `@DataJpaTest`), Testcontainers
- **Observability:** Actuator, Micrometer metrics, structured logging, OpenTelemetry tracing
- **Packaging and deployment:** executable JARs, Docker images (Buildpacks or Jib), GraalVM native images
- Messaging basics (Kafka or RabbitMQ) and caching (Redis)

**Framework comparison:**

| Framework | Strengths | Best for |
|---|---|---|
| [Spring Boot](https://spring.io/projects/spring-boot) | Largest ecosystem, most jobs, huge documentation | Default choice for jobs and enterprise apps |
| [Quarkus](https://quarkus.io/) | Fast startup, low memory, strong native-image support, dev mode | Cloud-native and Kubernetes services |
| [Micronaut](https://micronaut.io/) | Compile-time DI, low memory | Microservices, serverless |
| [Helidon](https://helidon.io/) | Lightweight, built around virtual threads | Small services on modern Java |
| [Jakarta EE](https://jakarta.ee/) | Vendor-neutral standard APIs | Teams on application servers |

**Best pick:** Spring Boot. Start with the official [Spring Guides](https://spring.io/guides), generate projects at [start.spring.io](https://start.spring.io/), and read the [Spring Boot reference docs](https://docs.spring.io/spring-boot/).

**Milestone:** you have deployed a REST API with authentication, a PostgreSQL database, migrations, integration tests with Testcontainers, and metrics.

## Stage 7: The JVM, Performance and Mastery

**Time:** ongoing.

**Learn:**
- **How the JVM runs your code:** class loading, bytecode (`javap -c`), the interpreter, JIT compilers (C1, C2), deoptimization
- **Memory:** heap vs stack, object layout, compact object headers (product feature in Java 25), escape analysis
- **Garbage collectors:** G1 (default), ZGC (low pause, generational), Parallel, Serial, Shenandoah; reading GC logs (`-Xlog:gc*`); read the [HotSpot GC Tuning Guide](https://docs.oracle.com/en/java/javase/25/gctuning/)
- **Profiling and diagnostics:** JDK Flight Recorder and [JDK Mission Control](https://www.oracle.com/java/technologies/jdk-mission-control.html), [async-profiler](https://github.com/async-profiler/async-profiler), `jcmd`, `jstat`, heap dumps with [Eclipse MAT](https://eclipse.dev/mat/)
- **Benchmarking:** [JMH](https://github.com/openjdk/jmh); never trust a `System.nanoTime()` loop
- **Startup and footprint:** class data sharing, Project Leyden's ahead-of-time cache (`-XX:AOTCache`, Java 24+), [GraalVM Native Image](https://www.graalvm.org/)
- **Modules (JPMS)** and `jlink` for small runtime images
- **The specification:** the [Java Language Specification and JVM Specification](https://docs.oracle.com/javase/specs/)
- **Design:** *Effective Java* items, design patterns where they fit, API design, backward compatibility
- **Follow OpenJDK:** read JEPs, mailing lists and the [OpenJDK GitHub repo](https://github.com/openjdk/jdk); try early-access builds at [jdk.java.net](https://jdk.java.net/)

**Milestone:** you can diagnose a memory leak from a heap dump, explain a latency spike from a GC log, and back performance claims with JMH.

## Which JDK Should I Install?

All of these are builds of OpenJDK and are compatible for learning and most production use. The difference is license terms and support.

| Distribution | Cost | Notes |
|---|---|---|
| [Eclipse Temurin (Adoptium)](https://adoptium.net/) | Free | Community-built, widely used default |
| [Oracle JDK](https://www.oracle.com/java/technologies/downloads/) | Free under Oracle's NFTC terms for current releases; paid support | Check Oracle's license terms for your use |
| [Oracle OpenJDK builds](https://jdk.java.net/) | Free (GPLv2 + Classpath Exception) | Only updated for six months per release |
| [Amazon Corretto](https://aws.amazon.com/corretto/) | Free | Long-term updates from Amazon |
| [Microsoft Build of OpenJDK](https://learn.microsoft.com/en-us/java/openjdk/) | Free | Used across Azure |
| [Azul Zulu](https://www.azul.com/downloads/) | Free builds; paid support | Wide platform coverage |
| [GraalVM](https://www.graalvm.org/) | Free | Adds Native Image and polyglot features |

**Best pick for learners:** Eclipse Temurin 25 (LTS), installed with SDKMAN! or your OS package manager.

## Best Java Resources Compared

| Resource | Type | Cost | Level | Best for |
|---|---|---|---|---|
| [Java Programming MOOC (Helsinki)](https://java-programming.mooc.fi/) | Course + exercises | Free | Beginner | The best free structured start |
| [dev.java Learn](https://dev.java/learn/) | Official tutorials | Free | All | Modern features, JVM tools |
| [Think Java 2e](https://greenteapress.com/wp/think-java-2e/) | Book | Free | Beginner | Gentle introduction to programming |
| [Introduction to Programming Using Java (Eck)](https://math.hws.edu/javanotes/) | Book | Free | Beginner to intermediate | Thorough textbook, includes GUI with JavaFX |
| [Princeton IntroCS in Java](https://introcs.cs.princeton.edu/java/home/) | Booksite | Free (book paid) | Beginner | CS-flavoured programming with great exercises |
| [Algorithms, 4th ed. booksite](https://algs4.cs.princeton.edu/home/) | Booksite + code | Free site, paid book | Intermediate | Data structures and algorithms in Java |
| [Baeldung](https://www.baeldung.com/) | Articles | Free (some paid courses) | Intermediate | Answers to almost any "how do I do X in Java/Spring" |
| [Spring Guides](https://spring.io/guides) | Official tutorials | Free | Intermediate | Building real Spring apps step by step |
| *Effective Java* (Bloch) | Book | Paid | Intermediate to advanced | Writing correct, idiomatic Java |
| [Exercism Java track](https://exercism.org/tracks/java) | Exercises + mentoring | Free | Beginner to intermediate | Practice with feedback |

**Best pick:** the Helsinki MOOC (free) for fundamentals, dev.java for modern features, *Effective Java* for idioms, then the Spring Guides plus a real project.

## Books

**Free (legally free online):**
- [Think Java, 2nd edition](https://greenteapress.com/wp/think-java-2e/) by Allen B. Downey and Chris Mayfield (CC license, free PDF and HTML).
- [Introduction to Programming Using Java](https://math.hws.edu/javanotes/) by David J. Eck (free online textbook).
- [Crafting Interpreters](https://craftinginterpreters.com/) by Robert Nystrom: free online; the first half builds an interpreter in Java. Superb intermediate project book.

**Paid (worth buying):**
- *Effective Java*, 3rd edition, Joshua Bloch (Addison-Wesley, 2018): the most recommended Java book. Older than records and virtual threads, but its advice on API design, generics, exceptions and concurrency still holds.
- *Java Concurrency in Practice*, Brian Goetz et al. (Addison-Wesley, 2006): the classic on threads and the memory model.
- *Head First Java*, 3rd edition, Kathy Sierra, Bert Bates and Trisha Gee (O'Reilly, 2022): visual, beginner-friendly.
- *Core Java* (two volumes), Cay S. Horstmann (Pearson): comprehensive reference, updated for recent LTS releases.
- *Modern Java in Action*, Raoul-Gabriel Urma, Mario Fusco and Alan Mycroft (Manning, 2018): lambdas, streams, functional style.
- *The Well-Grounded Java Developer*, 2nd edition, Benjamin Evans, Jason Clark and Martijn Verburg (Manning, 2022): JVM internals, build tools, concurrency, beyond-the-basics topics.
- *Java Performance*, 2nd edition, Scott Oaks (O'Reilly, 2020): GC, JIT and profiling.

## Courses, Videos and Practice

- [Java Programming MOOC](https://java-programming.mooc.fi/): free, University of Helsinki.
- [dev.java](https://dev.java/learn/): free official tutorials, including JVM tools and security.
- [Java YouTube channel](https://www.youtube.com/@java): free, official; JEP Café and Java Newscast explain new features.
- [Spring YouTube channel](https://www.youtube.com/@SpringSourceDev) and [Spring Academy](https://spring.academy/): free and paid Spring courses from the Spring team.
- [Algorithms, Part I (Princeton, Coursera)](https://www.coursera.org/learn/algorithms-part1): free to audit; Java-based.
- [Exercism Java track](https://exercism.org/tracks/java): free practice with mentoring.
- [Codewars](https://www.codewars.com/) and [LeetCode](https://leetcode.com/): free practice problems in Java.
- [JetBrains Academy / Hyperskill](https://hyperskill.org/): paid project-based Java tracks.
- **Certification:** Oracle offers Java SE certifications such as the Java SE 21 Developer Professional exam (1Z0-830). They are paid and optional; check [Oracle University](https://education.oracle.com/) for the current exams.

## Tooling Cheat Sheet

| Task | Tool / command |
|---|---|
| Run a single file | `java Main.java` |
| REPL | `jshell` |
| Build | `./mvnw package` or `./gradlew build` |
| Run tests | `./mvnw test` or `./gradlew test` |
| See dependency tree | `./mvnw dependency:tree` or `./gradlew dependencies` |
| List JVM processes | `jps` or `jcmd` |
| Thread dump | `jcmd <pid> Thread.print` |
| Heap dump | `jcmd <pid> GC.heap_dump heap.hprof` |
| Start Flight Recorder | `jcmd <pid> JFR.start duration=60s filename=rec.jfr` |
| GC statistics | `jstat -gcutil <pid> 1000` |
| Disassemble bytecode | `javap -c -p MyClass.class` |
| Build a minimal runtime | `jlink --add-modules java.base --output myjre` |
| Static analysis | Error Prone, SpotBugs, Checkstyle, PMD |
| Benchmark | JMH |

## Projects to Build, by Level

**Beginner**
1. **Command-line to-do list** saved to a file with `java.nio.file`.
2. **Bank account simulator:** classes, exceptions for overdrafts, unit tests.
3. **Text adventure game:** rooms as a graph, commands parsed with `switch` expressions.

**Intermediate**
4. **Library management REST API** with Spring Boot, PostgreSQL, Flyway and Testcontainers.
5. **Concurrent web crawler** using virtual threads and a `ConcurrentHashMap` of visited URLs.
6. **Expense tracker** with records, sealed types for transaction kinds, and stream reports.
7. **Chat server** with plain sockets, then with WebSockets in Spring.

**Advanced**
8. **Interpreter for a small language** following [Crafting Interpreters](https://craftinginterpreters.com/).
9. **Key-value store** with a write-ahead log, compaction and a simple network protocol.
10. **Rate limiter library** (token bucket, sliding window) with JMH benchmarks and concurrency tests.
11. **Event-driven microservices** with Kafka, idempotent consumers and distributed tracing.
12. **Contribute to an open-source Java project** such as a library you use; start with documentation or "good first issue" labels.

## Common Mistakes and How to Avoid Them

| Mistake | Fix |
|---|---|
| Learning from Java 8-era tutorials only | Use dev.java and resources that cover Java 21+ |
| Comparing strings with `==` | Use `equals` (`==` compares references) |
| Overriding `equals` without `hashCode` | Override both, or use records |
| Catching `Exception` and ignoring it | Catch specific exceptions; log or rethrow with context |
| Returning `null` everywhere | Return empty collections; use `Optional` for absent return values |
| Mutable shared state across threads | Prefer immutability (records, `List.of`), confine state, or use concurrent collections |
| Using virtual threads for CPU-heavy work | Virtual threads help blocking I/O; use a bounded pool for CPU work |
| Deep inheritance hierarchies | Favor composition and interfaces; seal hierarchies you control |
| JPA N+1 queries | Use fetch joins or entity graphs; log SQL in development |
| "Tuning" the JVM without measuring | Measure with JFR and JMH first; defaults are good |

## How to Know You Have Mastered Java

You can:
- [ ] Write idiomatic modern Java with records, sealed types, pattern matching and streams
- [ ] Explain `equals`/`hashCode`, generics variance (`? extends` vs `? super`) and type erasure
- [ ] Choose the right collection and explain its complexity
- [ ] Explain the Java Memory Model, `volatile` and happens-before
- [ ] Use virtual threads correctly and know their limits
- [ ] Build, test and deploy a Spring Boot service with a database
- [ ] Read a GC log, take and analyse a heap dump, and profile with JFR or async-profiler
- [ ] Write a correct JMH benchmark
- [ ] Read a JEP and explain what it changes
- [ ] Review a colleague's pull request for concurrency and API design issues

## FAQ

**How long does it take to learn Java?**
For a complete beginner, the basics take about 2-3 months and job-ready backend skills (Java plus Spring, SQL, Git and testing) take about 9-12 months at 8-10 hours per week. An experienced developer from C#, Kotlin or C++ can be productive within weeks.

**Is Java still worth learning in 2027?**
Yes. Java runs a huge share of enterprise backends, banking and fintech systems, big data tools (Kafka, Spark, Flink, Elasticsearch), and Android's ecosystem. The language now ships a release every six months, and features like virtual threads and records have modernised it substantially.

**Which Java version should I learn?**
Java 25, the current LTS. Knowing Java 21 features covers most production code; knowing Java 25 covers new projects.

**Java or Python first?**
Python is quicker to start with. Java teaches types, compilation and object-oriented design more explicitly, which many universities prefer. If your goal is backend or enterprise jobs, Java is an excellent first language. Since Java 25, beginner programs need no class boilerplate, which narrows the gap.

**Java or Kotlin?**
Kotlin runs on the JVM and is the preferred language for Android. Java is still more common in backend job postings. Learning Java first makes Kotlin easy, and the reverse is also true; many teams use both.

**Is Java free to use?**
OpenJDK builds such as Eclipse Temurin, Amazon Corretto and Microsoft's build are free. Oracle JDK has its own license terms; read them before using it in production.

**Do I need Spring to get a Java job?**
For most backend roles, yes or something similar. Spring Boot appears in a large majority of Java backend job postings. Learn core Java first, then Spring Boot.

**What is the difference between JDK, JRE and JVM?**
The JVM runs bytecode. The JDK is the full development kit (compiler `javac`, tools, JVM, libraries). Separate JREs are no longer distributed by Oracle; you install a JDK, or ship a custom runtime made with `jlink`.

**Are Java certifications worth it?**
They can help in some enterprise and consulting markets and are a structured way to fill gaps, but they are optional. A portfolio of projects and open-source contributions often counts for more.

**What is Project Valhalla?**
An OpenJDK project adding value classes (objects without identity that can be stored flat in memory) and related changes. Parts are being targeted at upcoming releases; follow the [Valhalla project page](https://openjdk.org/projects/valhalla/) for status.

## Where to Go Next

- **Kotlin:** [Kotlin documentation](https://kotlinlang.org/docs/home.html), especially if you want Android or more concise JVM code.
- **Android:** [Android Developers](https://developer.android.com/courses) courses (Kotlin-first).
- **Data engineering on the JVM:** [Apache Kafka](https://kafka.apache.org/documentation/), [Apache Spark](https://spark.apache.org/docs/latest/), [Apache Flink](https://flink.apache.org/).
- **Distributed systems:** learn system design, caching, messaging and consistency models.
- **JVM internals:** Aleksey Shipilev's [JVM Anatomy Quarks](https://shipilev.net/jvm/anatomy-quarks/) series.
- **Stay current:** [Inside Java](https://inside.java/), the [JEP index](https://openjdk.org/jeps/0), and the [Java Almanac](https://javaalmanac.io/) for API differences between versions.

## Contributing

Spotted an outdated recommendation, a broken link or a great free Java resource that is missing? Open an issue or a pull request. Please keep additions:
- **Real and verified** (link to the official page),
- **Legally free** if listed as free,
- **Clearly marked** as paid when they cost money,
- Written in your own words.

If this helped you, a star helps others find it.

## More free resources
Part of the [Ralpberry Labs](https://github.com/Ralpberry-Labs) open-source collection. See also [Top 100 Open Source](https://github.com/Ralpberry-Labs/top-100-oss).
