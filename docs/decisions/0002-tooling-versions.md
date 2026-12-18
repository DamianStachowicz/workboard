# Tooling Versions

Date: 2026-12-18 - Status: Accepted

## Context

The project uses a Java backend, an Angular frontend, and PostgreSQL. These version baselines keep the stack compatible while preferring supported releases over floating major versions.

Spring Boot's BOM manages the versions of Hibernate, Jackson, JUnit, Mockito, Testcontainers, Flyway, and the PostgreSQL JDBC driver. They are not pinned independently in this ADR.

## Decision

| Technology | Version | Type | Source URL | Why |
| --- | --- | --- | --- | --- |
| Java | 25 LTS | Choice | <https://www.oracle.com/java/technologies/java-se-support-roadmap.html>, <https://docs.spring.io/spring-boot/4.2/system-requirements.html> | Java 25 is the latest LTS and is supported by Spring Boot 4.2. It provides a newer LTS baseline for learning without an immediate Java upgrade. |
| Spring Boot | 4.2.x | Choice | <https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes>, <https://docs.spring.io/spring-boot/4.2/reference/using/build-systems.html#using.build-systems.dependency-management> | Starting on the newer Spring generation lets this learning project use its APIs without a near-term major migration; its BOM keeps managed dependencies aligned. |
| Angular | 22.x | Choice | <https://angular.dev/reference/versions> | Angular 22 is the actively supported baseline; an exact major keeps its Node.js and TypeScript compatibility ranges meaningful. |
| TypeScript | >=6.0.0 <6.1.0 | Constraint | <https://angular.dev/reference/versions> | This is Angular 22's declared TypeScript range; a newer compiler is outside that compatibility guarantee. |
| Node.js | 26.x | Choice | <https://angular.dev/reference/versions>, <https://nodejs.org/en/about/previous-releases>, <https://github.com/nodejs/Release/blob/main/schedule.json> | Angular 22 accepts Node.js 26, whose scheduled end of life is April 30, 2029, versus April 30, 2028 for 24 and April 30, 2027 for 22. This gives the project more time before a required runtime upgrade. |
| PostgreSQL | 18 | Choice | <https://www.postgresql.org/docs/18/release-18.html>, <https://www.postgresql.org/support/versioning/>, <https://docs.hibernate.org/orm/7.4/dialect/>, <https://jdbc.postgresql.org/changelogs/2026-10-07-42.7.14-release/> | PostgreSQL 18 is an established, supported major with fixes through 18.7 and support through November 2030. PostgreSQL 19 was released on 2026-11-19; Hibernate 7.4 documents PostgreSQL 14 as its dialect minimum, not a PostgreSQL 19 guarantee, and pgjdbc 42.7.14 predates PostgreSQL 19. Use 18 until the PostgreSQL 19 combination is explicitly verified. |

Oracle's roadmap lists Premier Support through September 2030 for Java 25 and September 2028 for Java 21, and Extended Support through September 2033 and September 2031 respectively (or later). These dates apply to commercially supported Oracle JDK releases, not a guarantee of free updates. This personal-use project does not depend on commercial support: free builds are available for both versions, and the decision rests on the newer LTS baseline and Spring Boot compatibility, not Oracle's commercial support horizon.

## Consequences

- The TypeScript range is intentionally limited to Angular 22's supported range; moving to TypeScript 6.1 or later requires checking Angular compatibility first.
- The PostgreSQL Compose image must use the `18` major tag rather than a floating `latest` tag. This keeps local environments on the same major and avoids an unplanned major upgrade, which may require `pg_upgrade` or dump and restore.
- PostgreSQL 19 adoption is deferred until the managed JDBC driver and Hibernate version are verified against it, including an integration test.

## Alternatives

- Java 21 LTS was considered, but Java 25 is also an LTS release, is supported by Spring Boot 4.2, and provides a newer baseline for learning.
- Spring Boot 3.5 supports Java 25 and offers a more established generation, but starting on 4.2 avoids learning and then migrating from an older major in a new project. This trades the maturity and existing examples of 3.5 for exposure to the newer generation. See the [3.5 system requirements](https://docs.spring.io/spring-boot/3.5/system-requirements.html).
- Node.js 22 and 24 are compatible with Angular 22, but their scheduled end-of-life dates are April 30, 2027 and April 30, 2028, respectively, earlier than Node.js 26's April 30, 2029.
- PostgreSQL 19 was considered for its newer features and longer support end date, but it had been released only four weeks before this decision and the selected ORM/driver combination did not have explicit PostgreSQL 19 compatibility confirmation. PostgreSQL 18 is supported through 2030 and is the more conservative baseline.
- An unbounded TypeScript version was considered, but it could move beyond the range Angular 22 documents as compatible.
