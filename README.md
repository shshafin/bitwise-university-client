# 🎓 Bitwise University - Client

A comprehensive university management system client providing students, instructors, and administrators with a unified platform for education and institutional management. Built with React and TypeScript.

## ✨ Features

- 👨‍🎓 **Student Portal** - Enrollment, course registration, grade tracking
- 👨‍🏫 **Instructor Dashboard** - Course management, grading, attendance
- 🛡️ **Admin Panel** - User management, analytics, reports
- 📚 **Course Catalog** - Browse courses, prerequisites, schedules
- 📝 **Assignment Management** - Submit, review, grade assignments
- 📊 **Grade Tracking** - GPA calculation, transcript generation
- 💬 **Communication** - Messaging, announcements, notifications
- 📅 **Academic Calendar** - Important dates, events, schedules
- 🔐 **Secure Access** - Role-based access control

## 🚀 Tech Stack

| Layer | Technology |
|-------|-----------|
| **Framework** | React 18+ |
| **Language** | TypeScript |
| **State Management** | Redux Toolkit |
| **Styling** | Tailwind CSS |
| **HTTP Client** | Axios |
| **Routing** | React Router v6 |
| **UI Components** | Custom Components |

## 📋 Prerequisites

- Node.js (v16+)
- npm or yarn
- Modern web browser
- Git

## 🔧 Installation

```bash
# Clone repository
git clone https://github.com/shshafin/bitwise-university-client.git
cd bitwise-university-client

# Install dependencies
npm install

# Setup environment
cp .env.example .env.local
```

## 📝 Environment Configuration

```env
REACT_APP_API_URL=http://localhost:5000/api
REACT_APP_JWT_SECRET=your_jwt_secret
REACT_APP_UPLOAD_URL=http://localhost:5000/uploads
```

## 🏃 Running the Application

```bash
# Development mode
npm start

# Production build
npm run build

# Run tests
npm test

# Deploy to GitHub Pages
npm run deploy
```

## 📁 Project Structure

```
src/
├── components/
│   ├── Navigation/
│   ├── StudentPortal/
│   │   ├── EnrollmentForm.tsx
│   │   ├── GradeTracker.tsx
│   │   └── CourseRegistration.tsx
│   ├── InstructorDashboard/
│   │   ├── GradingInterface.tsx
│   │   ├── AttendanceTracker.tsx
│   │   └── AssignmentReview.tsx
│   └── AdminPanel/
│       ├── UserManagement.tsx
│       ├── Reports.tsx
│       └── Analytics.tsx
├── pages/
│   ├── Home.tsx
│   ├── Dashboard.tsx
│   ├── Courses.tsx
│   ├── Grades.tsx
│   └── Profile.tsx
├── services/
│   ├── courseService.ts
│   ├── gradeService.ts
│   └── enrollmentService.ts
├── hooks/
│   ├── useAuth.ts
│   ├── useCourses.ts
│   └── useGrades.ts
├── store/
│   ├── slices/
│   │   ├── authSlice.ts
│   │   ├── courseSlice.ts
│   │   └── enrollmentSlice.ts
│   └── store.ts
└── styles/
    └── globals.css
```

## 👥 User Roles

### Students
- View enrolled courses
- Register for courses
- Submit assignments
- Check grades and GPA
- Access course materials
- Communicate with instructors

### Instructors
- Create and manage courses
- Upload course materials
- Grade assignments and exams
- Track attendance
- Send announcements
- View class analytics

### Administrators
- Manage users (create, edit, delete)
- Oversee all courses
- Generate institutional reports
- Manage academic calendar
- System configuration
- Analytics and insights

## 📚 Key Components

### Course Registration
- View available courses
- Add/drop courses
- Check prerequisites
- View course schedules
- Manage cart and checkout

### Grade Dashboard
- View current grades
- Calculate GPA
- Download transcript
- Grade trends visualization

### Assignment Submission
- Upload assignments
- Check submission status
- View feedback
- Track deadlines

### Announcements
- View course announcements
- Institutional news
- Important notifications
- Push notifications

## 🎨 UI/UX Features

- Clean, modern interface
- Responsive design (mobile, tablet, desktop)
- Dark/light mode toggle
- Accessibility (WCAG 2.1)
- Fast navigation
- Intuitive workflows

## 🔐 Security

- JWT authentication
- Secure session management
- Protected routes
- Input validation
- XSS protection
- CSRF protection

## 📱 Responsive Breakpoints

- **Mobile**: < 640px
- **Tablet**: 640px - 1024px
- **Desktop**: > 1024px

## 🧪 Testing

```bash
# Unit tests
npm test

# Test with coverage
npm test -- --coverage

# E2E tests
npm run test:e2e
```

## 🔄 API Integration

### Key Endpoints
```
GET    /api/courses              - Get all courses
POST   /api/enrollment           - Enroll in course
GET    /api/grades/:student_id   - Get student grades
POST   /api/assignments/submit   - Submit assignment
GET    /api/announcements        - Get announcements
```

## 🚀 Deployment

### Vercel
```bash
npm run build
vercel deploy
```

### GitHub Pages
```bash
npm run build
npm run deploy
```

### Docker
```bash
docker build -t bitwise-client .
docker run -p 3000:3000 bitwise-client
```

## 🐛 Troubleshooting

**API Connection Error**
- Verify backend server is running
- Check API_URL in .env.local

**Authentication Issues**
- Clear browser cookies and cache
- Re-login with credentials

**Build Errors**
- Clear node_modules: `rm -rf node_modules`
- Reinstall: `npm install`

## 📚 Documentation

- [React Docs](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)
- [Redux Documentation](https://redux.js.org)
- [Tailwind CSS](https://tailwindcss.com)

## 📄 License

MIT License - Educational Use

## 👨‍💻 Author

**Shafin Hossain**
- GitHub: [@shshafin](https://github.com/shshafin)
- LinkedIn: [linkedin.com/in/shshafin](https://linkedin.com/in/shshafin)

---

<div align="center">

**[⬆ back to top](#-bitwise-university---client)**

Made with ❤️ for education

</div>
