
![database-relation](https://github.com/user-attachments/assets/b635bf4a-875a-492d-8290-dcbf0e1f9ef1)

#### 1. **User Model**
   - **Fields:**
     - `Id`: Primary key of the user table, auto-incremented integer.
     - `Role`: A string indicating the role of the user (e.g., "admin", "member").
     - `Name`: The full name of the user.
     - `Email`: The email address of the user.
     - `Password`: Encrypted password for authentication.
     - `CreatedAt` and `UpdatedAt`: Timestamps for record creation and updates.
   - **Relations:**
     - `Tasks`: A user can have many tasks, represented as a slice of `Task` structs. This is a one-to-many relationship.
     - **Constraints:**
       - `OnDelete:CASCADE`: If a user is deleted, all related tasks will also be deleted. This ensures data integrity and prevents orphaned records in the task table.
     - **Callback Function:**
       - `AfterDelete`: A GORM hook that ensures tasks related to a deleted user are also removed from the database.

#### 2. **Task Model**
   - **Fields:**
     - `Id`: Primary key of the task table, auto-incremented integer.
     - `UserId`: Foreign key that references the `User` model, establishing a relationship with the user who created the task.
     - `Title`: The title of the task.
     - `Description`: Detailed description of the task.
     - `Status`: Status of the task (e.g., "Pending", "In Progress", "Completed").
     - `Reason`: Reason for any changes in task status, default is an empty string.
     - `Revision`: An integer representing the number of times the task has been revised.
     - `DueDate`, `SubmitDate`, `RejectedDate`, `ApprovedDate`: Date fields for various stages of the task's lifecycle.
     - `Attachment`: File path or URL to an attachment related to the task.
     - `CreatedAt` and `UpdatedAt`: Timestamps for record creation and updates.
   - **Relations:**
     - `User`: Belongs to a `User`, indicating the user who owns this task. This establishes a many-to-one relationship with the `User` model.

### Flow of Data and Operations

1. **User Creation:**
   - When a new user is created, an entry is added to the `users` table with all required fields.
   - A user can then create multiple tasks. The `UserId` field in the `Task` model is used to link each task to its creator.

2. **Task Creation:**
   - A task is created by a user and is associated with that user via the `UserId` field.
   - Each task contains information such as the title, description, status, and associated dates.

3. **Task and User Relationship:**
   - A `User` can have many `Tasks`, but each `Task` belongs to only one `User`.
   - If a `User` is deleted, all their associated `Tasks` are also deleted due to the `OnDelete:CASCADE` constraint.

4. **Data Management and Integrity:**
   - The `AfterDelete` hook in the `User` model ensures that when a user is deleted, all their tasks are properly removed from the database.
   - This hook uses the `Returning` clause to confirm and log which tasks were deleted, enhancing data integrity.

### Relational Diagram Representation

The diagram can be visualized as:

```
+----------------------+
|        User          |
+----------------------+
| Id (PK)              |
| Role                 |
| Name                 |
| Email                |
| Password             |
| CreatedAt            |
| UpdatedAt            |
+----------------------+
         | 1         n
         | 
         v
+----------------------+
|        Task          |
+----------------------+
| Id (PK)              |
| UserId (FK)          |
| Title                |
| Description          |
| Status               |
| Reason               |
| Revision             |
| DueDate              |
| SubmitDate           |
| RejectedDate         |
| ApprovedDate         |
| Attachment           |
| CreatedAt            |
| UpdatedAt            |
+----------------------+
```

### Summary

- The `User` model can have multiple `Task` entries associated with it.
- Deleting a `User` will also delete all associated `Tasks` due to the `OnDelete:CASCADE` constraint.
- The `Task` model contains various fields to track the progress and lifecycle of a task.

This structure allows for a robust and scalable task management system, ensuring data integrity and clear relational mapping between users and their tasks.