# Cost Management Web

A full-featured project cost management application built with React. This application demonstrates modern web development practices, component-based architecture, and RESTful API integration for managing project budgets and tracking expenses.

## 🎯 Project Overview

Cost Management Web is a Single Page Application (SPA) that enables users to create and manage projects with allocated budgets, add services to projects, and track costs in real-time. The application enforces budget constraints and provides an intuitive interface for monitoring project expenses.

**Key Value Proposition:**
- Real-time budget tracking and validation
- Intuitive CRUD operations for projects and services
- Responsive design with modular components
- Clean separation of concerns with component-based architecture

## ✨ Features

- **Project Management**: Create, read, update, and delete projects with custom budgets
- **Service Tracking**: Add multiple services to projects with individual cost tracking
- **Budget Validation**: Automatic validation to prevent exceeding allocated budgets
- **Category System**: Organize projects by categories (Infra, Dev, Design, Planning)
- **Real-time Updates**: Instant feedback on cost calculations and budget status
- **Responsive UI**: Clean, modern interface with loading states and user messages
- **Client-side Routing**: Seamless navigation with React Router v6

## 🛠️ Tech Stack

### Frontend
- **React 18.2.0** - Modern UI library with hooks
- **React Router DOM v6.11.2** - Client-side routing and navigation
- **React Icons 4.9.0** - Icon library for UI elements
- **CSS Modules** - Scoped styling for components

### Backend
- **JSON Server 0.17.3** - Mock REST API server for development

### Build & Development Tools
- **Create React App (react-scripts 5.0.1)** - Zero-config build tooling
- **Node.js & npm** - Package management and build scripts

### Testing
- **Jest** - JavaScript testing framework
- **React Testing Library** - Component testing utilities
- **@testing-library/user-event** - User interaction simulation

### Additional Libraries
- **uuid 9.0.0** - Unique identifier generation for services
- **web-vitals** - Performance monitoring

## 🏗️ Architecture Overview

The application follows a **component-based architecture** with clear separation of concerns:

### Design Patterns
- **Container/Presentational Components**: Separation of logic and UI
- **State Lifting**: Managing shared state at appropriate levels
- **Controlled Components**: Form inputs managed by React state
- **Unidirectional Data Flow**: Props passed from parent to child components
- **Custom Hooks**: useState and useEffect for side effects and state management

### Project Structure
```
src/
├── components/
│   ├── form/           # Reusable form components (Input, Select, SubmitButton)
│   ├── layout/         # Layout components (Navbar, Footer, Container, Message)
│   ├── pages/          # Page-level components (Home, Projects, NewProject, etc.)
│   ├── project/        # Project-specific components (ProjectForm, ProjectCard)
│   └── services/       # Service-specific components (ServiceForm, ServiceCard)
├── imgs/              # Image assets
├── App.js             # Main app component with routing
└── index.js           # Application entry point
```

### API Integration
- RESTful API calls using Fetch API
- CRUD operations: GET, POST, PATCH, DELETE
- JSON data format
- Local development server on port 5000

### Data Flow
1. User interacts with form components
2. State is managed via useState hooks
3. Form submission triggers API calls
4. Response updates component state
5. UI re-renders with new data
6. Loading states and messages provide feedback

## 🚀 Quick Start

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/danielRibeiro27/cost-management-web.git
cd cost-management-web
```

2. Install dependencies:
```bash
npm install
```

### Running the Application

The application requires two concurrent processes:

1. **Start the JSON Server (Backend)**:
```bash
npm run backend
```
This starts the mock API server on `http://localhost:5000`

2. **Start the React App (Frontend)** (in a new terminal):
```bash
npm start
```
This starts the development server on `http://localhost:3000`

The application will automatically open in your default browser.

### Database Setup

The application uses a JSON file (`db.json`) as a mock database. The initial data structure includes:
- **Projects**: Array of project objects with name, budget, category, cost, and services
- **Categories**: Predefined categories (Infra, Dev, Design, Planning)

No additional database configuration is required.

### Available Scripts

- `npm start` - Runs the frontend in development mode
- `npm run backend` - Starts the JSON Server API
- `npm run build` - Creates an optimized production build
- `npm test` - Runs the test suite
- `npm run eject` - Ejects from Create React App (one-way operation)

## 🧪 Testing

The project is configured with Jest and React Testing Library for unit and integration testing.

Run tests with:
```bash
npm test
```

**Testing Capabilities:**
- Component rendering tests
- User interaction simulation
- DOM query utilities
- Snapshot testing

## 📁 Project Highlights for Recruiters

### Code Quality & Best Practices
- **Modular Component Design**: Reusable components with single responsibility
- **CSS Modules**: Scoped styling to prevent conflicts
- **Clean Code**: Readable and maintainable component structure
- **Error Handling**: Catch blocks for async operations
- **Loading States**: User feedback during async operations
- **Form Validation**: Budget and cost constraint enforcement

### Problem-Solving & Features
- **Budget Validation Logic**: Prevents service costs from exceeding project budgets
- **Dynamic Routing**: URL parameters for project editing
- **State Management**: Efficient use of React hooks for local state
- **CRUD Operations**: Complete implementation of Create, Read, Update, Delete
- **User Experience**: Loading indicators, success/error messages, and confirmations

### Scalability Considerations
- Component reusability across the application
- Separation of business logic from presentation
- Modular architecture for easy feature additions
- RESTful API design ready for backend replacement

## 🚀 Future Improvements

- [ ] Add user authentication and authorization
- [ ] Implement data persistence with a real database (PostgreSQL/MongoDB)
- [ ] Add comprehensive test coverage (unit, integration, e2e)
- [ ] Implement form validation library (e.g., Formik, React Hook Form)
- [ ] Add data visualization for budget tracking (charts/graphs)
- [ ] Implement pagination for project lists
- [ ] Add search and filter functionality
- [ ] Set up CI/CD pipeline with GitHub Actions
- [ ] Deploy to production (Vercel, Netlify, or AWS)
- [ ] Add TypeScript for type safety
- [ ] Implement state management library (Redux/Zustand) for complex state
- [ ] Add internationalization (i18n) support
- [ ] Optimize performance with React.memo and useMemo

## 📄 License

This project is for educational purposes and portfolio demonstration.

---

**Developed by Daniel Ribeiro** | [GitHub](https://github.com/danielRibeiro27)
