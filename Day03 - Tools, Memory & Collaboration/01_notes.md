# Day 3 — Tools, Memory & Collaboration

## Learning Objectives

| # | Learning Objective | Description |
|---|--------------------|-------------|
| 1 | Use Tools with Agents | Learn how to equip agents with tools to extend their capabilities |
| 2 | Create Custom Tools | Understand how to build custom tools for specific use cases |
| 3 | Implement Agent Memory | Learn about short-term and long-term memory in CrewAI |
| 4 | Enable Agent Collaboration | Understand how agents share information and collaborate |
| 5 | Manage Context Sharing | Learn how to pass context effectively between agents |

---

## Note 1: Using Tools with CrewAI Agents

### 1. Introduction

**Tools** are functions that agents can use to interact with the world beyond just language. Think of tools as superpowers for your agents—they can search the web, read files, call APIs, perform calculations, and much more.

Without tools, agents are limited to what they "know" from their training. With tools, agents can:
- Access real-time information
- Perform actions (send emails, create files, etc.)
- Interact with external systems
- Extend their capabilities dynamically

Benefits:
- **Extended Capabilities**: Agents can do more than just generate text
- **Real-World Integration**: Connect agents to actual systems and data
- **Specialization**: Different agents can have different tools
- **Efficiency**: Tools can automate repetitive tasks

### 2. Deep-Dive Explanation

#### What Are Tools?

Tools are Python functions that agents can call. They:
- Take inputs (parameters)
- Perform actions or computations
- Return outputs (results)
- Can interact with external systems

**Basic Tool Structure:**
```python
def my_tool(input_param):
    # Do something
    result = perform_action(input_param)
    return result
```

#### Built-in Tools vs Custom Tools

**Built-in Tools** (provided by CrewAI):
- `SerperDevTool`: Web search
- `FileReadTool`: Read files
- `FileWriteTool`: Write files
- `DirectoryReadTool`: List directory contents
- And more...

**Custom Tools** (you create):
- Specific to your use case
- Integrate with your systems
- Perform domain-specific actions

#### How Agents Use Tools

When an agent needs to use a tool:
1. Agent receives a task
2. Agent decides it needs information/action
3. Agent calls appropriate tool
4. Tool executes and returns result
5. Agent uses result to complete task

**Example Flow:**
```
Task: "Research latest AI trends"
  ↓
Agent: "I need to search the web"
  ↓
Tool: SerperDevTool("AI trends 2024")
  ↓
Result: [Search results...]
  ↓
Agent: Uses results to complete research
```

### 3. Instructor Examples

#### Example 1: Agent with Built-in Tool

```python
from crewai import Agent, Task, Crew
from crewai_tools import SerperDevTool

# Create a tool
search_tool = SerperDevTool()

# Create agent with tool
researcher = Agent(
    role='Research Specialist',
    goal='Find accurate information using web search',
    backstory='You are an expert researcher...',
    tools=[search_tool],  # Agent can use this tool
    verbose=True
)

# Create task
research_task = Task(
    description='Research the latest developments in quantum computing',
    agent=researcher,
    expected_output='Research summary with sources'
)

# Create crew
crew = Crew(
    agents=[researcher],
    tasks=[research_task]
)

result = crew.kickoff()
```

Execution flow:
1. Agent receives research task
2. Agent decides it needs current information
3. Agent calls `search_tool` with query
4. Tool searches the web and returns results
5. Agent uses search results to complete research
6. Agent returns comprehensive research summary

#### Example 2: Multiple Tools for One Agent

```python
from crewai import Agent
from crewai_tools import SerperDevTool, FileReadTool, FileWriteTool

# Create multiple tools
search_tool = SerperDevTool()
read_tool = FileReadTool()
write_tool = FileWriteTool()

# Agent with multiple tools
researcher = Agent(
    role='Research Analyst',
    goal='Research topics and save findings',
    backstory='You are a research analyst...',
    tools=[search_tool, read_tool, write_tool],  # Multiple tools
    verbose=True
)

# This agent can:
# - Search the web (search_tool)
# - Read files (read_tool)
# - Write files (write_tool)
```

Execution flow:
- Agent can choose which tool to use based on the task
- For research: uses `search_tool`
- For reading existing data: uses `read_tool`
- For saving results: uses `write_tool`
- Agent decides autonomously which tool fits the situation

#### Example 3: Different Tools for Different Agents

```python
from crewai import Agent
from crewai_tools import SerperDevTool, FileReadTool

search_tool = SerperDevTool()
read_tool = FileReadTool()

# Researcher has search tool
researcher = Agent(
    role='Researcher',
    goal='Find information',
    backstory='...',
    tools=[search_tool]  # Only search
)

# Analyst has file reading tool
analyst = Agent(
    role='Data Analyst',
    goal='Analyze data from files',
    backstory='...',
    tools=[read_tool]  # Only file reading
)

# Each agent has tools matching their role
```

