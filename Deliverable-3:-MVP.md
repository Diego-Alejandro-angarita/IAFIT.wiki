# 1. Architecture & Data

## 1.1. Deployment Diagram
We have considered continuing to use the latest version of the deployment diagram. Check all the documentation at the following link.
[Deployment Diagram: IAFIT](https://github.com/Diego-Alejandro-angarita/IAFIT/wiki/Deployment-Diagram:-IAFIT)

## 1.2. Component Diagram
Similarly to the deployment diagram, this section will be retaking the last version of the component diagram since it provides the information required on the sprint.
[Component Diagram: IAFIT](https://github.com/Diego-Alejandro-angarita/IAFIT/wiki/Component-Diagram:-IAFIT)

## 1.3. Data Model
No changes were needed for this model. Check the latest update.
[ERD(entity-relationship diagram)](https://github.com/Diego-Alejandro-angarita/IAFIT/wiki/ERD(entity%E2%80%90relationship-diagram))

# 2. Corporate Image
For this section, we have designed a specific page. Check it out here: 
[Acceptance and Usability Test Design](https://github.com/Diego-Alejandro-angarita/IAFIT/wiki/Acceptance-and-Usability-Test-Design)

# 3. Repository
Review the README file.

# 4. Usability & User Experience Acceptance Test

## 4.1 System Information
* **System Name:** IAFIT
* **Version:** MVP v1.0.0

## 4.2 General Objective of the Test
Evaluate how effectively, efficiently, and satisfactorily the university community can interact with the IAFIT system to accomplish key tasks such as navigating the campus map, using the directory, and querying the AI assistant.

## 4.3 Scope of Evaluation
* **Functionalities / Modules to Evaluate:** Interactive map, AI Chat, Directory, Events, and Restaurants.
* **Out of Scope Functionalities:** Backend administration, database modification, and external administrative university platforms.

## 4.4 Input and Output Criteria
* **Input Criteria:** Execution of predefined search queries in the chat, navigation tasks in the map, and information retrieval in the directory and events modules.
* **Output Criteria:** Task completion percentage (Eficacia), time on task (Eficiencia), SUS scores, and qualitative user feedback.

## 4.5 User Profile Definition
* **Type of User to Evaluate:** End-users (University students).
* **Relevant User Characteristics:** Individuals seeking institutional information, campus locations, and academic directories.

## 4.6 Success Metrics
* **Task completion rate (%):** Evaluated through Eficacia scores.
* **Time on task (seconds/minutes):** Evaluated through Eficiencia times.
* **User satisfaction score:** Evaluated via SUS and willingness to use on a 1-10 scale.

## 4.7 Usability Indicators
* **Learnability:** System intuitiveness.
* **Efficiency:** Time taken to complete searches.
* **Error prevention and recovery:** Handling of chat context and map freezing.
* **User satisfaction:** Visual appeal and overall perception.

## 4.8 Scales and Instruments
* System Usability Scale (SUS)
* Custom questionnaire: Open questions regarding future usage likelihood.
* Observation checklist: Direct observation to capture pain points and bugs.

## 4.9 Test Procedure Description
1. Introduction and briefing to the user about the IAFIT platform.
2. Execution of tasks involving the map, directory, events, and chat modules.
3. Observation and data collection regarding efficacy, efficiency, and specific system behaviors.
4. Post-test questionnaire including SUS rating and open feedback questions.

## 4.10 Evaluator Role
* Guide the session and provide access to the system.
* Observe user behavior and navigation flow.
* Record metrics such as Eficacia and Eficiencia.
* Document specific incidents, strengths, and user suggestions without influencing their interactions.

## 4.11 Instructions for the User
* Perform queries and navigation tasks naturally as you would on campus.
* Explore the map, search for professors in the directory, and ask the chat questions.
* Report any confusion regarding terminology or interface functionality.

## 4.12 Test Execution Results

**User 1**
* **Profile description:** End-user.
* **Tasks performed:** Interaction with map, directory, events, and chat.
* **Metrics collected:** Eficacia 90, Eficiencia 2:00.
* **Usability scores:** SUS 4.
* **Observations and issues encountered:** Interface is intuitive with good colors. No restaurants appear during search. Directory meaning is unclear and lacks expanded information. Missing back arrow in events. Map froze when closing the university area. Chat output needs better formatting. Rated future usage an 8/10.

**User 2**
* **Profile description:** End-user.
* **Tasks performed:** Interaction with map, directory, chat, and restaurants.
* **Metrics collected:** Eficacia 95, Eficiencia 2:00.
* **Usability scores:** SUS 4.
* **Observations and issues encountered:** Map is highly intuitive. Chat requires specific instructions and struggles with open questions regarding current state information. Directory reference is unclear. High loading time for restaurants and information gaps exist. Rated future usage a 9/10.

**User 3**
* **Profile description:** End-user.
* **Tasks performed:** Navigation, directory lookup, and chat queries.
* **Metrics collected:** Eficacia 100, Eficiencia 2:00.
* **Usability scores:** SUS 5.
* **Observations and issues encountered:** System is very intuitive with good state updates. Directory meaning is unclear and lacks expanded teacher info. Student groups information is incomplete. Needs a broader scope of information in the chat. Rated future usage a 10/10.

**User 4**
* **Profile description:** End-user.
* **Tasks performed:** Map filtering, events review, restaurant scheduling, and chat interactions.
* **Metrics collected:** Eficacia 100, Eficiencia 2:00.
* **Usability scores:** SUS 5.
* **Observations and issues encountered:** Map, filters, events, and restaurant schedules are very good. Directory name is not clear. Chat loses context with shortened words and has high regulation. Missing back button in events. Rated future usage a 10/10.

## 4.13 Results Analysis
* **Common usability issues:** The term "directorio" is unclear to users across the board and lacks expandable information for professors. The AI chat struggles to maintain context with shortened words or open-ended questions.
* **Differences in performance:** Efficacy varied slightly from 90 to 100, though efficiency was universally consistent at 2:00.
* **Strengths of the system:** The interactive map and filters are highly intuitive, the visual design is well-received, and event/restaurant schedules provide high value.
* **Critical pain points:** Chat formatting and strict prompting requirements; missing data entities in restaurants and student groups; missing navigation flows, such as a back button from the events section.

## 4.14 Conclusions and Improvement Opportunities
* **Whether the system meets usability expectations:** The system meets expectations, evidenced by SUS scores of 4 and 5 and high intent to use ranging from 8 to 10.
* **Key improvements to implement:** Rename or redesign the "Directorio" section to clarify its purpose. Improve the AI chat's formatting and its ability to answer context-free or open questions. Populate missing database information for teachers, student groups, and restaurants.
* **Prioritized recommendations for future iterations:** Implement structural navigation fixes such as direct return buttons from panels, enhance chat robustness against shortened inputs, optimize loading times for the restaurant module, and resolve map freezing issues.

# 5. Project Management

**Weekly Meeting Date:** April 26, 2026
**Project:** IAFIT - AI Assistant for EAFIT University

## 5.1.1. What did we do last week?
The team executed the Acceptance and Usability Tests for MVP v1.0.0. Testing covered the frontend modules (Interactive Map, Directory, Events, Restaurants) and the AI Chat. We gathered quantitative and qualitative data from four end-users, achieving an efficacy rate between 90% and 100%, an average efficiency of 2:00 minutes per task, and System Usability Scale (SUS) scores of 4 and 5, indicating high user satisfaction and system intuitiveness.

## 5.1.2. What are we going to do this week?
Development efforts will shift toward resolving the critical pain points identified during usability testing:
* **UI/UX Refinement:** Rename the "Directory" section to improve clarity and expand the data schema to display detailed professor profiles. Add a dedicated return routing button in the Events component to prevent dead-end navigation.
* **AI Chat Optimization:** Adjust the state management and system prompts to prevent context loss when users input shortened words or open-ended questions.
* **Performance and State Management:** Debug the frontend state update logic that causes the map to freeze when closing the university area. Optimize the FastAPI endpoints to reduce the high loading times in the restaurant's module.
* **Database Population:** Insert the missing entities for student groups and restaurants into the vector store and relational database to ensure query completeness.

## 5.1.3. Are there any obstacles on the way?
The primary technical friction involves the AI chat's context handling. Modifying the RAG pipeline to accurately process vague or open-ended queries without increasing token latency or hallucination risk requires careful tuning of the retrieval thresholds.

## 5.2. Sprint Retrospective Period: Current Sprint

### 5.2.1 Keep Doing
Maintaining continuous state updates for UI components. Users reported high satisfaction with the visual feedback during system loading phases and map interactions. The practice of conducting direct observation tests must also continue, as it accurately highlighted functional gaps like the missing back arrows.

### 5.2.2 Start Doing
Implementing stricter data validation and completeness checks before release. Incomplete records for student groups and restricted professor information negatively impacted the perceived utility of the directory. A Quality Assurance checkpoint for data integrity should precede future usability tests.

### 5.2.3 Stop Doing
Deploying frontend components without complete navigation loops. The omission of a return path to the main dashboard from the Events view forces users to break their session flow. All future UI components must guarantee explicit routing back to the core navigation tree.

# Annex: Brand Purpose and Meeting Details

* **Misión:** Mejorar la experiencia de los usuarios de la universidad EAFIT dentro del campus.
* **Visión:** Hacer de la información del campus de la universidad EAFIT accesible para cualquier tipo de usuario.
* **Valores:** Creatividad, Confianza, Innovación y Compromiso.

### Weekly Meeting via Teams
<img width="1600" alt="image" src="https://github.com/user-attachments/assets/be485aad-b5aa-4bfb-b1b9-990bad38a7a5" />
