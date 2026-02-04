# APPLE-REPORTS-RAG-CHATBOT
This project demonstrates how to build a **hallucination-resistant RAG system** where the model is strictly limited to provided documents and fails safely when information is missing.

---

## 🚀 Features

- Answers questions using **Apple  earnings reports only**
- Prevents hallucinations and guess-based responses
- Handles financial terminology variations (e.g. “net sales” vs “revenue”)
- Uses vector search with controlled retrieval
- Designed for financial accuracy and reliability

---

## 🧠 System Architecture

-User Query

   ↓
   
-n8n Workflow Trigger

   ↓
   
-Query Normalization / Expansion

   ↓
   
-Vector Store Retrieval
(Apple Earnings Documents)

   ↓
   
-Context Validation

   ↓
   
-Strict Answer Generation (LLM)
(Document-only reasoning)

   ↓
   
-Final Answer or Safe Refusal

