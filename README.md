# Smart HR Resume Extractor

An AI-powered academic and professional tool designed to automate the parsing of candidate resumes. By combining **FastAPI** for a robust backend engine and **Streamlit** for an intuitive user interface, this application extracts unstructured information from PDF resumes and structures it into validated JSON formatting (Name, Email, Education, Skills, and Experience) using the **Mistral-Nemo-Instruct** LLM.

---

## Features
- **Automated Text Extraction:** Uses `PyPDF2` to read raw text bytes straight from uploaded PDF resumes.
- **LLM-Powered Structuring:** Outsources parsing to `Mistral-Nemo-Instruct-2407` alongside LangChain's strict schema validators.
- **Decoupled Architecture:** Features a localized FastAPI background server communicating with a Streamlit interface.
- **Secure Local Tunneling:** Exposes the application workspace seamlessly via an `ngrok` tunnel for quick testing in cloud notebook containers.

---

## Technology Stack
- **Large Language Model:** `mistralai/Mistral-Nemo-Instruct-2407` (12B parameter model optimized for advanced reasoning and structured data extraction)
- **Orchestration & Prompt Engineering:** `LangChain` (`StructuredOutputParser`, `ResponseSchema`, and `PromptTemplate` to enforce rigid, schema-compliant JSON outputs)
- **Document Processing:** `PyPDF2` (for parsing and decoding raw text streams directly from PDF files)
- **Backend API Framework:** `FastAPI` & `Uvicorn` (to build and host a high-performance, asynchronous extraction endpoint)
- **Frontend Dashboard:** `Streamlit` (for building an interactive, user-friendly UI to handle file uploads and render JSON payloads)
- **Secure Tunneling:** `pyngrok` (to securely expose the local frontend microservice from isolated cloud notebook environments)
- **Deep Learning Framework:** `PyTorch` (utilizing `float16` precision and automated CUDA device mapping for rapid GPU inference)

---

## Prerequisites & Setup

### 1. Get an Ngrok Auth Token
Because the frontend and backend interact through web-based microservices within a container, you need a free Ngrok token to safely expose the UI link:
1. Sign up or log into [Ngrok](https://ngrok.com/).
2. Navigate to your dashboard and copy your **Authtoken**.
3. Replace the placeholder token string inside the notebook setup cell with your active token.

### 2. Configure Your Session Passcode
To secure the local handshake between the frontend interface and your FastAPI backend without hardcoding sensitive variables, a session passcode variable is used in the notebook:
```python
SESSION_PASSCODE = "set_your_passcode_here"