Execution flow:
- Researcher uses search tool to find information
- Analyst uses file tool to read data files
- Tools are specialized per agent role
- Prevents agents from doing things outside their expertise

#### Example 4: Custom Tool Creation

```python
from crewai_tools import tool
import requests

@tool("Weather Checker")
def check_weather(city: str) -> str:
    """Check the current weather for a given city.
    
    Args:
        city: The name of the city to check weather for
        
    Returns:
        A string with the current weather information
    """
    # Example API call (replace with actual API)
    # response = requests.get(f"https://api.weather.com/{city}")
    # return response.json()
    
    # For demo purposes:
    return f"The weather in {city} is sunny, 72°F"

# Use custom tool
weather_agent = Agent(
    role='Weather Reporter',
    goal='Provide accurate weather information',
    backstory='...',
    tools=[check_weather],  # Custom tool
    verbose=True
)
```

Execution flow:
- Custom tool is created with `@tool` decorator
- Tool has a name, description, and function
- Agent can call this tool like any other
- Tool executes custom logic and returns result
- Agent uses the result in its task

### 4. Mini Summary

**Key Takeaways:**
1. **Tools extend agent capabilities** beyond just text generation
2. **Built-in tools** provide common functionality (search, file I/O)
3. **Custom tools** let you integrate with your specific systems
4. **Agents choose tools autonomously** based on task needs
5. **Different agents can have different tools** for specialization

---

## Note 2: Memory in CrewAI

### 1. Introduction

**Memory** allows agents to remember information across conversations and tasks. Just like humans, agents need memory to:
- Remember previous interactions
- Build on past work
- Maintain context across sessions
- Learn from experience

CrewAI supports two types of memory:
- **Short-term memory**: Context within a single crew execution
- **Long-term memory**: Persistent memory across multiple sessions

Benefits:
- **Context Continuity**: Agents remember what happened before
- **Efficiency**: Don't repeat work already done
- **Learning**: Agents improve over time
- **Collaboration**: Agents can reference past interactions

### 2. Deep-Dive Explanation

#### Short-Term Memory

**Short-term memory** is the context that flows through a single crew execution:
- Task outputs become context for subsequent tasks
- Agents can reference previous task results
- Memory exists only during crew execution
- Cleared when crew finishes

**How it works:**
```
Task 1 → Output stored in memory
Task 2 → Can access Task 1 output
Task 3 → Can access Task 1 & Task 2 outputs
```

#### Long-Term Memory

**Long-term memory** persists across multiple crew executions:
- Stored in a database or vector store
- Agents can recall past conversations
- Builds knowledge over time
- Survives crew restarts

**Use cases:**
- Remembering user preferences
- Learning from past mistakes
- Building knowledge base
- Maintaining conversation history

#### Memory Implementation

CrewAI uses **vector stores** for long-term memory:
- Information is embedded as vectors
- Similar information is retrieved together
- Enables semantic search
- Efficient storage and retrieval

### 3. Instructor Examples

#### Example 1: Short-Term Memory (Task Context)

```python
from crewai import Agent, Task, Crew

researcher = Agent(role='Researcher', ...)
writer = Agent(role='Writer', ...)

# Task 1: Research
research_task = Task(
    description='Research Python best practices',
    agent=researcher,
    expected_output='Research summary'
)

# Task 2: Write (remembers research)
write_task = Task(
    description='Write article based on research',
    agent=writer,
    context=[research_task],  # Short-term memory: uses research output
    expected_output='Article'
)

crew = Crew(
    agents=[researcher, writer],
    tasks=[research_task, write_task]
)

result = crew.kickoff()
# Writer agent "remembers" research results through context
```

Execution flow:
1. `research_task` executes and produces output
2. Output is stored in crew's short-term memory
3. `write_task` receives research output as context
4. Writer agent uses this context (memory) to write article
5. Memory is cleared when crew finishes

#### Example 2: Explicit Memory Passing

```python
from crewai import Agent, Task, Crew

analyst = Agent(role='Analyst', ...)
writer = Agent(role='Writer', ...)

task1 = Task(description='Analyze data', agent=analyst)
task2 = Task(description='Write report', agent=writer)
task3 = Task(description='Create summary', agent=writer)

# Task 3 can access both task1 and task2 outputs
task3.context = [task1, task2]  # Explicit memory

crew = Crew(
    agents=[analyst, writer],
    tasks=[task1, task2, task3]
)
```

Execution flow:
- `task3` explicitly receives context from both `task1` and `task2`
- Writer agent has access to both analyses
- Can combine information from multiple sources
- Memory is explicitly managed through context

#### Example 3: Long-Term Memory Setup

