# Deployment Architecture: IAFIT (RAG System)

This page outlines the deployment physical and execution environment for the **IAFIT** project. It illustrates how the different hardware nodes, execution environments, and external cloud services interact to support the Retrieval-Augmented Generation (RAG) architecture.

---

## 1. Client Node: Student Device 
This represents the end-user's physical device (laptop, smartphone, or tablet) accessing the system.

* **Execution Environment:** `<<Web Browser>>`
* **Artifact:** `Frontend (TypeScript/HTML/SCSS)`
* **Technical Justification:** The frontend is downloaded and executed entirely on the client side. This offloads UI rendering from the servers, allowing the backend to dedicate its computing power strictly to API routing and RAG orchestration.
* **Communication:** Sends requests to the backend via **HTTP/REST**.

## 2. Server Node: Backend Server 
This is the core infrastructure hosting the business logic. 

* **Execution Environment:** `<<Python Environment (venv)>>`
    * *Note on Best Practices:* Wrapping the server in a virtual environment (`venv`) or a Docker container is critical. It isolates dependencies (like `fastapi`, `langchain`, or `pinecone-client`), preventing version conflicts across different development machines.
* **Artifact 1: Main API (Python):** The entry point that receives REST HTTP requests from the student's browser. It parses the payload and determines the intent.
* **Artifact 2: RAG Engine:** The orchestrator that executes the actual workflow. It handles the processing of communicating with databases and external AI services.

## 3. Storage Node: Data Storage 
The persistence layer where the university's knowledge base resides.

* **Execution Environment:** `<<Vector DB / Relational>>`
* **Artifact:** `EAFIT Information and Documents`
* **Technical Justification:** A standard relational database (SQL) is insufficient for a RAG architecture because it relies on exact keyword matches. A Vector DB is deployed here to store text as embeddings, enabling the system to perform *semantic similarity searches* (e.g., matching "where can I find block 20" with documents about "campus locations").

## 4. Cloud Node: External AI Services 
This represents infrastructure that is not managed locally and is handled by third-party providers.

* **Execution Environment:** `<<External API>>`
* **Artifact:** `Language Model (LLM)`
* **Technical Justification:** Running a high-tier LLM locally requires significant GPU resources. By outsourcing this processing to a cloud provider (Gemini), the system ensures low latency and high-quality generation. 

---

## 5. Network Flow & Execution 
Here is the step-by-step physical route a request takes across the network:

1. **Request:** The student's browser sends an HTTP payload over the internet to the Backend Server.
2. **Retrieval:** The `Main API` passes the intent to the `RAG Engine`, which makes a local or network call to the `Vector DB` to **retrieve university context**.
3. **Augmentation & Prompting:** The `RAG Engine` packages the student's original query alongside the retrieved EAFIT documents and sends an outgoing HTTPS request containing the enriched prompt to the `External API`.
4. **Generation:** The Cloud LLM processes the prompt, generates the response, and sends it back to the `RAG Engine`, which then routes it back to the student's browser.

---

> [!WARNING]
> **Security Consideration**
> Ensure that the connection between the `RAG Engine` and the `External API` is heavily secured. API keys for the LLM must be stored in environment variables (`.env`) on the Backend Server and **never** exposed in the Frontend repository.

<img width="712" alt="image" src="https://github.com/user-attachments/assets/44d38a18-346d-45da-9822-a12b61ffe81d" />