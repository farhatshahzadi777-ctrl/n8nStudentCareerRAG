# n8nStudentCareerRAG
Watch the demo of the **Student Career RAG Agent workflow** here:
[Watch the Student Career RAG Video](https://drive.google.com/file/d/1FJVNZrU1lKpMnwQ6OdoM5RIGYTGLZ7Ng/view?usp=sharing)

A **Student Career Guidance RAG Agent** created in **n8n**.  

This project provides a **student counseling assistant** that helps students in Pakistan explore educational paths after FSC, ICS, FA, and IT. It recommends subjects, universities, scholarships, and career opportunities using a **Retrieval-Augmented Generation (RAG)** approach.

---

## Purpose

The Student Career RAG Agent allows students to:

- Explore educational paths after FSC, ICS, FA, and IT.  
- Find suitable university programs based on eligibility and interests.  
- Discover scholarships and funding opportunities.  
- Get actionable career guidance and deadlines.  
- Receive structured, concise, and reliable responses.

This is a **document-driven, safe, and informative AI assistant** for student career planning.

---

## Workflow Overview

**How it works:**  

1. **User Question:** Student asks about education or scholarships.  
2. **Chat Trigger:** The message enters the n8n workflow via the chat interface.  
3. **Knowledge Base:** Pre-loaded data (PDFs/text) on courses, universities, scholarships.  
4. **Document Loader & Text Splitter:** Converts documents into chunks for processing.  
5. **Gemini Embeddings:** Converts text chunks into vectors for semantic search.  
6. **Vector Store:** Stores embeddings in memory for fast retrieval.  
7. **AI Agent:** Uses retrieved information to generate responses.  
8. **Gemini Chat Model:** Generates the final text response.  
9. **Conversation Memory:** Maintains short-term context for follow-up questions.  
10. **Final Answer:** Structured and actionable response delivered to the user.

---

## Workflow Components Explained

- **Website Chat Interface:** Entry point for students to ask questions.  
- **Mock Knowledge Base Data:** Contains preloaded educational information and scholarship details.  
- **Text Splitter:** Divides documents into manageable chunks.  
- **Document Loader:** Reads the content from documents and prepares them for embedding.  
- **Gemini Embeddings:** Converts textual data into vectors for semantic search.  
- **Vector Store:** Stores and retrieves relevant knowledge efficiently.  
- **Vector Store Retriever:** Fetches top results from the knowledge base for the AI agent.  
- **Conversation Memory:** Keeps track of recent interactions for context-aware responses.  
- **AI Agent:** Core decision-making engine; formats, summarizes, and outputs responses.  
- **Gemini Chat Model:** Generates the final natural language response using system instructions.

---

## Key Features

- Provides accurate guidance using **structured knowledge base**.  
- Offers **eligibility, fees, deadlines, and scholarships** for top universities.  
- Delivers **short, clear, and actionable responses**.  
- Supports follow-up questions with **conversation memory**.  
- Focused on **student-friendly, educational guidance**.

---

## Possible Improvements & Future Modifications

- **Add document source citations:** Reference the source of each response for transparency.  
- **Multi-language support:** Responses in Urdu and English.  
- **Admin dashboard:** Track queries, answer quality, and trends.  
- **Auto-updating knowledge base:** Keep data current with periodic updates.  
- **Relevance score tracking:** Record confidence levels to improve response accuracy.  
- **Live retrieval from educational websites:** Fetch real-time program, scholarship, and admission information.  
- **Student personalization:** Tailor recommendations based on marks, interests, and goals.  
- **University API integration:** Connect to official APIs for live updates on admissions and scholarships.

---

## Gaps / Limitations

- Currently works only with **preloaded documents**.  
- Does not fetch **real-time information** from external websites.  
- Recommendations are **general guidance**, not personalized counseling beyond provided data.  
- Focused on **Pakistani universities and scholarships** only.

---

## Disclaimer

This tool is **for educational purposes only**. It does **not replace professional counseling** or provide medical, financial, or legal advice. All information is **based on preloaded datasets** and public sources.

---

## Author

**Fara AI Automation & n8n Workflow Developer**