```python
from crewai import Agent, Crew
from crewai.memory import Memory
from langchain.vectorstores import Chroma
from langchain.embeddings import OpenAIEmbeddings

# Setup vector store for long-term memory
vector_store = Chroma(
    collection_name="crew_memory",
    embedding_function=OpenAIEmbeddings()
)

# Create memory
memory = Memory(vector_store=vector_store)

# Agent with long-term memory
agent = Agent(
    role='Assistant',
    goal='Help users with their questions',
    backstory='...',
    memory=True  # Enable long-term memory
)

crew = Crew(
    agents=[agent],
    memory=memory  # Crew-level memory
)
```

Execution flow:
- Vector store is created for persistent storage
- Memory is enabled at agent and crew level
- Agent interactions are stored in vector store
- Future interactions can retrieve past context
- Memory persists across crew executions

#### Example 4: Memory in Multi-Agent Collaboration

```python
from crewai import Agent, Task, Crew

# Agents with memory awareness
researcher = Agent(
    role='Researcher',
    goal='Research topics',
    backstory='...',
    memory=True  # Can remember past research
)

writer = Agent(
    role='Writer',
    goal='Write content',
    backstory='...',
    memory=True  # Can remember past writing
)

# Tasks that build on memory
task1 = Task(description='Research topic A', agent=researcher)
task2 = Task(description='Research topic B', agent=researcher)
task3 = Task(description='Write about both topics', agent=writer, 
             context=[task1, task2])

crew = Crew(
    agents=[researcher, writer],
    tasks=[task1, task2, task3],
    memory=True  # Crew-level memory
)

# First execution: learns about topics A and B
result1 = crew.kickoff()

# Second execution: can reference previous research
result2 = crew.kickoff(inputs={'topic': 'topic C'})
# Writer can remember topics A and B from before
```

Execution flow:
- First execution: Research and writing stored in memory
- Second execution: Agents can recall previous topics
- Writer can reference past research when writing about topic C
- Memory enables continuity across sessions

### 4. Mini Summary

**Key Takeaways:**
1. **Short-term memory** flows through task context within one execution
2. **Long-term memory** persists across multiple sessions using vector stores
3. **Context parameter** enables explicit memory passing between tasks
4. **Memory=True** enables persistent memory for agents and crews
5. **Memory enables** continuity, learning, and better collaboration

---

## Note 3: Agent Collaboration & Information Sharing

### 1. Introduction

In multi-agent systems, **collaboration** is how agents work together to achieve common goals. Effective collaboration requires:
- **Information sharing**: Agents pass data to each other
- **Context awareness**: Agents understand what others have done
- **Coordination**: Agents work in harmony, not conflict
- **Complementary skills**: Each agent contributes unique value

Benefits:
- **Better outcomes**: Collaboration produces better results than individual work
- **Efficiency**: Agents build on each other's work
- **Quality**: Multiple perspectives improve output
- **Scalability**: Easy to add more agents to the collaboration

### 2. Deep-Dive Explanation

#### How Agents Collaborate

Agents collaborate through:
1. **Task Dependencies**: Tasks depend on outputs from other tasks
2. **Context Passing**: Information flows from one agent to another
3. **Shared Memory**: Agents access common knowledge base
4. **Coordination**: Process type determines collaboration pattern

#### Collaboration Patterns

**Pattern 1: Sequential Collaboration**
```
Agent A → Agent B → Agent C
```
- Linear flow
- Each agent builds on previous
- Simple and predictable

**Pattern 2: Parallel Collaboration**
```
    Agent A
      ↓
Agent B → Agent C
      ↓
    Agent D
```
- Multiple agents work simultaneously
- Results combined later
- Faster execution

**Pattern 3: Hierarchical Collaboration**
```
      Manager
    /    |    \
Agent A Agent B Agent C
```
- Manager coordinates
- Workers execute
- Manager combines results

#### Information Sharing Mechanisms

**1. Task Context**
- Explicit passing through `context=[task]`
- Most common method
- Clear and predictable

**2. Shared Memory**
- Agents access same memory store
- Implicit sharing
- Persistent across sessions

**3. Crew-Level State**
- Shared state at crew level
- All agents can access
- Managed by crew

### 3. Instructor Examples

#### Example 1: Basic Information Sharing

```python
from crewai import Agent, Task, Crew

researcher = Agent(role='Researcher', ...)
writer = Agent(role='Writer', ...)
editor = Agent(role='Editor', ...)

# Research shares info with writer
research_task = Task(
    description='Research topic',
    agent=researcher
)

# Writer receives research info
write_task = Task(
    description='Write article',
    agent=writer,
    context=[research_task]  # Information sharing
)

# Editor receives article info
edit_task = Task(
    description='Edit article',
    agent=editor,
    context=[write_task]  # Information sharing
)

crew = Crew(
    agents=[researcher, writer, editor],
    tasks=[research_task, write_task, edit_task]
)
```

