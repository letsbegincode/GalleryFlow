# 🖼️ Gallery App

A modern, full-stack image gallery application built with React, Node.js, and Vercel services. Features secure admin authentication, image upload/management, and a beautiful public gallery interface.

## ✨ Features

### 🎨 Public Gallery
- **Responsive Design**: Beautiful grid layout that adapts to all screen sizes
- **Image Optimization**: Automatic image compression and optimization
- **Infinite Scroll**: Smooth pagination with lazy loading
- **Image Details**: Click to view full-size images with metadata
- **Search & Filter**: Find images by tags and categories
- **Dark/Light Theme**: Toggle between themes for better viewing experience

### 🔐 Admin Dashboard
- **Secure Authentication**: JWT-based admin login system
- **Image Management**: Upload, edit, and delete images
- **Bulk Operations**: Manage multiple images efficiently
- **Metadata Editing**: Update titles, descriptions, and tags
- **Upload Progress**: Real-time upload status with progress indicators

### 🛠️ Technical Features
- **Cloud Storage**: Vercel Blob for scalable image storage
- **Caching**: Redis integration for improved performance
- **Security**: Password hashing, JWT tokens, and CORS protection
- **API Rate Limiting**: Built-in protection against abuse
- **Error Handling**: Comprehensive error management and user feedback

## 🚀 Tech Stack

### Frontend
- **React 19** - Modern UI framework
- **Styled Components** - CSS-in-JS styling
- **React Router** - Client-side routing
- **Axios** - HTTP client for API calls
- **React Dropzone** - Drag & drop file uploads
- **React Icons** - Beautiful icon library

### Backend
- **Node.js** - Server runtime
- **Express.js** - Web framework
- **JWT** - Authentication tokens
- **Bcrypt** - Password hashing
- **Multer** - File upload handling
- **CORS** - Cross-origin resource sharing

### Infrastructure
- **Vercel Blob** - Cloud image storage
- **Upstash Redis** - Caching and sessions
- **Vercel KV** - Key-value storage
- **Vercel** - Deployment platform

## 📋 Prerequisites

Before running this application, you'll need:

- **Node.js** (v18 or higher)
- **npm** or **yarn**
- **Vercel Account** (for blob storage and deployment)
- **Upstash Account** (for Redis)

## 🛠️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/letsbegincode/GalleryFlow.git
cd gallery-app-main
```

### 2. Install Dependencies

```bash
# Install server dependencies
cd server
npm install

# Install client dependencies
cd ../client
npm install
```

### 3. Environment Configuration

#### Server Environment Variables

Copy `server/env.example` to `server/.env` and configure:

```bash
# Server Configuration
PORT=5001
NODE_ENV=development
CLIENT_URL=http://localhost:3000

# JWT Configuration
JWT_SECRET=your_super_strong_and_unique_jwt_secret_key_please_change_this
JWT_EXPIRES_IN=1h

# Vercel Blob Storage
BLOB_READ_WRITE_TOKEN=your_vercel_blob_token_here

# Upstash Redis
UPSTASH_REDIS_REST_URL=https://your-upstash-instance-region.upstash.io
UPSTASH_REDIS_REST_TOKEN=your_upstash_token_here

# Vercel KV Storage
KV_REST_API_URL=https://your-kv-instance-region.upstash.io
KV_REST_API_TOKEN=your_kv_token_here

# Admin Authentication
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD_HASH=your_hashed_admin_password_here

