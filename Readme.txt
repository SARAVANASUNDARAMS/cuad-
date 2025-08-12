README – Contract Clause Extraction & Semantic Search

1. Overview
-----------
This project extracts specific legal clauses (Termination, Confidentiality, Liability) from contracts and allows semantic search over the extracted clauses.
The system uses RoBERTa for clause extraction and Sentence Transformers for semantic similarity search.

2. Requirements
---------------
Install dependencies in your Python environment:

pip install transformers sentence-transformers torch

3. Files
--------
- subset_50_texts_normalized.json – Input contracts (normalized text format)
- extracted_clauses_roberta.json – Output file with extracted clauses
- cuad.ipynb – Code to extract clauses using RoBERTa and semantic search over extracted clauses


4. How to Run
-------------

Step 1 – Extract Clauses
------------------------
cuad.py

1. Loads normalized contract texts from JSON.
2. Uses a RoBERTa QA model (deepset/roberta-base-squad2) to answer:
   - "What is the termination clause?"
   - "What is the confidentiality clause?"
   - "What is the liability clause?"
3. Saves results into extracted_clauses_roberta.json.

Step 2 – Semantic Search
------------------------

1. Loads extracted_clauses_roberta.json.
2. Embeds all clauses using all-MiniLM-L6-v2.
3. Prompts the user for a natural language query.
4. Returns top-5 most relevant clauses with similarity scores.

5. Approach Explanation
-----------------------

5.1 Clause Extraction (RoBERTa QA)
----------------------------------
- Uses extractive question answering to locate the most relevant span of text for each clause type.
- The model receives:
  - Context: Full contract text
  - Question: Clause-specific question
- The answer span is extracted directly from the contract.

5.2 Semantic Search (Embeddings)
--------------------------------
- Clause texts are transformed into vector embeddings using SentenceTransformer.
- User queries are also embedded.


6. Flow Diagram
---------------
          ┌───────────────────────────┐
          │  Load Contract Texts JSON │
          └──────────────┬────────────┘
                         │
                         ▼
         ┌─────────────────────────────┐
         │  RoBERTa QA Clause Extraction
         └──────────────┬──────────────┘
                         │
                         ▼
     ┌────────────────────────────────────┐
     │  Save Extracted Clauses to JSON    │
     └──────────────────┬─────────────────┘
                         │
                         ▼
   ┌───────────────────────────────────────┐
   │ Load Clauses & Create Embeddings      
   └──────────────────┬────────────────────┘
                       │
                       ▼
         ┌───────────────────────────┐
         │ User Enters Search Query  │
         └──────────────┬────────────┘
                        │
                        ▼
        ┌────────────────────────────┐
        │ Compute Cosine Similarities│
        └──────────────┬─────────────┘
                       │
                       ▼
           ┌─────────────────────────┐
           │ Return Top-K Clauses    │
           └─────────────────────────┘

7. Example Output
-----------------
Extraction:
Contract: Sample_Contract.pdf
Termination Clause: Either party may terminate with 30 days written notice.
Confidentiality Clause: All proprietary information must remain confidential.
Liability Clause: Liability limited to direct damages only.

Semantic Search:
Query: How can the contract be ended early?
Top 1: Either party may terminate with 30 days written notice.
