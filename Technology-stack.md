# Technology stack

***

## Maven
We use [Apache Maven](https://maven.apache.org/) for project management;
This includes building, packaging, linting and testing.
Maven is widely used in industry and known among some of out team members.

***

## IDE
We suggest using [IntelliJ IDEA](https://www.jetbrains.com/idea/) since it
integrates well with out build system, has an excellent support for Java
development and is extensible with widely available plugins aligned with the
project needs.

We also highly suggest installing the google-java-format extension.

***

## Application framework

[Spring boot](https://spring.io/projects/spring-boot) is an easy-to-market
solution for developing Spring-based applications.
Spring boot comes with opinionated industry-based and well-tested default
configuration.
This allows us to start working right away with a widely used default
configuration, but also easily override any part of the stack to suit any
particular needs.


***

## Operating system

This project is expected to run in a [Debian 11
amd64](https://www.debian.org/releases/stable/amd64/) installation.
At the time of writing, there are no distribution nor architecture-specific
requirements, but this is the only supported configuration guaranteed to be
actively supported and maintained.

***

## Persistance

At the time of writing, we require a single persistance engine.

The project expects a PostgreSQL backend (and thus may use specific features of
[the PostgreSQL SQL dialect](https://www.postgresql.org/docs/14/sql.html)).

PostgreSQL is very well supported all along our framework, is tailored for our
project use-case and widely known by members of our team.

