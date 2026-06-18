# Metro Construction Progress Monitoring System

## Overview

The Metro Construction Progress Monitoring System is a comprehensive, computer vision-powered platform developed in partnership with São Paulo Metro to automate construction progress monitoring and BIM validation. The system integrates advanced artificial intelligence, cloud infrastructure, and cross-platform applications to enable real-time tracking of construction site progress, structural element detection, and data-driven project insights. Through automated image analysis using YOLOv8 object detection and Building Information Modeling (BIM) integration, the platform provides objective, quantifiable progress metrics for large-scale infrastructure projects.

## Project Context

This project is an academic Computer Science initiative developed at Instituto Mauá de Tecnologia as a capstone project. The platform represents a full-stack solution demonstrating modern software engineering practices, cloud technology integration, artificial intelligence deployment, and cross-platform application development. The partnership with São Paulo Metro provides a real-world context for optimizing construction site documentation and progress validation.

## Business Problem

Construction projects, particularly large-scale infrastructure initiatives like metro expansion, face significant challenges in:

- **Progress Documentation**: Manual documentation of construction progress is time-consuming, error-prone, and subjective
- **Quality Assurance**: Traditional site inspections cannot provide continuous, objective validation of work completion
- **Structural Verification**: Validating that constructed elements match architectural specifications requires extensive manual comparison
- **Data Accessibility**: Construction teams lack centralized, real-time access to project progress metrics
- **BIM Integration**: Architectural models and construction reality exist in disconnected systems

The Metro Construction Progress Monitoring System addresses these challenges by automating construction site analysis through computer vision and enabling seamless BIM correlation.

## Solution Overview

The platform operates through an integrated workflow:

1. **Project Creation**: Users create construction projects with metadata and documentation through web or mobile interfaces
2. **Image Capture**: Construction teams upload photographs of active construction sites
3. **AI Analysis**: The system automatically processes images using trained YOLOv8 models to detect structural elements (columns, beams, etc.)
4. **BIM Correlation**: Backend analysis correlates detected elements against the architectural BIM model
5. **Progress Metrics**: The system generates quantifiable progress percentages and detailed analysis reports
6. **Dashboard Access**: Project managers access real-time progress visualization, historical tracking, and export capabilities

This automated workflow replaces manual site surveys with objective, continuous monitoring accessible from web browsers and mobile applications.

## System Architecture

The platform follows a modular, cloud-native architecture that separates concerns across specialized components:

```
Construction Site (Physical)
    ↓
Mobile/Web Chatbot Client (Flutter)
    ↓ (Upload Images, Create Projects)
Backend API (Python Flask)
    ├→ Retrieve BIM Models (AWS S3 / IFC Parser)
    ├→ Download Construction Images (AWS S3)
    ├→ Object Detection (Roboflow YOLO Inference)
    └→ Data Correlation & Analysis
    ↓
Database (Supabase PostgreSQL)
    ↓ (Real-time Subscriptions)
Dashboard Visualization (Flutter Web)
    ↓
Project Managers (Metrics, Reports, CSV Export)
```

**Communication Flow**:
- Frontend applications communicate with Supabase for authentication, project CRUD, and file management
- Backend API processes images independently, integrating with Roboflow serverless inference
- S3 storage handles all file I/O (IFC models, images, analysis results)
- Real-time subscriptions enable live progress updates across clients

## Technologies

### Frontend

- **Flutter**: Cross-platform UI framework for iOS, Android, and Web (v3.0.0+)
- **FlutterFlow**: Visual development framework for rapid UI prototyping
- **GoRouter**: Type-safe declarative routing and navigation
- **Provider**: Reactive state management and dependency injection
- **Material Design 3**: UI components and design system
- **FL Chart**: Data visualization for progress metrics
- **Firebase/Supabase**: Authentication and real-time database integration

### Backend

