# 1. Initial Figma UI Mockup For IntelliMock

![image](https://github.com/user-attachments/assets/c3a0a9e3-fa5a-4999-8c2e-2730c82d1252)

This UI mockup was made during the early design phase to help plan how the app should look and flow before building it. It gave the chance to test out ideas, make sure everything made sense for users, and keep things simple and clear. Working with a rough version helped quickly tweak layouts or features. It also made it easier to spot any confusing parts early. Overall, it saved time later and made the final product more user friendly. 

[Link to Figma](https://www.figma.com/design/XJs3YFF7C1rIk5Z0BcgKTD/Untitled?node-id=0-1&t=f18MRBQSfhv5nsHs-1)


# 2. MongoDB Schema Diagram

<img width="770" height="634" alt="image" src="https://github.com/user-attachments/assets/7257abcc-9eae-4b66-8f90-f44186afa43a" />


# 3. Initial Backend Architecture and Design Plan

During the early development phase of IntelliMock, the backend architecture was carefully planned to support key functionalities such as user authentication, chat session management, AI-driven conversations, and review generation. Our backend was built using Spring Boot, and structured using standard layers for clean separation of concerns: Controller, Service, and Repository.

Layered Backend Structure

	•	Controllers (/controllers): Handle API endpoints, accept HTTP requests, and delegate logic to service classes.
	•	Services (/services): Contain core business logic such as generating AI responses, creating/deleting chat sessions, and managing user sessions.
	•	Repositories (/repositories): Interface with MongoDB collections for persisting Chat, Message, User, Summary, and Review documents using Spring Data MongoDB.

This layered approach made our backend logic modular and testable. Each component had a single responsibility, reducing coupling and making future development more maintainable.

# 4. RAG Design and Prompt Engineering for AI Interview Flow
In the backend, a simplified form of Retrieval-Augmented Generation (RAG) was implemented to enrich prompts for our AI interviewer. While traditional RAG uses vector databases and semantic search, our system instead injects structured contextual fields directly into the prompt template before sending it to the LLM via LangChain4j.

This method gave full control over what information the LLM receives, and helped produce highly personalised and context-aware interview conversations.


## Why the project Injected Specific Fields into the Prompt
Each injected field serves a clear purpose in improving AI relevance and realism:
| Field               | Purpose                                                                 |
|--------------------|-------------------------------------------------------------------------|
| `cv`               | Captures the candidate's background, experiences, and technical skills. Used to tailor follow-up questions. |
| `jobDescription`   | Tells the AI what the candidate is applying for. Ensures responses stay aligned to role-specific criteria. |
| `companyContext`   | Gives the AI a sense of company culture and domain. Used to craft realistic and brand-aligned responses. |
| `jobTitle`         | Reinforces the position being discussed to avoid generic interview questions. |
| `companyName`      | Injected to personalise the AI's tone and make responses feel authentic. |
| `previousMessages` | Allows the AI to remain consistent and avoid repeating questions. Also helps assess candidate behaviour. |
| `message.getMessage()` | The most recent user input—ensures AI’s reply is grounded in the actual conversation. |

This structured context injection lets the LLM behave like a real interviewer who has done their prep work: they know who the candidate is, the job they’re hiring for, and the company culture they represent.

## Prompt Structure Strategy.

	•	Forcing the AI to maintain a persona (e.g., hiring manager).
	•	Enforcing professional tone and avoiding metadata.
	•	Defining an exit condition (e.g., “end the interview if the candidate gives 2+ nonsense replies”).
	•	Summarising or steering based on chat history.


# 5. JWT and OAuth flow
<img width="868" height="507" alt="image" src="https://github.com/user-attachments/assets/517f3b7a-ce2b-4830-b694-d48b03822dc0" />


# 6. Final backend/frontend architecture

## frontend UML diagram
<img width="734" height="649" alt="image" src="https://github.com/user-attachments/assets/786f1651-498b-4faa-9440-8328513f81df" />

## backend UML diagram
<img width="859" height="641" alt="image" src="https://github.com/user-attachments/assets/2778b3e7-7a29-4c6b-9c8c-1d84f31812e6" />

