# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres
to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [15.9.1] - 2026-12-31

### Changed
- Maven wrapper: use the script-only wrapper of maven-wrapper 3.4.0 without the `maven-wrapper.jar`

## [15.9.0] - 2026-12-30

### Dependencies
- **org.codehaus.mojo:license-maven-plugin**: 2.10.1 → 2.11.0 (minor)
- **ch.admin.bit.jeap:jeap-license-template**: 1.23.0 → 1.24.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.38.0 → 0.41.0 (minor)

## [15.8.0] - 2026-12-29

### Dependencies
- **at.yawk.lz4:lz4-java**: 1.16.0 → 1.17.0 (minor)
- **io.github.classgraph:classgraph**: 6.0.3 → 6.0.4 (patch)
- **ch.admin.bit.jeap:jeap-license-template**: 1.22.0 → 1.23.0 (minor)
- **software.amazon.awssdk:bom**: 2.61.6 → 2.61.7 (patch)
- **com.fasterxml.uuid:java-uuid-generator**: 5.2.0 → 5.2.1 (patch)
- **io.floci:testcontainers-floci**: 2.18.1 → 2.19.0 (minor)
- **org.springdoc:springdoc-openapi-starter-webmvc-ui**: 3.3.0 → 3.3.1 (patch)
- **org.springdoc:springdoc-openapi-starter-common**: 3.3.0 → 3.3.1 (patch)

## [15.7.0] - 2026-12-29

### Security
- Override httpclient5 (managed by Spring Boot) from 5.6.5 to 5.6.6 to address CVE-2026-135460 and
  CVE-2026-135461 (certificate pinning bypass in `SpkiPinningClientTlsStrategy`).

## [15.6.0] - 2026-12-26

### Dependencies
- **org.xerial.snappy:snappy-java**: 1.1.10.12 → 1.1.10.13 (patch)
- **com.github.luben:zstd-jni**: 1.6.0-2 → 1.6.0-3 (patch)
- **ch.admin.bit.jeap:jeap-license-template**: 1.21.0 → 1.22.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.37.1 → 0.38.0 (minor)
- **net.javacrumbs.shedlock:shedlock-spring**: 7.12.0 → 7.13.0 (minor)
- **net.javacrumbs.shedlock:shedlock-provider-jdbc-template**: 7.12.0 → 7.13.0 (minor)
- **software.amazon.awssdk:bom**: 2.61.4 → 2.61.6 (patch)
- **org.opensearch.client:opensearch-java**: 3.11.0 → 3.11.1 (patch)

## [15.5.0] - 2026-12-22

### Dependencies
- **org.springframework.cloud:spring-cloud-dependencies**: 2026.0.0 → 2026.0.1 (patch)
- **io.github.git-commit-id:git-commit-id-maven-plugin**: 10.1.0 → 10.1.1 (patch)
- **ch.admin.bit.jeap:jeap-license-template**: 1.19.0 → 1.21.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.35.0 → 0.37.1 (minor)
- **software.amazon.awssdk:bom**: 2.61.1 → 2.61.4 (patch)
- **io.rest-assured:rest-assured**: 7.0.0 → 7.0.1 (patch)
- **io.rest-assured:spring-mock-mvc**: 7.0.0 → 7.0.1 (patch)
- **io.rest-assured:json-path-gpath**: 7.0.0 → 7.0.1 (patch)
- **io.rest-assured:xml-path-gpath**: 7.0.0 → 7.0.1 (patch)
- **io.rest-assured:json-path**: 7.0.0 → 7.0.1 (patch)
- **io.rest-assured:xml-path**: 7.0.0 → 7.0.1 (patch)
- **io.floci:testcontainers-floci**: 2.18.0 → 2.18.1 (patch)
- **software.amazon.msk:aws-msk-iam-auth**: 2.4.0 → 2.4.1 (patch)

## [15.4.1] - 2026-12-21

### Security
- Upgrade Spring Boot from 4.2.0 to 4.2.1. This brings Tomcat 11.0.30, Spring Framework 7.1.1, Spring Kafka 4.2.1 and
  Spring Security 7.2.1 and addresses the findings in tomcat-embed-core/-websocket, spring-core, spring-web,
  spring-webmvc, spring-context-support, spring-kafka and spring-security-oauth2-authorization-server.
- Upgrade Spring AI from 2.1.0 to 2.1.1 (DoS in mcp-spring-webmvc and spring-ai-starter-mcp-server-webmvc).
- Remove the `netty.version` and `postgresql.version` overrides, as Spring Boot 4.2.1 now manages the same versions
  (4.2.22.Final and 42.7.15).

## [15.4.0] - 2026-12-21

### Changed
- `-DskipTests` and `-DskipITs` work again as in plain Maven: `-DskipTests` skips the unit tests (Surefire) and
  `-DskipITs` the integration tests (Failsafe). Before, both were ignored, because `skip.surefire.tests` and
  `skip.failsafe.tests` defaulted to `false`. They now default to `${skipTests}` and `${skipITs}` and still work.
  See [docs/tests.md](docs/tests.md).

## [15.3.0] - 2026-12-19

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.14.0 → 1.19.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.30.0 → 0.35.0 (minor)
- **software.amazon.awssdk:bom**: 2.60.4 → 2.61.1 (minor)
- **org.springdoc:springdoc-openapi-starter-webmvc-ui**: 3.2.1 → 3.3.0 (minor)
- **org.springdoc:springdoc-openapi-starter-common**: 3.2.1 → 3.3.0 (minor)
- **org.wiremock.integrations:wiremock-spring-boot-standalone**: 4.4.3 → 4.4.5 (patch)

## [15.2.0] - 2026-12-18

### Security
- Upgrade Jackson 3.x (tools.jackson) from 3.2.4 to 3.3.1 and Jackson 2.x from 2.22.4 to 2.23.1 to address
  CVE-2026-142546 in jackson-databind.

## [15.1.1] - 2026-12-16

### Security
- Upgrade GlassFish JAXB from 4.0.9 to 4.0.10 to address CVE-2026-92877 in jaxb-core.

## [15.1.0] - 2026-12-15

### Dependencies
- **at.yawk.lz4:lz4-java**: 1.15.0 → 1.16.0 (minor)
- **com.github.luben:zstd-jni**: 1.6.0-1 → 1.6.0-2 (patch)
- **io.github.git-commit-id:git-commit-id-maven-plugin**: 10.0.2 → 10.1.0 (minor)
- **ch.admin.bit.jeap:jeap-license-template**: 1.13.0 → 1.14.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.29.0 → 0.30.0 (minor)
- **software.amazon.awssdk:bom**: 2.60.2 → 2.60.4 (patch)

## [15.0.0] - 2026-12-12

### Dependencies
- **software.amazon.awssdk:bom**: 2.60.0 → 2.60.2 (patch)
- **software.amazon.cryptools:AmazonCorrettoCryptoProvider**: 2.5.0 → 2.6.0 (minor)
- **io.floci:testcontainers-floci**: 2.17.0 → 2.18.0 (minor)
- **org.apache.maven:maven-artifact**: 3.10.2 → 3.10.3 (patch)
- **org.apache.maven:maven-compat**: 3.10.2 → 3.10.3 (patch)
- **org.apache.maven:maven-core**: 3.10.2 → 3.10.3 (patch)
- **org.apache.maven:maven-plugin-api**: 3.10.2 → 3.10.3 (patch)
- **org.eclipse.jgit:org.eclipse.jgit**: 7.8.1.202611041320-r → 8.0.0.202612020050-r (major)
- **software.amazon.jdbc:aws-advanced-jdbc-wrapper**: 4.7.0 → 4.8.0 (minor)

## [14.1.0] - 2026-12-11

### Security
- Fix vulnerability by overriding a version managed by Spring Boot:
  - **io.netty:netty-bom**: 4.2.20.Final → 4.2.22.Final (`netty.version`), CVE-2026-147430 in netty-codec-http3

## [14.0.0] - 2026-12-10

### Dependencies
- **io.github.classgraph:classgraph**: 4.8.201 → 6.0.3 (major)
- **org.codehaus.mojo:license-maven-plugin**: 2.10.0 → 2.10.1 (patch)
- **ch.admin.bit.jeap:jeap-license-template**: 1.11.0 → 1.13.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.27.0 → 0.29.0 (minor)
- **org.codehaus.plexus:plexus-utils**: 4.2.0 → 4.3.0 (minor)
- **org.codehaus.plexus:plexus-xml**: 4.2.1 → 4.2.2 (patch)