- **Python 3.10+**: Core server language
- **Flask**: Lightweight web framework for REST API
- **Roboflow**: Serverless object detection inference API
- **ifcopenshell**: BIM/IFC file parsing and structural element extraction
- **ThreadPoolExecutor**: Parallel image processing and download optimization

### Database

- **Supabase**: PostgreSQL-based Backend-as-a-Service
- **PostgREST**: RESTful API to PostgreSQL
- **GoTrue**: Authentication management with JWT tokens
- **Realtime Client**: Real-time database subscriptions
- **Supabase Storage**: File storage management

### APIs and Integrations

- **Roboflow Inference API**: Serverless YOLOv8 model deployment
- **AWS S3**: Cloud object storage for BIM models, images, and results
- **RESTful APIs**: HTTP communication between frontend and backend
- **OAuth 2.0**: Apple Sign-In integration

### Infrastructure

- **Docker**: Containerization for consistent deployment
- **Heroku/Render**: Cloud platform deployment
- **AWS S3**: Object storage with versioning and lifecycle policies
- **Supabase Cloud**: Managed PostgreSQL and authentication

## Main Features

### User Management
- Email-based registration and login with secure password handling
- OAuth integration with Apple Sign-In
- User profile creation and settings management
- JWT token-based session management with automatic renewal

### Project Management
- Create, read, update, and delete construction projects
- Project metadata (name, location, description, dates)
- Full-text search capabilities for project discovery
- Comprehensive project detail views with progress visualization
- Project status tracking and history

### Image Management & AI Processing
- Batch upload of construction site photographs
- Organized file storage per project
- Real-time image processing with YOLO object detection
- Processing status tracking and progress indicators
- Detected element annotation and visualization
- CSV export of analysis results

### BIM Correlation & Analysis
- Automated extraction of structural elements from IFC BIM models
- Comparison of detected elements against BIM specifications
- Percentage-based coverage metrics
- Per-image and aggregated analysis statistics
- Detection confidence scoring

### Progress Tracking
- Unified progress metric calculation
- Percentage-based project completion visualization
- Historical progress tracking
- Processing duration monitoring
- Real-time metric updates across connected clients

### Data Visualization
- Interactive charts and graphs for progress metrics
- Responsive UI adapting to desktop, tablet, and mobile screens
- Material Design 3 theme with light/dark mode support
- Animated transitions and data updates

### Navigation & Accessibility
- Sidebar navigation for quick feature access
- Responsive layout for various screen sizes
- Form validation and user input handling
- Error messaging and user feedback

## System Components

### Frontend Chatbot (Mobile & Web)

**Purpose and Responsibilities**:
The Flutter-based client applications provide construction teams with intuitive interfaces for project documentation and progress tracking. These applications handle user authentication, project management, image uploads, and real-time progress visualization. Built with FlutterFlow, they follow modern mobile-first design principles and provide consistent experiences across iOS, Android, and Web platforms.

**Key Responsibilities**:
- Authentication and session management
- Project CRUD operations
- Image selection and upload orchestration
- Real-time data synchronization with backend
- Progress visualization and reporting
- Local caching and offline capability

