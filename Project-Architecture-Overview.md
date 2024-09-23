## Introduction

This project is a **Task Management System** built using **Flutter** for the front end and **Golang** for the back end. The system follows a **Model-View-Controller (MVC)** architecture pattern, ensuring a clean separation of concerns and scalability. This page provides an in-depth look at the architecture and flow of the application components.

## Project Structure

![flowchart](https://github.com/user-attachments/assets/02d0aff8-4a31-4ba7-ad4f-bc0aa273db44)

### File Structure

- **`main.go`**: The entry point of the Golang application.
- **`config/database.go`**: Handles database initialization and connection.
- **`controllers/task_controller.go`**: Manages task-related routes and logic.
- **`controllers/user_controller.go`**: Manages user-related routes and logic.
- **`models/task.go`**: Defines the structure of the task data model.
- **`models/user.go`**: Defines the structure of the user data model.

### Flow Diagram

The following diagram illustrates the interaction between different components of the project:

![Architecture Diagram](link_to_diagram_image)

### Workflow Explanation

1. **`main.go`**:
   - Initializes the database by invoking `config/database.go`.
   - Sets up routing for the endpoints `/tasks` and `/users`.
   - Directs incoming requests to the respective controllers.

2. **`config/database.go`**:
   - Establishes and maintains the database connection.
   - Ensures models have access to the database for performing CRUD operations.

3. **`controllers/task_controller.go`**:
   - Handles the `/tasks` route.
   - Uses `models/task.go` to interact with the database.
   - Provides endpoints for creating, reading, updating, and deleting tasks.

4. **`models/task.go`**:
   - Defines the structure and fields of a task.
   - Maps the database fields to Golang structures.

5. **`controllers/user_controller.go`**:
   - Handles the `/users` route.
   - Manages user authentication and account operations.
   - Uses `models/user.go` for database interactions related to users.

6. **`models/user.go`**:
   - Defines the structure and fields of a user.
   - Manages user data mapping between the application and the database.

## Database Configuration

The `config/database.go` file is crucial for setting up the database connection. It initializes the connection parameters and ensures all models (`task.go` and `user.go`) can interact with the database without directly handling connection logic in controllers.

```go
// Example snippet from config/database.go
package config

import (
    "gorm.io/driver/mysql"
    "gorm.io/gorm"
)

var DB *gorm.DB

func ConnectDB() {
    dsn := "user:password@tcp(127.0.0.1:3306)/dbname?charset=utf8mb4&parseTime=True&loc=Local"
    db, err := gorm.Open(mysql.Open(dsn), &gorm.Config{})
    if err != nil {
        panic("Failed to connect to database!")
    }
    DB = db
}
```

## Routing and Controllers

The `main.go` file defines the routing for the application. Each route is associated with a specific controller:

```go
// Example snippet from main.go
package main

import (
    "github.com/gin-gonic/gin"
    "your_project/controllers"
)

func main() {
    router := gin.Default()
    
    // Initialize the database
    config.ConnectDB()
    
    // Define routes
    router.GET("/tasks", controllers.GetTasks)
    router.POST("/tasks", controllers.CreateTask)
    router.GET("/users", controllers.GetUsers)
    router.POST("/users", controllers.CreateUser)
    
    router.Run()
}
```

## Task Controller

The `task_controller.go` handles all task-related operations such as creating, reading, updating, and deleting tasks.

```go
// Example snippet from task_controller.go
package controllers

import (
    "net/http"
    "your_project/models"
    "github.com/gin-gonic/gin"
)

// GetTasks returns all tasks
func GetTasks(c *gin.Context) {
    var tasks []models.Task
    models.DB.Find(&tasks)
    c.JSON(http.StatusOK, gin.H{"data": tasks})
}

// CreateTask creates a new task
func CreateTask(c *gin.Context) {
    var input models.Task
    if err := c.ShouldBindJSON(&input); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    models.DB.Create(&input)
    c.JSON(http.StatusOK, gin.H{"data": input})
}
```

## User Controller

The `user_controller.go` manages user-related operations, such as user registration and authentication.

```go
// Example snippet from user_controller.go
package controllers

import (
    "net/http"
    "your_project/models"
    "github.com/gin-gonic/gin"
)

// CreateUser registers a new user
func CreateUser(c *gin.Context) {
    var input models.User
    if err := c.ShouldBindJSON(&input); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    models.DB.Create(&input)
    c.JSON(http.StatusOK, gin.H{"data": input})
}
```

## Conclusion

This architecture is designed to be modular and scalable, making it easier to maintain and extend as the project grows. Each component has a distinct role and responsibility, ensuring a clean separation of concerns and efficient data flow.