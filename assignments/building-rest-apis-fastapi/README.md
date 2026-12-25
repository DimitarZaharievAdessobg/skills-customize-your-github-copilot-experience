# 📘 Assignment: Building REST APIs with FastAPI

## 🎯 Objective

Build a small REST API with FastAPI by defining routes, validating request data, and returning structured JSON responses.

## 📝 Tasks

### 🛠️ Create a FastAPI Application

#### Description
Set up a FastAPI application and create a route that reports whether the API is running.

#### Requirements
Completed program should:

- Import and create a `FastAPI` application.
- Define a `GET /` route that returns a JSON welcome message.
- Run successfully with `uvicorn` on a local port.

### 🛠️ Build a Student Resource

#### Description
Create endpoints that use an in-memory list to manage student records.

#### Requirements
Completed program should:

- Define a Pydantic model for a student with a name and age.
- Define a `GET /students` route that returns all students.
- Define a `POST /students` route that validates input and adds a student.
- Return an appropriate success response containing the created student.

### 🛠️ Add Resource Lookup and Validation

#### Description
Extend the API with a route that retrieves one student and handles missing records.

#### Requirements
Completed program should:

- Define a `GET /students/{student_id}` route.
- Return the matching student's JSON data for a valid ID.
- Return a `404` response with a clear error message when the ID does not exist.
- Use FastAPI's `HTTPException` for the missing-record response.
