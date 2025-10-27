# 📚 Intelligent Document Q&A System with Gemini AI

A powerful RAG (Retrieval-Augmented Generation) system that allows you to upload documents and ask questions about them using AI. Built with LangChain, CLIP embeddings, ChromaDB, and Google Gemini 2.0 Flash.

⚠️ **IMPORTANT**: This implementation currently provides a **simplified version** of the full agent-based workflow. See workflow comparison below.

## ✨ Features

- **Multi-Format Document Support**: Upload PDFs, Word documents, and Excel files
- **Intelligent Search**: Uses CLIP embeddings for semantic understanding of documents
- **AI-Powered Answers**: Leverages Google Gemini 2.0 Flash for generating natural language responses
- **Session-Based Memory**: Each Gradio session maintains its own isolated document memory
- **Source Citation**: Answers include exact page numbers and file references
- **High-Quality Processing**: 200 DPI document rendering for crisp images
- **Text Extraction**: Extracts and stores text content from documents for better context

## 🏗️ Architecture

### Current Implementation (Simplified)

**Components:**
1. **Config** - System configuration and settings
2. **DocumentValidator** - Validates uploaded documents (PDF, DOCX, XLSX)
3. **ScreenshotConverter** - Converts documents to high-resolution images and extracts text
4. **EmbeddingGenerator** - Generates embeddings using CLIP model
5. **VectorDatabase** - Stores embeddings in ChromaDB for fast retrieval
6. **DocumentPipeline** - Orchestrates the complete document processing workflow
7. **GeminiChatBot** - Question-answering interface with Gemini AI integration

**Current Workflow:**
```
Document Upload → Validation → Image/Text Extraction → CLIP Embeddings → ChromaDB Storage
                                                                          ↓
User Question → CLIP Semantic Search → Gemini AI Generation → Formatted Answer
```

### Intended Workflow (From Diagram)

The workflow diagram shows a **full agent-based system** with:

**INPUT LAYER:**
- Manual document upload ✓ (Implemented)
- MCP Auto-Fetch from Google Drive/SharePoint ✗ (Removed as requested)

**AI PROCESSING LAYER (Not Yet Implemented):**
- Coordinator Agent ✗
- Analyzer Agent (RAG) ✓ (Simplified version exists)
- Writer Agent ✗
- Reviewer Agent ✗
- Memory Agent ✗
- MCP Agent ✗ (Removed as requested)

**CONTROL LAYER (Not Yet Implemented):**
- Confidence threshold check (>85%) ✗
- Auto Approve for high confidence ✗
- Human Review (HITL) for low confidence ✗

**OUTPUT LAYER (Not Yet Implemented):**
- Conversation history storage ✗
- Middleware for cost/performance/logs ✗
- Final Output PDF/Report generation ✗

**Status:** The current implementation is a **simplified RAG chatbot** without the full agent orchestration and control layer. See `CURRENT_IMPLEMENTATION.md` for detailed comparison.

## 🚀 Quick Start

### Installation

1. Clone the repository:
```bash
cd langchain
```

2. Create and activate virtual environment:
```bash
python -m venv myenv
myenv\Scripts\activate  # Windows
source myenv/bin/activate  # Linux/Mac
```

3. Install dependencies:
```bash
pip install -r requirements.txt
```

### Usage

1. Open the notebook `input_layer.ipynb` in Jupyter or VS Code

2. Run all cells in order (cells 0-11):
   - Cells 0-2: Imports and configuration
   - Cell 3: DocumentValidator class
   - Cell 4: ScreenshotConverter class
   - Cell 5: EmbeddingGenerator class
   - Cell 6: VectorDatabase class
   - Cell 7: DocumentPipeline class
   - Cell 8: GeminiChatBot class
   - Cell 9: Initialize pipeline and chatbot
   - Cell 10: Gradio UI setup
   - Cell 11: Launch the interface

3. The Gradio interface will open in your browser

4. Upload documents and start asking questions!

## 📋 Requirements

### Python Packages
- `langchain` - Document processing
- `langchain-community` - Community integrations
- `langchain-core` - Core LangChain functionality
- `chromadb` - Vector database
- `transformers` - CLIP model
- `torch` - PyTorch for ML operations
- `PyMuPDF` - PDF processing
- `Pillow` - Image processing
- `google-generativeai` - Gemini AI
- `gradio` - Web interface

See `requirements.txt` for complete list.

