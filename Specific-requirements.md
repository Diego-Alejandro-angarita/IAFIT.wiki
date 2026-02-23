## 3.1 Functional Requirements Specification (FR)

* **FR01:** AS SOON AS the user submits a text query, THE system SHALL BE ABLE TO generate a text response in less than 5 seconds.
* **FR02:** IF the user selects the "Campus Map" button, THEN THE system SHALL BE ABLE TO load the map interface in less than 3 seconds.
* **FR03:** IN CASE the user submits a query containing more than 500 characters, THE system SHALL BE ABLE TO display a "Query too long" error message.
* **FR04:** IF the user enters an unregistered EAFIT email, THEN THE system SHALL BE ABLE TO display an "Unregistered User" error message immediately.
* **FR05:** WHILE the system searches the knowledge base for a queried document, THE system SHALL BE ABLE TO display a visual loading indicator on the interface.
* **FR06:** IF the user asks for a specific department's contact info, THEN THE system SHALL BE ABLE TO retrieve the corresponding phone number and email from the knowledge base.
* **FR07:** IF the user queries the academic calendar, THEN THE system SHALL BE ABLE TO retrieve a list of scheduled events for the current month.
* **FR08:** AFTER the user clicks the "End Session" button, THE system SHALL BE ABLE TO delete the current chat history from the active memory.
* **FR09:** IN CASE the system loses connection to the database, THE system SHALL BE ABLE TO show a "Connection Error" alert immediately.
* **FR10:** AS SOON AS the application launches, THE system SHALL BE ABLE TO present the main chat interface.
* **FR11:** IF the user requests contact details for a specific professor, THEN THE system SHALL BE ABLE TO extract the professor's email address from the directory.
* **FR12:** AS SOON AS the user clicks the "Copy" icon next to an answer, THE system SHALL BE ABLE TO copy the selected text response to the device clipboard in less than 1 second.
* **FR13:** IF the user attempts to submit an empty text field, THEN THE system SHALL BE ABLE TO display a "Please enter a question" alert immediately.
* **FR14:** IF the user asks for cafeteria locations, THEN THE system SHALL BE ABLE TO list the available food service areas on campus.
* **FR15:** IF the user asks about a building's location, THEN THE system SHALL BE ABLE TO provide a text-based description of the location relative to main campus landmarks in less than 3 seconds.
* **FR16:** IF the user submits a rating of 1 to 5 stars for an AI response, THEN THE system SHALL BE ABLE TO record the numerical rating in the database.
* **FR17:** AS SOON AS an administrator uploads a new PDF policy document, THE system SHALL BE ABLE TO extract the text blocks for the search index within 60 seconds.
* **FR18:** AFTER the user changes the application language to English, THE system SHALL BE ABLE TO replace all interface labels with their English equivalents.
* **FR19:** IF a user query matches a predefined restricted keyword, THEN THE system SHALL BE ABLE TO reject the query and show a standard policy warning.
* **FR20:** AFTER the system generates a response, THE system SHALL BE ABLE TO display a list of 3 related follow-up question suggestions.

## 3.2 Usability Requirements Specification (UR)

* **UR01:** IF the user initiates a common operation, THEN THE system SHALL BE ABLE TO complete the task execution with a success rate of at least 90% without external assistance.
* **UR02:** AS SOON AS the user submits a standard AI query, THE system SHALL BE ABLE TO render the system response in less than 3 seconds.
* **UR03:** AS SOON AS a first-time user accesses the interface, THE system SHALL BE ABLE TO facilitate the completion of core tasks in less than 2 minutes without prior training.
* **UR04:** IF the user initiates navigation from the home screen, THEN THE system SHALL BE ABLE TO grant access to any main feature within a maximum of 3 interactions.
* **UR05:** AFTER the user submits a post-interaction feedback form, THE system SHALL BE ABLE TO record the satisfaction score to verify a minimum 85% positive usability threshold.
* **UR06:** IF the user inputs incorrect data, THEN THE system SHALL BE ABLE TO present a clear recovery action allowing task correction within exactly 1 additional interaction.

## 3.3 Logical Database Requirements Specification (DR)

* **DR01 (Sources & Governance):** IF an administrator updates a source status to "Deactivated", THEN THE system SHALL BE ABLE TO retain the associated content chunks in the database for a minimum of 12 months for audit purposes.
* **DR02 (Campus Locations):** IF an administrator assigns an office to a person, THEN THE system SHALL BE ABLE TO validate that the room identifier is unique within its block and floor immediately.
* **DR03 (Room Availability):** AS SOON AS a new availability slot is submitted for a room, THE system SHALL BE ABLE TO reject the entry if the time range overlaps with any existing slots for that specific room.
* **DR04 (People Directory):** IF a directory record is created, THEN THE system SHALL BE ABLE TO enforce a unique institutional email format to ensure data integrity.
* **DR05 (Events & Activities):** AFTER an organizer publishes an on-campus event, THE system SHALL BE ABLE TO verify that the event start time is chronologically before the end time prior to saving.
* **DR06 (Academic Calendar):** AS SOON AS the notification scheduler triggers, THE system SHALL BE ABLE TO check the notification logs to prevent duplicate messages for the same user and calendar item.

## 3.4 Constraints

- **Stack constraint:** Must follow the selected architecture (Web UI + Node.js backend + RAG/LLM + vector database) to remain feasible within the course scope.  
- **Official-source constraint:** Answers must be grounded in curated/official university sources to reduce hallucinations and ensure reliability.  
- **Integration constraint:** “Real-time” features (room availability, calendar notifications, events) depend on stable APIs/data access; otherwise they must be simplified to periodic or static updates.  
- **Performance constraint:** Responses should be fast for wayfinding and Q&A; requires retrieval optimization, caching, and timeouts for external services (LLM/maps/DB).  
- **Security & privacy constraint:** Role-based access for admin/internal data; secure handling of logs and any personal data (including optional location) with minimal collection and controlled retention.  
- **Accessibility constraint:** UI must work for diverse users (students/visitors) with clear language, low cognitive load, and basic accessibility support.  