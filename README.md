# Social Media Application

A complete Instagram-like social media application built with the MEAN stack (MongoDB, Express.js, Angular, Node.js).

## 🚀 Features

### Core Features
- **User Authentication** - Secure login, registration, and password reset
- **User Profiles** - Customizable profiles with bio, website, and privacy settings
- **Posts** - Create posts with multiple images, captions, and location tags
- **Comments** - Add comments with nested replies and mentions
- **Follow System** - Follow/unfollow users with mutual followers tracking
- **Likes & Saves** - Like posts and comments, save posts for later
- **Feed** - Personalized feed based on following
- **Search** - Search users and posts by tags
- **Image Upload** - Drag & drop image upload with cropping and compression

### Advanced Features
- **Real-time Updates** - Live notifications and activity feed
- **Privacy Controls** - Private accounts and posts
- **Analytics** - Post view counts and engagement rates
- **Responsive Design** - Mobile-first design with Material Design
- **Infinite Scroll** - Smooth pagination for posts and comments
- **Image Optimization** - Automatic image compression and resizing
- **Security** - JWT authentication, rate limiting, input validation

## 🛠 Tech Stack

### Backend
- **Node.js** - Runtime environment
- **Express.js** - Web framework
- **MongoDB** - Database
- **Mongoose** - ODM for MongoDB
- **JWT** - Authentication
- **Multer** - File upload handling
- **bcryptjs** - Password hashing
- **express-validator** - Input validation
- **CORS** - Cross-origin resource sharing
- **Helmet** - Security headers

### Frontend
- **Angular 16** - Frontend framework
- **Angular Material** - UI component library
- **TypeScript** - Type-safe JavaScript
- **RxJS** - Reactive programming
- **SCSS** - Advanced CSS styling
- **Hammer.js** - Touch gestures
- **ngx-infinite-scroll** - Infinite scrolling
- **ngx-spinner** - Loading indicators
- **ngx-toastr** - Toast notifications

## 📁 Project Structure

```
blog/
├── Backend/                 # Node.js/Express backend
│   ├── models/             # MongoDB models
│   ├── routes/             # API routes
│   ├── middleware/         # Custom middleware
│   ├── uploads/            # Uploaded files
│   ├── server.js           # Main server file
│   ├── package.json        # Backend dependencies
│   └── README.md           # Backend documentation
├── Frontend/               # Angular frontend
│   ├── src/
│   │   ├── app/
│   │   │   ├── components/ # UI components
│   │   │   ├── services/   # API services
│   │   │   ├── guards/     # Route guards
│   │   │   └── interceptors/ # HTTP interceptors
│   │   ├── assets/         # Static assets
│   │   └── environments/   # Environment configs
│   ├── package.json        # Frontend dependencies
│   └── README.md           # Frontend documentation
└── README.md               # This file
```

## 🚀 Quick Start

### Prerequisites
- Node.js (v16 or higher)
- MongoDB
- Angular CLI

### Backend Setup

1. **Navigate to backend directory**
   ```bash
   cd Backend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment**
   Create a `.env` file in the Backend directory:
   ```env
   PORT=5000
   MONGODB_URI=mongodb://localhost:27017/social-media-app
   JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
   NODE_ENV=development
   ```

4. **Start MongoDB**
   Make sure MongoDB is running on your system.

5. **Start the server**
   ```bash
   npm run dev
   ```
   Backend will be running on `http://localhost:5000`

### Frontend Setup

1. **Navigate to frontend directory**
   ```bash
   cd Frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   ng serve
   ```
   Frontend will be running on `http://localhost:4200`

## 📚 API Documentation

### Authentication Endpoints
- `POST /api/auth/register` - Register a new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user
- `PUT /api/auth/change-password` - Change password

### User Endpoints
- `GET /api/users/profile/:username` - Get user profile
- `PUT /api/users/profile` - Update user profile
- `POST /api/users/profile-picture` - Upload profile picture
- `GET /api/users/search` - Search users

### Post Endpoints
- `POST /api/posts` - Create a new post
- `GET /api/posts/feed` - Get personalized feed
- `GET /api/posts/:postId` - Get specific post
- `PUT /api/posts/:postId` - Update post
- `DELETE /api/posts/:postId` - Delete post
- `POST /api/posts/:postId/like` - Like/unlike post
- `POST /api/posts/:postId/save` - Save/unsave post

### Comment Endpoints
- `POST /api/comments/:postId` - Add comment to post
- `GET /api/comments/:postId` - Get comments for post
- `PUT /api/comments/:commentId` - Update comment
- `DELETE /api/comments/:commentId` - Delete comment

### Follow Endpoints
- `POST /api/follows/:userId` - Follow user
- `DELETE /api/follows/:userId` - Unfollow user
- `GET /api/follows/:userId/status` - Check follow status

## 🔧 Configuration

### Environment Variables

#### Backend (.env)
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/social-media-app
JWT_SECRET=your-super-secret-jwt-key-change-this-in-production
CLOUDINARY_CLOUD_NAME=your-cloudinary-cloud-name
CLOUDINARY_API_KEY=your-cloudinary-api-key
CLOUDINARY_API_SECRET=your-cloudinary-api-secret
NODE_ENV=development
```

#### Frontend (environment.ts)
```typescript
export const environment = {
  production: false,
  apiUrl: 'http://localhost:5000/api'
};
```

## 🎨 Features in Detail

### User Authentication
- Secure JWT-based authentication
- Password hashing with bcrypt
- Password reset functionality
- Account verification system

### Post Management
- Multiple image upload support
- Image compression and optimization
- Caption and location tagging
- Privacy controls (public/private)
- Like, comment, and save functionality

### Social Features
- Follow/unfollow system
- Mutual followers tracking
- User search and discovery
- Activity feed
- Real-time notifications

### User Profiles
- Customizable profile information
- Profile picture upload
- Bio and website links
- Privacy settings
- Follower/following lists

### Comments System
- Nested replies support
- Mention system (@username)
- Like comments
- Edit and delete functionality
- Real-time updates

## 🔒 Security Features

- **JWT Authentication** - Secure token-based authentication
- **Password Hashing** - bcrypt for password security
- **Input Validation** - Comprehensive validation for all inputs
- **Rate Limiting** - Prevent abuse with request limits
- **CORS** - Configured for cross-origin requests
- **Helmet** - Security headers for protection
- **File Upload Validation** - Image type and size validation
- **XSS Protection** - Input sanitization
- **CSRF Protection** - Cross-site request forgery protection

## 📱 Responsive Design

The application is built with a mobile-first approach:
- Responsive navigation
- Touch-friendly interactions
- Optimized for all screen sizes
- Progressive Web App features

## 🚀 Deployment

### Backend Deployment
1. Set up a MongoDB database
2. Configure environment variables
3. Deploy to your hosting service (Heroku, AWS, etc.)
4. Set up file upload storage (Cloudinary, AWS S3, etc.)

### Frontend Deployment
1. Update environment configuration
2. Build for production: `ng build --configuration production`
3. Deploy to your hosting service (Netlify, Vercel, etc.)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Angular Material for UI components
- MongoDB for database
- Express.js for backend framework
- All the open-source libraries used in this project

## 📞 Support

If you have any questions or need help with the project, please open an issue on GitHub.

---

**Happy Coding! 🎉** 