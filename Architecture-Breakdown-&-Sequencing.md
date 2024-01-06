# Sequencing
![SequenceDiagram](https://github.com/WaitThatShouldntWork/InferGPT/raw/main/images/SequenceDiagram.png)


# Architecture Breakdown
![ArchitectureOverview](https://github.com/WaitThatShouldntWork/InferGPT/raw/main/images/ArchitectureOverview.png)

## Agents

## Tools

## Neo4j 
### Memory Modules

#### Working
When a new conversation starts, a copy of the episodic/semantic graph is made to store conversation, tasks etc. It's also used to infer and carry out most functions below. Once the conversation has finished, the conversation and any actions taken are summarised, and the graph is then restructured and formatted to be more suitable and efficient (see [long-term processing](####Long-term processing) for later use if new nodes and relationships have been made. Once processed, it is turned back into long-term memory.

Use to store:
Workspace, Tasks, and current conversation chain.

#### Long-term (Episodic & Prospective)
Episodic memory is needed to recall past events – recent or distant. You use episodic memory when you remember personal experiences, such as what you had for lunch or when you attended a family gathering.

#### Long-term processing 
You use this to remember the meanings of words or remember facts

Sparse Representation:

In your knowledge graph, you could implement a sparse representation of data, akin to how individual memories are represented by small sets of neurons in the hippocampus. This means only storing essential connections and relationships, rather than trying to link every piece of information with everything else.
You might represent each key concept or entity in your graph with a limited number of connections that are highly relevant, avoiding excessive interlinking that could dilute the significance of each connection.

#### 

More to come!