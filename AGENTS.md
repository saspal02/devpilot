## Project overview

- `Devpilot` is a Java 25 / Spring Boot 4.2 application.
- Persistence uses Spring Data JPA with Hibernate and PostgreSQL.
- OpenAPI documentation is generated automatically for the REST API.

## Project structure

- Production sources live in `src/main/java`.
- Code is organized by domain/feature.
- Application configuration lives in `src/main/resources/application.yml`.
- Make database schema changes only through Flyway migrations in `src/main/resources/db/migration` directory.

## Development

- The build uses Maven; always use the checked-in `./mvnw` wrapper.
- Docker Compose supplies local development services; start it manually with `docker compose up -d` before running the app.

Run from the repository root:

```shell
./mvnw spring-boot:run
./mvnw test
./mvnw package
```

## Working conventions

- Use constructor injection and follow adjacent Java code and Lombok patterns.
- Run the narrowest meaningful verification while iterating.
- Keep changes task-scoped and preserve unrelated existing changes. When a required file is already modified, integrate with those changes.
- Never commit production credentials. Keep secrets in environment variables or local, unversioned overrides.
- Add concise, verifiable repository-wide guidance discovered during a task to `AGENTS.md`; omit task details and duplicate documentation.

This file provides guidance to AI Agents when working with code in this repository.

## Build Commands
- **Full build with tests**: `./mvnw clean verify`
- **Single test class**: `./mvnw test -Dtest=com.example.MyTestClass`
- **Run application**: `./mvnw spring-boot:run`
- **Code formatting**: `./mvnw spotless:apply`
- **Docker image build**: `./mvnw clean compile spring-boot:build-image -DskipTests`

## Commit and Pull Request Guidelines

### Commit Messages
- **Format**: `type(scope): description`
- **Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`
- **Examples**:
  - `feat(auth): add JWT token refresh functionality`
  - `fix(api): handle null pointer in message service`
  - `test(ui): add component tests for login form`

### Pull Requests
- **Branch naming**: `feature/description`, `fix/issue-number-description`
- **Title**: Clear, concise description of changes
- **Description**: Include what was changed and why
- **Testing**: Ensure all tests pass, coverage meets requirements
- **Code review**: Address all reviewer feedback