## [13.5.0] - 2026-12-09

### Security
- Fix vulnerability by overriding a transitive dependency version:
  - **io.github.classgraph:classgraph**: managed at 4.8.201 (was 4.8.120 via software.amazon.glue:schema-registry-serde,
    4.8.193 via org.openrewrite:rewrite-java), CVE-2026-145564

## [13.4.0] - 2026-12-08

### Dependencies
- **io.github.git-commit-id:git-commit-id-maven-plugin**: 10.0.1 → 10.0.2 (patch)
- **software.amazon.awssdk:bom**: 2.59.16 → 2.60.0 (minor)

## [13.3.0] - 2026-12-07

### Dependencies
- **ch.admin.bit.jeap:jeap-license-template**: 1.10.0 → 1.11.0 (minor)
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.26.0 → 0.27.0 (minor)
- **software.amazon.awssdk:bom**: 2.59.15 → 2.59.16 (patch)

## [13.2.0] - 2026-12-05

### Dependencies
- **at.yawk.lz4:lz4-java**: 1.14.1 → 1.15.0 (minor)
- **com.github.luben:zstd-jni**: 1.5.7-28 → 1.6.0-1 (minor)
- **org.codehaus.mojo:exec-maven-plugin**: 3.7.0 → 3.8.0 (minor)
- **org.codehaus.mojo:license-maven-plugin**: 2.9.0 → 2.10.0 (minor)
- **ch.admin.bit.jeap:jeap-license-template**: 1.5.0 → 1.10.0 (minor)
- **net.javacrumbs.shedlock:shedlock-spring**: 7.11.0 → 7.12.0 (minor)
- **net.javacrumbs.shedlock:shedlock-provider-jdbc-template**: 7.11.0 → 7.12.0 (minor)
- **software.amazon.awssdk:bom**: 2.59.7 → 2.59.15 (patch)

## [13.1.0] - 2026-12-04

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.14.1 → 0.26.0 (minor)

## [13.0.0] - 2026-12-03

### Changed
- REST Assured 7 renamed `json-path` and `xml-path` to `json-path-gpath` and `xml-path-gpath` and no longer
  brings them along with `rest-assured`. The new modules are now managed as well. **Breaking:** projects whose
  tests evaluate JSON or XML paths (e.g. `body("field", ...)`) fail with "no JSON path engine is on the
  classpath" until they add `io.rest-assured:json-path-gpath` (or `xml-path-gpath`) as a test dependency.
  `json-path` and `xml-path` stay managed for now; they relocate to the new names and are removed in REST Assured 8.

### Fixed
- Manage PostgreSQL JDBC 42.7.15 to fix SNYK-JAVA-ORGPOSTGRESQL-22911540,
  -22922528, -22928030, -22946104, -22953403, -22957226 and -22957227.

### Dependencies
- **io.rest-assured** (`rest-assured`, `spring-mock-mvc`, `json-path`, `xml-path`): 6.3.0 → 7.0.0 (major)

## [12.0.1] - 2026-12-01

### Changed
- Publish releases to Maven Central again

## [12.0.0] - 2026-11-24

### Changed
- Removed the `maven-compiler-plugin.version` pin: Spring Boot 4.2.0 manages the same version (3.16.0)

### Dependencies
- **org.springframework.boot:spring-boot-dependencies**: 4.1.2 → 4.2.0 (minor)
- **org.springframework.cloud:spring-cloud-dependencies**: 2025.1.4 → 2026.0.0 (major)
- **org.springframework.ai:spring-ai-bom**: 2.0.2 → 2.1.0 (minor)
- **ch.admin.bit.jeap:jeap-license-template**: 1.4.0 → 1.5.0 (minor)
- **software.amazon.awssdk:bom**: 2.59.3 → 2.59.7 (patch)
- **org.apache.maven:maven-artifact**: 3.10.1 → 3.10.2 (patch)
- **org.apache.maven:maven-compat**: 3.10.1 → 3.10.2 (patch)
- **org.apache.maven:maven-core**: 3.10.1 → 3.10.2 (patch)
- **org.apache.maven:maven-plugin-api**: 3.10.1 → 3.10.2 (patch)
- **org.springdoc:springdoc-openapi-starter-webmvc-ui**: 3.2.0 → 3.2.1 (patch)
- **org.springdoc:springdoc-openapi-starter-common**: 3.2.0 → 3.2.1 (patch)
- **software.amazon.jdbc:aws-advanced-jdbc-wrapper**: 4.6.0 → 4.7.0 (minor)
- **software.amazon.glue:schema-registry-serde**: 2.0.2 → 3.0.1 (major)

## [11.17.0] - 2026-11-21

### Dependencies
- **at.yawk.lz4:lz4-java**: 1.14.0 → 1.14.1 (patch)
- **org.sonarsource.scanner.maven:sonar-maven-plugin**: 5.8.0.7211 → 5.9.0.7382 (minor)
- **ch.admin.bit.jeap:jeap-license-template**: 1.3.0 → 1.4.0 (minor)
- **software.amazon.awssdk:bom**: 2.59.1 → 2.59.3 (patch)
- **org.codehaus.plexus:plexus-utils**: 4.1.0 → 4.2.0 (minor)
- **org.opensearch:opensearch-testcontainers**: 4.1.0 → 4.1.1 (patch)

## [11.16.0] - 2026-11-19

### Changed
- License compliance check accepts the MIT-0 license

## [11.15.0] - 2026-11-17

### Dependencies
- **com.github.luben:zstd-jni**: 1.5.7-26 → 1.5.7-28 (patch)
- **ch.admin.bit.jeap:jeap-license-template**: 1.2.0 → 1.3.0 (minor)
- **software.amazon.awssdk:bom**: 2.57.13 → 2.59.1 (minor)
- **org.apache.maven:maven-artifact**: 3.10.0 → 3.10.1 (patch)
- **org.apache.maven:maven-compat**: 3.10.0 → 3.10.1 (patch)
- **org.apache.maven:maven-core**: 3.10.0 → 3.10.1 (patch)
- **org.apache.maven:maven-plugin-api**: 3.10.0 → 3.10.1 (patch)
- **org.codehaus.plexus:plexus-xml**: 4.2.0 → 4.2.1 (patch)
- **org.opensearch.client:opensearch-java**: 3.10.0 → 3.11.0 (minor)

## [11.14.0] - 2026-11-14

### Dependencies
- **com.github.luben:zstd-jni**: 1.5.7-25 → 1.5.7-26 (patch)
- **org.scala-lang:scala-library**: 3.10.0 → 3.10.1 (patch)
- **org.codehaus.mojo:exec-maven-plugin**: 3.6.4 → 3.7.0 (minor)
- **org.codehaus.mojo:license-maven-plugin**: 2.8.0 → 2.9.0 (minor)
- **net.javacrumbs.shedlock:shedlock-spring**: 7.10.1 → 7.11.0 (minor)
- **net.javacrumbs.shedlock:shedlock-provider-jdbc-template**: 7.10.1 → 7.11.0 (minor)
- **software.amazon.awssdk:bom**: 2.57.11 → 2.57.13 (patch)
- **org.bouncycastle:bcpkix-jdk18on**: 1.86 → 1.87 (minor)
- **org.bouncycastle:bcprov-jdk18on**: 1.86 → 1.87 (minor)
- **io.confluent:kafka-avro-serializer**: 8.4.0 → 8.4.1 (patch)
- **software.amazon.glue:schema-registry-serde**: 2.0.1 → 2.0.2 (patch)
- **software.amazon.msk:aws-msk-iam-auth**: 2.3.9 → 2.4.0 (minor)

## [11.13.0] - 2026-11-10

### Dependencies
- **at.yawk.lz4:lz4-java**: 1.13.0 → 1.14.0 (minor)
- **software.amazon.awssdk:bom**: 2.57.10 → 2.57.11 (patch)

## [11.12.0] - 2026-11-09

### Dependencies
- **at.yawk.lz4:lz4-java**: 1.12.1 → 1.13.0 (minor)
- **org.codehaus.mojo:license-maven-plugin**: 2.7.1 → 2.8.0 (minor)
- **ch.admin.bit.jeap:jeap-license-template**: 1.1.1 → 1.2.0 (minor)
- **au.com.dius.pact.consumer:junit5**: 4.7.6 → 4.7.7 (patch)
- **au.com.dius.pact.provider:junit5**: 4.7.6 → 4.7.7 (patch)
- **au.com.dius.pact.provider:maven**: 4.7.6 → 4.7.7 (patch)
- **software.amazon.awssdk:bom**: 2.57.8 → 2.57.10 (patch)
- **com.networknt:json-schema-validator**: 3.0.8 → 3.0.9 (patch)
- **org.eclipse.jgit:org.eclipse.jgit**: 7.8.0.202609011348-r → 7.8.1.202611041320-r (patch)
- **software.amazon.jdbc:aws-advanced-jdbc-wrapper**: 4.5.0 → 4.6.0 (minor)

