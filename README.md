# 🎓 AcademicRAG – AI-Powered Student Records Assistant

AcademicRAG is a Retrieval-Augmented Generation (RAG) application that enables users to interact with student academic records using natural language.

The system extracts information from academic marksheets, converts the extracted records into vector embeddings, stores them in ChromaDB, and uses an LLM to answer academic queries.

## Key Features

- Automated academic marksheet extraction using PDFPlumber and OCR.
- Hybrid OCR using Tesseract and EasyOCR for scanned documents.
- Text embeddings using Sentence Transformers.
- Persistent vector storage and semantic retrieval using ChromaDB.
- LLM-powered question answering using Groq and Llama 3.3 70B.
- Interactive chatbot interface using Gradio.
- Academic performance queries, including grades, SGPA and CGPA.
- Duplicate document detection during data ingestion.

## Architecture

1. **Document Processing:** Extract academic information from PDF and image-based marksheets.
2. **Text Refinement:** Use an LLM to structure extracted academic information.
3. **Embedding Generation:** Convert records into vector embeddings using all-MiniLM-L6-v2.
4. **Vector Storage:** Store records and embeddings in ChromaDB.
5. **Retrieval:** Retrieve relevant student records using semantic similarity.
6. **Response Generation:** Pass retrieved context to the LLM to generate answers.
7. **User Interface:** Display responses through an interactive Gradio chatbot.

## Technology Stack

- Python
- Google Colab
- PyTorch
- Sentence Transformers
- ChromaDB
- Groq API
- Llama 3.3 70B
- Microsoft Phi-3 Mini (experimental)
- Gradio
- PDFPlumber
- Tesseract OCR
- EasyOCR

## Running the Project

This notebook was developed using Google Colab.

1. Open `AcademicRAG.ipynb` in Google Colab.
2. Install the required dependencies.
3. Configure the `GROQ_API_KEY` secret in Colab.
4. Mount Google Drive.
5. Provide your own authorized marksheet dataset.
6. Execute the extraction and database ingestion cells.
7. Execute the chatbot cells to launch the interface.

## Privacy and Security

The repository does not include original student marksheets, identifiable student records, database files or API credentials.

Use authorized academic data and protect personal information.

## Limitations

- OCR accuracy depends on marksheet quality and layout.
- LLM-generated answers depend on retrieved context.
- Complex aggregate queries may require structured database operations rather than vector retrieval alone.
- Academic records should be verified against their original documents.

## Future Improvements

- LLM evaluation and benchmarking.
- Response latency and API cost analysis.
- Structured SQL-based academic analytics.
- Multilingual query support.
- Improved document extraction accuracy.

## Author

Developed as an AI/ML project exploring document intelligence, vector databases and Retrieval-Augmented Generation.
