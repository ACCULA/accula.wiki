# Backend Development Stack

## What do we need

### Required

1. HTTP server (client requests handling)
2. HTTP client (requests to 3rd party services like Github)
3. Database
4. Database driver
5. Data format for client-server interconnection
6. Serialization/Deserialization
7. Build and dependency management system

### Optional

1. Dependency Injection
2. ORM (if data model will be relational)

## Requirements

1. Relevance (chosen technologies must be used in real enterprise applications)
2. Less boilerplate
3. An ability for effective CPU utilizing
4. Simple usage
5. Team members experience with chosen technologies
6. Open-source + suitable licensing

## Candidates

### HTTP

1. [Spring Boot over servlet container (classic)](https://spring.io/projects/spring-boot)
    * Classic: RestControllers, thread and connection per request model. Threads are idle most of the time
    * simple and time-tested
    * Many things integrated: DI, FasterXML Serialization/Deserialization
    * Spring Data
    * boring
    * not so fashionable at non-blocking technologies era
2. [Spring Boot Webflux](https://docs.spring.io/spring/docs/current/spring-framework-reference/web-reactive.html)
    * [Functional endpoints](https://docs.spring.io/spring/docs/current/spring-framework-reference/web-reactive.html#webflux-fn)
    * [Reactor Netty](https://projectreactor.io/docs/netty/release/reference/index.html)
    * All pros of previous one
    * Reactive
    * Non-blocking
    * At least 2 team members worked with that
    * Uses [Reactor](https://projectreactor.io/docs/core/release/reference/) - popular and helpful implementation of [Reactive Streams](https://www.reactive-streams.org/) specefication
    * Spring Data supports R2DBC
    * declarative
    * May be complex little-bit?
3. [Vert.x](https://vertx.io/docs/)
    * Interesting idea
    * Non-blocking
    * Reactive driver for SQL
    * Callbacks
    * None of the team members worked with that
    * Goes well with Kotlin coroutines. None of the team members has enough experience with kotlin
    * Kotlin is not a standard in enterprise
4. [Play framework](https://www.playframework.com/) with [Akka Streams](https://doc.akka.io/docs/akka/current/stream/index.html)
    * Cool so much!
    * Lot of DB integrations
    * So much verbose and really painful in Java
    * Only one team developer knows Scala well
    * Extremely complex!
5. [One-nio](https://github.com/odnoklassniki/one-nio)
    * Extremely fast
    * Own fast serialization
    * Too low-level for our project. Many things need to be written manually
6. [Netty](https://netty.io/)
    * In general same thing as one-nio
7. [Reactor-Netty](https://projectreactor.io/docs/netty/release/reference/index.html)
    * Netty plus Reactor, that makes easier to use R2DBC
    * Anyway many things need to be written manually

### Database

It looks like we'll use something relational because it's suitable for our domain.

1. PostgreSQL
    * Experience to work with
    * Actively used in enterprise
    * Lots of drivers exist
2. MySQL
    * ± same

### Драйвер

1. JDBC (classic)
    * time-tested
    * boring
    * blocking
2. ADBA
    * Looks like it's stillborn spec
3. [R2DBC](https://r2dbc.io/)
    * Reactive Streams
    * Non-blocking
    * r2dbc-pool
    * уже stable
    * supported in Spring Data
4. [Vert.x Reactive](https://vertx.io/docs/vertx-pg-client/java/)
    * Goes well with Vert.x
    * Technical preview stage
5. [Vert.x JDBC](https://vertx.io/docs/vertx-jdbc-client/java/)
    * Stable
    * JDBC =(

### Data format

1. JSON
    * Let's just stop here. It's used everywhere. A de-facto standard in the frontend world
2. XML
3. Protobuf

### Serialization/Deserialization

1. FasterXML Jackson
    * According to benchmarks - it's very fast for JSON
    * Spring default
2. GSON
    * Slower
3. Protobuf
    * unnecessarily for us
4. HTTP framework preinstalled solution
    * One-nio has its own fast serialization. Low-level so much

## Build and dependency management system

1. Maven
    * declarative
    * de-facto standard a few time ago
    * spaghetti XML
2. Ant + Ivy
    * it's already the last century
3. Gradle
    * declarative + imperative
    * kotlin / groovy
    * useful
    * becomes increasingly popular

## Summary

We should choose

* Java 14 (Is gonna be released 17 March)
* Spring Boot Webflux over Reactor-Netty
    * Functional endpoints
* Lombok
* R2DBC
   * Spring Data
   * pool
* PostgreSQL
* JSON
* FasterXML Jackson
* Gradle

Because it's relevant, powerful, suited well to each other, declarative, laconic, team members worked with that. And it finally meets all our requirements.

Traditional Spring Boot - is the nearest competitor, but it's too boring.

Vert.x - is another interesting option, but none of team members worked with that and some of its interesting features are in technical preview stage