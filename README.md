# FarmPulse AI — Production MVP

Full-featured web platform for crop/animal disease detection and management connecting Farmers and Veterinarians.

## 🚀 Features

### Core Functionality
- **Role-based Authentication**: Farmer, Vet, and Admin roles with JWT-based security
- **AI-Powered Diagnosis**: Text (NLP) and Image (CV) analysis with confidence scoring
- **Real-time Communication**: WebRTC video calls with in-app chat
- **Offline-First**: Capture images and reports offline, auto-sync when online
- **Multilingual Support**: English + Indic languages with full i18n
- **Voice Interface**: Speech-to-Text for symptom input and voice navigation
- **Outbreak Alerts**: Geo-based disease outbreak notifications
- **Prescription Management**: Generate and download PDF reports
- **Analytics Dashboard**: Admin insights, heatmaps, and export tools

### Technical Highlights
- Hybrid AI fusion (text + image analysis)
- Feedback loop for model retraining
- Similar case search with vector embeddings
- Redis caching and pub/sub notifications
- WebSocket signaling for P2P video
- Offline sync with service worker strategy

## 🛠 Tech Stack

### Frontend
- React.js (functional components + hooks)
- Tailwind CSS
- React Router
- Axios
- jsPDF
- react-i18next
- WebRTC

### Backend
- FastAPI (Python)
- Uvicorn
- MongoDB (Motor async driver)
- Redis
- JWT authentication
- WebSockets
- TensorFlow/PyTorch (with mock fallbacks)

## 📁 Project Structure

```
FarmPulse/
├── frontend/          # React application
├── backend/           # FastAPI server
├── docs/              # Documentation and diagrams
├── tests/             # E2E tests and Postman collections
└── README.md
```

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ and npm/yarn
- Python 3.9+
- MongoDB 5.0+
- Redis 6.0+

### Backend Setup

```bash
cd backend
python -m venv venv
# Windows PowerShell:
.\venv\Scripts\Activate.ps1
# Install dependencies
pip install -r requirements.txt
# Copy environment file
cp .env.example .env
# Edit .env with your configuration
# Run database seed
python scripts/seed_db.py
# Start server
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Backend will run on: http://localhost:8000
API docs (Swagger): http://localhost:8000/docs

### Frontend Setup

```bash
cd frontend
npm install
# Copy environment file
cp .env.example .env
# Edit .env with backend URL
# Start dev server
npm start
```

Frontend will run on: http://localhost:3000

### Redis Setup

```bash
# Windows (install from https://github.com/microsoftarchive/redis/releases)
# Or use Docker:
docker run -d -p 6379:6379 redis:latest
```

### MongoDB Setup

```bash
# Install MongoDB Community Edition or use Docker:
docker run -d -p 27017:27017 --name mongodb mongo:latest
```

## 👥 Default Users (Seed Data)

After running `seed_db.py`:

**Farmer Account**
- Email: farmer@test.com
- Password: farmer123

**Vet Account**
- Email: vet@test.com
- Password: vet123

**Admin Account**
- Email: admin@test.com
- Password: admin123

## 🔑 Environment Variables

### Backend (.env)
```
MONGODB_URL=mongodb://localhost:27017
DATABASE_NAME=farmpulse
JWT_SECRET_KEY=your-secret-key-change-in-production
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440
REDIS_URL=redis://localhost:6379
CORS_ORIGINS=http://localhost:3000

# Optional: External API Keys (use mocks if not provided)
GOOGLE_TRANSLATE_API_KEY=
GOOGLE_SPEECH_API_KEY=
AGORA_APP_ID=
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
SMS_API_KEY=
```

### Frontend (.env)
```
REACT_APP_API_URL=http://localhost:8000
REACT_APP_WS_URL=ws://localhost:8000
```

## 🧪 Testing

### Backend Tests
```bash
cd backend
pytest tests/ -v
```

### Frontend Tests
```bash
cd frontend
npm test
```

### E2E Tests
Import `tests/FarmPulse_Postman_Collection.json` into Postman and run the collection.

## 📊 API Documentation

Once the backend is running, visit:
- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## 🏗 Architecture

See `docs/architecture.md` for detailed system architecture and flow diagrams.

## 🔐 Security Features

- JWT-based authentication with secure token management
- Password hashing with bcrypt
- Role-based access control (RBAC)
- Input validation and sanitization
- Rate limiting on API endpoints
- CORS configuration
- Secure WebSocket connections

## 🌍 Multilingual Support

Supported languages:
- English
- Hindi
- Tamil
- Telugu
- Kannada
- Bengali
- (Extensible for more Indic languages)

## 📱 Offline Capability

- Local image capture and storage
- Background sync queue
- Connectivity status monitoring
- Automatic retry logic
- Progress indicators

## 🔄 AI Model Integration

### Current Setup (Mock Mode)
The platform includes mock AI responses for development. To integrate real models:

1. **Text NLP Model**: Replace `backend/app/services/ai_inference.py::analyze_text_symptoms()`
2. **Image CV Model**: Replace `backend/app/services/ai_inference.py::analyze_image()`
3. Place model files in `backend/models/` directory
4. Update model loading logic in `ai_inference.py`

See `backend/app/services/ai_inference.py` for integration TODOs.

## 🎥 Video Calling

### Default: WebRTC P2P
Uses FastAPI WebSocket signaling for peer-to-peer connections.

### Fallback Options
For production or environments where P2P fails:
- Agora SDK integration examples in `frontend/src/services/video/`
- Twilio integration skeleton provided
- Set API keys in `.env` to enable

## 📧 Notifications

- In-app notifications (real-time via WebSocket)
- Email notifications (configure SMTP)
- SMS alerts (integrate Twilio or SMS gateway)
- Push notifications (configure Firebase Cloud Messaging)

See `backend/app/services/notification_service.py` for integration points.

## 📈 Monitoring & Logging

- Structured logging with Python logging module
- Request/response logging
- Error tracking with stack traces
- Performance metrics hooks
- Health check endpoints: `/health` and `/api/admin/health`

## 🚀 Deployment Notes

### Production Checklist
- [ ] Change JWT_SECRET_KEY to strong random value
- [ ] Use managed MongoDB (MongoDB Atlas)
- [ ] Use managed Redis (Redis Cloud)
- [ ] Configure SSL/TLS certificates
- [ ] Set up CDN for static assets
- [ ] Enable production logging and monitoring
- [ ] Configure backup strategy
- [ ] Set up CI/CD pipeline
- [ ] Enable rate limiting and DDoS protection
- [ ] Review and harden CORS settings

### Deployment Options
- **Backend**: Uvicorn + Gunicorn on AWS EC2, Google Cloud Run, or Heroku
- **Frontend**: Netlify, Vercel, AWS S3 + CloudFront
- **Database**: MongoDB Atlas
- **Cache**: Redis Cloud or AWS ElastiCache

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request

## 📄 License

MIT License - see LICENSE file for details

## 🐛 Known Issues & TODOs

- Video call recording (raw media) requires TURN server in production
- Vector search for similar cases needs MongoDB Atlas or FAISS setup
- SMS gateway integration pending API key configuration
- Model retraining pipeline is logged but not automated

## 📞 Support

For issues and questions:
- GitHub Issues: [Create an issue]
- Email: support@farmpulse.ai
- Documentation: See `docs/` folder

---

**Built with ❤️ for farmers and veterinarians**
