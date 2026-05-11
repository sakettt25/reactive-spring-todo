# Reactive Todo API

A reactive REST API for managing Todos, built with **Spring Boot WebFlux** and **Spring Data R2DBC**.

## Tech Stack

- **Spring Boot 4.0.6** (WebFlux)
- **Spring Data R2DBC** (Reactive Database Access)
- **H2 Database** (In-Memory)
- **Lombok**
- **SpringDoc OpenAPI** (Swagger UI)

## API Endpoints

| Method   | URL                | Description              |
|----------|--------------------|--------------------------|
| `GET`    | `/api/todos`       | Get all todos            |
| `GET`    | `/api/todos/{id}`  | Get a todo by ID         |
| `POST`   | `/api/todos`       | Create a new todo        |
| `PUT`    | `/api/todos/{id}`  | Update an existing todo  |
| `DELETE` | `/api/todos/{id}`  | Delete a todo by ID      |

## Run

```bash
./gradlew bootRun
```

## Swagger UI

Once running, open: [http://localhost:8080/swagger-ui.html](http://localhost:8080/swagger-ui.html)

## Sample Request

```json
POST /api/todos
{
  "title": "Learn Reactive Spring Boot",
  "completed": false
}
```
