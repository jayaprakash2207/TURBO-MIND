# TurboMind

![TurboMind Banner](https://via.placeholder.com/800x200/007bff/ffffff?text=TurboMind+-+Medical+Q%26A+Prototype) <!-- Replace with actual banner: e.g., https://github.com/jayaprakash2207/TURBO-MIND/blob/main/assets/banner.png -->

[![Python](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.104.1-green.svg)](https://fastapi.tiangolo.com/)
[![Streamlit](https://img.shields.io/badge/Streamlit-1.29.0-red.svg)](https://streamlit.io/)
[![License](https://img.shields.io/badge/license-MIT-yellow.svg)](LICENSE)
[![Issues](https://img.shields.io/github/issues/jayaprakash2207/TURBO-MIND)](https://github.com/jayaprakash2207/TURBO-MIND/issues)
[![Stars](https://img.shields.io/github/stars/jayaprakash2207/TURBO-MIND)](https://github.com/jayaprakash2207/TURBO-MIND/stargazers)

TurboMind is a cutting-edge medical Q&A prototype that harnesses the power of retrieval-augmented generation (RAG), context compression, and conversational memory to deliver intelligent, context-aware responses. Built for experimentation and learning, it combines a robust FastAPI backend with an intuitive Streamlit frontend, offering pluggable LLM backends for flexible deployment.

> **⚠️ Disclaimer:** This project is for educational and prototyping purposes only. It is not intended for production medical use or real-world healthcare applications.

## 🚀 Features

- **🧠 RAG-Powered Responses:** Leverages Chroma vector stores and embeddings for accurate, context-rich answers.
- **⚡ TurboQuant Compression:** Simulates quantization-based compression to optimize context length and response speed.
- **🗣️ Conversational Memory:** Maintains short-term and long-term memory buffers for coherent multi-turn conversations.
- **🔌 Pluggable LLMs:** Seamlessly switch between Google's Gemini and local OpenAI-compatible servers.
- **📊 Real-Time Metrics:** Tracks latency, memory usage, compression ratios, and context lengths.
- **🎨 User-Friendly UI:** Interactive Streamlit interface for easy querying and visualization.
- **🔧 Customizable:** Easy configuration via environment variables for API keys, models, and settings.

## 🏗️ Architecture

TurboMind's architecture is designed for modularity and scalability:

![TurboMind Architecture Diagram](https://via.placeholder.com/600x300/28a745/ffffff?text=Architecture+Diagram) <!-- Replace with actual diagram: e.g., https://github.com/jayaprakash2207/TURBO-MIND/blob/main/assets/architecture.png -->

```mermaid
graph TD
    A[User Query] --> B[FastAPI /chat Endpoint]
    B --> C[RAG Pipeline]
    C --> D[Chroma Vector Store]
    D --> E[Context Retrieval]
    E --> F[TurboQuant Compression]
    F --> G[Memory Manager]
    G --> H[LLM Backend]
    H --> I[Response Generation]
    I --> J[Metrics Calculation]
    J --> K[Return to Frontend]
    K --> L[Streamlit UI]
```

### High-Level Flow for a `/chat` Request:
1. **Query Reception:** User question arrives at the FastAPI `/chat` endpoint.
2. **Retrieval:** RAG pipeline fetches top relevant documents from the Chroma vector store.
3. **Compression:** Retrieved context is compressed using a quantization-inspired simulation.
4. **Memory Integration:** Conversational memory (short-term and long-term) is added for context continuity.
5. **LLM Processing:** Final prompt is sent to the configured LLM backend (Gemini or local).
6. **Response & Metrics:** AI-generated response, along with performance metrics, is returned to the Streamlit frontend.

### Key Modules:
- `backend/main.py`: FastAPI application with the core `/chat` endpoint and metrics tracking.
- `backend/rag.py`: Handles Kaggle dataset loading, embedding generation, and Chroma storage/retrieval.
- `backend/compression.py`: Implements TurboQuant-like context compression and memory optimization.
- `backend/memory.py`: Manages short-term (last 5 messages) and long-term (trimmed to 200 chars) conversation buffers.
- `backend/llm_client.py`: Routes requests to Gemini or local LLM clients.
- `backend/gemini_client.py`: Integrates with Google's Gemini API for model selection and inference.
- `backend/local_llm_client.py`: Connects to local OpenAI-compatible servers.
- `frontend/app.py`: Streamlit-based user interface for interactive chatting.

## 📂 Project Layout

```
TURBO-MIND/
├── backend/                 # FastAPI backend and core logic
│   ├── main.py              # Main FastAPI app and /chat endpoint
│   ├── rag.py               # RAG pipeline with Chroma vector store
│   ├── compression.py       # TurboQuant compression simulation
│   ├── memory.py            # Conversation memory management
│   ├── llm_client.py        # LLM router
│   ├── gemini_client.py     # Gemini API integration
│   └── local_llm_client.py  # Local LLM client
├── frontend/                # Streamlit UI
│   └── app.py               # Main Streamlit application
├── requirements.txt         # Python dependencies
├── .env                     # Environment configuration (not committed)
└── README.md                # This file
```


## 🛠️ Installation & Setup

### Prerequisites
- Python 3.8+
- A Kaggle account (for dataset access)
- API keys for Gemini (if using default backend)

### Quick Start
1. **Clone the Repository:**
   ```bash
   git clone https://github.com/jayaprakash2207/TURBO-MIND.git
   cd TURBO-MIND
   ```

2. **Set Up Virtual Environment:**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install Dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure Environment:**
   Create a `.env` file in the project root:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   GEMINI_MODEL=gemini-1.5-flash
   USE_LOCAL_LLM=0
   LOCAL_LLM_URL=http://127.0.0.1:1234/v1/chat/completions
   LOCAL_LLM_MODEL=auto
   LOCAL_LLM_TIMEOUT=120
   ```
   > **Note:** Export as environment variables if preferred.

## 🚀 Running TurboMind

### Start the Backend
```bash
uvicorn backend.main:app --reload --port 8000
```
The API will be accessible at `http://127.0.0.1:8000`.

### Start the Frontend
In a new terminal:
```bash
streamlit run frontend/app.py
```
The UI will launch in your browser, connecting to the backend at `http://127.0.0.1:8000/chat`.

## 📡 API Reference

### `POST /chat`
Interact with the TurboMind engine via HTTP POST.

**Query Parameters:**
- `query` (string, required): The user's question.
- `bits` (int, optional, default: 4): Compression level (affects context reduction).

**Response JSON:**
```json
{
  "response": "Asthma is a chronic respiratory condition...",
  "memory_usage": 1024000,
  "latency": 1.23,
  "context_length": 1500,
  "original_length": 3000,
  "compressed_length": 1200,
  "compression_ratio": 0.4,
  "bits": 4
}
```

**Example Request:**
```bash
curl -X POST "http://127.0.0.1:8000/chat?query=What%20is%20asthma%3F&bits=4"
```

## 📊 Data & Datasets

TurboMind utilizes the [`chaitanyakck/medical-text`](https://www.kaggle.com/datasets/chaitanyakck/medical-text) dataset from Kaggle, fetched dynamically via `kagglehub`. 

- **First Run:** Expect a download delay as the dataset is cached locally.
- **Indexing:** Limited to the first 500 chunks (300 chars each) for performance.
- **Chunking:** Simple fixed-length splitting; ideal for quick prototyping.

## 🔧 Advanced Configuration

### TurboQuant Compression
Inspired by cutting-edge research, our compression simulates quantization by embedding text with `all-MiniLM-L6-v2`, quantizing embeddings to `2^bits` levels, and applying a length reduction factor of `bits/8`. This proof-of-concept bridges theoretical advancements in AI efficiency.

![TurboQuant Compression Performance](https://blog.google/static/blogv2/images/google-research/turboquant-quantization-2.png) <!-- Official image from Google Research blog -->

*Figure: TurboQuant's KV cache compression performance on LongBench benchmark (from Google Research).*

### Memory Management
- **Short-Term:** Retains the last 5 messages for immediate context.
- **Long-Term:** Trims older messages to 200 characters each.
- Combined into the final prompt for coherent conversations.

### LLM Backends

#### Gemini (Default)
- Integrates with `google-generativeai`.
- Auto-selects models (prefers `flash` variants if available).
- Requires `GEMINI_API_KEY`.

#### Local LLM
- Set `USE_LOCAL_LLM=1` to enable.
- Compatible with servers like Ollama or LM Studio.
- Auto-resolves model via `/v1/models` if `LOCAL_LLM_MODEL=auto`.

## 🐛 Troubleshooting

- **Dataset Download Fails:** Ensure Kaggle authentication (`kaggle login`) and access to the dataset.
- **Gemini Errors:** Verify `GEMINI_API_KEY` and network connectivity.
- **Local LLM Issues:** Confirm the server exposes `/v1/chat/completions` and `/v1/models`.
- **Frontend Connection:** Backend must be running on `127.0.0.1:8000`.

## ⚠️ Limitations

- **Prototype Scope:** Small RAG index (500 chunks) for speed; not suitable for large-scale applications.
- **Compression Simulation:** May lose critical information; treat as experimental.
- **Medical Use:** Responses are not validated or safe for healthcare decisions—use at your own risk.

## 🔮 Future Enhancements

- Persistent disk-backed Chroma vector stores.
- Advanced chunking and semantic filtering.
- Source citations and traceability.
- Multi-user conversation history.
- Integration with additional LLM providers (e.g., OpenAI API).

## 🌟 Inspiration

This project draws significant inspiration from **TurboQuant: Redefining AI Efficiency with Extreme Compression** (Amir Zandieh and Vahab Mirrokni, Google Research, March 24, 2026). Their groundbreaking work on theoretically grounded quantization algorithms addresses memory bottlenecks in LLMs and vector search by eliminating overhead in traditional methods. TurboQuant's PolarQuant and QJL techniques achieve massive compression without accuracy loss, enabling faster similarity searches and unclogging key-value caches.

![TurboQuant Needle-in-Haystack Results](https://blog.google/static/blogv2_images/google-research/turboquant-quantization-3.png) <!-- Official image from Google Research blog -->

*Figure: TurboQuant's performance on long-context "needle-in-haystack" tasks, demonstrating lossless compression (from Google Research).*

Our TurboQuant simulation in `backend/compression.py` echoes these principles, applying quantization-inspired reductions to RAG contexts for optimized AI responses. For the full paper and visuals, check out the [original Google Research blog post](https://blog.google/technology/ai/turboquant-ai-efficiency-extreme-compression/).

## 🤝 Contributing

Contributions are welcome! Please:
1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/awesome-enhancement`).
3. Commit your changes (`git commit -m 'Add awesome enhancement'`).
4. Push to the branch (`git push origin feature/awesome-enhancement`).
5. Open a Pull Request.

For major changes, open an issue first to discuss.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Kaggle](https://www.kaggle.com/) for the medical text dataset.
- [FastAPI](https://fastapi.tiangolo.com/) and [Streamlit](https://streamlit.io/) for the web frameworks.
- [Chroma](https://www.trychroma.com/) for vector storage.
- [Google Generative AI](https://ai.google.dev/) for LLM capabilities.
- **Google Research** for the inspiring TurboQuant advancements.

---

Made with ❤️ for AI enthusiasts and medical researchers. Star this repo if you find it useful! 🌟

[🔗 View on GitHub](https://github.com/jayaprakash2207/TURBO-MIND) | [📧 Contact](mailto:jayaprakash22072005@gmail.com) <!-- Replace with actual contact -->
