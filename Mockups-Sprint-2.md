This section presents the graphical representation of the user interfaces developed for Sprint 2. These visual models reflect the structural requirements and illustrate the intended user interactions with the system.

### Main View: Interactive Chat Interface
<img width="2527" alt="image" src="https://github.com/user-attachments/assets/dc774bae-aa9c-4075-b39c-b5d77153591d" />
<img width="2529" alt="image" src="https://github.com/user-attachments/assets/e88c9b53-84a8-4522-acfc-21c657bbfe3e" />
<img width="1600" alt="image" src="https://github.com/user-attachments/assets/19454308-2f27-4ea3-8cf8-b85498bbab6e" />
<img width="1600" alt="image" src="https://github.com/user-attachments/assets/f2d6ba92-8d33-4150-91eb-093a3988355d" />
<img width="1600" alt="image" src="https://github.com/user-attachments/assets/fd8ad68d-fce5-4168-92a8-3ffb222bf268" />



* **What? (Content Groups):**
  * **Interactive Map & Details:** A top-level map visualization featuring a dismissible overlay sidebar that displays specific location data (e.g., "Bloque 20 — Edificio de Ciencias", detailing floor levels, accessibility, and infrastructure).
  * **Quick Access Grid:** A central grid containing categorical shortcut buttons for high-frequency queries ("Campus y Ubicación", "Aulas Disponibles", "Restaurantes", "Eventos", etc.).
  * **Input Area:** A primary natural language search bar anchored at the bottom, labeled "¿Qué necesitas saber sobre EAFIT?" alongside a prominent "Preguntar" submit button.
  * **Global Navigation:** A bottom tab bar containing icons for core system routing (Home, Chat, Map, Calendar, Profile).

* **Where? (Information Structure):**
  * The map component occupies the upper portion of the viewport to provide spatial context. 
  * Location-specific details are rendered as a left-aligned, semi-transparent overlay panel over the map.
  * The AI assistant interaction zone is structured as a large bottom panel, bringing the category grid and input field closer to the bottom edge to maximize ergonomics and touch accessibility.

* **How? (User Interaction):**
  * Users can interact with map pins to dynamically fetch and render building infrastructure data within the left panel.
  * The quick-access grid allows users to trigger predefined contextual workflows without typing.
  * For custom inquiries, the user inputs text into the bottom search field and clicks "Preguntar" (or presses Enter) to initiate the RAG backend process and receive an AI-generated response.
  * Navigation between different application states is handled via the bottom icon bar.
