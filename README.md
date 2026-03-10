## 🎓 Students Management With Blazor – Project Architecture 

The Students Management With Blazor solution is usually built using Blazor WebAssembly architecture and is divided into three main projects:

StudentsManagement (Server)

StudentsManagement.Client (Client UI)

StudentsManagement.Shared (Shared Models)

It uses technologies such as:

Blazor WebAssembly

ASP.NET Core

C#

Entity Framework Core

This architecture separates frontend, backend, and shared models.

## 1️⃣ Overall Architecture

The system follows Client–Server architecture.

Browser
   │
   │
StudentsManagement.Client (Blazor UI)
   │
   │ HTTP API
   │
StudentsManagement (Server API)
   │
   │ Entity Framework
   │
Database

The Shared project sits between both layers.

StudentsManagement.Shared

It contains common models used by both client and server.

## 2️⃣ StudentsManagement (Server Project)

This is the backend API project built with ASP.NET Core.

Responsibilities

Handle API requests

Connect to database

Perform CRUD operations

Business logic

Typical folders

StudentsManagement
│
├── Controllers
│   └── StudentController.cs
│
├── Data
│   └── AppDbContext.cs
│
├── Services
│   └── StudentService.cs
│
└── Program.cs

Example Controller

[ApiController]
[Route("api/[controller]")]
public class StudentController : ControllerBase
{
    private readonly AppDbContext _context;

    public StudentController(AppDbContext context)
    {
        _context = context;
    }

    [HttpGet]
    public async Task<IEnumerable<Student>> GetStudents()
    {
        return await _context.Students.ToListAsync();
    }
}

## 3️⃣ StudentsManagement.Client (Blazor UI)

This is the frontend application built with Blazor WebAssembly.

It runs directly in the browser.

Responsibilities

Display UI

Call server APIs

Manage UI state

Handle user input

Typical structure

StudentsManagement.Client
│
├── Pages
│   ├── Index.razor
│   ├── Students.razor
│
├── Services
│   └── StudentService.cs
│
├── Shared
│   └── MainLayout.razor
│
└── Program.cs

Example API Call

public async Task<List<Student>> GetStudents()
{
    return await _httpClient.GetFromJsonAsync<List<Student>>("api/student");
}

Example Blazor Page

@page "/students"

<h3>Students List</h3>

@foreach (var student in students)
{
    <p>@student.Name</p>
}

## 4️⃣ StudentsManagement.Shared (Shared Models)

This project contains classes shared between Client and Server.

Purpose:

Avoid duplicate code

Share models

Ensure same data structure

Example structure

StudentsManagement.Shared
│
└── Models
    └── Student.cs
Example Student Model
public class Student
{
    public int Id { get; set; }

    public string Name { get; set; }

    public int Age { get; set; }

    public string Course { get; set; }
}


Both Client and Server use this model.


## 5️⃣ Data Flow

The request flow works like this:

User opens Blazor UI
        │
        ▼
StudentsManagement.Client
        │
        │ HTTP API request
        ▼
StudentsManagement (Server)
        │
        ▼
Database

Response returns:

Database → Server → Client → UI Display

## 6️⃣ Example CRUD Flow

Create Student

User fills form
      │
Client sends POST request
      │
Server saves data
      │
Database updated
Read Students
Client requests students
      │
Server queries database
      │
Data returned to UI

## 7️⃣ Database Structure Example

Students
---------
Id
Name
Age
Course

## 8️⃣ Advantages of This Architecture

✔ Clean separation of frontend and backend
✔ Shared models reduce duplication
✔ Easy to maintain and scale
✔ Supports modern web APIs
✔ Better code organization

## 9️⃣ Real Professional Structure

A production system might include:

StudentsManagement
│
├── Controllers
├── Services
├── Repositories
├── Data
├── DTOs
├── Mapping

## ✅ In simple words:

The StudentsManagement Blazor project is divided into:

StudentsManagement → Server API

StudentsManagement.Client → Blazor UI

StudentsManagement.Shared → Shared models

This architecture allows clean separation between frontend and backend in a Blazor WebAssembly application.