# Student Management REST API

A beginner-friendly Spring Boot REST API using Java 17 and Maven.

## Requirements
- JDK 17
- Spring Tool Suite (STS) or Eclipse with Spring Tools
- Internet connection for the first Maven dependency download

## Import into STS
1. Extract `StudentManagement.zip`.
2. Open STS.
3. Select **File → Import**.
4. Select **Maven → Existing Maven Projects** and click **Next**.
5. Browse to the extracted `StudentManagement` folder.
6. Ensure `pom.xml` is selected, then click **Finish**.
7. Wait for Maven to download dependencies.
8. Right-click `StudentManagementApplication.java` → **Run As → Spring Boot App**.

The application runs at `http://localhost:8082`.

## API endpoints

| Method | URL | Purpose |
|---|---|---|
| GET | `/students` | List all students |
| GET | `/students/{id}` | Get one student |
| POST | `/students` | Add a student |
| PUT | `/students/{id}` | Update a student |
| DELETE | `/students/{id}` | Delete a student |

## Example POST body

Send this JSON to `http://localhost:8082/students` using Postman:

```json
{
  "name": "Sai Kumar",
  "email": "sai@example.com",
  "course": "Java Full Stack"
}
```

The API assigns the student ID automatically.

## Important
This starter version stores data in memory. Student records are cleared when the application restarts. A later version can add MySQL persistence.