**Repository Links**:
- [Mobile Application](https://github.com/PI-CanteiroDeObras/mobile-application)
- [Web Application](https://github.com/PI-CanteiroDeObras/web-application)

### Backend Processing API

**Purpose and Responsibilities**:
The Python Flask backend serves as the core processing engine, orchestrating the complete analysis pipeline from image ingestion through BIM correlation. This component handles parallel image downloads, integrates with computer vision services, correlates results with architectural models, and generates comprehensive analysis reports. The API is stateless and designed for horizontal scaling.

**Key Responsibilities**:
- IFC file parsing and BIM structural element extraction
- Parallel image download optimization from cloud storage
- Roboflow YOLO integration for object detection
- Detected element correlation with BIM specifications
- CSV report generation and export
- S3 object storage management
- Environment configuration and credential management

**Repository Link**:
- [Backend API](https://github.com/PI-CanteiroDeObras/backend-api)

### ML Model Training & Deployment

**Purpose and Responsibilities**:
The YOLOv8 model training pipeline creates and optimizes the computer vision models that power structural element detection. This repository manages the complete training workflow, from dataset preparation through model evaluation, producing production-ready models deployed via Roboflow's serverless inference infrastructure.

**Key Responsibilities**:
- YOLOv8 model configuration and training
- Dataset management and preprocessing
- Training hyperparameter optimization
- Early stopping and checkpoint management
- Model evaluation and metrics tracking
- Deployment preparation for serverless inference

**Repository Link**:
- [Train YOLO Model](https://github.com/PI-CanteiroDeObras/train-yolo-model)

## Screenshots

### Customer Interface

The mobile and web applications provide intuitive, modern interfaces for project management:

- **Login & Registration**: Email-based authentication with validation
- **Projects Dashboard**: Centralized grid view of all construction projects
- **Project Details**: Comprehensive project information, progress metrics, and documentation
- **Image Gallery**: Organized media upload and browsing interface
- **Profile Management**: User settings and account configuration

### Seller Dashboard

The web application dashboard delivers real-time progress metrics:

- **Project Overview**: Summary cards with project status and completion percentages
- **Progress Charts**: Visual representation of construction metrics over time
- **Image Analysis Results**: Detailed detection results with annotations
- **Export Controls**: CSV download and report generation

### Database Structure

**Core Tables**:
- `users`: User accounts with authentication tokens
- `projects`: Construction project metadata and status
- `project_images`: Image metadata, upload timestamps, processing status
- `analysis_results`: Detection results, correlation metrics, confidence scores
- `bim_elements`: Extracted structural elements from IFC models

**Relationships**:
- Users have many Projects (1:N)
- Projects have many Images (1:N)
- Images have many Analysis Results (1:N)
- Projects reference BIM Elements (M:N)

### System Flow

```
1. User Authentication
   └→ Login/Register via Supabase GoTrue
   
2. Project Creation
   └→ User creates project in web/mobile app
   └→ Metadata stored in Supabase PostgreSQL
   
3. Image Upload
   └→ User selects images from device or captures new photos
   └→ Files uploaded to Supabase Storage / AWS S3
   └→ Metadata recorded in database
   
4. Processing Pipeline
   └→ Backend API triggered (webhook or polling)
   └→ IFC model downloaded from S3
   └→ Structural elements extracted via ifcopenshell
   └→ Images batch downloaded in parallel (8 workers)
   └→ Each image sent to Roboflow YOLO inference
   └→ Detected elements correlated with BIM data
   
5. Results Storage
   └→ Analysis results stored in database
   └→ CSV report generated and uploaded to S3
   └→ Real-time subscriptions notify clients
   
6. Dashboard Visualization
   └→ Users view progress metrics and trends
   └→ Export results as CSV for further analysis
   └→ Historical tracking for project management
```

## My Contributions

Based on the integrated project architecture:

### Architecture & System Design
- Designed end-to-end system architecture connecting frontend applications, backend processing, and cloud services
- Implemented separation of concerns across specialized repositories (frontend, backend, ML)
- Established data flow patterns for image processing pipelines and real-time updates

### Frontend Development
- Built responsive Flutter applications for iOS, Android, and Web platforms
- Implemented MVVM architecture with FlutterFlow for maintainable UI code
- Configured Supabase authentication with JWT token management
- Created project management interface with CRUD operations
- Designed sidebar navigation and modal dialogs for project creation
- Implemented image upload with real-time progress tracking
- Configured responsive layouts for multiple device form factors

### Backend Architecture & Integration
- Architected Flask-based REST API for image processing orchestration
- Integrated ifcopenshell for BIM/IFC file parsing and structural element extraction
- Implemented parallel download optimization using ThreadPoolExecutor (8 concurrent workers)
- Configured Roboflow YOLO integration for serverless object detection
- Developed data correlation algorithm comparing detected elements against BIM models
- Implemented CSV report generation with per-image statistics
- Configured AWS S3 integration for cloud file storage and management

### Machine Learning Implementation
- Configured YOLOv8 model training pipeline with Ultralytics framework
- Managed dataset organization with 850 annotated images
- Implemented training optimization with early stopping (50 epochs patience)
- Tuned hyperparameters (batch size 24, input resolution 512×512)
- Deployed trained model to Roboflow for serverless inference

### Cloud Infrastructure & DevOps
- Configured Supabase for PostgreSQL database, authentication, and real-time subscriptions
- Integrated AWS S3 for scalable object storage
- Implemented Docker containerization for consistent deployment
- Configured Heroku/Render deployment with Procfile and runtime specifications
- Established environment variable management for secure credential handling

### Database Design
- Designed Supabase PostgreSQL schema for users, projects, images, and analysis results
- Configured real-time subscriptions for live data synchronization
- Implemented relational integrity and proper indexing

### Security Implementation
- Implemented JWT token-based authentication and session management
- Configured secure credential management through environment variables
- Implemented OAuth integration with Apple Sign-In
- Established secure file upload handling with validation

## Technical Challenges

### Challenge 1: Real-time Image Processing at Scale
**Problem**: Processing multiple high-resolution construction site images while maintaining responsive user experience and providing progress feedback.

**Solution**: Implemented parallel download strategy with ThreadPoolExecutor (8 concurrent workers) to optimize I/O-bound operations. Configured Roboflow serverless inference to eliminate local processing overhead. Established real-time database subscriptions to push progress updates to connected clients without polling.

### Challenge 2: BIM-Reality Correlation
**Problem**: Automatically matching detected architectural elements in images with corresponding elements in complex BIM models while accounting for viewpoint variations and occlusions.

**Solution**: Developed percentage-based correlation algorithm that counts detected elements against BIM specifications. Implemented per-image tracking with aggregated statistics to show overall progress coverage. Used confidence scoring from YOLO to weight detection reliability.

### Challenge 3: Cross-Platform Consistency
**Problem**: Maintaining consistent functionality, design, and performance across iOS, Android, and Web platforms using single codebase.

**Solution**: Utilized Flutter framework for cross-platform development with FlutterFlow for rapid prototyping. Implemented responsive design patterns with adaptive layouts. Configured platform-specific configurations for native feature access (camera, file system).

### Challenge 4: Cloud Storage Scalability
**Problem**: Managing efficient storage and retrieval of potentially thousands of high-resolution construction images and BIM models.

**Solution**: Leveraged AWS S3 for scalable object storage with prefix-based organization. Implemented batch download operations with configurable concurrency. Used S3 lifecycle policies for cost optimization.

### Challenge 5: Real-time Data Synchronization
**Problem**: Keeping multiple connected clients synchronized with backend processing results and project updates.

**Solution**: Configured Supabase Realtime subscriptions for automatic data propagation. Implemented reactive state management using Provider pattern. Established cache invalidation strategies for stale data handling.

## Repository Map

| Repository | Purpose | Technology | Role |
|---|---|---|---|
| [mobile-application](https://github.com/PI-CanteiroDeObras/mobile-application) | iOS/Android client for project management and image uploads | Flutter, Dart, Supabase | User-facing application |
| [web-application](https://github.com/PI-CanteiroDeObras/web-application) | Web dashboard for progress tracking and analysis visualization | Flutter Web, Dart, Supabase | Web-based project management |
| [backend-api](https://github.com/PI-CanteiroDeObras/backend-api) | Core processing engine for image analysis and BIM correlation | Python, Flask, Roboflow | Processing & analysis |
| [train-yolo-model](https://github.com/PI-CanteiroDeObras/train-yolo-model) | YOLOv8 model training pipeline for structural element detection | Python, YOLOv8, Ultralytics | ML model creation |

## Team

This project was developed by Computer Science students at Instituto Mauá de Tecnologia as an academic capstone initiative. The team collaborated on architecture design, full-stack implementation, AI integration, and cloud deployment to create a production-ready platform for construction progress monitoring. The partnership with São Paulo Metro provided real-world requirements and validation for the system design.

**Developers**: 
- Lead: Murilo Sacchi (@murilosacchi)
- Contributors: Arthur Falzetta (@arthurfalzetta) and team members

## Future Improvements

### Feature Enhancements
- **Multi-Element Detection**: Extend object detection beyond columns to include beams, walls, concrete slabs, and other structural elements
- **Advanced Analytics Dashboard**: Implement trend analysis, anomaly detection, and predictive completion date forecasting
- **Offline Synchronization**: Enable mobile apps to work offline with local-first data sync
- **Collaborative Features**: Add real-time team collaboration, comments, and role-based access control
- **Map Integration**: Geolocation features for construction site tracking with GPS coordinates
- **Automated Alerts**: Notifications when progress falls below expected thresholds or anomalies are detected
- **Document Annotation**: In-app image markup and measurement tools for site documentation
- **PDF Report Generation**: Create professional reports with analysis results and historical metrics

### Technical Improvements
- **Performance Optimization**: Implement pagination for large image sets and lazy loading for dashboards
- **Caching Strategy**: Enhanced intelligent cache invalidation and intelligent result caching
- **Comprehensive Testing**: Unit, widget, and integration test coverage for critical business logic
- **CI/CD Pipeline**: Automated testing, linting, and deployment workflows
- **Accessibility**: WCAG 2.1 compliance improvements for inclusive design
- **Internationalization**: Multi-language support (Portuguese, Spanish, English)
- **Error Handling**: Enhanced error recovery mechanisms and user-friendly error messages
- **API Rate Limiting**: Implement request throttling for external service calls

### Infrastructure & Scalability
- **Batch Processing Queue**: Redis/RabbitMQ for managing concurrent analysis requests
- **Model Optimization**: Implement quantization and pruning for edge deployment
- **Database Optimization**: Query optimization and strategic indexing
- **Horizontal Scaling**: Stateless API design for load balancer distribution
- **Real-time Dashboards**: WebSocket support for live metric streaming

### Platform Expansions
- **Desktop Applications**: Flutter Desktop for Windows and macOS
- **Progressive Web App**: Enhanced PWA capabilities with offline support
- **Mobile Improvements**: Flutter Watch OS for notifications and quick actions
- **Wearable Support**: Integration with construction site monitoring devices

## Academic Context

**Institution**: Instituto Mauá de Tecnologia

**Program**: Computer Science

**Project Type**: Academic Capstone / Senior Project

**Partnership**: São Paulo Metro (METRÔ)

**Focus Areas**:
- Full-stack software engineering practices
- Cloud technology and infrastructure design
- Artificial intelligence and computer vision deployment
- Building Information Modeling (BIM) integration
- Real-time system architecture
- Cross-platform application development

**Learning Outcomes Demonstrated**:
- End-to-end system design and implementation
- Integration of multiple specialized technologies
- Cloud platform management and optimization
- Machine learning model training and deployment
- RESTful API design and implementation
- Database design and optimization
- Cross-platform mobile/web development
- Professional software engineering practices

---

**Last Updated**: June 2026

**Project Status**: Active Development

**License**: [Specify License]

For detailed information about specific components, refer to individual repository READMEs:
- [Mobile Application README](https://github.com/PI-CanteiroDeObras/mobile-application/blob/main/README.md)
- [Web Application README](https://github.com/PI-CanteiroDeObras/web-application/blob/main/README.md)
- [Backend API README](https://github.com/PI-CanteiroDeObras/backend-api/blob/main/README.md)
- [Train YOLO Model README](https://github.com/PI-CanteiroDeObras/train-yolo-model/blob/main/README.md)
