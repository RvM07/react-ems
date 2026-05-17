# Employee Management System (EMS)

A modern, lightweight employee task management application built with React and Vite. Perfect for small to medium teams to organize, track, and manage employee tasks and workflows.

## ✨ Features

- 🔐 **Role-Based Authentication** - Separate admin and employee dashboards
- 📋 **Task Management** - Create, assign, and track tasks across your team
- 👥 **Employee Dashboard** - Employees can view and manage their assigned tasks
- 🎛️ **Admin Dashboard** - Full control over all tasks and employee management
- 📊 **Task Analytics** - Visual tracking of active, completed, and failed tasks
- 💾 **Local Storage** - All data persists in your browser
- 🎨 **Clean UI** - Built with Tailwind CSS for a modern, responsive design

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn

### Installation

```bash
# Clone the repository
git clone <repo-url>
cd react-ems

# Install dependencies
npm install

# Start development server
npm run dev
```

The app will be available at `http://localhost:5173`

## 🔑 Login Credentials

### Admin Account
Perfect for managing the entire system and assigning tasks.

```
Email:    admin@male.com
Password: 123
```

### Employee Accounts
Each employee has their own account to view and manage their tasks.

| Employee |      Email      | Password |
|----------|-----------------|----------|
| Arjun    | emp1@male.com   |    123   |
| Sneha    | emp2@female.com |    123   |
| Ravi     | emp3@male.com   |    123   |
| Priya    | emp4@female.com |    123   |
| Karan    | emp5@male.com   |    123   |

## 📖 How to Use

### For Admins
1. Log in with admin credentials
2. Navigate to the admin dashboard
3. Create new tasks and assign them to employees by name
4. Set task categories, due dates, and descriptions
5. Monitor all employee tasks and their progress

### For Employees
1. Log in with your employee credentials
2. View your personalized dashboard
3. See all tasks assigned to you
4. Track task status: Active, New, Completed, or Failed
5. Mark tasks as completed or failed when done

## 🛠️ Available Scripts

```bash
# Start development server with hot reload
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Lint code
npm run lint
```

## 📁 Project Structure

```
src/
├── components/
│   ├── Auth/
│   │   └── Login.jsx               # Login form component
│   ├── Dashboard/
│   │   ├── AdminDashboard.jsx      # Admin interface
│   │   └── EmployeeDashboard.jsx   # Employee interface
│   ├── TaskList/                   # Task display components
│   └── other/
│       └── CreateTask.jsx          # Task creation form
├── context/
│   └── AuthProvider.jsx            # Authentication context
├── utils/
│   └── localStorage.jsx            # Local storage utilities & sample data
├── App.jsx                         # Main app component
└── main.jsx                        # Entry point
```

## 🎨 Tech Stack

- **Frontend Framework:** React 18
- **Build Tool:** Vite
- **Styling:** Tailwind CSS
- **State Management:** React Context API
- **Storage:** Browser LocalStorage
- **Dev Tools:** ESLint

## 💡 Features in Detail

### Task Management
- Create tasks with title, description, date, and category
- Assign tasks to employees by name
- Track task status: Active, New, Completed, Failed
- View task counts and analytics

### Dashboard Views
- **Admin Dashboard:** Overview of all tasks and employee assignments
- **Employee Dashboard:** Personal task list with status tracking

### Data Persistence
All data is stored in your browser's localStorage, so it persists between sessions.

## 🔒 Authentication Flow

1. User enters email and password
2. System validates credentials
3. Admin → Admin Dashboard
4. Employee → Employee Dashboard
5. Data is saved in localStorage for the session

## 🚧 Future Enhancements

- Backend API integration
- User registration
- Password encryption
- Email notifications
- Task priority levels
- Performance metrics and reporting

## 💬 Support

For issues or suggestions, please create an issue in the repository.

---