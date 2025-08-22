# 🚀 Simple Web App with Jenkins CI/CD

A modern Node.js web application with a comprehensive Jenkins CI/CD pipeline, featuring Express.js, testing, Docker support, and automated deployment.

## ✨ Features

- **Modern Web API**: RESTful endpoints with Express.js
- **Beautiful Frontend**: Responsive HTML/CSS/JavaScript interface
- **Comprehensive Testing**: Jest unit and integration tests
- **Code Quality**: ESLint configuration for consistent code style
- **Containerization**: Docker support with health checks
- **CI/CD Pipeline**: Full Jenkins pipeline with multiple stages
- **Security**: Security scanning and best practices
- **Monitoring**: Health check endpoints and logging

## 🏗️ Architecture

```
├── app.js                 # Main Express application
├── package.json          # Dependencies and scripts
├── public/               # Static frontend files
├── tests/                # Test files
├── Jenkinsfile          # Jenkins CI/CD pipeline
├── Dockerfile           # Docker containerization
├── docker-compose.yml   # Local development setup
├── .eslintrc.js         # Code quality rules
└── jest.config.js       # Testing configuration
```

## 🚀 Quick Start

### Prerequisites

- Node.js 16+ 
- npm 8+
- Docker (optional)
- Jenkins (for CI/CD)

### Local Development

1. **Clone and install dependencies:**
   ```bash
   git clone <your-repo>
   cd simple-web-app
   npm install
   ```

2. **Start the development server:**
   ```bash
   npm run dev
   ```

3. **Access the application:**
   - Main app: http://localhost:3000
   - Health check: http://localhost:3000/health
   - API docs: http://localhost:3000/api/users

### Docker Development

1. **Using Docker Compose:**
   ```bash
   # Production build
   docker-compose up app
   
   # Development with hot reload
   docker-compose up app-dev
   ```

2. **Manual Docker build:**
   ```bash
   docker build -t simple-web-app .
   docker run -p 3000:3000 simple-web-app
   ```

## 🧪 Testing

### Run Tests
```bash
# All tests
npm test

# Tests with coverage
npm test -- --coverage

# Watch mode
npm test -- --watch

# Specific test file
npm test -- tests/app.test.js
```

### Test Coverage
The project maintains 80%+ test coverage across:
- Unit tests for all API endpoints
- Integration tests for full request/response cycles
- Error handling and edge cases

## 🔍 Code Quality

### Linting
```bash
# Check code style
npm run lint

# Auto-fix issues
npm run lint -- --fix
```

### ESLint Rules
- 2-space indentation
- Single quotes
- Semicolons required
- No unused variables
- Prefer const over let/var

## 🐳 Docker

### Production Image
- Based on Node.js 18 Alpine
- Non-root user for security
- Health checks enabled
- Optimized layer caching

### Development Image
- Volume mounting for hot reload
- Development dependencies included
- Debug-friendly configuration

## 🚀 Jenkins CI/CD Pipeline

### Pipeline Stages

1. **Checkout**: Source code retrieval and git info
2. **Setup Environment**: Node.js and npm verification
3. **Install Dependencies**: Clean npm install with caching
4. **Lint Code**: ESLint code quality checks
5. **Run Tests**: Parallel unit and integration testing
6. **Security Scan**: npm audit vulnerability scanning
7. **Build Application**: Create production artifacts
8. **Docker Build**: Container image creation
9. **Deploy to Staging**: Automatic staging deployment
10. **Deploy to Production**: Production deployment (main/master branch)

### Pipeline Features

- **Branch-based deployment**: Different environments for different branches
- **Parallel execution**: Tests run concurrently for speed
- **Artifact management**: Build artifacts and test coverage reports
- **Error handling**: Comprehensive error handling and notifications
- **Cleanup**: Automatic workspace and Docker cleanup
- **Notifications**: Success/failure notifications with build details

### Jenkins Setup Requirements

- **Plugins**: 
  - Pipeline
  - Git
  - Docker
  - Test Results
  - Coverage
  - AnsiColor
  - Timestamper

- **Tools**:
  - Node.js installation
  - Docker daemon
  - Git credentials

### Pipeline Triggers

- **SCM Polling**: Every 5 minutes
- **Manual triggers**: On-demand execution
- **Webhook support**: GitHub/GitLab integration

## 📊 API Endpoints

### Core Endpoints
- `GET /` - Welcome message and app info
- `GET /health` - Application health status
- `GET /api/users` - List all users
- `POST /api/users` - Create new user

### Response Examples

**Health Check:**
```json
{
  "status": "healthy",
  "uptime": 123.45,
  "timestamp": "2024-01-01T12:00:00.000Z"
}
```

**Users List:**
```json
[
  {
    "id": 1,
    "name": "John Doe",
    "email": "john@example.com"
  }
]
```

## 🔧 Configuration

### Environment Variables
- `PORT`: Server port (default: 3000)
- `NODE_ENV`: Environment mode (development/production)

### Build Configuration
- **Node.js**: 18.x LTS
- **npm**: Latest compatible version
- **Test Coverage**: 80% minimum threshold
- **Docker**: Multi-stage builds with security best practices

## 📈 Monitoring & Health

### Health Checks
- Application health endpoint
- Docker health checks
- Uptime monitoring
- Performance metrics

### Logging
- Structured logging
- Error tracking
- Request/response logging
- Build pipeline logging

## 🚀 Deployment

### Staging Environment
- Automatic deployment on `develop` branch
- Integration testing
- Performance validation
- User acceptance testing

### Production Environment
- Automatic deployment on `main`/`master` branch
- Blue-green deployment support
- Rollback capabilities
- Production monitoring

## 🔒 Security Features

- **Helmet.js**: Security headers
- **CORS**: Cross-origin resource sharing
- **Input validation**: Request data validation
- **Error handling**: Secure error responses
- **Docker security**: Non-root user, minimal base image

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Ensure all tests pass
6. Submit a pull request

## 📝 License

MIT License - see LICENSE file for details

## 🆘 Support

- **Issues**: GitHub Issues
- **Documentation**: This README
- **CI/CD**: Jenkins pipeline logs
- **Testing**: Jest test output

## 🎯 Roadmap

- [ ] Kubernetes deployment manifests
- [ ] Advanced monitoring with Prometheus
- [ ] API documentation with Swagger
- [ ] Database integration
- [ ] Authentication system
- [ ] Performance optimization

---

**Built with ❤️ using Node.js, Express, Jenkins, and Docker**