## [11.11.0] - 2026-11-03

### Dependencies
- **com.google.guava:guava**: 33.7.2-jre → 33.8.0-jre (minor)
- **com.google.guava:guava-testlib**: 33.7.2-jre → 33.8.0-jre (minor)

## [11.10.0] - 2026-11-03

### Added
- Added dependency management for `org.springframework.ai:spring-ai-bom` (Spring AI).

## [11.9.2] - 2026-10-31

### Dependencies
- **com.github.luben:zstd-jni**: 1.5.7-24 → 1.5.7-25 (patch)
- **au.com.dius.pact.consumer:junit5**: 4.7.5 → 4.7.6 (patch)
- **au.com.dius.pact.provider:junit5**: 4.7.5 → 4.7.6 (patch)
- **au.com.dius.pact.provider:maven**: 4.7.5 → 4.7.6 (patch)
- **software.amazon.awssdk:bom**: 2.57.4 → 2.57.8 (patch)

## [11.9.1] - 2026-10-28

### Security
- Fix CVE-2026-110879 and CVE-2026-54512 (deserialization of untrusted data in `DatabindContext`, SNYK-JAVA-COMFASTERXMLJACKSONCORE-21761837, SNYK-JAVA-TOOLSJACKSONCORE-21761838) by updating the Jackson BOMs:
  - **com.fasterxml.jackson:jackson-bom** (Jackson 2.x): 2.22.3 → 2.22.4 (patch)
  - **tools.jackson:jackson-bom** (Jackson 3.x): 3.2.3 → 3.2.4 (patch)

## [11.9.0] - 2026-10-27

### Dependencies
- **org.xerial.snappy:snappy-java**: 1.1.10.10 → 1.1.10.12 (patch)
- **org.eclipse.parsson:parsson**: 1.1.8 → 1.1.9 (patch)
- **org.jacoco:jacoco-maven-plugin**: 0.8.15 → 0.8.16 (patch)
- **ch.admin.bit.jeap:jeap-license-template**: 1.1.0 → 1.1.1 (patch)
- **software.amazon.awssdk:bom**: 2.57.3 → 2.57.4 (patch)
- **io.confluent:kafka-avro-serializer**: 8.3.2 → 8.4.0 (minor)

## [11.8.1] - 2026-10-27

### Dependencies
- **org.springframework.boot:spring-boot-dependencies**: 4.1.1 → 4.1.2 (patch)

### Removed
- Removed the version pins for **tomcat** (11.0.27), **postgresql** (42.7.14) and **protobuf-java** (4.36.2), as they are now identical to the versions managed by Spring Boot 4.1.2. The CVE fixes from 11.8.0 (tomcat-embed, postgresql) remain in effect.

## [11.8.0] - 2026-10-26

### Security
- Fix vulnerabilities by overriding transitive dependency versions:
  - **org.apache.tomcat.embed:tomcat-embed-\***: 11.0.25 → 11.0.27 (patch)
  - **org.postgresql:postgresql**: 42.7.13 → 42.7.14 (patch)
  - **com.google.guava:guava**: managed at 33.7.2-jre (was 32.x/33.5.0 transitively)
  - **org.xerial.snappy:snappy-java**: managed at 1.1.10.10 (was 1.1.10.7 transitively)
  - **org.eclipse.parsson:parsson**: managed at 1.1.8 (was 1.1.7 transitively)

## [11.7.0] - 2026-10-24

### Dependencies
- **org.springframework.cloud:spring-cloud-dependencies**: 2025.1.3 → 2025.1.4 (patch)
- **at.yawk.lz4:lz4-java**: 1.12.0 → 1.12.1 (patch)
- **software.amazon.awssdk:bom**: 2.57.0 → 2.57.3 (patch)
- **io.rest-assured:rest-assured**: 6.2.0 → 6.3.0 (minor)
- **io.rest-assured:spring-mock-mvc**: 6.2.0 → 6.3.0 (minor)
- **io.rest-assured:json-path**: 6.2.0 → 6.3.0 (minor)
- **io.rest-assured:xml-path**: 6.2.0 → 6.3.0 (minor)
- **org.springdoc:springdoc-openapi-starter-webmvc-ui**: 3.1.1 → 3.2.0 (minor)
- **org.springdoc:springdoc-openapi-starter-common**: 3.1.1 → 3.2.0 (minor)

## [11.6.0] - 2026-10-20

### Dependencies
- **com.github.luben:zstd-jni**: 1.5.7-23 → 1.5.7-24 (patch)
- **software.amazon.awssdk:bom**: 2.56.0 → 2.57.0 (minor)
- **io.floci:testcontainers-floci**: 2.16.1 → 2.17.0 (minor)

## [11.5.0] - 2026-10-17

### Dependencies
- **software.amazon.awssdk:bom**: 2.55.15 → 2.56.0 (minor)
- **io.rest-assured:rest-assured**: 6.1.0 → 6.2.0 (minor)
- **io.rest-assured:spring-mock-mvc**: 6.1.0 → 6.2.0 (minor)
- **io.rest-assured:json-path**: 6.1.0 → 6.2.0 (minor)
- **io.rest-assured:xml-path**: 6.1.0 → 6.2.0 (minor)
- **software.amazon.jdbc:aws-advanced-jdbc-wrapper**: 4.4.0 → 4.5.0 (minor)

## [11.4.1] - 2026-10-13

### Dependencies
- **com.github.luben:zstd-jni**: 1.5.7-22 → 1.5.7-23 (patch)
- **software.amazon.awssdk:bom**: 2.55.14 → 2.55.15 (patch)

## [11.4.0] - 2026-10-10

### Dependencies
- **com.github.luben:zstd-jni**: 1.5.7-21 → 1.5.7-22 (patch)
- **software.amazon.awssdk:bom**: 2.55.11 → 2.55.14 (patch)
- **io.rest-assured:rest-assured**: 6.0.1 → 6.1.0 (minor)
- **io.rest-assured:spring-mock-mvc**: 6.0.1 → 6.1.0 (minor)
- **io.rest-assured:json-path**: 6.0.1 → 6.1.0 (minor)
- **io.rest-assured:xml-path**: 6.0.1 → 6.1.0 (minor)
- **software.amazon.glue:schema-registry-serde**: 2.0.0 → 2.0.1 (patch)

## [11.3.0] - 2026-10-06

### Dependencies
- **com.github.luben:zstd-jni**: 1.5.7-20 → 1.5.7-21 (patch)
- **org.scala-lang:scala-library**: 3.9.0 → 3.10.0 (minor)
- **org.wiremock.integrations:wiremock-spring-boot-standalone**: 4.4.2 → 4.4.3 (patch)

## [11.2.0] - 2026-10-03

### Dependencies
- **software.amazon.awssdk:bom**: 2.55.7 → 2.55.11 (patch)
- **com.networknt:json-schema-validator**: 3.0.7 → 3.0.8 (patch)
- **org.apache.maven:maven-artifact**: 3.9.16 → 3.10.0 (minor)
- **org.apache.maven:maven-compat**: 3.9.16 → 3.10.0 (minor)
- **org.apache.maven:maven-core**: 3.9.16 → 3.10.0 (minor)
- **org.apache.maven:maven-plugin-api**: 3.9.16 → 3.10.0 (minor)

## [11.1.3] - 2026-10-01

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.11.0.2 → 0.14.1 (minor)

## [11.1.2] - 2026-10-01

### Dependencies
- **com.fasterxml.jackson:jackson-bom**: 2.22.2 → 2.22.3 (security patches for CVE-2026-91776 and CVE-2026-91777)
- **tools.jackson:jackson-bom**: 3.2.2 → 3.2.3 (security patches for CVE-2026-91776 and CVE-2026-91777)

## [11.1.1] - 2026-09-29

### Dependencies
- **software.amazon.awssdk:bom**: 2.55.6 → 2.55.7 (patch)
- **com.google.guava:guava-testlib**: 33.7.1-jre → 33.7.2-jre (patch)

