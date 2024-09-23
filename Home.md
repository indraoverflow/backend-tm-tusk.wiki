# Backend TM Tusk

## Introduction

Welcome to the **Backend TM Tusk** project Wiki! This project is a Task Management System built using **Golang** for the backend, designed to provide a comprehensive API for managing users and tasks. The application follows the **Model-View-Controller (MVC)** architecture pattern, promoting a clear separation of concerns and enhancing maintainability and scalability.

## Project Overview

### Objective

The primary objective of this project is to offer a robust backend solution for task management, featuring user authentication, role-based access control, and task lifecycle management. It serves as an ideal backend foundation for any task management application.

### Key Features

1. **User Management:**
   - Registration and authentication of users.
   - Role-based access control (e.g., admin, member).
   - Secure password storage and validation.

2. **Task Management:**
   - CRUD (Create, Read, Update, Delete) operations for tasks.
   - Track task status (e.g., pending, in progress, completed).
   - Record task revisions, reasons for rejection, and approvals.

3. **Data Integrity:**
   - Cascade deletion of tasks when a user is deleted to maintain database integrity.
   - Utilization of GORM hooks to ensure data consistency.

4. **API Integration:**
   - RESTful API endpoints for managing users and tasks.
   - JSON-based data interchange for easy integration with frontend applications.

## Database Structure

The database consists of two primary models: `User` and `Task`. Below is a detailed description of each model and their relationships:

### User Model

- **Fields:**
  - `Id`: Unique identifier for each user (Primary Key).
  - `Role`: User's role within the system (e.g., "admin", "member").
  - `Name`: Full name of the user.
  - `Email`: Email address, used for login and communication.
  - `Password`: Encrypted password for authentication.
  - `CreatedAt` and `UpdatedAt`: Timestamps for record creation and updates.

- **Relationships:**
  - **Has Many Tasks**: A user can have multiple tasks. Deleting a user will automatically delete all related tasks due to the `OnDelete:CASCADE` constraint.

### Task Model

- **Fields:**
  - `Id`: Unique identifier for each task (Primary Key).
  - `UserId`: Foreign key linking the task to a specific user.
  - `Title`: Brief title of the task.
  - `Description`: Detailed description of the task.
  - `Status`: Current status of the task (e.g., "Pending", "In Progress", "Completed").
  - `Reason`: Reason for task status change, if applicable.
  - `Revision`: Number of times the task has been revised.
  - `DueDate`, `SubmitDate`, `RejectedDate`, `ApprovedDate`: Various dates tracking the task lifecycle.
  - `Attachment`: Path or URL to an attachment related to the task.
  - `CreatedAt` and `UpdatedAt`: Timestamps for record creation and updates.

- **Relationships:**
  - **Belongs to User**: Each task is linked to a user through the `UserId` foreign key, establishing a many-to-one relationship.

## Relational Diagram

The following diagram illustrates the relationship between the `User` and `Task` models:

![Relational Diagram](link_to_diagram_image)

- **User and Task Relationship:**
  - A single user can have multiple tasks, but each task is associated with only one user.
  - The relationship ensures that tasks are always linked to a valid user, maintaining data integrity.

## API Endpoints

### User Endpoints
- **`GET /users`**: Retrieve a list of all users.
- **`POST /users`**: Create a new user.
- **`GET /users/:id`**: Retrieve details of a specific user by ID.
- **`PUT /users/:id`**: Update details of a specific user.
- **`DELETE /users/:id`**: Delete a user and all their associated tasks.

### Task Endpoints
- **`GET /tasks`**: Retrieve a list of all tasks.
- **`POST /tasks`**: Create a new task.
- **`GET /tasks/:id`**: Retrieve details of a specific task by ID.
- **`PUT /tasks/:id`**: Update details of a specific task.
- **`DELETE /tasks/:id`**: Delete a task.

## How to Use

1. **Clone the Repository:**
   ```bash
   git clone https://github.com/indraoverflow/backend-tm-tusk.git
   ```
   
2. **Install Dependencies:**
   Navigate to the project directory and install the required Go packages:
   ```bash
   cd backend-tm-tusk
   go mod tidy
   ```
   
3. **Setup the Database:**
   Configure your database connection settings in the `config/database.go` file.

4. **Run the Application:**
   Start the server with:
   ```bash
   go run main.go
   ```
   The application will be available at `http://localhost:8080`.

5. **Testing API Endpoints:**
   Use tools like Postman or cURL to interact with the API endpoints and verify functionality.

## Contributing

We welcome contributions! Please fork the repository and create a pull request with your changes. Make sure to follow the coding standards and include tests for any new features or bug fixes.

## License

This project is licensed under the MIT License. See the [LICENSE](https://github.com/indraoverflow/backend-tm-tusk/blob/main/LICENSE) file for details.