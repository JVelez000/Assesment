# Miren las ramas, Hay una llamada Aqui esta el assesment, tuve que subirlo ahi
# Course Platform Assessment

This repository contains a robust, full-stack course management application built with **.NET 8** (backend) and **React** (frontend). The system is designed following **Clean Architecture** principles to ensure scalability, maintainability, and testability.

## 🚀 Tech Stack & Architecture

### Backend (.NET 8)
Built using **Clean Architecture** to separate concerns:
- **WebAPI**: Entry point, Controllers, and DI Configuration.
- **Application**: Business logic (Use Cases), DTOs, and Interfaces. Dependent ONLY on Domain.
- **Domain**: Core business entities (clean C# classes) and logic. No external dependencies.
- **Infrastructure**: Implementation of interfaces (EF Core, Repositories, Email Service, JWT Auth).

### Frontend (React + Vite)
- **Framework**: React 18
- **Styling**: Tailwind CSS (Utility-first) with a custom design system.
- **Architecture**: Component-based with specific layers for Context (State), Hooks (Logic), and Services (API).
- **Navigation**: React Router DOM v6.

### Database
- **PostgreSQL**: Relational database for robust data integrity.

---

## 📂 Project Structure

### Backend Structure (`CoursePlatformAssessment/`)
```text
CoursePlatformAssessment/
├── CoursePlatformAssessment.Domain/       # 🧠 Core Business Logic
│   ├── Entities/                          # database models (User, Course, Lesson)
│   └── Interfaces/                        # Repository contracts
│
├── CoursePlatformAssessment.Application/  # 💼 Application Logic
│   ├── UseCases/                          # CQRS-style handlers (CreateUser, CreateCourse...)
│   ├── DTOs/                              # Data Transfer Objects
│   └── Interfaces/                        # Service contracts (IEmailService, IJwtProvider)
│
├── CoursePlatformAssessment.Infrastructure/ # 🏗️ External Implementations
│   ├── Data/                              # DbContext & Migrations
│   ├── Repositories/                      # Data access implementation
│   └── Services/                          # EmailService, PasswordHasher
│
└── CoursePlatformAssessment.WebAPI/       # 🌐 API Entry Point
    ├── Controllers/                       # REST Endpoints
    └── Program.cs                         # Configuration & Dependency Injection
```

### Frontend Structure (`frontend/`)
```text
frontend/
├── src/
│   ├── components/
│   │   ├── ui/               # 🧱 Reusable atoms (Button, Card, Badge, Modal)
│   │   └── ...               # Context-specific components (EditCourseModal)
│   ├── context/              # ⚡ Global State (AuthContext for User/Role)
│   ├── hooks/                # 🎣 Custom Hooks (useAuth, useCourses, useCourseDetails)
│   ├── layouts/              # 📐 Page Wrappers (MainLayout, AuthLayout)
│   ├── pages/                # 📄 Route views (Dashboard, Login, CourseDetails)
│   ├── services/             # 🔌 Axios API configuration
│   └── styles/               # 🎨 Global CSS & Tailwind config
└── Dockerfile                # 🐳 Nginx container configuration
```

---

## 🛠️ Installation & Setup

You can run the project using **Docker (Recommended)** for a complete environment or manually.

### Option 1: Docker Compose (Plug & Play)
This brings up the Database, Backend (API), and Frontend (Web) automatically.

1. **Navigate to the root directory**:
   ```bash
   cd CoursePlatformAssessment
   ```
2. **Launch the services**:
   ```bash
   docker-compose up --build
   ```
3. **Access the App**:
   - **Frontend**: `http://localhost:5173`
   - **Backend API**: `http://localhost:5125` (Mapped from internal 8080)
   - **Database**: Port `5432`

*Credentials for AppSettings are automatically loaded via `.gitignore` exceptions.*

### Option 2: Manual Execution

#### Backend
1. Go to `CoursePlatformAssessment/CoursePlatformAssessment.WebAPI`.
2. Run `dotnet run`.
3. Server starts at `http://localhost:5125`.

#### Frontend
1. Go to `frontend`.
2. Run `npm install` then `npm run dev`.
3. Server starts at `http://localhost:5173`.

---

## 💡 Key Features & Functionality

### 🔐 Authentication & Roles
- **JWT Authentication**: Secure stateless authentication.
- **Validations**: Password complexity enforcement.
- **Roles**:
    - **Admin**: Full access. Can Create, Edit, Publish, Delete courses and manage generic users.
    - **User**: Read-only access to published courses. Progress tracking visualization.

### 📚 Course Management (Admin)
- **State Management**: Courses have a lifecycle (`Draft` ↔ `Published`).
    - *Draft*: Only visible to Admins.
    - *Published*: Visible to all users.
- **Lesson Management**: Add, reorder, and remove lessons via an interactive modal interface.
- **Soft Delete**: Courses are marked as deleted (archived) in the DB rather than physically removed, preserving data integrity.

### 🎨 User Experience
- **Responsive Dashboard**: Stats overview (Active/Draft courses) and grid layout.
- **Visual Feedback**: Real-time status badges, loading states, and toast notifications (simulated via alerts).
- **Modern UI**: Glassmorphism effects and consistent color palette (Indigo/Violet).

---

## 🐳 Docker Configuration Details
- **Backend Container**: Uses `mcr.microsoft.com/dotnet/aspnet:8.0`. configured to connect to the `db` container via internal networking.
- **Frontend Container**: Uses `nginx:alpine` to serve a production build of the React app. Includes custom Nginx routing to support SPA (Single Page Application) history mode.
- **Database**: Standard `postgres:15-alpine` with persistent volume storage.
