# Product Requirement Document for InferGPT
## 1. Purpose
The purpose of this document is to outline the product requirements for InferGPT, a personalized AI agent designed to understand and predict users' needs effectively, facilitating deep personal interactions, goal setting, task execution, and personalized recommendations.

## 2. Product Overview
InferGPT aims to be an AI that personalizes interactions based on the user's specific data, facilitating a seamless and intuitive experience without requiring explicit user input for every interaction.

## 3. Target Demographic & Sector
Essentially start as a Financial assistant initially to keep the scope narrow, but keep in mind this should grow to be general. 
See graph ontology example: {Example}

## 4. Onboarding
Get up to speed with current research and agent designs:
AutoGPT
Autogen
Voyager
GPT Engineer
LangChain
LangGraph & MultiAgents
CrewAI
LLM movie agent

## 5. Features and User Stories

### a. Data Ingestion
**User Story:** As a user, I want the AI to access my data from various sources so that it can understand me better.

**Task:** Enable InferGPT to pull data from local folders

**Inspiration:**:
https://github.com/microsoft/autogen

**Task:** Create an onboarding conversation flow that gathers some high-level info about the user. e.g "What would you like me to know about you first, or I can help you set a goal and go from there?" 

**Task:** Develop a secure API integration framework to pull data from designated data sources.

**Task:** Implement user permission protocols for data access.

### b. Conversational Inference
User Story: As a user, I want to be able to easily from various sources so that they can understand me better.
**Task:** Create a front end 

#### Task: Front end should have the ability to type messages & select model usage.

**Inspiration:**:
* [ChatGPT rip off](https://github.com/mckaywrigley/chatbot-ui)
* Streamlit 
* Gradio

**Task:** The front end should display what it's thinking, what phase of action it's at, and how many questions it needs to ask before its confident in its response/task and source of information.

**Inspiration:**:
* [Movie Agent](https://github.com/tomasonjo/llm-movieagent)
* [Evo Ninja ](https://github.com/polywrap/evo.ninja/tree/dev)

**Task:** Create a feedback loop to refine AI's understanding based on user interactions.

### b. Multi-Agents & architecture
User Story: As a user, I want the AI to perform complex tasks on my behalf and be personalised to my situation.

**Task:** Explore and decide on agent frameworks:

**Inspiration**
[LangGraph](https://github.com/langchain-ai/langgraph/blob/main/examples/multi_agent/hierarchical_agent_teams.ipynb)
[Microsoft Semantic Kernal SDK](https://github.com/microsoft/semantic-kernel)
[Crew AI](https://github.com/joaomdmoura/crewAI)

**Task:** Create Master Agent
** Inspiration **
[Evo Ninja](https://github.com/polywrap/evo.ninja/tree/dev)

**Task:** Create Planner Agent

**Task:** Create Memory Agent
** Inspiration ** 
[Text to Cypher](https://github.com/easwee/text2cypher)

**Task:** Create Data Agent

**Task:** Create Synthiser Agent
** Inspiration **
[Evo Ninja](https://github.com/polywrap/evo.ninja/tree/dev)
[AutoGen](https://github.com/microsoft/autogen/tree/main)

**Task:** Create Skill library & self verify
AI User Story: As an AI, I need to be able to adapt to unseen situations. This will require creating a new custom agent, tool or skill to achieve my task.
[Voyager](https://arxiv.org/pdf/2305.16291.pdf)

**Task:** Create Automatic Curriculum
AI User Story: As an AI, I need a progressive increase in difficulty to enable a manageable learning process, so I should provide myself with a steady stream of new tasks and challenges to achieve given task or goal.
[Voyager](https://arxiv.org/pdf/2305.16291.pdf)

### d. Task Execution
User Story: As a user, I want the AI to perform tasks on my behalf.

**Task:** Build a task management Canvas that the AI can use to execute user commands.
**Inspiration**: 
* Evo Ninja
* AutoGen
* CrewAI

**Task:** Create a reporting system for task outcomes.

### f. Next Best Question
User Story: As a user, I want the AI to be very clear on my intent and if in doubt, ask questions to check understanding before responding with an answer or carrying out a task. 

Task: Create a knowledge graph that stores and processes personal user data.

Task: Design an inference engine that utilizes the knowledge graph for deep understanding.

###5. Acceptance Criteria
The AI should ask for a reasonable amount
The AI must be able to ingest data from approved sources with user consent.
The AI should maintain a conversational context and recall previous interactions.
The AI should be able to perform designated tasks as instructed by the user.

### Benchmarking
[AutoGPT Benchmark](https://github.com/Significant-Gravitas/AutoGPT/tree/master/benchmark)
[Agent Board](https://github.com/hkust-nlp/AgentBoard)

6. Dependencies
* Data Privacy Laws and Regulations
* Third-Party Data Source APIs
* Open AI / Hardware/Server requirements for running LLMs
* Neo4j Desktop or cloud

7. Out of Scope
* Any data source integrations without user consent****
* Actions beyond the agreed-upon user permissions****

8. Risks
* Data breaches and privacy concerns
* User reliance on AI for decision-making

9. Future Enhancements
* Expansion of data sources
* Predictive Needs Analysis
* The system should support goal setting with tracking and reminders.
* Security: Ensure all data is encrypted and handled according to privacy laws.
* Scalability: Design the system to handle an increasing amount of user data and interactions.
* Performance: Optimize response times for real-time interaction.
* [Self Rewarding Language Models](https://arxiv.org/html/2401.10020v1)
* Multi-agent performance [AI Agents is all you need](https://www.linkedin.com/feed/update/urn:li:activity:7161697771463380993?updateEntityUrn=urn%3Ali%3Afs_updateV2%3A%28urn%3Ali%3Aactivity%3A7161697771463380993%2CFEED_DETAIL%2CEMPTY%2CDEFAULT%2Cfalse%29&lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base%3BTUwCGdzZQ5SQXuq3YzxIHQ%3D%3D)
