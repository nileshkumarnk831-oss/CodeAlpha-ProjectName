# Project Management Tool (Trello-like)

A collaborative project management tool similar to Trello and Asana with real-time updates, Kanban boards, task management, and team collaboration features.

## 🚀 Features

### Core Features
- **Authentication**: User registration, login with JWT
- **Projects**: Create, edit, delete projects with member management
- **Kanban Board**: Drag-and-drop tasks between columns (Todo, In Progress, Review, Completed)
- **Tasks**: Create, update, delete tasks with priorities, due dates, and labels
- **Comments**: Add comments to tasks with user mentions
- **Notifications**: Real-time notifications using Socket.IO
- **User Management**: Profiles, team members list, role-based access
- **Search & Filter**: Search projects and tasks with advanced filtering
- **Dashboard**: Statistics, recent activity, assigned tasks

### Bonus Features
- Dark/Light theme
- Responsive design (mobile, tablet, desktop)
- Calendar view
- Task time tracking
- File attachments
- Email notifications
- Online users status
- Typing indicators

## 📦 Tech Stack

### Frontend
- React.js with Vite
- HTML5, CSS3, JavaScript (ES6+)
- React Router for navigation
- Axios for API calls
- Context API for state management
- Socket.IO client for real-time updates
- dnd-kit for drag-and-drop

### Backend
- Node.js with Express.js
- JWT Authentication with bcrypt
- Socket.IO for real-time features
- Express Validator for validation
- Helmet for security
- CORS enabled
- Rate limiting

### Database
- MongoDB with Mongoose ODM

## 📁 Project Structure

```
project-management-tool/
├── frontend/                 # React Vite application
│   ├── src/
│   │   ├── components/      # Reusable React components
│   │   ├── pages/           # Page components
│   │   ├── context/         # Context API for state
│   │   ├── hooks/           # Custom hooks
│   │   ├── services/        # API services
│   │   ├── styles/          # Global styles
│   │   ├── utils/           # Utility functions
│   │   ├── App.jsx
│   │   └── main.jsx
│   ├── public/
│   ├── package.json
│   └── vite.config.js
├── backend/                  # Node.js Express application
│   ├── src/
│   │   ├── models/          # MongoDB schemas
│   │   ├── routes/          # API routes
│   │   ├── controllers/     # Route controllers
│   │   ├── middleware/      # Express middleware
│   │   ├── services/        # Business logic
│   │   ├── utils/           # Utility functions
│   │   ├── config/          # Configuration files
│   │   ├── socket/          # Socket.IO handlers
│   │   └── app.js           # Express app setup
│   ├── .env.example
│   ├── server.js            # Entry point
│   └── package.json
└── README.md
```

## 🔧 Installation & Setup

### Prerequisites
- Node.js (v16+)
- MongoDB (local or Atlas)
- npm or yarn

### Backend Setup

```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your configuration
npm run dev
```

### Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

## 🔐 Environment Variables

See `.env.example` files in both frontend and backend directories.

## 📚 API Documentation

See `API.md` for complete REST API documentation.

## 🤝 Contributing

1. Create a feature branch
2. Make your changes
3. Commit with clear messages
4. Push to the branch
5. Create a Pull Request

## 📄 License

MIT License
