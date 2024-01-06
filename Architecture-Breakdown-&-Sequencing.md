# Sequencing
![SequenceDiagram](https://github.com/WaitThatShouldntWork/InferGPT/raw/main/images/SequenceDiagram.png)


# Architecture Breakdown
![ArchitectureOverview](https://github.com/WaitThatShouldntWork/InferGPT/raw/main/images/ArchitectureOverview.png)

## Agents

### Orchestration Agents
#### MasterAgent
This agent is a central coordinating agent, responsible for managing the overall process, including chat interactions, predicting the best next steps, and finding the best agent for executing specific tasks.
The process loops:
- Predict Next Step: For each iteration of the execution loop, MasterAgent starts by making an informed prediction about what the best next step should be.
- Select Best Agent: Based on this prediction, Evo selects a best-fit agent persona.
- Contextualize Chat History: Based on the prediction from step 1 and the agent persona in step 2, the complete chat history is "contextualized" and only the most relevant messages are used for the final evaluation step.
- Evaluate and Execute: A final evaluation step is run to determine what agent function is executed to try and further achieve the user's goal.

The predictBestNextStep (method?) Method will take three parameters:

- messages: An array of ChatMessage objects, representing the conversation history.
- previousAgent: An optional parameter representing the agent that was used in the previous step.
- terminationStr: An optional string used to signal the termination of the process.

####PlannerAgent
The PlannerAgent is involved in planning and project management, with a focus on achieving set goals. It keeps check that it's achieved the criteria for the goals set by the user.

NextBestQuestionFunction
Uses an inference engine (yet to be decided, could be as simple as an property check) that checks for the goal and decides what information it needed before being able to provide recommendations, options, advice or carry out a task.

WorkingMemoryAgent:
The WorkingMemory Agent writes to the working memory:
- conversation context, 
- new web search information
- new user information 

LongTermMemorySynthesiserAgent (LTMSA):
We take inspiration from how the brain stores events using 'Sparse Representation': Individual memories are represented in the brain by small sets of neurons, spread across, rather than in local areas in the hippocampus. In graph terms, this means only storing 'essential' connections and relationships, rather than trying to link every piece of information with everything else, which is what will happen in the working memory.
Our ambition is to represent each key concept or entity in the graph with a limited number of highly relevant connections, avoiding excessive interlinking that could dilute the significance of each connection. How this functions exactly is yet to be worked out.

We're unsure whether few-shot will be enough to achieve 'cleaning up' the graph after a conversation has ended.

ProspectiveAgent: Reads and writes to prospective memory for appointments, dates or events that are due to happen in the future.

### Task Agents

CsvAnalystAgent: This agent is designed to perform various operations on CSV data, such as adding columns, filtering rows, joining by column, ordering columns, sorting by column, summing up column values, and writing files.

DeveloperAgent: This agent seems to be focused on development-related tasks, including reading and writing files, and reading directories. It also has commented-out functions for running Pytest and initializing Poetry, indicating potential capabilities for Python development workflows.

ResearcherAgent: This agent is equipped for conducting web research, scraping text, and handling file operations (reading and writing files, reading directories).

SynthesizerAgent: The SynthesizerAgent is focused on synthesizing or combining information, supported by file reading and writing capabilities.



## Tools

## Neo4j 



Inspired by:

#### Intent prediction
Coming soon

#### Recommendation engine
Required: goals


### Memory Modules

#### Working
When a new conversation starts, a copy of the episodic/semantic graph is made to store conversation, tasks etc. It's also used to infer and carry out most functions below. Once the conversation has finished, the conversation and any actions taken are summarised, and the graph is then restructured and formatted back into long-term memory to be more suitable and efficient (see long-term processing) for later use if new nodes and relationships have been made.

Stores:
Workspace, Tasks, and current conversation chain.

#### Long-term (Episodic & Semantic)
Episodic memory is needed to recall past events – recent or distant. You use episodic memory when you remember personal experiences, such as what you had for lunch or when you attended a family gathering.
Semantic Memory is needed to recall facts.

#### Prospective
Used to remember appointments, dates or events that are due to happen in the future.

#### 

#### Long-term memory ontology
##### Labels & nodes
##### Node properties
* Content
* ContentSource
* LastSourced 

##### Relationships 

##### Relationship properties





More to come!