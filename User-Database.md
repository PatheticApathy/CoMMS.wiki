## Table

    Users
  
    id INTEGER PRIMARY KEY AUTOINCREMENT,

    username TEXT NOT NULL UNIQUE,

    password TEXT NOT NULL,

    firstname TEXT,

    lastname TEXT,

    company_id INTEGER,

    jobsite_id INTEGER,

    role TEXT CHECK(role IN ('admin', 'user')),

    email TEXT NOT NULL UNIQUE,

    phone TEXT NOT NULL UNIQUE,

    profilepicture TEXT,

    FOREIGN KEY(company_id) REFERENCES Company(id),

    FOREIGN KEY(jobsite_id) REFERENCES JobSites(id)
    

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