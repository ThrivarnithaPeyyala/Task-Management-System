# Task Manager API

A small REST API for managing tasks, built with Java 25 and Spring Boot 4.

## Tech stack
- Java 25 (LTS)
- Spring Boot 4.1 (Web MVC, Data JPA, Validation)
- H2 in-memory database (no setup needed; data resets on restart)
- Maven
- JUnit 5, Mockito, AssertJ

## Project structure
```
src/main/java/com/example/taskmanager
├── TaskManagerApplication.java      # entry point
└── task
    ├── Task.java                    # database entity
    ├── TaskStatus.java              # TODO / IN_PROGRESS / DONE
    ├── TaskRequest.java             # input DTO (record) + validation rules
    ├── TaskResponse.java            # output DTO (record)
    ├── TaskRepository.java          # database access
    ├── TaskService.java             # business logic
    ├── TaskController.java          # REST endpoints
    ├── TaskNotFoundException.java
    └── GlobalExceptionHandler.java  # JSON error responses
```

## Run
```bash
mvn spring-boot:run
```
The API is available at http://localhost:8080/api/tasks

## Test
```bash
mvn test
```

## Endpoints
| Method | Path | Description |
|--------|------|-------------|
| GET | `/api/tasks` | List tasks. Optional filter: `?status=DONE` |
| GET | `/api/tasks/{id}` | Get one task |
| POST | `/api/tasks` | Create a task (201) |
| PUT | `/api/tasks/{id}` | Update a task |
| DELETE | `/api/tasks/{id}` | Delete a task (204) |

## Example
```bash
# create
curl -X POST localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":"Learn Spring Boot","description":"Build a REST API"}'

# list only finished tasks
curl "localhost:8080/api/tasks?status=DONE"

# validation error (blank title) -> 400 with details
curl -X POST localhost:8080/api/tasks \
  -H "Content-Type: application/json" \
  -d '{"title":""}'
```

## Ideas for next steps
- Add due dates and sorting
- Add pagination
- Swap H2 for PostgreSQL
- Add a Dockerfile and GitHub Actions CI
