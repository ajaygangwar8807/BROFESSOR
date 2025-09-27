# BROFESSOR - Invertis University AI Assistant

BROFESSOR is an intelligent Retrieval-Augmented Generation (RAG) chatbot designed to assist students, faculty, and visitors with information about Invertis University. It provides instant answers about courses, fees, admissions, scholarships, campus facilities, and more, powered by advanced AI and a comprehensive knowledge base of university documents.

Developed as part of **Smart India Hackathon (SIH)** by a team of 6 members from Invertis University:  
- Ajay Gangwar  
- Zaib shamsi
- Aman Vitthal Chaube
- HAMMAS 
- Faiz 
- Deepika Rajput

## 🌟 Features

- **Intelligent Q&A**: Get accurate answers about university programs, policies, and information
- **Multi-language Support**: Communicate in English, Hindi, Marathi, Gujarati, and Tamil
- **Category-based Queries**: Quick access buttons for common topics like courses, fees, admissions
- **Offline Mode**: Fallback responses when backend is unavailable
- **Real-time Chat Interface**: Modern, responsive UI with typing indicators
- **Document-based Knowledge**: Answers derived from official university syllabus and data
- **FastAPI Backend**: High-performance API with CORS support
- **Vector Search**: Powered by Pinecone for semantic search capabilities

## 🛠 Tech Stack

### Backend
- **FastAPI**: Modern, fast web framework for building APIs
- **Pinecone**: Vector database for efficient similarity search
- **LangChain**: Framework for building LLM applications
- **OpenAI GPT-4o-mini**: Advanced language model for response generation
- **OpenAI Embeddings**: Text-embedding-3-large for document vectorization
- **Python**: Core programming language

### Frontend
- **React 18**: UI library with hooks
- **TypeScript**: Type-safe JavaScript
- **Vite**: Fast build tool and development server
- **ShadCN/UI**: Modern UI components
- **Tailwind CSS**: Utility-first CSS framework
- **React Query**: Data fetching and state management
- **React Router**: Client-side routing

## 📋 Prerequisites

Before running this project, ensure you have the following installed:

- **Python 3.8+**
- **Node.js 18+**
- **npm or bun**
- **Git**

### API Keys Required
- **OpenAI API Key**: For embeddings and chat completion
- **Pinecone API Key**: For vector database operations

## 🚀 Installation & Setup

### 1. Clone the Repository
```bash
git clone <repository-url>
cd brofessor
```

### 2. Backend Setup

#### Install Python Dependencies
```bash
cd backend
pip install -r requirements.txt
```

#### Environment Configuration
Create a `.env` file in the `backend` directory:
```env
PINECONE_API_KEY=your_pinecone_api_key
PINECONE_ENV=your_pinecone_environment
OPENAI_API_KEY=your_openai_api_key
INDEX_NAME=raza
```

#### Data Ingestion (Optional)
If you need to ingest new documents:
```bash
python khan_vector/ingest.py
```

#### Run Backend Server
```bash
uvicorn khan_vector.api.main:app --reload --host 0.0.0.0 --port 8000
```

The API will be available at `http://localhost:8000`

### 3. Frontend Setup

#### Install Dependencies
```bash
cd frontend/uni-sahay-55
npm install
# or
bun install
```

#### Run Development Server
```bash
npm run dev
# or
bun run dev
```

The frontend will be available at `http://localhost:5173`

## 📖 Usage

### API Endpoints

#### Health Check
```http
GET /api/health/
```

#### Chat
```http
POST /api/chat/
Content-Type: application/json

{
  "query": "What courses are available?"
}
```

### Frontend Features

1. **Chat Interface**: Type your questions or use category buttons
2. **Language Selection**: Choose your preferred language from the dropdown
3. **Category Buttons**: Quick access to common queries:
   - Course Details
   - Fee Structure
   - Admission Process
   - Scholarships
   - Campus Facilities
   - Academic Calendar
   - Contact Information
   - And more...

4. **New Chat**: Start fresh conversations anytime
5. **Offline Mode**: Automatic fallback when backend is unavailable

## 🏗 Project Structure

```
brofessor/
├── backend/
│   ├── khan_vector/
│   │   ├── api/
│   │   │   └── main.py          # FastAPI application
│   │   ├── routers/
│   │   │   ├── chat.py          # Chat endpoint
│   │   │   └── health.py        # Health check
│   │   ├── data/                # University documents
│   │   ├── ingest.py            # Document ingestion script
│   │   └── chatbot_db.py        # Database utilities
│   ├── requirements.txt
│   └── .env                     # Environment variables
├── frontend/
│   └── uni-sahay-55/
│       ├── src/
│       │   ├── components/
│       │   │   └── ChatInterface.tsx
│       │   ├── pages/
│       │   │   └── Index.tsx
│       │   └── App.tsx
│       ├── package.json
│       └── vite.config.ts
└── README.md
```

## 🔧 Configuration

### Pinecone Setup
1. Create a Pinecone account at [pinecone.io](https://pinecone.io)
2. Create a new index with:
   - Dimension: 3072 (for text-embedding-3-large)
   - Metric: cosine
   - Vector type: dense

### OpenAI Setup
1. Get your API key from [OpenAI Platform](https://platform.openai.com)
2. Ensure sufficient credits for embeddings and chat completion

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Invertis University for providing the knowledge base
- OpenAI for powerful language models
- Pinecone for vector database technology
- LangChain for RAG framework
- FastAPI and React communities

## 📞 Support

For questions or support, please contact the development team or create an issue in the repository.

---

**Made with ❤️ for Invertis University students and faculty**