### System Requirements
- Python 3.8+
- 4GB+ RAM recommended
- Internet connection for model download (first run)
- GPU optional but recommended for faster processing

## 🎯 Key Features Explained

### 1. Document Processing
- **Validation**: Checks file format, size, and integrity
- **Text Extraction**: Extracts text from PDF and Word documents
- **High-Resolution Conversion**: Converts pages to 200 DPI images
- **Embedding Generation**: Creates 512-dimensional vectors using CLIP

### 2. Intelligent Search
- **Semantic Matching**: Uses CLIP embeddings for understanding content beyond keywords
- **Multiple Results**: Returns top 5 most relevant document pages
- **Confidence Scores**: Shows similarity scores for each result
- **Session Filtering**: Only searches documents uploaded in current session

### 3. AI-Powered Answers
- **Gemini 2.0 Flash**: Uses Google's latest flash model for fast, accurate responses
- **Context-Aware**: Considers multiple document excerpts for comprehensive answers
- **Source Attribution**: Includes file names and page numbers in responses
- **Intelligent Summarization**: Automatically extracts key concepts and topics

### 4. Session Management
- Each Gradio session has isolated document memory
- Uploaded documents are tracked per session
- Clean separation between different user sessions

## 💡 Example Usage

### Upload a Document
1. Click "Upload Document" in the Gradio interface
2. Select a PDF, DOCX, or XLSX file
3. Click "Process Document"
4. Wait for processing to complete

### Ask Questions
Try asking:
- "What is this document about?"
- "What are the main topics covered?"
- "Summarize the key concepts"
- "What are the important details?"

### Example Output
```
📚 Main Topics Covered:

Topic: Operating Systems, Lab Exercises

**Sources:**
- Files: OS LAB RECORD.pdf, langchain.pdf
- Pages: 1-50
- Confidence: 85.2%

**Extracted Content:**
- Page 1: Introduction to operating systems...
- Page 5: Process scheduling algorithms...
- Page 12: Memory management techniques...
```

## 🔧 Configuration

Edit `Config` class in the notebook to customize:

```python
class Config:
    SCREENSHOT_DPI = 200  # Document resolution
    VECTOR_DB_PATH = "./vector_db"  # Database location
    CLIP_MODEL = "openai/clip-vit-base-patch32"  # CLIP model
    MAX_FILE_SIZE_MB = 50  # Maximum file size
    CONFIDENCE_THRESHOLD = 0.85  # Confidence threshold for answers
```

## 🤖 Gemini AI Integration

The system uses Google Gemini 2.0 Flash for generating answers:

- **API Key**: Configured in GeminiChatBot class
- **Model**: Automatically tries `gemini-2.0-flash`, `gemini-2.0-flash-exp`, or `gemini-1.5-flash`
- **Fallback**: Uses text-only mode if LLM unavailable

## 📁 Project Structure

```
langchain/
├── input_layer.ipynb          # Main notebook
├── requirements.txt            # Dependencies
├── vector_db/                  # ChromaDB database
├── storage/
│   ├── documents/             # Processed documents
│   └── outputs/               # Generated outputs
└── README.md                  # This file
```

## 🐛 Troubleshooting

### Common Issues

**"No module named..."**
- Solution: Install missing packages with `pip install <package-name>`

**"CUDA out of memory"**
- Solution: System will automatically fall back to CPU

**"Gemini API error"**
- Solution: Check your API key and internet connection

**"Port already in use"**
- Solution: The system automatically finds a free port

### Getting Help

1. Check that all cells are run in order
2. Verify your virtual environment is activated
3. Ensure all dependencies are installed
4. Restart kernel if encountering caching issues

## 🎓 Technical Details

### Embeddings
- **Model**: CLIP (Contrastive Language-Image Pre-training)
- **Dimensions**: 512
- **Metric**: Cosine similarity
- **Database**: ChromaDB with persistent storage

### Processing Pipeline
1. Document validation (format, size, integrity)
2. Text extraction from PDF/DOCX
3. Image conversion at 200 DPI
4. CLIP embedding generation
5. Vector database storage with metadata
6. Semantic search on user queries
7. AI-powered answer generation

## 📝 License

This project is provided as-is for educational and research purposes.

## 🙏 Acknowledgments

- **LangChain** for document processing
- **Google Gemini** for AI capabilities
- **CLIP** by OpenAI for embeddings
- **ChromaDB** for vector storage
- **Gradio** for the user interface

---

**Happy Document Q&A! 📚🤖**