## [11.1.0] - 2026-09-26

### Dependencies
- **at.yawk.lz4:lz4-java**: 1.11.3 → 1.12.0 (minor)
- **com.github.luben:zstd-jni**: 1.5.7-18 → 1.5.7-20 (patch)
- **software.amazon.awssdk:bom**: 2.55.2 → 2.55.6 (patch)
- **software.amazon.msk:aws-msk-iam-auth**: 2.3.8 → 2.3.9 (patch)

## [11.0.0] - 2026-09-22

### Dependencies
- **com.github.luben:zstd-jni**: 1.5.7-17 → 1.5.7-18 (patch)
- **org.scala-lang:scala-library**: 2.13.17 → 3.9.0 (major)
- **software.amazon.awssdk:bom**: 2.55.1 → 2.55.2 (patch)
- **org.wiremock.integrations:wiremock-spring-boot-standalone**: 4.2.3 → 4.4.2 (minor)

## [10.0.1] - 2026-09-22

### Fixed
- Pinned `org.scala-lang:scala-library` to 2.13.17 to fix CVE-2022-36944, a transitive dependency
  of `com.kjetland:mbknor-jackson-jsonschema_2.13` pulled in by `io.confluent:kafka-avro-serializer`
  and `software.amazon.glue:schema-registry-serde`.

## [10.0.0] - 2026-09-19

### Dependencies
- **com.github.luben:zstd-jni**: 1.5.7-16 → 1.5.7-17 (patch)
- **ch.admin.bit.jeap:jeap-license-template**: 1.0.3 → 1.1.0 (minor)
- **software.amazon.awssdk:bom**: 2.54.18 → 2.55.1 (minor)
- **com.google.protobuf:protobuf-java**: 4.36.1 → 4.36.2 (patch)
- **io.confluent:kafka-avro-serializer**: 8.3.1 → 8.3.2 (patch)
- **software.amazon.glue:schema-registry-serde**: 1.1.27 → 2.0.0 (major)

## [9.7.1] - 2026-09-17

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.11.0.1 → 0.11.0.2 (patch)

## [9.7.0] - 2026-09-17

### Dependencies
- **ch.admin.bit.jeap:jeap-central-publishing-maven-plugin**: 0.7.0.1 → 0.11.0.1 (minor)

## [9.6.2] - 2026-09-15

### Dependencies
- **at.yawk.lz4:lz4-java**: 1.11.2 → 1.11.3 (patch)
- **software.amazon.awssdk:bom**: 2.54.17 → 2.54.18 (patch)

## [9.6.1] - 2026-09-15

### Dependencies
- **com.fasterxml.jackson:jackson-bom**: 2.22.1 → 2.22.2 (security patch for CVE-2026-68497, CPU
  exhaustion via `Duration`/`XMLGregorianCalendar` deserialization)
- **tools.jackson:jackson-bom**: 3.1.5 → 3.2.2 (new override for the same CVE-2026-68497; this
  Jackson 3.x BOM was previously left unpinned)

## [9.6.0] - 2026-09-12

### Dependencies
- **org.codehaus.mojo:exec-maven-plugin**: 3.6.3 → 3.6.4 (patch)
- **org.apache.maven.plugins:maven-plugin-plugin**: 3.15.2 → 3.16.0 (minor)
- **net.javacrumbs.shedlock:shedlock-spring**: 7.10.0 → 7.10.1 (patch)
- **net.javacrumbs.shedlock:shedlock-provider-jdbc-template**: 7.10.0 → 7.10.1 (patch)
- **software.amazon.awssdk:bom**: 2.54.13 → 2.54.17 (patch)
- **org.bouncycastle:bcpkix-jdk18on**: 1.85 → 1.86 (minor)
- **org.bouncycastle:bcprov-jdk18on**: 1.85.2 → 1.86 (minor)
- **org.apache.maven.plugin-tools:maven-plugin-annotations**: 3.15.2 → 3.16.0 (minor)

## [9.5.0] - 2026-09-11

### Changed
- Introduced a new settings-based Pact broker configuration (`jeap.pact.broker.default-url`) while retaining the BIT Pact
  broker as default for now. Relying on the old default is deprecated, it will be removed in a future release. Configure
  your Pact broker by setting the new `jeap.pact.broker.default-url` property instead.
- Switched from the deprecated host/scheme/port Pact broker URL configuration to the `pactbroker.url` configuration. 

## [9.4.2] - 2026-09-10

### Dependencies
- **com.github.luben:zstd-jni**: 1.5.6-10 → 1.5.7-16 (security patch for CVE-2026-87795, out-of-bounds
  read; transitive dependency of `org.apache.kafka:kafka-clients`, not managed by Spring Boot)

## [9.4.1] - 2026-09-09

### Dependencies
- **io.netty:netty-bom**: 4.2.16.Final → 4.2.17.Final (security patch for CVE-2026-75595)

### Added
- CI check (`ci/check-version-pins.sh`, run by every CI build) that fails the
  build on version pins which are equal to or behind the version managed by the
  `spring-boot-dependencies` BOM, because such a pin no longer raises the version and becomes a
  downgrade at the next Spring Boot upgrade. See [docs/version-pin-check.md](docs/version-pin-check.md).

### Removed
- Version overrides due to CVEs that Spring Boot 4.1.1 already provides at the same or a newer version:
  `netty.version` (4.2.17.Final), `postgresql.version` (42.7.13), `logback.version` (1.5.38),
  `jackson-bom.version` (3.1.5) and `httpcore5.version` (5.4.3). Three of them had become downgrades.
- Version pins that repeated the version managed by Spring Boot 4.1.1, along with the
  `<dependencyManagement>` and `<pluginManagement>` entries that only carried them:
  `commons-lang3.version` (3.20.0), `jsonassert.version` (1.5.3), `testcontainers.version` (2.0.5),
  `maven-source-plugin.version` (3.4.0), `maven-javadoc-plugin.version` (3.12.0),
  `maven-enforcer-plugin.version` (3.6.3) and `build-helper-maven-plugin.version` (3.6.1). The
  effective versions are unchanged - they now come from the Spring Boot BOM.

## [9.4.0] - 2026-09-08

### Dependencies
- **org.sonarsource.scanner.maven:sonar-maven-plugin**: 5.7.0.6970 → 5.8.0.7211 (minor)
- **org.eclipse.jgit:org.eclipse.jgit**: 7.7.1.202607240634-r → 7.8.0.202609011348-r (minor)
- **org.springdoc:springdoc-openapi-starter-webmvc-ui**: 3.1.0 → 3.1.1 (patch)
- **org.springdoc:springdoc-openapi-starter-common**: 3.1.0 → 3.1.1 (patch)
- **org.wiremock.integrations:wiremock-spring-boot-standalone**: 4.2.2 → 4.2.3 (patch)

## [9.3.0] - 2026-09-05

### Dependencies
- **org.apache.maven.plugins:maven-compiler-plugin**: 3.15.0 → 3.16.0 (minor)
- **io.github.git-commit-id:git-commit-id-maven-plugin**: 10.0.0 → 10.0.1 (patch)
- **net.javacrumbs.shedlock:shedlock-spring**: 7.9.0 → 7.10.0 (minor)
- **net.javacrumbs.shedlock:shedlock-provider-jdbc-template**: 7.9.0 → 7.10.0 (minor)
- **software.amazon.awssdk:bom**: 2.54.9 → 2.54.13 (patch)
- **io.floci:testcontainers-floci**: 2.15.0 → 2.16.1 (minor)
- **org.opensearch.client:opensearch-java**: 3.9.0 → 3.10.0 (minor)
- **software.amazon.msk:aws-msk-iam-auth**: 2.3.7 → 2.3.8 (patch)

## [9.2.2] - 2026-09-03

### Dependencies
- **org.apache.tomcat.embed:tomcat-embed-core**: 11.0.23 → 11.0.25 (security patches for CVE-2026-65182, CVE-2026-65905 and CVE-2026-68525)

## [9.2.1] - 2026-09-01

### Dependencies
- **software.amazon.awssdk:bom**: 2.54.7 → 2.54.9 (patch)
- **com.google.protobuf:protobuf-java**: 4.36.0 → 4.36.1 (patch)

## [9.2.0] - 2026-08-29

