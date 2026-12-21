## Mini RAG App

A small retrieval-augmented generation (RAG) app in C#. It answers questions about a folder of text documents and cites the passages it used. I built it to learn how RAG works from the ground up, so it uses no AI or vector-database libraries. Every step is plain .NET code.

Everything runs locally with Ollama, so no API key or cloud account is needed.

**How it works**

Indexing (once)           
docs/*.txt → split into chunks → embed each chunk → in-memory index

Answering (each)          
question → embed → find the closest chunks → add them to the prompt → LLM answer with citations
1. Chunking: each document is split into passages of 200 words, overlapping by 30 words so a fact is not cut in half at a boundary.
2. Embedding: each chunk is turned into a vector with nomic-embed-text.
3. Retrieval: the question is embedded with the same model and compared with every chunk using cosine similarity. The 3 closest chunks are selected.
4. Generation: the chunks are numbered and added to the prompt. llama3.2 is instructed to answer only from them, cite sources like [1], and say it doesn't know when the answer isn't there.

**Requirements**

.NET 10 SDK
Ollama, with these models:


bash

ollama pull nomic-embed-text

ollama pull llama3.2


Run it
1. Put some .txt files in the docs folder.
2. From the project folder, run:


bash

dotnet run

3. Type a question and press Enter. Press Enter on an empty line to quit.

The app prints the retrieved chunks with their similarity scores before the answer, so you can see what the model was given.

**Example documents**

The docs folder holds text copied from Wikipedia articles on deep learning, machine learning and retrieval-augmented generation. Wikipedia text is available under the CC BY-SA 4.0 licence.


**Project Structure**

| File                   | Purpose                                                        |
| ---------------------- | -------------------------------------------------------------- |
| `Program.cs`           | The whole pipeline: indexing, retrieval, prompt and generation |
| `docs/`                | The documents the app answers from                             |
| `ConsoleAppRAG.csproj` | Project file, with no external packages                        |

**Planned improvements**
- Save the index to a file, so documents are embedded only once
- Refuse to answer when no chunk is similar enough to the question
- Measure Recall@3 on a test set of 20 questions, and compare chunk sizes
- Add BM25 keyword search and merge it with vector search using Reciprocal Rank Fusion
- Store vectors in SQL Server 2025 using its vector type

**Results**

Recall@3 on the test set, filled in as each improvement is added:

**Retrieval Performance**

| Version                       | Chunk size | Recall@3       |
| ----------------------------- | ---------- | -------------- |
| Vector search only            | 200 words  | to be measured |
| Hybrid search (vector + BM25) | 200 words  | to be measured |
