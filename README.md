# Learnoid - Learning Management System

![Status](https://img.shields.io/badge/status-active-brightgreen) ![Node.js](https://img.shields.io/badge/node.js-v18-green) ![React](https://img.shields.io/badge/React-v18.3-blue)

Learnoid is a comprehensive **Learning Management System (LMS)** built with modern technologies. It provides a complete platform for educators to create and manage courses, and for students to discover, enroll, and learn from courses with real-time progress tracking and interactive features.

## 🎯 Features

### For Educators

- **Course Management**: Create, edit, and publish courses with rich multimedia content
- **Content Creation**: Use a rich text editor (Quill) to add detailed course descriptions and materials
- **Student Dashboard**: View enrolled students and track their progress
- **Analytics**: Monitor course performance and student engagement
- **Payment Integration**: Receive payments securely via Stripe

### For Students

- **Course Discovery**: Browse and search through available courses
- **Detailed Course Information**: View course descriptions, instructor info, ratings, and pricing
- **Enrollment**: Secure checkout and course enrollment with Stripe integration
- **Learning Dashboard**: Track enrolled courses and learning progress
- **Video Player**: Stream course videos with progress tracking
- **Progress Tracking**: Automatic progress calculation and course completion status
- **Ratings & Reviews**: Submit ratings and testimonials for courses
- **My Enrollments**: Manage and access all enrolled courses from a centralized dashboard

## 🏗️ Project Structure

```
Learnoid/
├── client/                    # React + Vite Frontend
│   ├── src/
│   │   ├── components/       # Reusable React components
│   │   │   ├── educator/     # Educator-specific components (Navbar, Sidebar, Footer)
│   │   │   └── student/      # Student-specific components (Hero, CourseCard, etc.)
│   │   ├── pages/            # Page components
│   │   │   ├── educator/     # Dashboard, AddCourse, MyCourses, etc.
│   │   │   └── student/      # Home, CoursesList, Player, etc.
│   │   ├── context/          # React Context for state management
│   │   ├── assets/           # Static assets and utilities
│   │   ├── App.jsx           # Main App component with routing
│   │   ├── main.jsx          # Entry point
│   │   └── index.css         # Global styles
│   ├── vite.config.js        # Vite configuration
│   ├── tailwind.config.js    # Tailwind CSS configuration
│   ├── package.json          # Client dependencies
│   └── eslint.config.js      # ESLint configuration
│
├── server/                    # Express.js Backend
│   ├── controllers/          # Business logic controllers
│   │   ├── courseController.js
│   │   ├── educatorController.js
│   │   ├── userController.js
│   │   └── webhooks.js       # Clerk & Stripe webhooks
│   ├── models/               # MongoDB Schemas
│   │   ├── User.js
│   │   ├── Course.js
│   │   ├── CourseProgress.js
│   │   └── Purchase.js
│   ├── routes/               # API routes
│   │   ├── userRoutes.js
│   │   ├── educatorRoutes.js
│   │   └── courseRoute.js
│   ├── middlewares/          # Express middlewares
│   │   └── authMiddleware.js
│   ├── configs/              # Configuration files
│   │   ├── mongodb.js
│   │   ├── cloudinary.js
│   │   └── multer.js
│   ├── server.js             # Express app entry point
│   ├── package.json          # Server dependencies
│   └── vercel.json           # Vercel deployment config
│
└── README.md                  # This file
```

## 🛠️ Tech Stack

### Frontend

| Technology            | Purpose                                        |
| --------------------- | ---------------------------------------------- |
| **React 18.3**        | UI library for building interactive components |
| **Vite 5.4**          | Next-gen build tool and dev server             |
| **React Router 7**    | Client-side routing                            |
| **Tailwind CSS 3.4**  | Utility-first CSS framework                    |
| **Clerk Auth**        | Authentication and user management             |
| **Axios**             | HTTP client for API requests                   |
| **Quill 2.0**         | Rich text editor for content creation          |
| **React Toastify**    | Toast notifications                            |
| **React YouTube**     | YouTube video player integration               |
| **React Star Rating** | Rating component for reviews                   |
| **RC Progress**       | Progress bar visualization                     |
| **ESLint**            | Code quality and linting                       |

### Backend

| Technology        | Purpose                           |
| ----------------- | --------------------------------- |
| **Node.js**       | JavaScript runtime                |
| **Express 4.21**  | Web framework for API development |
| **MongoDB 8.8**   | NoSQL database                    |
| **Mongoose**      | MongoDB object modeling           |
| **Clerk Express** | Authentication middleware         |
| **Stripe**        | Payment processing                |
| **Cloudinary**    | Image hosting and transformation  |
| **Multer**        | File upload handling              |
| **JWT**           | Token-based authentication        |
| **BCrypt**        | Password hashing                  |
| **CORS**          | Cross-Origin Resource Sharing     |
| **Dotenv**        | Environment variable management   |
| **Nodemon**       | Development auto-reload           |
| **Svix**          | Webhook management                |

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm or yarn
- MongoDB database
- Clerk account (for authentication)
- Stripe account (for payments)
- Cloudinary account (for image hosting)

### Installation

#### 1. Clone and Setup

```bash
# Navigate to project directory
cd Learnoid

# Install client dependencies
cd client
npm install

# Install server dependencies
cd ../server
npm install
```

#### 2. Environment Configuration

**Server (.env):**

```
MONGODB_URI=your_mongodb_connection_string
CLERK_SECRET_KEY=your_clerk_secret_key
STRIPE_SECRET_KEY=your_stripe_secret_key
CLOUDINARY_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
PORT=5000
```

**Client (.env.local):**

```
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
VITE_API_URL=http://localhost:5000
```

### Running the Project

#### Development Mode

**Terminal 1 - Backend:**

```bash
cd server
npm run server  # Runs with nodemon for auto-reload
```

**Terminal 2 - Frontend:**

```bash
cd client
npm run dev     # Runs Vite dev server
```

The application will be available at `http://localhost:5173`

#### Production Build

**Client:**

```bash
cd client
npm run build   # Creates optimized build in dist/
npm run preview # Preview production build locally
```

**Server:**

```bash
cd server
npm start       # Run with Node.js
```

## 📡 API Endpoints

### Authentication

- `POST /clerk` - Clerk webhook for authentication events
- `POST /stripe` - Stripe webhook for payment events

### User Routes (`/api/user`)

- User registration and profile management
- Authentication endpoints

### Educator Routes (`/api/educator`)

- Create and manage courses
- View student enrollments
- Track course analytics

### Course Routes (`/api/course`)

- Get all courses
- Get course details
- Enrollment management
- Progress tracking
- Rating and review submission

## 🔐 Authentication

The application uses **Clerk** for modern authentication:

- Social login (Google, GitHub, etc.)
- Email/password authentication
- User profile management
- Session management

Authentication is handled via Clerk middleware in the backend and Clerk React components in the frontend.

## 💳 Payment Integration

**Stripe** integration for secure payments:

- Course enrollment checkout
- Payment processing and confirmation
- Webhook handling for payment events
- Automatic subscription and purchase management

## 📁 File Upload & Storage

**Cloudinary** for image hosting:

- Course thumbnails and media
- User profile pictures
- Content images
- Automatic image optimization

**Multer** for local file handling during upload processing.

## 🗄️ Database Models

### User

- User profile information
- Authentication details
- Role (student/educator)
- Payment information

### Course

- Course metadata (title, description, price)
- Instructor information
- Course content and modules
- Video links
- Ratings and reviews

### Purchase

- Purchase history
- Payment status
- Enrollment records
- Transaction details

### CourseProgress

- Student progress tracking
- Completed modules
- Last accessed timestamp
- Completion percentage

## 🧪 Code Quality

### Linting

```bash
cd client
npm run lint    # Run ESLint checks
```

### Build & Preview

```bash
cd client
npm run build   # Build for production
npm run preview # Preview production build
```

## 📦 Deployment

### Frontend (Client)

- Configured for **Vercel** deployment (see `vercel.json`)
- Build output: `dist/` directory
- Environment variables managed in Vercel dashboard

### Backend (Server)

- Configured for **Vercel** deployment (see `vercel.json`)
- Set environment variables in Vercel dashboard
- MongoDB Atlas recommended for hosted database

### Deployment Steps

1. Push code to GitHub repository
2. Connect repository to Vercel
3. Configure environment variables in Vercel
4. Auto-deploy on push to main branch

## 🎓 Learning Management Features

### Course Management

- Rich text content editor (Quill)
- Video integration (YouTube)
- Progress tracking system
- Student enrollment management

### Student Experience

- Course discovery and filtering
- Detailed course information pages
- Secure checkout process
- Video player with progress saving
- Course completion tracking
- Review and rating system

### Educator Dashboard

- Revenue tracking
- Student enrollment statistics
- Course performance metrics
- Student progress overview

## 📝 Development Notes

### State Management

- React Context API for global state
- Component-level state with hooks
- Persistent state via localStorage

### Component Structure

- Separate components for educator and student views
- Reusable utility components
- CSS modules with Tailwind CSS

### Error Handling

- Toast notifications for user feedback
- Centralized API error handling
- Form validation

## 🐛 Troubleshooting

### Common Issues

**Port already in use:**

```bash
# Change PORT in .env (server) or modify Vite config (client)
```

**Database connection errors:**

- Verify MongoDB URI in `.env`
- Check MongoDB cluster IP whitelist
- Ensure credentials are correct

**Build errors:**

```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

**Authentication errors:**

- Verify Clerk keys in environment variables
- Check Clerk dashboard for configuration
- Ensure URLs are whitelisted in Clerk

## 📄 License

This project is licensed under the ISC License.

## 👥 Contributing

Contributions are welcome! Please ensure:

- Code passes ESLint checks
- Follow the existing code structure
- Update documentation as needed
- Test your changes before submitting

## 📞 Support

For issues or questions:

1. Check existing documentation
2. Review error messages carefully
3. Check the troubleshooting section
4. Refer to technology documentation (React, Express, MongoDB, etc.)

## 🔄 Development Workflow

1. Create a feature branch
2. Make your changes
3. Run linting: `npm run lint`
4. Build and preview changes
5. Test thoroughly
6. Submit pull request

---

**Last Updated:** May 2026  
**Version:** 1.0.0