### Dependencies
- **at.yawk.lz4:lz4-java**: 1.11.1 → 1.11.2 (patch)
- **net.javacrumbs.shedlock:shedlock-spring**: 7.8.0 → 7.9.0 (minor)
- **net.javacrumbs.shedlock:shedlock-provider-jdbc-template**: 7.8.0 → 7.9.0 (minor)
- **software.amazon.awssdk:bom**: 2.53.2 → 2.54.7 (minor)
- **com.google.protobuf:protobuf-java**: 4.35.1 → 4.36.0 (minor)
- **com.networknt:json-schema-validator**: 3.0.6 → 3.0.7 (patch)
- **io.floci:testcontainers-floci**: 2.14.0 → 2.15.0 (minor)
- **org.codehaus.plexus:plexus-utils**: 4.0.3 → 4.1.0 (minor)
- **org.codehaus.plexus:plexus-xml**: 4.1.1 → 4.2.0 (minor)
- **software.amazon.jdbc:aws-advanced-jdbc-wrapper**: 4.3.0 → 4.4.0 (minor)

## [9.1.0] - 2026-08-27

### Dependencies
- **com.fasterxml.jackson:jackson-bom**: 2.21.5 -> 2.22.1 (security patches)

## [9.0.3] - 2026-08-27

### Dependencies
- **org.springframework.cloud:spring-cloud-dependencies**: 2025.1.2 → 2025.1.3 (patch)
- Remove **org.springframework.cloud:spring-cloud-context**: pinned to 5.0.3 due to CVE-2026-59284 (Missing Authorization)

## [9.0.2] - 2026-08-27

### Dependencies
- **org.springframework.cloud:spring-cloud-context**: pinned to 5.0.3 due to CVE-2026-59284 (Missing Authorization)

## [9.0.1] - 2026-08-22

### Dependencies
- **org.springframework.boot:spring-boot-dependencies**: 4.1.0 → 4.1.1 (patch)

## [9.0.0] - 2026-08-20

### Dependencies
- **org.apache.avro:avro**: 1.12.1 → 1.12.2 (patch)
- **org.apache.avro:avro-compiler**: 1.12.1 → 1.12.2 (patch)

**Breaking:** Avro 1.12.2 hardens `org.apache.avro.util.ClassSecurityValidator`: classes referenced from Avro
schemas have to be trusted explicitly, otherwise Avro rejects them with a `SecurityException`. Libraries and
services therefore require jeap-messaging 17.17.0 or newer, which registers a validator trusting the jEAP and
application Avro classes.

## [8.13.0] - 2026-08-18

### Dependencies
- **software.amazon.awssdk:bom**: 2.53.1 → 2.53.2 (patch)
- **com.google.jimfs:jimfs**: 1.3.1 → 1.3.2 (patch)
- **io.floci:testcontainers-floci**: 2.13.0 → 2.14.0 (minor)
- **com.google.guava:guava-testlib**: 33.6.0-jre → 33.7.1-jre (minor)

## [8.12.1] - 2026-08-18

### Dependencies
- **at.yawk.lz4:lz4-java**: pinned to 1.11.1 due to CVE-2026-59949 (NULL pointer dereference / out-of-bounds read in the native XXHash implementations); transitive dependency of `org.apache.kafka:kafka-clients`, not managed by Spring Boot

## [8.12.0] - 2026-08-18

### Changed
- Manage the `sonar-maven-plugin` version in `pluginManagement` so that `mvn sonar:sonar` uses a fixed plugin version instead of the one resolved from the plugin prefix

## [8.11.0] - 2026-08-15

### Dependencies
- **net.javacrumbs.shedlock:shedlock-spring**: 7.7.0 → 7.8.0 (minor)
- **net.javacrumbs.shedlock:shedlock-provider-jdbc-template**: 7.7.0 → 7.8.0 (minor)
- **org.togglz:togglz-spring-boot-starter**: 4.6.2 → 4.6.4 (patch)
- **org.togglz:togglz-spring-security**: 4.6.2 → 4.6.4 (patch)
- **software.amazon.awssdk:bom**: 2.51.4 → 2.53.1 (minor)
- **com.fasterxml.uuid:java-uuid-generator**: 5.1.0 → 5.2.0 (minor)
- **com.google.jimfs:jimfs**: 1.3.0 → 1.3.1 (patch)
- **org.apache.commons:commons-text**: 1.12.0 → 1.15.0 (minor)

## [8.10.0] - 2026-08-13

### Changed
- Centralize `build-helper-maven-plugin` and `maven-plugin-plugin` versions into `pluginManagement` (previously duplicated across lib repos)

### Dependencies
- **org.apache.httpcomponents.core5:httpcore5**: 5.4.2 → 5.4.3 (CVE-2026-54399)

## [8.9.1] - 2026-08-12

### Changed
- update commons-lang3 from 3.17.0 to 3.20.0

## [8.9.0] - 2026-08-12

### Changed
- Centralize non-jeap 3rd-party dependency versions previously managed individually in lib repos (avro, testcontainers, springdoc-openapi, maven-plugin-annotations, etc.) into this parent's dependencyManagement

## [8.8.0] - 2026-08-11

### Dependencies
- **org.apache.commons:commons-collections4**: 4.5.0 → 4.6.0 (minor)
- **software.amazon.awssdk:bom**: 2.51.3 → 2.51.4 (patch)

## [8.7.1] - 2026-08-10

### Dependencies
- **au.com.dius.pact.consumer:junit5**: 4.7.4 → 4.7.5 (patch)
- **au.com.dius.pact.provider:junit5**: 4.7.4 → 4.7.5 (patch)
- **au.com.dius.pact.provider:maven**: 4.7.4 → 4.7.5 (patch)

## [8.7.0] - 2026-08-08

### Dependencies
- **au.com.dius.pact.consumer:junit5**: 4.7.3 → 4.7.4 (patch)
- **au.com.dius.pact.provider:junit5**: 4.7.3 → 4.7.4 (patch)
- **au.com.dius.pact.provider:maven**: 4.7.3 → 4.7.4 (patch)
- **software.amazon.awssdk:bom**: 2.50.3 → 2.51.3 (minor)
- **org.bouncycastle:bcprov-jdk18on**: 1.85 → 1.85.2 (patch)

## [8.6.1] - 2026-08-04

### Dependencies
- **software.amazon.awssdk:bom**: 2.50.2 → 2.50.3 (patch)

## [8.6.0] - 2026-08-01

### Dependencies
- **software.amazon.awssdk:bom**: 2.49.4 → 2.50.2 (minor)

## [8.5.6] - 2026-07-28

### Dependencies
- **software.amazon.awssdk:bom**: 2.49.3 → 2.49.4 (patch)

## [8.5.5] - 2026-07-25

### Dependencies
- **software.amazon.awssdk:bom**: 2.49.1 → 2.49.3 (patch)

## [8.5.4] - 2026-07-23

### Dependencies
- **ch.qos.logback:logback-core**: pinned to 1.5.37 due to Expression Injection vulnerability CVE-2026-13006 (full fix; 1.5.36 was only a partial fix)
- **org.apache.tomcat.embed:tomcat-embed-core**: pinned to 11.0.23 due to CVE-2026-55956 (Improper Authentication) and CVE-2026-55276 (Detection of Error Condition Without Action)

## [8.5.3] - 2026-07-23

### Dependencies
- **io.netty:netty-all**: pinned to 4.2.16.Final due to CVE-2026-59901, CVE-2026-55831, CVE-2026-55833, CVE-2026-56745
- **software.amazon.awssdk:bom**: 2.49.0 → 2.49.1 (patch)

## [8.5.2] - 2026-07-22

### Dependencies
- **org.postgresql:postgresql**: pinned to 42.7.12 due to CVE-2026-54291
- **com.fasterxml.jackson:jackson-bom**: pinned to 2.21.5 due to CVE-2026-54515, CVE-2026-59889, GHSA-mhm7-754m-9p8w
- **tools.jackson:jackson-bom**: pinned to 3.1.5 due to CVE-2026-59889
- **software.amazon.awssdk:bom**: 2.48.3 → 2.49.0 (minor)

## [8.5.1] - 2026-07-18

### Dependencies
- **software.amazon.awssdk:bom**: 2.48.0 → 2.48.3 (patch)

## [8.5.0] - 2026-07-15

### Dependencies
- **software.amazon.awssdk:bom**: 2.47.5 → 2.48.0 (minor)

## [8.4.0] - 2026-07-13

