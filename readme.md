
RESUME CHATBOT USING RETRIEVAL-AUGMENTED GENERATION (RAG)
=======================================================

📌 PROJECT OVERVIEW
------------------
🧠 This project implements a Resume Chatbot that answers user questions
   strictly based on resume content using Retrieval-Augmented Generation (RAG).

🚫 The chatbot does NOT guess or hallucinate.
✅ If the requested information is not present in the resume, it clearly states so.

🎯 The focus of this project is correctness, grounding, and real-world NLP design
   rather than UI or superficial chatbot behavior.

-------------------------------------------------------

✨ KEY FEATURES
--------------
🔍 Semantic resume search using sentence embeddings  
🤖 Question answering grounded only in resume data  
🛑 Hallucination control with strict fallback response  
🆔 Resume traceability using unique Resume IDs  
💻 Command-line based chatbot using Python input  
🧩 Clean and modular RAG pipeline  

-------------------------------------------------------

🧰 TECHNOLOGIES USED
-------------------
🐍 Python  
📊 Pandas  
🔢 NumPy  
📐 Scikit-learn  
🧠 SentenceTransformers (all-MiniLM-L6-v2)  
🌐 Google Gemini API (LLM for response generation)  

-------------------------------------------------------

🧭 SYSTEM ARCHITECTURE (RAG PIPELINE)
------------------------------------
❓ User Question  
⬇️  
🧠 Sentence Embedding  
⬇️  
📏 Cosine Similarity Search  
⬇️  
📂 Top-K Relevant Resume Chunks  
⬇️  
🤖 Google Gemini LLM  
⬇️  
✅ Grounded Natural Language Answer  

-------------------------------------------------------

📁 DATASET DESCRIPTION
---------------------
📄 Resume data stored in CSV format  
🆔 Each resume assigned a unique Resume_ID  

📌 CSV format chosen for:
• Cleaner text structure  
• Reliable preprocessing  
• Better embedding quality  
• No PDF parsing noise  

-------------------------------------------------------

🧹 TEXT PROCESSING PIPELINE
--------------------------
1️⃣ Text Cleaning  
   • Convert text to lowercase  
   • Remove extra spaces and symbols  
   • Normalize resume text  

2️⃣ Text Chunking  
   • Resume text split into overlapping chunks  
   • Chunk size approximately 300 words  
   • Overlap of approximately 50 words  

📈 Chunking improves semantic retrieval accuracy
   and preserves contextual continuity.

-------------------------------------------------------

🔎 SEMANTIC RETRIEVAL
--------------------
📐 Each text chunk converted into a 384-dimensional embedding  
❓ User questions embedded using the same model  
📏 Cosine similarity used to measure relevance  
🏆 Top-K most relevant chunks selected  

📍 This step retrieves WHERE the answer exists.

-------------------------------------------------------

🧠 RETRIEVAL-AUGMENTED GENERATION (RAG)
-------------------------------------
🔍 Retrieval identifies relevant resume sections  
🤖 Gemini LLM generates answers using retrieved context only  
🚫 The LLM has no access to external knowledge  

✅ This ensures answers are accurate and grounded.

-------------------------------------------------------

🛑 HALLUCINATION CONTROL
-----------------------
🚦 The chatbot enforces strict response rules:

• Answer only if information is explicitly present  
• No guessing or inference allowed  
• No external knowledge added  
• Fixed fallback response used when data is missing  

📌 Fallback Response:
"The resume does not contain this information."

✔️ This behavior was explicitly tested and verified.

-------------------------------------------------------

▶️ HOW TO RUN THE PROJECT
------------------------
1️⃣ Install required libraries:
   pip install pandas numpy scikit-learn sentence-transformers google-generativeai

2️⃣ Set Gemini API Key (Windows PowerShell):
   setx GEMINI_API_KEY "your_api_key_here"

3️⃣ Run the notebook or Python script  

4️⃣ Ask resume-related questions via command line  

❌ To exit the chatbot, type:
exit

-------------------------------------------------------

💬 EXAMPLE QUESTIONS
-------------------
• What machine learning projects has the candidate worked on?  
• What programming languages does the candidate know?  
• Does the candidate have experience in data science?  
• What is the candidate’s expected salary?  

(If not present, the chatbot safely declines.)

-------------------------------------------------------

🌟 PROJECT HIGHLIGHTS
--------------------
🚀 Implements a real-world RAG-based system  
🎯 Focuses on correctness and explainability  
🧠 Demonstrates strong NLP and semantic search concepts  
💼 Suitable for internships and entry-level AI/ML roles  

-------------------------------------------------------

🔮 FUTURE ENHANCEMENTS
---------------------
🌐 Web-based UI (Streamlit or React)  
📤 Resume upload support  
📊 Resume ranking and comparison  
🗄️ Vector database integration (FAISS / Pinecone)  

-------------------------------------------------------

👤 AUTHOR
---------
Trinabh Singh Thakur  
B.Tech CSE (Artificial Intelligence & Machine Learning)

-------------------------------------------------------
END OF FILE
-------------------------------------------------------