Execution flow:
1. Researcher completes research → output stored
2. Writer receives research output → uses it to write
3. Editor receives article → uses it to edit
4. Information flows: Research → Writing → Editing
5. Each agent builds on previous agent's work

#### Example 2: Multi-Source Information Sharing

```python
from crewai import Agent, Task, Crew

researcher1 = Agent(role='Tech Researcher', ...)
researcher2 = Agent(role='Market Researcher', ...)
analyst = Agent(role='Analyst', ...)

# Two parallel research tasks
tech_research = Task(
    description='Research technical aspects',
    agent=researcher1
)

market_research = Task(
    description='Research market trends',
    agent=researcher2
)

# Analyst receives info from both researchers
analysis_task = Task(
    description='Analyze both research findings',
    agent=analyst,
    context=[tech_research, market_research]  # Multiple sources
)

crew = Crew(
    agents=[researcher1, researcher2, analyst],
    tasks=[tech_research, market_research, analysis_task]
)
```

Execution flow:
- `tech_research` and `market_research` execute (potentially in parallel)
- Both outputs are stored
- `analysis_task` receives both outputs as context
- Analyst can combine information from both sources
- Collaboration enables comprehensive analysis

#### Example 3: Hierarchical Collaboration

```python
from crewai import Agent, Task, Crew, Process

manager = Agent(
    role='Project Manager',
    goal='Coordinate team effectively',
    backstory='Experienced manager...'
)

worker1 = Agent(role='Researcher', ...)
worker2 = Agent(role='Writer', ...)

task1 = Task(description='Research', agent=worker1)
task2 = Task(description='Write', agent=worker2)

crew = Crew(
    agents=[manager, worker1, worker2],
    tasks=[task1, task2],
    process=Process.hierarchical,
    manager_llm=manager
)
```

Execution flow:
- Manager receives both tasks
- Manager coordinates: assigns task1 to worker1, task2 to worker2
- Workers execute tasks (potentially in parallel)
- Workers share results with manager
- Manager combines and coordinates final output
- Collaboration is managed, not just sequential

#### Example 4: Shared Memory Collaboration

```python
from crewai import Agent, Task, Crew
from crewai.memory import Memory

# Shared memory for all agents
memory = Memory(...)

researcher = Agent(
    role='Researcher',
    goal='Research topics',
    backstory='...',
    memory=True  # Shares memory
)

writer = Agent(
    role='Writer',
    goal='Write content',
    backstory='...',
    memory=True  # Shares same memory
)

crew = Crew(
    agents=[researcher, writer],
    memory=memory  # Crew-level shared memory
)

# First execution
crew.kickoff(inputs={'topic': 'AI'})
# Both agents store/access shared memory

# Second execution
crew.kickoff(inputs={'topic': 'ML'})
# Both agents can recall previous AI research
```

Execution flow:
- Both agents share the same memory store
- Research from first execution is stored
- Writer can access researcher's past work
- Second execution: both agents can reference previous work
- Collaboration through shared knowledge base

### 4. Mini Summary

**Key Takeaways:**
1. **Collaboration** happens through task dependencies and context passing
2. **Information sharing** enables agents to build on each other's work
3. **Multiple sources** can be combined through context lists
4. **Hierarchical process** enables managed collaboration
5. **Shared memory** allows persistent collaboration across sessions

---

## Day Summary / Key Takeaways

### What We Learned Today

1. **Tools**: Extend agent capabilities with built-in or custom tools
2. **Memory**: Short-term (task context) and long-term (vector stores) memory
3. **Collaboration**: Agents share information through context and memory
4. **Information Flow**: Context parameter enables explicit information sharing
5. **Shared Memory**: Persistent memory enables cross-session collaboration

### Key Insights

- **Tools are essential** for real-world agent applications
- **Memory enables continuity** and learning across sessions
- **Context passing** is the primary collaboration mechanism
- **Different agents can have different tools** for specialization
- **Shared memory** enables persistent collaboration

### Best Practices

- Equip agents with tools matching their roles
- Use context to pass information between tasks
- Enable memory for agents that need continuity
- Design clear information flow between agents
- Use appropriate collaboration patterns

### Common Pitfalls to Avoid

- Agents without necessary tools
- Missing context dependencies
- Overlapping tool assignments
- Unclear information flow
- Not using memory when needed

### Next Steps

Tomorrow, we'll learn about:
- Crew execution models and flows
- Sequential vs hierarchical workflows in detail
- Debugging and optimizing multi-agent crews
- Handling failures and retries

### Practice Reminder

Complete today's student tasks to practice using tools and memory. The mini project will help you build a tool-enabled knowledge crew!