### Dependencies
- **software.amazon.awssdk:bom**: 2.46.17 → 2.47.5 (minor)
- **org.bouncycastle:bcpkix-jdk18on**: 1.84 → 1.85 (minor)
- **org.bouncycastle:bcprov-jdk18on**: 1.84 → 1.85 (minor)
- **io.rest-assured:rest-assured**: 6.0.0 → 6.0.1 (patch)
- **io.rest-assured:spring-mock-mvc**: 6.0.0 → 6.0.1 (patch)
- **io.rest-assured:json-path**: 6.0.0 → 6.0.1 (patch)
- **io.rest-assured:xml-path**: 6.0.0 → 6.0.1 (patch)

## [8.3.4] - 2026-06-29

### Dependencies
- **au.com.dius.pact.provider:maven**: 4.7.2 → 4.7.3 (patch)
- **au.com.dius.pact.provider:maven**: 4.7.2 → 4.7.3 (patch)
- **au.com.dius.pact.consumer:junit5**: 4.7.2 → 4.7.3 (patch)
- **au.com.dius.pact.provider:junit5**: 4.7.2 → 4.7.3 (patch)
- **au.com.dius.pact.provider:maven**: 4.7.2 → 4.7.3 (patch)
- **software.amazon.awssdk:bom**: 2.46.15 → 2.46.17 (patch)

## [8.3.3] - 2026-06-23

### Fixed
- Align property spring-boot.version with parent version (4.1.0)

## [8.3.2] - 2026-06-20

### Dependencies
- **au.com.dius.pact.provider:maven**: 4.7.1 → 4.7.2 (patch)
- **au.com.dius.pact.provider:maven**: 4.7.1 → 4.7.2 (patch)
- **au.com.dius.pact.consumer:junit5**: 4.7.1 → 4.7.2 (patch)
- **au.com.dius.pact.provider:junit5**: 4.7.1 → 4.7.2 (patch)
- **au.com.dius.pact.provider:maven**: 4.7.1 → 4.7.2 (patch)
- **software.amazon.awssdk:bom**: 2.46.13 → 2.46.15 (patch)

## [8.3.1] - 2026-06-18

### Dependencies
- **software.amazon.awssdk:bom**: 2.46.12 → 2.46.13 (patch)

## [8.3.0] - 2026-06-17

### Dependencies
- **org.springframework.boot:spring-boot-dependencies**: 4.0.7 → 4.1.0 (minor)
- **org.springframework.cloud:spring-cloud-dependencies**: 2025.1.1 → 2025.1.2 (patch)
- **software.amazon.awssdk:bom**: 2.46.9 → 2.46.12 (patch)

## [8.2.0] - 2026-06-12

### Dependencies
- update spring boot 4.0.6 → 4.0.7 (patch)
- update jacoco-maven-plugin 0.8.14 → 0.8.15 (patch)
- update aws.sdk 2.46.0 → 2.46.9 (patch)
- update protobuf-java 4.35.0 → 4.35.1 (patch)
- manage logstash version in parent to omit different versions in child modules

## [8.1.0] - 2026-06-03
- Updated maven-enforcer-plugin from 3.6.2 to 3.6.3
- Updated git-commit-id-maven-plugin from 9.0.2 to 10.0.0
- Updated pact-jvm from 4.6.20 to 4.7.1
- Updated togglz from 4.6.1 to 4.6.2
- Updated aws.sdk from 2.43.36 to 2.46.0
  - Users of ApacheHttpClient should switch to Apache5HttpClient
- Updated com.google.protobuf:protobuf-java (managed dependency) from 4.34.1 to 4.35.0
- Removed jackson dependency overwrite, spring boot 4.0.6 uses 3.1.2
- Added renovate configuration

## [8.0.2] - 2026-06-03
- re-add removed version-bump-postfix property to fix automated version update scripts

## [8.0.1] - 2026-06-01
- removed test scope from rest-assured dependencies as some projects use them in production for AfterDeployment tests

## [8.0.0] - 2026-06-01
- update version to 8.0.0 to prevent version problems

## [7.0.1] - 2026-06-01
- added rest-assured json-path and xml-path

## [7.0.0] - 2026-05-26
- Official release with spring boot 4
- Added org.apache.tomcat.embed:tomcat-embed-core as managed dependency with version 11.0.22 (replace 11.0.21) to fix CVEs
- added io.rest-assured:spring-mock-mvc as dependency
- Use new bump version patterns for maven helper plugin.

## [6.0.3] - 2026-04-16

### Changed

- Override org.thymeleaf:thymeleaf and org.thymeleaf:thymeleaf-spring6 to version 3.1.4.RELEASE due to CVE-2026-40477 and CVE-2026-40478

## [6.0.2] - 2026-04-13

### Changed

- Added org.apache.tomcat.embed:tomcat-embed-core as managed dependency with version 10.1.54 (replace 10.1.53) to fix CVE-2026-34483, CVE-2026-34486, CVE-2026-34487 

## [6.0.1] - 2026-04-13

### Changed

- Spring Boot 3.5.13 (updates spring-security to version without known vulnerabilities)

## [6.0.0] - 2026-04-02

### Changed

- Upgraded Java version from 21 to 25

## [5.20.0] - 2026-03-25

### Changed

- Updated maven-compiler-plugin from 3.14.1 to 3.15.0
- Updated shedlock from 7.5.0 to 7.7.0
- Updated pact-jvm from 4.6.19 to 4.6.20
- Updated togglz from 4.4.0 to 4.6.1
- Updated aws.sdk from 2.41.5 to 2.42.20

## [5.19.4] - 2026-03-23

### Changed

- Spring Boot 3.5.12 (updates spring-security to version without known vulnerabilities)
 
## [5.19.3] - 2026-03-12

### Changed

- Remove enforce-banned-dependencies

## [5.19.2] - 2026-03-10

### Changed

- Remove dependency management for assertj to use the latest version from spring boot

## [5.19.1] - 2026-03-10

### Changed

- Spring Boot 3.5.11 (updates zookeeper to version without known vulnerabilities)

## [5.19.0] - 2026-03-02

### Changed

- Pinned Jackson library version to 2.21.1 to fix GHSA-72hv-8253-57qq

## [5.18.0] - 2026-02-25

### Added
- Add confluent repository to pom.xml for confluent dependency access in OSS

## [5.17.1] - 2026-01-27

### Changed

- Spring Boot 3.5.10
- Pin assertj-core to 3.27.7 due to CVE-2026-24400

## [5.17.0] - 2026-01-14

### Changed

- Updated maven-source-plugin from 3.3.1 to 3.4.0
- Updated maven-enforcer-plugin from 3.6.1 to 3.6.2
- Updated shedlock from 6.10.0 to 7.5.0
- Updated jacoco-maven-plugin from 0.8.13 to 0.8.14
- Updated exec-maven-plugin from 3.6.0 to 3.6.3
- Updated aws.sdk from 2.34.6 to 2.41.5
- Updated bcpkix-jdk18on fom 1.82 to 1.83
- Updated bcprov-jdk18on fom 1.82 to 1.83
- Updated org.codehaus.mojo-license-maven-plugin from 2.7.0 to 2.7.1
- Updated yawk-lz4-java from 1.10.1 to 1.10.2

## [5.16.8] - 2026-01-07

### Changed

- Pin at.org.bitbucket.b_c jose4j version to 0.9.6 to address CVE-2024-29371

## [5.16.7] - 2025-12-22

### Changed

- Update pact jvm version from 4.6.17 to 4.6.19 to address CVE-2025-66516

## [5.16.6] - 2025-12-19

### Changed

- Upgraded spring boot from 3.5.8 to 3.5.9
- Pin at.org.bitbucket.b_c jose4j version to 0.9.5 to address CVE-2024-29371

## [5.16.5] - 2025-12-16

- add mockito as an agent also to default maven-surefire-plugin configuration to prevent logged warnings

## [5.16.4] - 2025-12-15

- add mockito as an agent to prevent logged warnings

## [5.16.3] - 2025-12-08

- Pin at.yawk.lz4 lz4-java version to 1.10.1 to address CVE-2025-66566
- Revert previous fix 

- ## [5.16.2] - 2025-12-08

- Pin lz4-java version to 1.10.1 to address CVE-2025-66566

## [5.16.1] - 2025-12-04

- Pin version of lz4-java to 1.8.1 to fix CVE-2025-12183

## [5.16.0] - 2025-11-27

- Add compiler args (parameters:true, proc:full) for Java 25 compatibilty
- Spring Boot 3.5.8

## [5.15.1] - 2025-11-12

- Added automatic publishing of consumer pacts to the pact maven plugin management. Developers no longer need to manually
  configure the publish goal in their pact consumers. The execution is bound to the install phase to prevent
  race conditions with pact file creation during the test phase.