# Gallery Configuration
GALLERY_PAGE_LIMIT=12
```

#### Client Environment Variables

Copy `client/env.example` to `client/.env` and configure:

```bash
# Client Configuration
REACT_APP_API_URL=http://localhost:5001/api
REACT_APP_GALLERY_PAGE_LIMIT=12
```

### 4. Set Up Admin Password

Generate a hashed password for admin authentication:

```bash
cd server
node utils/hashPassword.js "your_admin_password"
```

Copy the generated hash to your `ADMIN_PASSWORD_HASH` environment variable.

### 5. Configure External Services

#### Vercel Blob Storage
1. Create a Vercel account
2. Create a new Blob store
3. Copy the `BLOB_READ_WRITE_TOKEN` to your environment variables

#### Upstash Redis
1. Create an Upstash account
2. Create a new Redis database
3. Copy the `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` to your environment variables

## 🚀 Running the Application

### Development Mode

#### Start the Server
```bash
cd server
npm run dev
```
Server will run on `http://localhost:5001`

#### Start the Client
```bash
cd client
npm start
```
Client will run on `http://localhost:3000`

### Production Build

#### Build the Client
```bash
cd client
npm run build
```

#### Start Production Server
```bash
cd server
npm start
```

## 📱 Usage

### Public Gallery
1. Visit the homepage to browse all uploaded images
2. Use the search bar to find specific images by tags
3. Click on any image to view it in full size
4. Toggle between light and dark themes using the theme button

### Admin Access
1. Navigate to `/admin/login`
2. Enter your admin email and password
3. Access the admin dashboard to manage images

### Admin Dashboard Features
- **Upload Images**: Drag & drop or click to upload new images
- **Edit Metadata**: Update image titles, descriptions, and tags
- **Delete Images**: Remove images from the gallery
- **Bulk Operations**: Select multiple images for batch operations

## 🚀 Deployment

### Vercel Deployment

This app is configured for easy deployment on Vercel:

1. **Connect Repository**: Link your GitHub repository to Vercel
2. **Configure Environment Variables**: Add all environment variables in Vercel dashboard
3. **Deploy**: Vercel will automatically build and deploy your app

The `vercel.json` file is already configured for optimal deployment.

### Environment Variables for Production

Make sure to set these in your Vercel dashboard:
- All server environment variables
- `REACT_APP_API_URL` pointing to your production API
- `REACT_APP_GALLERY_PAGE_LIMIT` for pagination

## 🔧 API Endpoints

### Public Endpoints
- `GET /api/media` - Get paginated gallery images
- `GET /api/media/:id` - Get specific image details

### Admin Endpoints (Protected)
- `POST /api/admin/login` - Admin authentication
- `POST /api/admin/upload` - Upload new images
- `PUT /api/admin/media/:id` - Update image metadata
- `DELETE /api/admin/media/:id` - Delete image

## 🛡️ Security Features

- **JWT Authentication**: Secure admin access
- **Password Hashing**: Bcrypt for password security
- **CORS Protection**: Configured for secure cross-origin requests
- **Input Validation**: Server-side validation for all inputs
- **File Type Validation**: Only allows image uploads
- **Rate Limiting**: Protection against abuse

## 🎨 Customization

### Styling
The app uses Styled Components for styling. Main theme configuration is in:
- `client/src/styles/theme.js` - Theme variables
- `client/src/styles/GlobalStyles.js` - Global styles

### Configuration
- `GALLERY_PAGE_LIMIT` - Number of images per page
- `JWT_EXPIRES_IN` - Token expiration time
- `CLIENT_URL` - Frontend URL for CORS

## 🐛 Troubleshooting

### Common Issues

1. **Environment Variables Not Loading**
   - Ensure `.env` files are in the correct directories
   - Restart the development server after changes

2. **Image Upload Fails**
   - Check Vercel Blob token configuration
   - Verify file size limits (default: 10MB)
   - Ensure file is a valid image format

3. **Admin Login Issues**
   - Verify admin email and password hash in environment variables
   - Check JWT secret configuration

4. **CORS Errors**
   - Ensure `CLIENT_URL` is correctly set
   - Check that frontend and backend URLs match

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Vercel](https://vercel.com) for hosting and blob storage
- [Upstash](https://upstash.com) for Redis services
- [React](https://reactjs.org) for the amazing frontend framework
- [Express](https://expressjs.com) for the robust backend framework

---

**Happy coding! 🎉**
