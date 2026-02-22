## 2. References

This section provides supporting information that complements the Software Requirements Specification (SRS) of the IAFTI Campus Assistant. These materials provide context, justification, and operational considerations that support system design and implementation.

Unless explicitly stated, the items described in this section are considered **supporting references and not mandatory system requirements**.

---

## 2.1 Sample Input and Output Formats

### Sample User Input

The system primarily receives input through natural language queries and structured filters.

**Examples of natural language queries:**

- “Where is Block 38 located?”
- “Which classrooms are available right now?”
- “How can I contact Professor María Gómez?”
- “What events are happening this week?”

**Examples of structured input parameters:**

- Room search filters: building, capacity, time range
- Directory filters: department, role
- Event filters: date, category

---

### Sample System Output

System responses are presented in structured and readable formats.

**Examples:**

- Textual AI response with verified information
- Map view with highlighted location
- List of available rooms with status indicators
- Event cards with date, time, and location
- Directory profile with contact information

Outputs may include visual indicators such as availability status (available, occupied, reserved), navigation paths, or notification alerts.

---

### Status in Requirements

These formats illustrate expected system behavior and are considered part of the functional interface design, but they are not strict technical requirements unless explicitly specified in functional specifications.

---

## 2.2 Background and Supporting Information

The system is designed to serve a diverse user population including students, faculty, administrative staff, and visitors. Many users require rapid access to campus information while navigating physical spaces or managing academic activities.

**Key contextual considerations include:**

- Large and complex campus infrastructure
- High frequency of routine information requests
- Need for reliable and verified institutional data
- Increasing demand for digital self-service tools
- Requirement for consistent communication channels

The system integrates multiple institutional information sources to provide centralized and validated responses.

### Status in Requirements

This information provides **contextual justification** for system development and supports design decisions. It is **not considered a system requirement**, but it informs the overall project scope.

---

## 2.3 Problem Description

The software is intended to address several operational and informational challenges within the university environment.

### Identified Problems

1. **Fragmented access to information**  
   Campus information is distributed across multiple platforms, making it difficult for users to find reliable data quickly.

2. **High volume of repetitive inquiries**  
   Administrative departments receive frequent requests related to locations, schedules, and services, increasing operational workload.

3. **Navigation difficulties within campus infrastructure**  
   New students and visitors often experience difficulty locating facilities and offices.

4. **Limited awareness of academic and cultural activities**  
   Many users are unaware of events, seminars, and student groups due to dispersed communication channels.

5. **Lack of centralized communication and notification mechanisms**  
   Important academic dates and institutional updates may not reach all users efficiently.

### Status in Requirements

This problem description defines the **operational context and objectives** of the system. It provides justification for development but does not represent specific functional requirements.

---

## 2.4 Special Packaging and Deployment Instructions

The system must be packaged and deployed in accordance with institutional security and operational standards.

### Security and Access Control

- Code repositories must be access-restricted.
- Sensitive institutional data must be protected through authentication and authorization mechanisms.
- API credentials and configuration files must not be publicly exposed.

### Deployment and Initial Loading

- The system must support controlled deployment within university infrastructure or approved cloud environments.
- Initial data loading must include verified institutional sources and baseline campus information.

### Data Protection and Compliance

- User data handling must comply with applicable privacy regulations and institutional policies.
- Logs and monitoring tools must follow data retention and access control guidelines.

### Export and Distribution

- The software is intended for institutional use and must not be distributed externally without authorization.
- Export of data or system components must comply with institutional governance policies.

### Status in Requirements
Security, deployment, and data protection measures described above are considered operational constraints and mandatory implementation conditions. These are therefore binding requirements for system deployment and maintenance.

---

## 2.5 Summary of Reference Classification

| Information Type                     | Considered System Requirement |
|-------------------------------------|-------------------------------|
| Sample input/output formats          | No (illustrative design references) |
| Background and supporting context   | No (informational) |
| Problem description                 | No (contextual justification) |
| Security and deployment packaging   | Yes (operational constraints) |