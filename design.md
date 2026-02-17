# System Design — Udaan

## 1. Architecture Overview
Udaan follows a modular, AI-driven architecture designed for scalability and rural accessibility.

Frontend (Mobile/Web)
→ Backend API
→ AI Processing Services
→ Database
→ External Integrations

## 2. Technology Stack

### Frontend
- Flutter / React
- Voice recording interface
- Multilingual support

### Backend
- FastAPI (Python)
- REST APIs
- JWT-based authentication

### AI Components
- Whisper for speech-to-text
- LLM (Gemini) via LangChain
- NLP-based entity extraction
- Price prediction logic

### Database
- PostgreSQL for users and products
- ElasticSearch for fast product search
- Google Sheets for market price tracking

### External Integrations
- Shopify for product listing
- WhatsApp (pywhatkit / API) for promotion
- SERPAPI for market price data

### Cloud Infrastructure
- AWS EC2 for compute
- AWS S3 for image storage
- AWS RDS for database

## 3. Data Flow

1. User records voice and uploads image
2. Audio is converted to text using Whisper
3. AI extracts product details
4. AI generates product description
5. Price is suggested using market data
6. Product is stored in database
7. Product is auto-listed and promoted

## 4. Security Design
- JWT-based user authentication
- Secure storage of user data
- Consent-based WhatsApp messaging

## 5. Scalability
- Asynchronous processing for AI tasks
- Modular services for easy scaling
- Cloud-native deployment

## 6. Future Enhancements
- Offline voice input support
- Edge AI inference
- Automatic scheme application
