# Product Requirement Document for InferGPT
## 1. Purpose
The purpose of this document is to outline the product requirements for InferGPT, a personalized AI agent designed to understand and predict users' needs effectively, facilitating deep personal interactions, goal setting, task execution, and personalized recommendations.

## 2. Product Overview
InferGPT aims to be an AI that personalizes interactions based on the user's specific data, facilitating a seamless and intuitive experience. See repo readme and home wiki for more details.

See: [graph ontology example](https://github.com/WaitThatShouldntWork/InferGPT/raw/main/images/OntologyExample.png)

and especially [voyager](https://arxiv.org/pdf/2305.16291.pdf) paper for how InferGPT can learn new skills in unfamiliar domains.

## 3. Target Demographic & Sector
Initially start as a Financial assistant to keep the scope narrow, but keep in mind our approach should then work for any direction the user wishes to send InferGPT and therefore be general. 

### User story map
User story map to be completed such as [example](https://clickup.com/resources/software-teams/how-to-map-a-user-story)

### Test Hypothesis: 
**To be completed.**

## 4. Onboarding
Get up to speed with current research and agent designs (in order of priority & insight):
* [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT)
* [Voyager](https://arxiv.org/pdf/2305.16291.pdf)
* [Movie Agent](https://github.com/tomasonjo/llm-movieagent)
* [MemGPT](https://research.memgpt.ai/)
* [LangGraph Multi-carlo Tree search](https://github.com/langchain-ai/langgraph/blob/main/examples/lats/lats.ipynb)
* [Knowledge graph RAG](https://www.youtube.com/watch?v=bRD09ndyJNs&list=PL9Hl4pk2FsvX-5QPvwChB-ni_mFF97rCE&index=21&pp=iAQB)
* [Evo Ninja ](https://github.com/polywrap/evo.ninja/tree/dev)

More of the same & agent frameworks:

* [Langchain](https://www.langchain.com/langchain)
* [LangGraph and Multi Agents](https://github.com/langchain-ai/langgraph/blob/main/examples/multi_agent/hierarchical_agent_teams.ipynb)
* [CrewAI](https://github.com/joaomdmoura/crewAI)
* [AutoGen](https://github.com/microsoft/autogen)
* [GPT Engineer](https://github.com/gpt-engineer-org/gpt-engineer)

Recommend guides to get hands on & learn:
* [build your own genai app](https://neo4j.com/developer-blog/genai-app-how-to-build/)
* [Neo4j chatbot](https://github.com/neo4j-graphacademy/llm-chatbot-python)

## 5. Features and User Stories

### a. Data Ingestion
**User Story:** As a user, I want the AI to access my data from various sources so that it can understand me better.

**Task:** Enable InferGPT to pull data from local folders

**Inspiration:**
[AutoGen](https://github.com/microsoft/autogen)

**Task:** Create an onboarding conversation flow that gathers some high-level info about the user. e.g "What would you like me to know about you first, or I can help you set a goal and go from there?" 

**Task:** Develop a secure API integration framework to pull data from designated data sources.

**Task:** Implement user permission protocols for data access.

### b. Conversational Inference

**User Story:** As a user, I want to be able to easily from various sources so that they can understand me better.
**Task:** Create front end 

**Inspiration:**
* [ChatGPT rip off](https://github.com/mckaywrigley/chatbot-ui)
* Streamlit 
* Gradio

**Task:** Front end should have the ability to type messages & select model usage.

**Task:** The front end should display what it's thinking, what phase of action it's at, and how many questions it needs to ask before it's confident in its response/task and source of information.

**Inspiration:**:
* [Movie Agent](https://github.com/tomasonjo/llm-movieagent)
* [Evo Ninja ](https://github.com/polywrap/evo.ninja/tree/dev)

**Task:** Create a feedback loop to refine AI's understanding based on user interactions.

### c. Multi-Agents & architecture
User Story: As a user, I want the AI to perform complex tasks on my behalf and be personalised to my situation.

**Task:** Explore and decide on agent frameworks:

**Inspiration**
* [LangGraph](https://github.com/langchain-ai/langgraph/blob/main/examples/multi_agent/hierarchical_agent_teams.ipynb)
* [Microsoft Semantic Kernal SDK](https://github.com/microsoft/semantic-kernel)
* [Crew AI](https://github.com/joaomdmoura/crewAI)
* [Custom like Evo Ninja](https://github.com/polywrap/evo.ninja/tree/dev)

**Task** stream chain of thought to terminal

**Task:** Create Director Agent

**Inspiration**
* [Evo Ninja](https://github.com/polywrap/evo.ninja/tree/dev)

**Tools**
* Automatic Curriculum
* Canvas

**Task:** Create Planner Agent

**Tools** 
* Next best question

**Task:** Create Memory Agent

**Inspiration** 
[Text to Cypher](https://github.com/easwee/text2cypher)

### d. Neo4j Knowledge graph

**User Story:** As an AI, to be able to infer the next best question, personalise, and remember conversations and other functions, I'll need a memory.

**Task:** Create a knowledge graph that stores and processes personal user data.
**Task:** Support text to cypher llm that can manage ontology, database and read/write to store.
**Task:** Support goal setting with tracking and reminders.
**Task:** Support next best question inference

**Task:** Create Data Agent

**Task:** Create Synthiser Agent

**Inspiration**
[Evo Ninja](https://github.com/polywrap/evo.ninja/tree/dev)
[AutoGen](https://github.com/microsoft/autogen/tree/main)

**Task:** Create Skill library & self verify
**AI User Story:** As an AI, I need to be able to adapt to unseen situations. This will require creating a new custom agent, tool or skill to achieve my task.
[Voyager](https://arxiv.org/pdf/2305.16291.pdf)

**Task:** Create Automatic Curriculum
**AI User Story:** As an AI, I need a progressive increase in difficulty to enable a manageable learning process, so I should provide myself with a steady stream of new tasks and challenges to achieve a given task or goal.
[Voyager](https://arxiv.org/pdf/2305.16291.pdf)

### e. Task Execution
**User Story:** As a user, I want the AI to perform tasks on my behalf.

**Task:** Build a task management Canvas that the AI can use to execute user commands.

**Inspiration**: 
* Evo Ninja
* AutoGen
* CrewAI

**Task:** Create a reporting system for task outcomes.

### f. Next Best Question
**User Story:** As a user, I want the AI to be very clear on my intent and if in doubt, ask questions to check understanding before responding with an answer or carrying out a task. 

**Task:** Design an inference engine that utilizes the knowledge graph for deep understanding.

## 6. Acceptance Criteria
The AI should be able to:
* have a JSON list of agents that can be switched on and off (fed into director agent) 
* clarify intent or task within a reasonable amount of questions (# to be defined - estimated 3 to 10)
* ingest data from approved sources with user consent.
* Maintain a conversational context and recall previous interactions.
* perform designated tasks as instructed by the user.
* create new agents and skills if tasked to action in an area it's unfamiliar with
* Use APIs or local LLMs
* The AI should be able to compete and be benched on public AI agent benchmarks 

## 7. Benchmarking
* [AutoGPT Benchmark](https://github.com/Significant-Gravitas/AutoGPT/tree/master/benchmark)
* [Agent Board](https://github.com/hkust-nlp/AgentBoard)
* Strech goal: reach #1 on the AutoGPT/GAIA benchmark!
* Outrageous goal: pass financial advisor exams?

**Other benchmarks to consider:**
[GAIA](https://arxiv.org/abs/2311.12983)

## 8. Dependencies
* Data Privacy Laws and Regulations
* Third-Party Data Source APIs
* Open AI / Hardware / Cloud requirements for running LLMs
* Neo4j Desktop or cloud

## 9. Out of Scope
* Any data source integrations without user consent
* Actions beyond the agreed-upon user permissions

## 10. Risks
* Data breaches and privacy concerns
* User reliance on AI for decision-making
* It becomes ASI /s

## 11. Future Enhancements
* [Dynamic user interface:](https://x.com/steventey/status/1763702388559339856?s=20)
* Local models / Ollama
* QLoRa and [Self-learning LLMs](https://arxiv.org/pdf/2401.10020.pdf) when quartermaster creates new agent
* Expansion of data sources
* Predictive Needs / Forecast intent
* Recommend Actions
* Security: Ensure all data is encrypted and handled according to privacy laws.
* Scalability: Design the system to handle an increasing amount of user data and interactions.
* Performance: Optimize response times for real-time interaction.
* [Self Rewarding Language Models](https://arxiv.org/html/2401.10020v1)
* Multi-agent performance [AI Agents is all you need](https://www.linkedin.com/feed/update/urn:li:activity:7161697771463380993?updateEntityUrn=urn%3Ali%3Afs_updateV2%3A%28urn%3Ali%3Aactivity%3A7161697771463380993%2CFEED_DETAIL%2CEMPTY%2CDEFAULT%2Cfalse%29&lipi=urn%3Ali%3Apage%3Ad_flagship3_profile_view_base%3BTUwCGdzZQ5SQXuq3YzxIHQ%3D%3D)

### 11a. The case for for allowing AI to make mistakes & to be treated like colleagues - ramblings
Pointing to Michaels point, building a perfectly robust system is impossible. (using the "3 tescos example"). In that instance, companies need to change their mindset that it's ok for the AI to come back to the user with uncertainty. "Which one of these 3 transactions is it?" - as this is what a human would do. Instead at the moment, especially in software engineering, we say to ourselves: "it would be an error to return all 3, so we cant do it". Additionally, in human enviroments, new staff undergo training and are expected to make mistakes, if allow the same room for AI, only on the condition that it can improve itself, this will be the path to generally capable systems. Sure we do this today, but usually through extensive engineer and testing and once done, the AI isn't given scope to adapt hereon. (The reason for this is simple - systems haven't been capable of such a thing, even viably, until now!) 

The system therefore needs the ability to fail, get given feedback, iterate and improve. To achieve this, the system will need:
* quartermaster
* access to its OWN code.
* long term & contextual memory

### 11b. Teach it the skills it needs
https://github.com/OpenInterpreter/open-interpreter/blob/main/interpreter/core/computer/skills/skills.py
