# Diabetes Meal Plan Generator - Backend

A comprehensive backend system for generating personalized diabetes meal plans using AI and machine learning algorithms.

## Features

- **AI-Powered Meal Planning**: Intelligent meal plan generation based on user preferences and health requirements
- **User Management**: Complete user authentication and profile management system
- **Meal Plan Generation**: Dynamic meal plan creation with nutritional analysis
- **AI Coach System**: Personalized coaching and recommendations
- **Consumption Tracking**: Monitor and analyze food consumption patterns
- **PDF Generation**: Export meal plans and reports in PDF format
- **Azure Blob Storage**: Secure file and image storage
- **Comprehensive Testing**: Extensive test coverage with 90%+ coverage targets

## Technology Stack

- **Framework**: FastAPI (Python)
- **Database**: SQLAlchemy with PostgreSQL support
- **Authentication**: JWT-based security
- **AI Integration**: OpenAI GPT models for intelligent responses
- **Storage**: Azure Blob Storage for file management
- **Testing**: pytest with comprehensive coverage
- **Deployment**: Docker containerization

## Project Structure

```
backend/
├── app/                    # Main application package
│   ├── routers/           # API route definitions
│   └── assets/            # Static assets
├── services/              # Business logic services
├── routers/               # Additional route modules
├── models.py              # Database models
├── database.py            # Database configuration
├── main.py                # Application entry point
├── requirements.txt       # Python dependencies
└── Dockerfile            # Container configuration
```

## Key Components

### Core Systems
- **Meal Plan Generation**: AI-driven meal planning algorithms
- **User Profile Management**: Comprehensive user data handling
- **AI Coach**: Personalized coaching and recommendations
- **Consumption Analysis**: Food intake tracking and analysis
- **PDF Export**: Report generation and export functionality

### API Endpoints
- User authentication and management
- Meal plan CRUD operations
- AI coaching interactions
- Consumption tracking
- Data export and privacy management

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/kapilpatelworks/BACKEND.git
   cd BACKEND
   ```

2. **Set up virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Environment Configuration**
   - Copy `azure-env-template.txt` to `.env`
   - Configure your Azure and database credentials

5. **Database Setup**
   ```bash
   python init_db.py
   python init_admin.py
   ```

6. **Run the application**
   ```bash
   python main.py
   ```

## Docker Deployment

```bash
# Build the container
docker build -t diabetes-meal-plan-backend .

# Run the container
docker run -p 8000:8000 diabetes-meal-plan-backend
```

## Testing

The project includes comprehensive testing with high coverage targets:

```bash
# Run all tests
python -m pytest

# Run with coverage
python -m pytest --cov=. --cov-report=html

# Run specific test categories
python -m pytest test_database_comprehensive.py
python -m pytest test_integration_comprehensive.py
```

## API Documentation

Once the server is running, visit:
- **Interactive API Docs**: `http://localhost:8000/docs`
- **ReDoc Documentation**: `http://localhost:8000/redoc`

## Configuration

Key configuration files:
- `constants.py`: Application constants and settings
- `prompts.json`: AI prompt templates
- `azure-env-template.txt`: Environment variable template

## Performance Features

- **Advanced Calibration System**: Optimized meal plan generation
- **Caching Mechanisms**: Improved response times
- **Database Optimization**: Efficient query patterns
- **Load Balancing**: Scalable architecture support

## Security

- JWT-based authentication
- Role-based access control
- Data encryption and privacy protection
- Secure file upload handling

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## License

This project is licensed under the MIT License.

## Support

For support and questions, please open an issue in the GitHub repository.

## Performance Metrics

- **Test Coverage**: 90%+ target
- **API Response Time**: <200ms average
- **Database Query Optimization**: Advanced indexing strategies
- **Scalability**: Docker-based horizontal scaling support
