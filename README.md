# RetinalAI - Diabetic Retinopathy Detection System

An advanced AI-powered diagnostic system that uses deep learning to analyze retinal images and detect diabetic retinopathy with high accuracy.

## Features

- AI-powered retinal image analysis
- Multi-model ensemble prediction
- Grad-CAM explainability for transparent diagnosis
- Automated report generation
- Doctor-patient collaboration platform
- Appointment scheduling system

## Prerequisites

- Docker and Docker Compose installed
- At least 8GB RAM (for model loading)
- Internet connection (for initial model downloads)

## Getting Started

1. Clone this repository:
   ```
   git clone <repository-url>
   cd final-version-of-frontend
   ```

2. Build and run the containers:
   ```
   docker-compose up --build
   ```

3. Access the application:
   - Frontend: http://localhost:3000
   - Backend API: http://localhost:5000

## Model Downloads

The system automatically downloads all required models from Google Drive on first run:
- Clinical Prediction Model
- Stage 1 Fundus Classifier
- ResNet50 Model
- EfficientNet Model
- VGG16 Model
- DenseNet121 Model

## Project Structure

```
.
├── backend/                 # Flask backend application
│   ├── app.py              # Main application file
│   ├── requirements.txt    # Python dependencies
│   ├── download_models.py  # Script to download models from Google Drive
│   └── models/             # Directory where models are stored
├── src/                    # React frontend source code
├── Dockerfile              # Backend Docker configuration
├── Dockerfile.frontend     # Frontend Docker configuration
├── docker-compose.yml      # Docker Compose configuration
└── README.md               # This file
```

## Deployment Options

### Local Development

For development purposes, you can run the frontend and backend separately:

**Backend:**
```bash
cd backend
pip install -r requirements.txt
python app.py
```

**Frontend:**
```bash
npm install
npm run dev
```

### Production Deployment

For production deployment, you can use the Docker configuration:

1. Build the images:
   ```
   docker-compose build
   ```

2. Run the containers:
   ```
   docker-compose up -d
   ```

## Environment Variables

The application uses the following environment variables:

**Backend:**
- `FLASK_ENV`: Set to `development` or `production`

**Frontend:**
- `NODE_ENV`: Set to `development` or `production`

## API Endpoints

- `/api/register` - User registration
- `/api/login` - User login
- `/api/predict` - Image analysis
- `/api/results` - Get analysis results
- `/api/appointments` - Manage appointments

## Contributing

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a pull request

## License

This project is for demonstration purposes only.