## Table

    Users
  
    id INTEGER PRIMARY KEY AUTOINCREMENT,

    username TEXT NOT NULL UNIQUE,

    password TEXT NOT NULL,

    name TEXT NOT NULL,

    company TEXT NOT NULL,

    site TEXT NOT NULL,

    role TEXT NOT NUll

## Queries

  GetAllUsers

    SELECT id, username, name, company, site, role FROM Users;

  GetUser

    SELECT id, username, name, company, site, role FROM Users WHERE id = ?;

  AddUser

    INSERT INTO Users(username, password, name, company, site, role) VALUES (?,?,?,?,?,?) RETURNING *;

  UpdateUser

    UPDATE Users SET username = ?, password = ?, name = ?, company = ?, site = ?, role = ? WHERE id = ? RETURNING *;

  DeleteUser

    DELETE FROM Users WHERE id = ?;

### users.go

Run this file to insert dummy data for testing purposes.