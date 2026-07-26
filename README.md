# Hotel Management System

A full-stack hotel management application built with the MERN stack (MongoDB, Express, React/Angular, Node.js). This system provides comprehensive tools for managing hotel operations including room reservations, guest information, booking management, and staff operations.

## 📋 Table of Contents

- [Features](#features)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Backend Setup](#backend-setup)
- [Frontend Setup](#frontend-setup)
- [Running the Application](#running-the-application)
- [API Documentation](#api-documentation)
- [Database Schema](#database-schema)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## ✨ Features

- **Room Management**: Add, update, and manage hotel rooms with availability tracking
- **Booking System**: Complete reservation and booking management functionality
- **Guest Management**: Store and manage guest information and history
- **Payment Processing**: Handle booking payments and transactions
- **Admin Dashboard**: Comprehensive dashboard for hotel administrators
- **Real-time Updates**: Live data updates across the application
- **User Authentication**: Secure login and registration system
- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Notification System**: Toast notifications for user feedback
- **RESTful API**: Complete backend API with comprehensive endpoints

## 🛠 Tech Stack

### Backend
- **Runtime**: Node.js
- **Framework**: Express 5.1.0
- **Database**: MongoDB 9.0.0
- **Authentication**: JWT (JSON Web Tokens)
- **CORS**: cors 2.8.5

### Frontend
- **Framework**: Angular 21.0.1
- **Language**: TypeScript
- **Routing**: Angular Router 21.0.1
- **UI Components**: Platform Browser 21.0.1
- **Notifications**: ngx-toastr 19.1.0
- **Package Manager**: npm

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

### Global Requirements
- **Node.js**: v18.x or higher
- **npm**: v9.x or higher
- **Git**: Latest version

### Backend Requirements
- **MongoDB**: v5.0 or higher (local or cloud instance like MongoDB Atlas)

### Frontend Requirements
- **Angular CLI**: v21.0.1 or higher (install with: `npm install -g @angular/cli`)

To verify your installations:

```bash
node --version
npm --version
git --version
```

## 🚀 Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Grantlinkz/Hotel-Management-Project.git
cd Hotel-Management-Project
```

## 🔧 Backend Setup

### 1. Navigate to Backend Directory

```bash
cd backend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Create Environment File

Create a `.env` file in the backend directory:

```env
# Server Configuration
PORT=5000
NODE_ENV=development

# Database Configuration
MONGODB_URI=mongodb://localhost:27017/hotel_management
# Or use MongoDB Atlas
# MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/hotel_management

# JWT Configuration
JWT_SECRET=your_jwt_secret_key_here
JWT_EXPIRE=7d

# API Configuration
API_BASE_URL=http://localhost:5000

# CORS Configuration
CORS_ORIGIN=http://localhost:4200
```

### 4. Connect to MongoDB

Ensure MongoDB is running locally or use MongoDB Atlas:

**Local MongoDB**:
```bash
# On Windows
mongod

# On macOS/Linux
brew services start mongodb-community
```

**MongoDB Atlas** (Cloud):
- Go to [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
- Create a cluster
- Get your connection string and update `.env`

### 5. Initialize Database (Optional)

Create initial database collections and indexes:

```bash
npm run seed  # If seed script is available
# or manually create collections through MongoDB CLI
```

## 📁 Frontend Setup

### 1. Navigate to Frontend Directory

From the project root:

```bash
cd frontend
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Create Environment File

Create `src/environments/environment.ts`:

```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:5000/api'
};
```

Create `src/environments/environment.prod.ts`:

```typescript
export const environment = {
  production: true,
  apiUrl: 'https://api.yourhotel.com'
};
```

## ▶️ Running the Application

### Option 1: Run Backend and Frontend Separately

#### Terminal 1 - Start Backend Server

```bash
cd backend
npm start
```

Backend runs on: `http://localhost:5000`

#### Terminal 2 - Start Frontend Server

```bash
cd frontend
npm start
```

Frontend runs on: `http://localhost:4200`

### Option 2: Run from Root Directory

If you have concurrent or similar package installed globally:

```bash
npm start
```

## 🎯 Application Access

Once both services are running:

- **Frontend**: [http://localhost:4200](http://localhost:4200)
- **Backend API**: [http://localhost:5000/api](http://localhost:5000/api)

## 🔌 API Documentation

### Authentication Endpoints

```
POST   /api/auth/register         # Register new user
POST   /api/auth/login            # Login user
POST   /api/auth/logout           # Logout user
GET    /api/auth/me               # Get current user
POST   /api/auth/refresh          # Refresh JWT token
```

### Room Endpoints

```
GET    /api/rooms                 # Get all rooms
GET    /api/rooms/:id             # Get room details
POST   /api/rooms                 # Create new room
PUT    /api/rooms/:id             # Update room
DELETE /api/rooms/:id             # Delete room
GET    /api/rooms/availability    # Check room availability
```

### Booking Endpoints

```
GET    /api/bookings              # Get all bookings
GET    /api/bookings/:id          # Get booking details
POST   /api/bookings              # Create new booking
PUT    /api/bookings/:id          # Update booking
DELETE /api/bookings/:id          # Cancel booking
GET    /api/bookings/guest/:guestId  # Get guest bookings
```

### Guest Endpoints

```
GET    /api/guests                # Get all guests
GET    /api/guests/:id            # Get guest details
POST   /api/guests                # Create new guest
PUT    /api/guests/:id            # Update guest
DELETE /api/guests/:id            # Delete guest
```

### Payment Endpoints

```
POST   /api/payments              # Create payment
GET    /api/payments/:id          # Get payment details
PUT    /api/payments/:id          # Update payment
GET    /api/payments/booking/:bookingId  # Get booking payments
```

## 📊 Database Schema

### Collections

#### Users Collection
```javascript
{
  _id: ObjectId,
  name: String,
  email: String (unique),
  password: String (hashed),
  role: String (admin, staff, guest),
  phone: String,
  createdAt: Date,
  updatedAt: Date
}
```

#### Rooms Collection
```javascript
{
  _id: ObjectId,
  roomNumber: String (unique),
  roomType: String (single, double, suite),
  capacity: Number,
  price: Number,
  amenities: [String],
  status: String (available, occupied, maintenance),
  floor: Number,
  createdAt: Date,
  updatedAt: Date
}
```

#### Bookings Collection
```javascript
{
  _id: ObjectId,
  bookingNumber: String (unique),
  guestId: ObjectId,
  roomId: ObjectId,
  checkInDate: Date,
  checkOutDate: Date,
  numberOfGuests: Number,
  status: String (pending, confirmed, checked-in, checked-out, cancelled),
  specialRequests: String,
  totalPrice: Number,
  createdAt: Date,
  updatedAt: Date
}
```

#### Guests Collection
```javascript
{
  _id: ObjectId,
  firstName: String,
  lastName: String,
  email: String,
  phone: String,
  address: String,
  city: String,
  country: String,
  idDocument: String,
  createdAt: Date,
  updatedAt: Date
}
```

## 📁 Project Structure

```
Hotel-Management-Project/
├── backend/
│   ├── models/                   # MongoDB models
│   ├── routes/                   # API routes
│   ├── controllers/              # Request handlers
│   ├── middleware/               # Custom middleware
│   ├── utils/                    # Utility functions
│   ├── config/                   # Configuration files
│   ├── .env                      # Environment variables
│   ├── package.json              # Dependencies
│   └── server.js                 # Entry point
│
├── frontend/
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/       # Reusable components
│   │   │   ├── pages/            # Page components
│   │   │   ├── services/         # API services
│   │   │   ├── models/           # TypeScript models
│   │   │   ├── guards/           # Route guards
│   │   │   └── app.module.ts     # Root module
│   │   ├── assets/               # Static assets
│   │   ├── environments/         # Environment configs
│   │   ├── styles/               # Global styles
│   │   ├── index.html            # Main HTML
│   │   └── main.ts               # Entry point
│   └── package.json              # Dependencies
│
├── package.json                  # Root dependencies (if monorepo)
└── README.md                     # This file
```

## 🧪 Testing

### Backend Testing

```bash
cd backend
npm test
```

### Frontend Testing

```bash
cd frontend
ng test
```

### E2E Testing

```bash
cd frontend
ng e2e
```

## 🐛 Troubleshooting

### MongoDB Connection Error

**Problem**: `Error: connect ECONNREFUSED 127.0.0.1:27017`

**Solution**:
```bash
# Start MongoDB locally (macOS/Linux)
brew services start mongodb-community

# Or start MongoDB manually (Windows)
mongod

# Or use MongoDB Atlas connection string in .env
```

### Port Already in Use

**For Backend**:
```bash
cd backend
npm start -- --port 5001
```

**For Frontend**:
```bash
cd frontend
ng serve --port 4201
```

### CORS Issues

Add frontend URL to backend `.env`:
```env
CORS_ORIGIN=http://localhost:4200
```

### npm Install Errors

Clear npm cache and reinstall:
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

### Dependencies Not Found

Install missing packages:
```bash
npm install
npm install --save ngx-toastr @angular/platform-browser @angular/router
```

## 🔒 Security Recommendations

- Keep `.env` files out of version control
- Use strong JWT secrets in production
- Implement rate limiting on API endpoints
- Validate all user inputs
- Use HTTPS in production
- Implement proper authentication and authorization
- Regularly update dependencies
- Use environment-specific configurations

## 📝 Available Scripts

### Backend Scripts

```json
{
  "start": "node server.js",
  "dev": "nodemon server.js",
  "test": "jest"
}
```

### Frontend Scripts

```json
{
  "ng": "ng",
  "start": "ng serve",
  "build": "ng build",
  "test": "ng test",
  "e2e": "ng e2e"
}
```

## 🚀 Deployment

### Deploy Backend to Heroku

```bash
cd backend
heroku create your-app-name
git push heroku main
heroku config:set MONGODB_URI=your_mongodb_uri
```

### Deploy Frontend to Netlify

```bash
cd frontend
ng build --prod
netlify deploy --prod --dir=dist/frontend
```

## 📚 Additional Resources

- [Angular Documentation](https://angular.io/docs)
- [Express.js Documentation](https://expressjs.com/)
- [MongoDB Documentation](https://docs.mongodb.com/)
- [Node.js Documentation](https://nodejs.org/docs/)
- [REST API Best Practices](https://restfulapi.net/)

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the ISC License - see the LICENSE file for details.

---

**Last Updated**: December 2025
**Co-Developer**: @Grantlinkz

**Getting Help**: If you encounter any issues, please open an issue on GitHub with detailed information about the problem.
