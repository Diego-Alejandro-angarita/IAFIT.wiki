# Architecture & Component Diagram: IAFIT

This page provides a technical breakdown of the **IAFIT Component Architecture**. Designed for the EAFIT University AI assistant, this system follows a modular approach to ensure scalability and efficient data flow through **Retrieval-Augmented Generation (RAG)**.

---

## 1. Frontend Layer (TypeScript/SCSS) 
This layer handles user experience and state persistence on the client side.

* **Chat Interface:** The core presentation component. It captures user input and renders the AI's responses.
* **State Manager:** Manages the conversation history and ensures UI reactivity. It communicates with the UI via the `I_EventosUI` interface.
* **HTTP Client:** Acts as the bridge to the backend API. It encapsulates `fetch` or `axios` logic, communicating internally via `I_Consultas` and externally via the `I_REST_Chat` interface.

## 2. Backend Layer (Python/FastAPI) 
The core engine of the system, leveraging **FastAPI** for high performance and native asynchronous support (crucial for LLM processing).

* **API Controller:** Exposes the endpoints consumed by the frontend. It validates incoming requests and routes them to the orchestrator.
* **RAG Orchestrator:** The main logic coordinator. It manages the following sequence:
    1. Requests text vectorization.
    2. Triggers semantic searches in the database.
    3. Constructs the final prompt using the retrieved context.
    4. Queries the external LLM.
* **Embedding Generator:** Transforms plain text into numerical vectors via the `I_Vectorizacion` interface, allowing the system to measure semantic similarity against EAFIT's official documents.
* **Vector DB Manager:** Serves as a middleware to execute similarity search operations (`I_Busqueda`) within the vector database.

## 3. Storage & External Services 
* **Vector Store (EAFIT Docs):** A specialized repository containing university documentation converted into vectors. Accessed via the `I_Query` interface, it allows for contextual searches rather than strict keyword matching.
* **LLM API:** An external service (Gemini, Llama) that receives the enriched prompt via `I_Prompting` and generates the final natural language response.

---

## Data Flow: The Life of a Query
To visualize the interconnections, the following steps trace a specific request: *"How do I book a study room in Block 19?"*

1. **Frontend:** User types into the `Chat Interface` -> `State Manager` updates the view -> `HTTP Client` sends a POST request.
2. **Backend:** `API Controller` receives the request -> `RAG Orchestrator` asks the `Embedding Generator` to vectorize the query -> `Vector DB Manager` searches the `Vector Store` for related documents.
3. **Generation:** The `Orchestrator` combines the original question with the retrieved documents and sends them to the `LLM API`.
4. **Response:** The process reverses until the final answer is rendered on the user's screen.

<img width="437" alt="image" src="https://github.com/user-attachments/assets/6fcb96a3-d1f7-4482-bec9-fbbb4319971d" />