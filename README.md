# Talk with Your Document

Interact with your documents using **Google Gemini** and **Streamlit**.  
Upload a **PDF**, **DOCX**, or **TXT** file and ask questions — the app retrieves the most relevant content and generates answers in real-time.

---

## Features

- Upload and read documents (`PDF`, `DOCX`, `TXT`)
- Automatic text extraction, chunking, and embedding
- Retrieve relevant document sections using **cosine similarity**
- Real-time AI-powered answers using the **Gemini API**
- Simple, clean **Streamlit** user interface

---

## Tech Stack

| Component | Purpose |
|-----------|---------|
| **Python 3.9+** | Runtime |
| **Streamlit** | Interactive web UI |
| **Google Gemini API** | Text generation & embeddings |
| **PyMuPDF (fitz)** | PDF text extraction |
| **python-docx** | `.docx` file reading |
| **scikit-learn** | Cosine similarity |
| **NumPy** | Vector operations |

---

## Project Structure

```text
talk-with-your-documents/
│
├── app.py                  # Main Streamlit app
├── utils/
│   ├── document_loader.py  # Reads & chunks documents
│   └── text_embedder.py    # Embedding & retrieval logic
├── requirements.txt        # Project dependencies
├── .gitignore              # Files to ignore in Git
└── README.md               # This file
```

---

## Installation

1. **Clone the repository**  
   ```bash
   git clone https://github.com/<your-username>/talk-with-your-documents.git
   cd talk-with-your-documents
   ```

2. **(Recommended) Create a virtual environment**
   ```bash
   python -m venv venv
   # macOS/Linux
   source venv/bin/activate
   # Windows
   venv\Scripts\activate
   ```


3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up the Gemini API key**
- Go to [Google AI Studio](https://aistudio.google.com/app/api-keys)
- Generate a new API key
- When the app launches, paste the key into the sidebar input field


5. **Run the app**
   ```bash
   streamlit run app.py
   ```