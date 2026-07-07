# Fieldwire

Spring Boot 3.1 REST API (Java 17) exposing CRUD for `Project` and `Floorplan` resources.
Projects persist to PostgreSQL; Floorplan photo uploads go to AWS S3.

- Build/run tooling: Maven via the `./mvnw` wrapper (no system `mvn` needed).
- Endpoints: `/api/v1/projects` (JSON, PostgreSQL only) and `/api/v1/floorplans` (multipart, PostgreSQL + S3). App serves on port `8080`.

## Cursor Cloud specific instructions

- Java: the project targets Java 17. The default `java` is already set to JDK 17 (`/usr/lib/jvm/java-17-openjdk-amd64`). If a command picks up another JDK, export `JAVA_HOME=/usr/lib/jvm/java-17-openjdk-amd64`.
- PostgreSQL must be running before starting the app or it fails at boot. The cluster is preconfigured on **port 5455** (non-default) with role `postgresUser`/`postgresPW` and database `postgres`, matching `src/main/resources/application.properties`. It is NOT auto-started on boot — start it with `sudo pg_ctlcluster 16 main start` (data and role persist in the snapshot).
- The `S3Client` bean is built at startup and needs an AWS region resolvable, so set `AWS_REGION` before running (e.g. `AWS_REGION=eu-west-1`). Real AWS credentials/buckets are only needed for actual Floorplan uploads, not to start the app or use Project endpoints. To exercise Floorplan endpoints end-to-end, provide valid AWS creds + the buckets named in `application.properties`.
- Run the app (dev): `AWS_REGION=eu-west-1 ./mvnw spring-boot:run`.
- Tests: there is no test source tree yet, so `./mvnw test` reports "No tests to run". There is no configured linter (checkstyle/spotless); `./mvnw compile` is the effective lint/compile check.
- Quick smoke test (no AWS needed): `curl -X POST localhost:8080/api/v1/projects -H 'Content-Type: application/json' -d '{"name":"Demo"}'` then `curl localhost:8080/api/v1/projects`.