## [5.15.0] - 2025-10-02

### Changed

- Updated maven-compiler-plugin from 3.14.0 to 3.14.1
- Updated maven-javadoc-plugin from 3.11.2 to 3.12.0
- Updated shedlock from 6.9.2 to 6.10.0
- Updated exec-maven-plugin from 3.5.1 to 3.6.0
- Updated aws.sdk from 2.32.14 to 2.34.6
- Updated bcpkix-jdk18on fom 1.81 to 1.82
- Updated bcprov-jdk18on fom 1.81 to 1.82
- Updated org.codehaus.mojo-license-maven-plugin from 2.6.0 to 2.7.0


## [5.14.0] - 2025-09-18

### Changed

- Upgraded to Spring Boot 3.5.6.

## [5.13.0] - 2025-08-25

### Changed

- Upgraded to Spring Boot 3.5.5.

## [5.12.1] - 2025-08-14

### Changed

- Added netty with version 4.1.124.Final (replace 4.1.123.Final) to fix CVE-2025-55163

## [5.12.0] - 2025-08-04

### Changed

- Updated Spring Boot from 3.5.3 to 3.5.4
- Updated maven-enforcer-plugin from 3.6.0 to 3.6.1
- Updated shedlock from 6.9.0 to 6.9.2
- Updated exec-maven-plugin from 3.5.0 to 3.5.1
- Updated aws.sdk from 2.31.76 to 2.32.14

## [5.11.0] - 2025-07-04

### Changed

- Updated Spring Boot from 3.4.6 to 3.5.3
- Updated Spring Cloud from 2024.0.1 to 2025.0.0
- Updated spring-security-oauth2-authorization-server from 1.4.3 to 1.5.1
- Updated maven-enforcer-plugin from 3.5.0 to 3.6.0
- Updated build-helper-maven-plugin from 3.6.0 to 3.6.1
- Updated shedlock from 6.8.0 to 6.9.0
- Updated aws.sdk from 2.31.54 to 2.31.76
- Updated bcpkix-jdk18on from 1.80 to 1.81
- Updated bcprov-jdk18on from 1.80 to 1.81
- Updated org.codehaus.mojo-license-maven-plugin from 2.5.0 to 2.6.0
- Updated maven-gpg-plugin from 3.2.7 to 3.2.8
- Updated com.google.protobuf:protobuf-java (managed dependency) from 3.25.5 to 3.25.8
- Removed postgresql as managed dependency
- Removed tomcat-embed-core as managed dependency

## [5.10.2] - 2025-06-18

### Added

- Added com.google.protobuf:protobuf-java as managed dependency with version 3.25.5 (replace 3.25.3) to fix CVE-2024-7254

## [5.10.1] - 2025-06-17

### Added

- Added org.apache.tomcat.embed:tomcat-embed-core as managed dependency with version 10.1.42 (replace 10.1.41) to fix CVE-2025-48988

## [5.10.0] - 2025-06-13

### Added

- Added org.postgresql:postgresql as managed dependency with version 42.7.7 to fix CVE-2025-49146

## [5.9.0] - 2025-06-03

### Changed

- Updated Spring Boot from 3.4.5 to 3.4.6
- Updated git-commit-id-maven-plugin from 9.0.1 to 9.0.2
- Updated shedlock from 6.4.0 to 6.8.0
- Updated exec-maven-plugin from 3.5.0 to 3.5.1
- Updated aws.sdk from 2.31.31 to 2.31.54

## [5.8.1] - 2025-05-26

### Changed

- Automation of jeap maven parent version bump

## [5.8.0] - 2025-04-30

### Changed

- Updated Spring Boot from 3.4.4 to 3.4.5
- Updated spring-security-oauth2-authorization-server from 1.4.2 to 1.4.3
- Updated shedlock from 6.3.0 to 6.4.0
- Updated commons-collections4 from 4.4 to 4.5.0
- Updated jacoco-maven-plugin from 0.8.12 to 0.8.13
- Updated aws.sdk from 2.31.8 to 2.31.31

## [5.7.1] - 2025-04-02

### Changed

- Add EPL 2.0 as acceptable license with different URL

## [5.7.0] - 2025-03-27

### Changed

- Updated Spring Boot from 3.4.3 to 3.4.4
- Updated Spring Cloud from 2024.0.0 to 2024.0.1
- Updated spring-security-oauth2-authorization-server from 1.4.0 to 1.4.2
- Updated maven-compiler-plugin from 3.13.0 to 3.14.0
- Updated maven-javadoc-plugin from 3.11.0 to 3.11.1
- Updated shedlock from 6.0.2 to 6.3.0
- Updated pact-jvm from 4.6.15 to 4.6.17
- Updated aws sdk from 2.30.32 to 2.31.8
- Updated bcpkix-jdk18on from 1.79 to 1.80
- Updated bcprov-jdk18on from 1.79 to 1.80
- Updated org.codehaus.mojo-license-maven-plugin from 2.4.0 to 2.5.0
- Updated jeap-license-template from 1.0.2 to 1.0.3
- Updated AmazonCorrettoCryptoProvider from 2.4.1 to 2.5.0
- Updated commit-id plugin to io.github.git-commit-id:git-commit-id-maven-plugin 9.0.1
- Removed Lombok version (included with Spring Boot)

## [5.6.1] - 2025-03-06

### Fixed

- Fixed license whitelist regexp for URL with + character

## [5.6.0] - 2025-03-06

### Changed

- Updated AWS SDK version from 2.20.91 to 2.30.32

## [5.5.5] - 2025-03-04

### Changed

- Updated Spring Boot to 3.4.3

## [5.5.4] - 2025-02-12

### Changed

- Consume GPG passphrase from env var MAVEN_GPG_PASSPHRASE as recommended by the maven-gpg-plugin
- Update maven-gpg-plugin to latest version 3.2.7

## [5.5.3] - 2025-02-12

### Changed

- Extended the regular expression for matching the 'Eclipse Public License v2.0' to also match
  if the license version is written as "v. 2.0".

## [5.5.2] - 2025-02-11

### Changed

- Include artifact version in maven central deployment name
- Generate git.commit.id property
- Manage dependency AmazonCorrettoCryptoProvider

## [5.5.1] - 2025-02-10

### Changed

- Validate maven central publish first, then deploy to repository

## [5.5.0] - 2025-02-07

### Changed

- Added maven central publish profile
- Updated Spring Boot to 3.4.2

## [5.4.1] - 2024-12-31

### Changed

- Updated Spring Boot to 3.4.1

## [5.4.0] - 2024-12-18

### Changed

- Updated Spring Boot to 3.4.0

## [5.3.0] - 2024-12-06

### Changed

- Prepare repository for Open Source distribution

## [5.2.5] - 2024-11-14

### Changed

- Updated license template to 1.0.2

## [5.2.4] - 2024-11-13

### Changed

- Added profile to run license compliance plugin during the build

## [5.2.3] - 2024-11-13

### Changed

- Added urls / developers information to pom.xml

## [5.2.2] - 2024-11-12

### Changed

- Run aggregate goal for license maven plugin in default (generate-resources) phase to avoid running it in phases
  where dependencies are not yet resolved, and to avoid running it event for CLI invocations of plugins   

## [5.2.1] - 2024-11-07

### Changed

- set release java version instead of source and target for maven compiler plugin

## [5.2.0] - 2024-11-05

### Changed

- Add version/configuration management for license plugins

## [5.1.1] - 2024-10-31

### Changed

- Upgraded spring boot from 3.3.4 to 3.3.5

## [5.1.0] - 2024-09-19

### Changed

- Upgraded spring boot from 3.3.3 to 3.3.4


## [5.0.0] - 2024-09-06

### Changed

- Upgraded Java version from 17 to 21
- Upgraded spring boot from 3.3.2 to 3.3.3
- Upgraded spring-security-oauth2-authorization-server from 1.1.3 to 1.3.2
- Upgraded third party library versions

## [4.11.1] - 2024-08-21

### Changed

- Generate manifest entries including the artifact version in jar files

## [4.11.0] - 2024-08-06

### Changed

- Use project.version as app version for Pacts (removed project.version.without.snapshot)
- Spring Boot 3.3.1 --> 3.3.2 upgrade

## [4.10.0] - 2024-07-12

### Changed

- Upgraded Spring boot version to 3.3.1

## [4.9.0] - 2024-07-03

### Changed

- Set deployAtEnd=true by default for the maven deploy plugin to avoid issues with incomplete publication

