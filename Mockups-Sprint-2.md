This section presents the graphical representation of the user interfaces developed for Sprint 2. These visual models reflect the structural requirements and illustrate the intended user interactions with the system.

### Main View: Interactive Chat Interface
<img width="2529" " alt="image" src="https://github.com/user-attachments/assets/dbf8d16b-4251-452e-addb-22165af2a141" />

* **What? (Content Groups):**
  * **Primary Content:** The central conversation thread displaying user queries and the AI's generated responses.
  * **Secondary Content:** A sidebar containing the history of previous sessions and contextual EAFIT document references.
  * **Input Area:** The text field and submission controls for new prompts.

* **Where? (Information Structure):**
  * The navigation sidebar is positioned on the left side of the screen, occupying 20% of the viewport width.
  * The active chat thread occupies the central-right area (80% of the viewport) to maximize reading comfort.
  * The input field is anchored to the bottom of the central area, remaining visible at all times regardless of vertical scrolling.

* **How? (User Interaction):**
  * The user inputs a text query in the bottom field and triggers the submission via the `Enter` key or the visual "Send" button.
  * Upon submission, the UI displays a loading state (e.g., a localized spinner or "Processing query...") while awaiting the backend RAG response.
  * Users can click on items in the sidebar history to retrieve and render past conversation states.
