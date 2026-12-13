# Bug Tracker Backend API Documentation

This document outlines the available endpoints in the Bug Tracker API.

## Start Server

Start the backend from this directory:

```powershell
go run ./cmd/bugtracker/main.go
```

In a second terminal, check that it is running:

```powershell
curl.exe http://localhost:8080/api/health
```

## Base URL

When running locally, the API base URL is:

```text
http://localhost:8080/api
```

All endpoint paths below are relative to this base URL. Combine the base URL
with an endpoint path to get the full request URL. For example:

```text
Base URL:     http://localhost:8080/api
Endpoint:     /health
Full URL:     http://localhost:8080/api/health
```

`GET /health` is documentation notation: `GET` is the HTTP method and
`/health` is the endpoint path. It is not a PowerShell command. In PowerShell,
use the `curl.exe` examples below. Windows PowerShell defines `curl` as an
alias for `Invoke-WebRequest`, so use `curl.exe` to run the actual curl program.

## Endpoints

The method-and-path lines under each endpoint (for example, `GET /health`)
describe the API; do not enter those lines directly in PowerShell. Use the
curl command shown for each endpoint instead. The examples use `curl.exe` for
Windows PowerShell; in a shell where `curl` runs the actual curl program, you
can omit `.exe`.

The JSON examples use PowerShell's `--%` stop-parsing token so the JSON quotes
are passed to `curl.exe` unchanged. Keep each command on one line.

### Health Check

```
GET /health
```

Full URL when running locally: `http://localhost:8080/api/health`

Returns the health status of the API.

**Response**
```json
{
    "status": "ok",
    "version": "1.0.0"
}
```

### Bugs

#### Create Bug
```
POST /bugs
```

Full URL (local): `http://localhost:8080/api/bugs`

Create a new bug report.

**Request Body**
```json
{
    "title": "Bug Title",
    "description": "Bug Description",
    "status": "Open",
    "priority": "Medium"
}
```

**Notes:**
- `status` must be one of: "Open", "In Progress", "Closed"
- `priority` must be one of: "Low", "Medium", "High"

**PowerShell (`curl.exe`) example**
```powershell
curl.exe --% -X POST http://localhost:8080/api/bugs -H "Content-Type: application/json" -d "{\"title\":\"Bug Title\",\"description\":\"Bug Description\",\"status\":\"Open\",\"priority\":\"Medium\"}"
```

**Response**
```json
{
    "id": 1,
    "title": "Bug Title",
    "description": "Bug Description",
    "status": "Open",
    "priority": "Medium",
    "created_at": "2025-02-12T16:11:35Z",
    "updated_at": "2025-02-12T16:11:35Z"
}
```

#### Get All Bugs
```
GET /bugs
```

Full URL (local): `http://localhost:8080/api/bugs`

Retrieve all bugs.

**PowerShell (`curl.exe`) example**
```powershell
curl.exe http://localhost:8080/api/bugs
```

**Response**
```json
[
    {
        "id": 1,
        "title": "Bug Title",
        "description": "Bug Description",
        "status": "Open",
        "priority": "Medium",
        "created_at": "2025-02-12T16:11:35Z",
        "updated_at": "2025-02-12T16:11:35Z"
    }
]
```

#### Get Bug
```
GET /bugs/{id}
```

Full URL (local): `http://localhost:8080/api/bugs/{id}`. Replace `{id}` with
the bug's ID; for example, bug 1 is at
`http://localhost:8080/api/bugs/1`.

Retrieve a specific bug by ID.

**PowerShell (`curl.exe`) example**
```powershell
curl.exe http://localhost:8080/api/bugs/1
```

**Response**
```json
{
    "id": 1,
    "title": "Bug Title",
    "description": "Bug Description",
    "status": "Open",
    "priority": "Medium",
    "created_at": "2025-02-12T16:11:35Z",
    "updated_at": "2025-02-12T16:11:35Z"
}
```

#### Update Bug
```
PUT /bugs/{id}
```

Full URL (local): `http://localhost:8080/api/bugs/{id}`. Replace `{id}` with
the bug's ID.

Update an existing bug.

**Request Body**
```json
{
    "title": "Updated Bug Title",
    "description": "Updated Bug Description",
    "status": "In Progress",
    "priority": "High"
}
```

**PowerShell (`curl.exe`) example**
```powershell
curl.exe --% -X PUT http://localhost:8080/api/bugs/1 -H "Content-Type: application/json" -d "{\"title\":\"Updated Bug Title\",\"description\":\"Updated Bug Description\",\"status\":\"In Progress\",\"priority\":\"High\"}"
```

**Response**
```json
{
    "id": 1,
    "title": "Updated Bug Title",
    "description": "Updated Bug Description",
    "status": "In Progress",
    "priority": "High",
    "created_at": "2025-02-12T16:11:35Z",
    "updated_at": "2025-02-12T16:12:35Z"
}
```

#### Delete Bug
```
DELETE /bugs/{id}
```

Full URL (local): `http://localhost:8080/api/bugs/{id}`. Replace `{id}` with
the bug's ID.

Delete a specific bug.

**PowerShell (`curl.exe`) example**
```powershell
curl.exe -X DELETE http://localhost:8080/api/bugs/1
```

**Response**
- Status: 204 No Content

#### Delete All Bugs
```
DELETE /bugs
```

Full URL (local): `http://localhost:8080/api/bugs`

Delete all bugs in the system.

**PowerShell (`curl.exe`) example**
```powershell
curl.exe -X DELETE http://localhost:8080/api/bugs
```

**Response**
```json
{
    "deleted": 5
}
```

### Comments

#### Add Comment
```
POST /bugs/{bugId}/comments
```

Full URL (local): `http://localhost:8080/api/bugs/{bugId}/comments`. Replace
`{bugId}` with the ID of the bug to comment on.

Add a comment to a specific bug.

**Request Body**
```json
{
    "content": "Comment content",
    "author": "Author Name"
}
```

**PowerShell (`curl.exe`) example**
```powershell
curl.exe --% -X POST http://localhost:8080/api/bugs/1/comments -H "Content-Type: application/json" -d "{\"content\":\"Comment content\",\"author\":\"Author Name\"}"
```

**Response**
```json
{
    "id": 1,
    "bug_id": 1,
    "content": "Comment content",
    "author": "Author Name",
    "created_at": "2025-02-12T16:11:35Z"
}
```

#### Get Comments
```
GET /bugs/{bugId}/comments
```

Full URL (local): `http://localhost:8080/api/bugs/{bugId}/comments`. Replace
`{bugId}` with the ID of the bug.

Get all comments for a specific bug.

**PowerShell (`curl.exe`) example**
```powershell
curl.exe http://localhost:8080/api/bugs/1/comments
```

**Response**
```json
[
    {
        "id": 1,
        "bug_id": 1,
        "content": "Comment content",
        "author": "Author Name",
        "created_at": "2025-02-12T16:11:35Z"
    }
]
```

## Error Responses

The API returns appropriate HTTP status codes and error messages:

- 400 Bad Request - Invalid input
- 404 Not Found - Resource not found
- 500 Internal Server Error - Server error

Error Response Format:
```json
{
    "error": "Error message description"
}
``` 