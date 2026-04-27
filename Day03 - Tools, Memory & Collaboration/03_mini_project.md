# Day 3 — Mini Project: Tool-Enabled Knowledge Crew

## Project Overview

In this mini project, you'll build a **Tool-Enabled Knowledge Crew** that uses tools to gather information, stores it in memory, and collaborates to create comprehensive knowledge outputs.

**Goal**: Create a working crew that demonstrates tools, memory, and agent collaboration.

**Time Estimate**: 2-3 hours

---

## Project Requirements

### 1. Crew Capabilities

Your crew must:

- **Use tools** to gather information (web search, file I/O, etc.)
- **Implement memory** (short-term at minimum, long-term if possible)
- **Enable collaboration** between agents through context sharing
- **Produce knowledge outputs** (research reports, summaries, etc.)

### 2. Technical Requirements

- **3-4 agents** with appropriate tools
- **4-6 tasks** with proper dependencies
- **At least 2 different tools** (can be built-in or custom)
- **Memory implementation** (short-term or long-term)
- **Working code** that executes successfully

---

## Step-by-Step Instructions

### Step 1: Choose Your Knowledge Domain (10 minutes)

Select a domain for your knowledge crew:
- **Option A**: Technology Research (AI, Cloud, etc.)
- **Option B**: Business Intelligence (Market analysis, trends)
- **Option C**: Academic Research (Literature review, synthesis)
- **Option D**: Content Curation (News aggregation, summaries)

### Step 2: Design Agents with Tools (30 minutes)

Create agents, each with specific tools:

```python
from crewai import Agent
from crewai_tools import SerperDevTool, FileReadTool, FileWriteTool

# Example: Research agent with web search
search_tool = SerperDevTool()

researcher = Agent(
    role='Knowledge Researcher',
    goal='Gather comprehensive information using web search',
    backstory='...',
    tools=[search_tool],  # Web search capability
    verbose=True
)

# Add more agents with different tools...
```

**Requirements:**
- Each agent should have tools matching their role
- At least one agent uses web search
- At least one agent uses file operations
- Tools should be relevant to the knowledge domain

### Step 3: Design Tasks with Dependencies (30 minutes)

Create tasks that share information:

```python
from crewai import Task

# Task 1: Gather information (uses tool)
research_task = Task(
    description='Research [your topic] using web search...',
    agent=researcher,
    expected_output='Research findings...'
)

# Task 2: Process information (uses context)
analysis_task = Task(
    description='Analyze the research findings...',
    agent=analyst,
    context=[research_task],  # Receives research output
    expected_output='Analysis results...'
)

# Add more tasks with dependencies...
```

**Requirements:**
- First task should use a tool
- Subsequent tasks should use context from previous tasks
- Clear information flow between agents
- Each task builds on previous work

### Step 4: Implement Memory (20 minutes)

Choose memory strategy:

**Option A: Short-term Memory (Task Context)**
```python
# Already implemented through context parameter
task2.context = [task1]  # Short-term memory
```

**Option B: Long-term Memory**
```python
from crewai.memory import Memory
from langchain.vectorstores import Chroma

vector_store = Chroma(...)
memory = Memory(vector_store=vector_store)

agent = Agent(..., memory=True)
crew = Crew(..., memory=memory)
```

### Step 5: Create and Configure Crew (15 minutes)

Assemble your crew:

```python
from crewai import Crew, Process

crew = Crew(
    agents=[researcher, analyst, writer],
    tasks=[research_task, analysis_task, writing_task],
    process=Process.sequential,  # or hierarchical
    verbose=True
)
```

### Step 6: Test and Refine (45 minutes)

1. Run your crew with a test topic
2. Verify tools are being used
3. Check information flow between tasks
4. Validate memory is working
5. Refine based on output quality

---

## Example Implementation

Here's a complete example:

