# Express API Template

REST API ready for production with Express.js and Docker configuration for deployment. Includes JWT authentication and Redis caching.

This repository was built to demonstrate backend design, testing, and API structure for AI model evaluation tasks.

## 🎯 Features

- **RESTful API**: Clean, well-structured REST endpoints
- **JWT Authentication**: Secure token-based authentication
- **Redis Caching**: Performance optimization with Redis
- **Docker Support**: Containerized deployment ready
- **Error Handling**: Comprehensive error handling middleware
- **Input Validation**: Request validation with express-validator
- **Database Integration**: PostgreSQL with Prisma ORM
- **Unit Tests**: Test coverage with Jest
- **API Documentation**: Swagger/OpenAPI documentation

## 🛠️ Tech Stack

- **Runtime**: Node.js 18+
- **Framework**: Express.js
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Cache**: Redis
- **Authentication**: JWT (jsonwebtoken)
- **Testing**: Jest, Supertest
- **Containerization**: Docker, Docker Compose
- **Documentation**: Swagger/OpenAPI

## 📦 Installation

```bash
# Clone the repository
git clone https://github.com/seu-usuario/express-api-template.git
cd express-api-template

# Install dependencies
npm install

# Set up environment variables
cp .env.example .env
# Edit .env with your configuration

# Set up database
npx prisma migrate dev

# Start Redis (if using Docker)
docker-compose up -d redis

# Run the application
npm run dev
```

## 🚀 Usage

### Development

```bash
npm run dev
```

Server will start on `http://localhost:3000`

### Production

```bash
npm run build
npm start
```

### With Docker

```bash
# Build and run with Docker Compose
docker-compose up -d

# View logs
docker-compose logs -f

# Stop services
docker-compose down
```

## 📁 Project Structure

```
express-api-template/
├── src/
│   ├── controllers/      # Route controllers
│   ├── models/           # Database models (Prisma)
│   ├── routes/           # API routes
│   ├── middleware/       # Custom middleware
│   ├── services/         # Business logic
│   ├── utils/            # Utility functions
│   ├── config/           # Configuration files
│   └── app.js            # Express app setup
├── tests/
│   ├── unit/             # Unit tests
│   └── integration/      # Integration tests
├── docker/
│   └── Dockerfile
├── docker-compose.yml
├── prisma/
│   └── schema.prisma
├── .env.example
├── package.json
└── README.md
```

## 🔐 API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `POST /api/auth/refresh` - Refresh JWT token
- `POST /api/auth/logout` - Logout user

### Users
- `GET /api/users` - Get all users (protected)
- `GET /api/users/:id` - Get user by ID (protected)
- `PUT /api/users/:id` - Update user (protected)
- `DELETE /api/users/:id` - Delete user (protected)

### Example Request

```bash
# Register
curl -X POST http://localhost:3000/api/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "securepass123"}'

# Login
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "user@example.com", "password": "securepass123"}'

# Get users (with token)
curl -X GET http://localhost:3000/api/users \
  -H "Authorization: Bearer YOUR_JWT_TOKEN"
```

## 🧪 Testing

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage

# Run in watch mode
npm run test:watch

# Run integration tests
npm run test:integration
```

## 🔒 Security Features

- JWT token-based authentication
- Password hashing with bcrypt
- Input validation and sanitization
- CORS configuration
- Rate limiting
- Helmet.js for security headers
- Environment variable management

## 📊 Redis Caching

Redis is used for:
- Session storage
- API response caching
- Rate limiting data
- Real-time data caching

Example caching implementation:

```javascript
// Cache user data
const cachedUser = await redis.get(`user:${userId}`);
if (cachedUser) {
  return JSON.parse(cachedUser);
}

const user = await User.findById(userId);
await redis.setex(`user:${userId}`, 3600, JSON.stringify(user));
return user;
```

## 🐳 Docker Configuration

### Docker Compose Services

- **api**: Express.js application
- **postgres**: PostgreSQL database
- **redis**: Redis cache

### Build and Run

```bash
docker-compose up --build
```

## 📝 Environment Variables

```env
# Server
PORT=3000
NODE_ENV=development

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# JWT
JWT_SECRET=your-secret-key
JWT_EXPIRES_IN=24h

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379

# CORS
CORS_ORIGIN=http://localhost:3000
```

## 🚀 Deployment

### Production Checklist

- [ ] Set `NODE_ENV=production`
- [ ] Use strong JWT secret
- [ ] Configure CORS properly
- [ ] Set up database backups
- [ ] Configure Redis persistence
- [ ] Set up monitoring and logging
- [ ] Enable HTTPS
- [ ] Configure rate limiting

## 📚 API Documentation

API documentation is available at `/api-docs` when running in development mode.

Swagger UI provides interactive API documentation.

## 🤝 Contributing

This is a template repository. Feel free to fork and adapt for your projects.

## 📄 License

MIT License

## 👤 Author

**Gabriel M. Maximo**
- Backend Developer
- AI Training Specialist
- Python • Node.js • Cloud

---

*Production-ready Express.js API template with best practices for scalability and maintainability.*