## [4.8.3] - 2024-05-02

### Changed

- Spring boot patch version upgrade to 3.2.5

## [4.8.2] - 2024-03-27

### Changed

- Spring boot patch version upgrade to 3.2.4

## [4.8.1] - 2024-03-11
### Added
- Added a pre-configuration for the pact mockserver to add the close header by default to fix failing pact consumer tests that are using cached connections.

## [4.8.0] - 2024-03-04
### Added
- Upgraded from Spring Boot 3.2.2 to 3.2.3.
- Upgraded Pact JVM from 4.6.6 to 4.6.7
- Added dependency management for bcprov-jdk18on (used by the legacy jEAP message encryption feature)

## [4.7.0] - 2024-02-16
### Added
- Added Maven Enforcer Plugin: Checks the use of Reactive and shows a Deprecation-Warning

## [4.6.1] - 2024-02-07
### Changed
- Upgraded pact jvm version to latest fix version 4.6.6.

## [4.6.0] - 2024-02-01
### Changed
- Started to manage the bouncycastle bcpkix-jdk18on version.

## [4.5.0] - 2024-01-25
### Changed
- Upgraded spring boot from 3.2.1 to 3.2.2

## [4.4.1] - 2024-01-22

### Fixed

- Use correct parameter format for the maven-compiler-plugin to fix metadata generation for reflection on method
  parameters

## [4.4.0] - 2024-01-16
### Changed
- Upgraded spring boot from 3.2.0 to 3.2.1

## [4.3.2] - 2024-01-04
### Changed
- Upgraded maven-compiler-plugin from 3.10.1 to 3.12.1

## [4.3.1] - 2023-12-20
### Changed
- Upgraded lombok from 1.18.28 to 1.18.30
- Upgraded jacoco maven plugin from 0.8.8 to 0.8.9

## [4.3.0] - 2023-12-13
### Changed
- Upgraded spring boot from 3.1.2 to 3.2.0
- Upgraded spring cloud from 2022.0.4 to 2023.0.0

## [4.2.0] - 2023-10-09
### Changed
- Add dependency management for Spring Cloud AWS

## [4.1.0] - 2023-09-18
### Changed
- Removed pact branch tagging and WiP pact verification.

## [4.0.1] - 2023-09-08
### Changed
- Fix profile bump-patch-version not marked as inherited

## [4.0.0] - 2023-08-16
### Changed
- Upgraded spring boot from 2.7 to 3.1
- Upgraded spring cloud from 2021.0.5 to 2022.0.4
- Upgraded Togglz from 3.3.3 to 4.0.1 for spring boot 3 compatibility
- Upgraded pact-jvm from 4.3.19 to 4.6.1
- Upgraded Lombok from 1.18.26 to 1.18.28 
- Remove maven-test-plugins.version (use managed version from spring)

## [3.6.0] - 2023-08-09
### Changed
- Upgrade spring boot from 2.7.12 to 2.7.14 

## [3.5.0] - 2023-06-23
### Changed
- Add dependency management for AWS SDK

## [3.4.2] - 2023-06-07
### Changed
- Upgrade spring boot from 2.7.11 to 2.7.12
  - Fixes https://github.com/spring-projects/spring-boot/issues/35163 (health probes not available on CF)

## [3.4.1] - 2023-04-20
### Changed
- Upgraded spring boot from 2.7.8 to 2.7.11

## [3.4.0] - 2023-02-21
### Changed
- Upgraded Java version from 11 to 17
- Upgraded spring boot from 2.7.4 to 2.7.8 and spring cloud from 2021.0.4 to 2021.0.5.
- Upgraded third party library versions

## [3.3.0] - 2022-09-26
### Changed
- Upgraded spring boot from 2.6.6 to 2.7.4 and spring cloud from 2021.0 to 2021.0.4.

## [3.2.0] - 2022-09-09
### Changed
- add version bump profiles

## [3.1.0] - 2022-07-12
### Changed
- add -parameters to Java compiler arguments

## [3.0.0] - 2022-07-11
### Changed
- Upgraded to pact jvm version 4.3.9, will break existing pact tests
- Added pacticipant branch declarations
- Replaced the computed branch tag based verification selection of {master,[develop],[feature]} with a consumer version selector
  selecting feature and main branches as well as deployments and releases.

## [2.4.6] - 2022-06-28
### Changed
- The javadoc generation is per default disabled. To enable the generation set the property `maven.javadoc.skip` to `false` in the pom.xml of your project.

## [2.4.5] - 2022-06-16
### Fixed
- Fixed the length of the short git commit id hash in pact versions to length 12. The configurable default length (7) has been used before.

## [2.4.4] - 2022-06-03
### Changed
- Changed goal of maven-source-plugin from jar to jar-no-fork to avoid duplicate code generation

## [2.3.4] - 2022-05-31
### Changed
- Upgraded spring-cloud-config-server to fix version 3.1.3 in order to get support for hyphens in profile names.

## [2.3.3] - 2022-03-31
### Changed
- Upgraded spring boot from 2.6.5 to 2.6.6 (https://tanzu.vmware.com/security/cve-2022-22965)

## [2.3.2] - 2022-03-31
### Changed
- Pin dependency to spring-cloud-function.version to 3.2.3 due to https://tanzu.vmware.com/security/cve-2022-22963

## [2.3.1] - 2022-03-29
### Changed
- Upgraded spring boot from 2.6.4 to 2.6.5 

## [2.3.0] - 2022-03-09
### Changed
- Upgraded spring boot from 2.6.3 to 2.6.4 and spring cloud from 2021.0.0 to 2021.0.1 

## [2.2.3] - 2022-02-08
### Changed
- Set property spring-boot.version to current spring boot version

## [2.2.2] - 2022-02-08
### Changed
- Spring Boot 2.6.3

## [2.2.1] - 2022-02-03
### Changed
- Remove jvm.config in .mvn Folder 

## [2.2.0] - 2021-12-22
### Changed
- Spring Boot 2.6.2
- Spring Cloud 2021.0.0

## [2.1.6] - 2021-12-10
### Added
- togglz-spring-security

## [2.1.5] - 2021-11-19
### Changed
- Lombok 1.18.22
- Spring Boot 2.5.7

## [2.1.4] - 2021-11-12
### Changed
- Spring Boot 2.5.6
- Spring Cloud 2020.0.4

## [2.1.3] - 2021-11-09
### Fixed
- Bringing back the spring-boot.version maven property.

## [2.1.2] - 2021-10-25
### Changed
- Use spring-boot-dependencies as parent pom instead of pom-type dependency

## [2.1.1] - 2021-10-14
### Changed
- togglz 3.0.0

## [2.1.0] - 2021-09-21
### Added
- Added Togglz v2.9.9 dependency

## [2.0.3]- 2021-08-17

### Fixed

- Fixed misconfiguration of source directories for the Javadoc maven plugin (see JEAP-2445).


## [2.0.2]- 2021-06-22

### Changed

- Spring Boot 2.5.1

## [2.0.1]- 2021-06-04

### Changed

- Pinned nimbus-jose-jwt to 9.9.3 in dependency management to make sure child modules use this version

## [2.0.0] - 2021-06-01

### Changed

* Spring Boot 2.5.0
* Spring Cloud 2020.0.3
* git-commit-id-plugin 4.0.4
* Shedlock 4.23.0
* jacoco-maven-plugin 0.8.7
* pact-jvm 4.2.5

## [1.3.4] - 2021-03-03

### Fixed

* Configuration of git commit ID plugin for dirty check during local CDC test execution

## [1.3.3] - 2021-03-02

### Changed

* Reverting git-commit-id style to the default ('flat').

## [1.3.2] - 2021-02-24

### Changed
* Speed up git-commit-id-plugin by using native git + offline mode

## [1.3.1] - 2020-11-25
### Fixed
* Problem with Javadoc generation for Avro-Classes

## [1.3.0] - 2020-11-24
### Added
* Generate Javadoc and Sources

## [1.2.1] - 2020-09-17
### Changed
* Add goal prepare-agent-integration to jacoco-maven-plugin by default
  
## [1.2.0] - 2020-08-25
### Added
* Adding build-helper-maven-plugin and configurations for consumer driven contract testing with PACT
  using the latest PACT JVM version 4.1.7.

## [1.1.0] - 2020-08-05
### Changed
* Updated to Spring Boot 2.3 and Spring Cloud SR7

## [1.0.0] - 2020-06-16
### Added
* Initial revision