```python
from crewai import Agent, Task, Crew, Process
from crewai_tools import SerperDevTool, FileReadTool, FileWriteTool

# Setup tools
search_tool = SerperDevTool()
read_tool = FileReadTool()
write_tool = FileWriteTool()

# Define agents with tools
researcher = Agent(
    role='Knowledge Researcher',
    goal='Gather comprehensive, accurate information on any topic',
    backstory="""You are an expert researcher with 10 years of experience 
    in information gathering and verification. You excel at using web 
    search to find reliable sources and synthesize information from 
    multiple sources.""",
    tools=[search_tool],
    verbose=True,
    allow_delegation=False
)

analyst = Agent(
    role='Information Analyst',
    goal='Analyze and synthesize information into key insights',
    backstory="""You are a data analyst with 8 years of experience in 
    business intelligence. You specialize in identifying patterns, 
    trends, and key insights from complex information.""",
    tools=[read_tool],  # Can read files if needed
    verbose=True,
    allow_delegation=False
)

knowledge_writer = Agent(
    role='Knowledge Base Writer',
    goal='Create comprehensive knowledge documents',
    backstory="""You are a technical writer with 7 years of experience 
    creating documentation and knowledge bases. You excel at organizing 
    information into clear, structured documents.""",
    tools=[write_tool],  # Can write output files
    verbose=True,
    allow_delegation=False
)

# Define tasks with dependencies
research_task = Task(
    description="""Research the topic: Artificial Intelligence in Healthcare
    
    Use web search to find:
    - Current applications of AI in healthcare
    - Benefits and challenges
    - Recent case studies or examples
    - Future trends and predictions
    
    Gather information from at least 5 reliable sources.""",
    agent=researcher,
    expected_output="""A comprehensive research summary containing:
    - Current AI applications in healthcare
    - Benefits and challenges
    - Recent case studies
    - Future trends
    - List of sources used"""
)

analysis_task = Task(
    description="""Analyze the research findings on AI in healthcare.
    
    Identify:
    - Main themes and patterns
    - Key insights and takeaways
    - Important connections between applications
    - Potential implications
    
    Synthesize the information into clear, actionable insights.""",
    agent=analyst,
    context=[research_task],  # Uses research output
    expected_output="""An analysis document with:
    - Main themes identified
    - Key insights
    - Connections between findings
    - Implications and recommendations"""
)

writing_task = Task(
    description="""Create a comprehensive knowledge document based on 
    the research and analysis.
    
    The document should include:
    1. Executive Summary
    2. Introduction
    3. Current Applications
    4. Benefits and Challenges
    5. Key Insights
    6. Future Trends
    7. Conclusions
    
    Structure it as a professional knowledge base article.""",
    agent=knowledge_writer,
    context=[research_task, analysis_task],  # Uses both outputs
    expected_output="""A comprehensive knowledge document (2000+ words) 
    with all required sections, well-structured and professional."""
)

# Create crew
crew = Crew(
    agents=[researcher, analyst, knowledge_writer],
    tasks=[research_task, analysis_task, writing_task],
    process=Process.sequential,
    verbose=True
)

# Execute
if __name__ == "__main__":
    print("Starting Knowledge Crew...")
    result = crew.kickoff()
    
    print("\n" + "="*60)
    print("KNOWLEDGE CREW OUTPUT")
    print("="*60)
    print(result)
    
    # Optionally save to file
    # knowledge_writer can use write_tool to save the output
```

---

## Expected Output

Your crew should produce:

1. **Research Output**: Comprehensive information gathered using tools
2. **Analysis Output**: Key insights synthesized from research
3. **Knowledge Document**: Final structured knowledge output

### Output Structure

```
Research Task:
- Uses SerperDevTool to search web
- Gathers information from multiple sources
- Produces research summary

Analysis Task:
- Receives research output (context)
- Analyzes and synthesizes
- Produces insights document

Writing Task:
- Receives research + analysis (context)
- Creates comprehensive knowledge document
- Can use FileWriteTool to save output
```

---

## Bonus Challenges

### Challenge 1: Add Custom Tool
Create a custom tool (e.g., data validator, formatter) and add it to an agent.

### Challenge 2: Implement Long-Term Memory
Set up vector store memory so the crew remembers past research across sessions.

### Challenge 3: Parallel Research
Design tasks so multiple research agents work on different aspects simultaneously.

### Challenge 4: Quality Checker Agent
Add an agent that reviews the final output for quality and completeness.

### Challenge 5: Multi-Format Output
Modify the crew to produce outputs in multiple formats (Markdown, JSON, HTML).

---

## Tips & Hints

### Development Tips
- **Start with tools**: Get web search working first
- **Test incrementally**: Verify each task before adding dependencies
- **Use verbose mode**: See how agents use tools
- **Check tool outputs**: Verify tools are returning expected results

### Common Issues
- **Tool not found**: Install `crewai-tools`: `pip install crewai-tools`
- **API keys**: Set up API keys for tools (SerperDev needs API key)
- **Context not passing**: Verify `context=[task]` syntax
- **Tool not being used**: Check agent has tool in `tools=[]` list

### Debugging
- Print tool outputs to verify they're working
- Check agent verbose output to see tool usage
- Test tasks individually before combining
- Verify context is being received correctly

---

## Submission Checklist

Before considering complete:

- [ ] 3-4 agents with appropriate tools
- [ ] 4-6 tasks with dependencies
- [ ] At least 2 different tools used
- [ ] Memory implemented (short-term minimum)
- [ ] Code runs successfully
- [ ] Information flows correctly between agents
- [ ] Output is coherent and complete
- [ ] Code is well-commented

---

## What You'll Learn

By completing this project:
- How to equip agents with tools
- How to create custom tools
- How to implement memory
- How agents collaborate through context
- How to build tool-enabled workflows

---

## Next Steps

After completing:
1. Experiment with different tools
2. Try adding more agents
3. Test with different topics
4. Implement long-term memory
5. Move to Day 4 to learn about workflows and orchestration!

**Remember**: Focus on getting tools working and information flowing. The quality will improve as you refine!
