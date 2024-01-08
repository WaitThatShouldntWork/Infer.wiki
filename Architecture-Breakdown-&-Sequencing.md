## Agents

### Orchestration Agents
#### MasterAgent
Inspired by the delocalised processing of the human brain: this agent is a central coordinating agent, responsible for managing the overall process, including chat interactions, predicting the best next steps, and finding the best agent for executing specific tasks.

The process loops:
- **Predict Next Step:** For each iteration of the execution loop, MasterAgent starts by making an informed prediction about what the best next step should be. The predictBestNextStep method will take three parameters:

1) messages: An array of ChatMessage objects from working memory, representing the conversation history.
2) previousAgent: An optional parameter representing the agent that was used in the previous step.
3) terminationStr: An optional string used to signal the termination of the process.

- **Select Best Agent:** Based on this prediction, MasterAgent selects a best-fit agent persona.

- **Contextualize Chat History:** Based on the prediction from step 1 and the agent persona in step 2, the complete chat history is "contextualized" and only the most relevant messages are used for the final evaluation step.

- **Evaluate and Execute:** A final evaluation step is run to determine what agent function is executed to try and further achieve the user's goal.

#### PlannerAgent
The PlannerAgent, inspired by the prefrontal cortex is involved in planning and project management, with a focus on achieving set goals. It keeps checking that it's achieved the criteria for the goals set by the user.

The process loops:
- **GoalRequired** Is a goal required to be set to answer the question and if so 
- **GoalCheck**Does the user have clear goals that relate to the question in mind?
- **ContextCheck** Do I need any further context to answer this question?
- **IfContextMissing** Calls QuestionGeneratorAgent to find missing context and generate actions or questions needed
- **IfNotContextMissing** Either carries out the task with TaskAgent or Call WorkingMemoryAgent and pull appropriate guidance or information

#### QuestionGeneratorAgent
Calls the NextBestQuestion function in Neo4j which infers on missing information needed from the graph and generates a list of questions to be answered. Pushes quantity to the front end and also tells the user how many questions need to be asked.

#### WorkingMemoryAgent:
The WorkingMemory Agent Reads and Writes to the working memory:
- conversation context
- new web search information
- new user information

#### LongTermMemorySynthesiserAgent (LTMSA):
We take inspiration from how the brain stores events using 'Sparse Representation': Individual memories are represented in the brain by small sets of neurons, spread across, rather than in local areas in the hippocampus. In graph terms, this means only storing 'essential' connections and relationships, rather than trying to link every piece of information with everything else, which is what will happen in the working memory.
Our ambition is to represent each key concept or entity in the graph with a limited number of highly relevant connections, avoiding excessive interlinking that could dilute the significance of each connection. How this functions exactly is yet to be worked out.

We're unsure whether few-shot will be enough to achieve 'cleaning up' the graph after a conversation has ended.

ProspectiveAgent: Reads and writes to prospective memory for appointments, dates or events that are due to happen in the future.

### Task Agents

CsvAnalystAgent: This agent is designed to perform various operations on CSV data, such as adding columns, filtering rows, joining by column, ordering columns, sorting by column, summing up column values, and writing files.

DeveloperAgent: This agent seems to be focused on development-related tasks, including reading and writing files, and reading directories. It also has commented-out functions for running Pytest and initializing Poetry, indicating potential capabilities for Python development workflows.

ResearcherAgent: This agent is equipped for conducting web research, scraping text, and handling file operations (reading and writing files, reading directories).

SynthesizerAgent: The SynthesizerAgent is focused on synthesizing or combining information, supported by file reading and writing capabilities.

## Neo4j 

### Data Science

#### Intent prediction
Coming soon

#### Recommendation engine
Coming Soon

#### NextBestQuestion
Uses an inference engine (yet to be decided, could be as simple as a property check) that checks for the goal and decides what information is needed before being able to provide recommendations, options, advice or carry out a task.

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

# Out of date diagrams:
# Sequencing
![SequenceDiagram](https://github.com/WaitThatShouldntWork/InferGPT/raw/main/images/SequenceDiagram.png)

# Architecture Breakdown
![ArchitectureOverview](https://github.com/WaitThatShouldntWork/InferGPT/raw/main/images/ArchitectureOverview.png)