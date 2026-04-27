# Day 4 — Mini Project: Hierarchical Content Production Crew

## Project Overview

In this mini project, you'll build a **Hierarchical Content Production Crew** that uses a manager agent to coordinate multiple worker agents. This demonstrates advanced workflow orchestration and parallel execution.

**Goal**: Create a hierarchical crew where a manager coordinates parallel content creation tasks.

**Time Estimate**: 2-3 hours

---

## Project Requirements

### 1. Crew Structure

Your crew must have:

- **1 Manager Agent**: Coordinates and delegates work
- **3+ Worker Agents**: Execute parallel tasks
- **4+ Tasks**: Mix of parallel and sequential work
- **Hierarchical Process**: Manager coordinates execution

### 2. Content Production Workflow

The crew should produce content through:

1. **Parallel Research**: Multiple agents research different aspects
2. **Coordination**: Manager combines research
3. **Content Creation**: Workers create content based on research
4. **Quality Review**: Final review and polish

---

## Step-by-Step Instructions

### Step 1: Design Manager Agent (20 minutes)

Create a manager that coordinates the team:

```python
from crewai import Agent

manager = Agent(
    role='Content Production Manager',
    goal='Coordinate content creation team and ensure high-quality output',
    backstory="""You are an experienced content production manager with 
    10 years of experience leading creative teams. You excel at breaking 
    down complex projects, assigning tasks appropriately, and ensuring 
    quality standards. You're skilled at coordinating parallel work 
    and synthesizing results from multiple team members.""",
    verbose=True,
    allow_delegation=True  # Manager can delegate
)
```

### Step 2: Design Worker Agents (30 minutes)

Create specialized worker agents:

```python
# Research workers (can work in parallel)
tech_researcher = Agent(
    role='Technology Researcher',
    goal='Research technical aspects of topics',
    backstory='Expert in technology research...',
    verbose=True
)

market_researcher = Agent(
    role='Market Researcher',
    goal='Research market trends and data',
    backstory='Expert in market research...',
    verbose=True
)

trend_researcher = Agent(
    role='Trend Analyst',
    goal='Identify current trends and patterns',
    backstory='Expert in trend analysis...',
    verbose=True
)

# Content creator
content_writer = Agent(
    role='Content Writer',
    goal='Create engaging content',
    backstory='Expert writer...',
    verbose=True
)
```

### Step 3: Design Tasks (30 minutes)

Create tasks for parallel and sequential execution:

```python
from crewai import Task

# Parallel research tasks (independent)
tech_research_task = Task(
    description='Research technical aspects of [topic]',
    agent=tech_researcher,
    expected_output='Technical research summary'
)

market_research_task = Task(
    description='Research market trends for [topic]',
    agent=market_researcher,
    expected_output='Market analysis summary'
)

trend_research_task = Task(
    description='Identify trends related to [topic]',
    agent=trend_researcher,
    expected_output='Trend analysis summary'
)

# Content creation (depends on research)
content_task = Task(
    description='Create comprehensive content based on all research',
    agent=content_writer,
    context=[tech_research_task, market_research_task, trend_research_task],
    expected_output='Complete content piece'
)
```

### Step 4: Configure Hierarchical Crew (20 minutes)

Set up hierarchical process:

```python
from crewai import Crew, Process

crew = Crew(
    agents=[
        manager,
        tech_researcher,
        market_researcher,
        trend_researcher,
        content_writer
    ],
    tasks=[
        tech_research_task,
        market_research_task,
        trend_research_task,
        content_task
    ],
    process=Process.hierarchical,
    manager_llm=manager,  # Manager coordinates
    verbose=True
)
```

### Step 5: Test and Debug (40 minutes)

1. Run the crew with a test topic
2. Observe manager coordination
3. Verify parallel execution
4. Check context passing
5. Debug any issues

### Step 6: Optimize and Document (20 minutes)

1. Optimize based on execution
2. Add error handling
3. Document the workflow
4. Create execution flow diagram

---

## Example Implementation

Complete example:

```python
from crewai import Agent, Task, Crew, Process

# Manager Agent
manager = Agent(
    role='Content Production Manager',
    goal='Coordinate content creation team and ensure high-quality, comprehensive content',
    backstory="""You are an experienced content production manager with 
    12 years of experience leading creative and technical teams. You excel 
    at breaking down complex content projects, assigning tasks to the right 
    specialists, and ensuring all pieces come together cohesively. You're 
    skilled at coordinating parallel research efforts and synthesizing 
    diverse information into unified content strategies.""",
    verbose=True,
    allow_delegation=True
)

# Worker Agents
tech_researcher = Agent(
    role='Technology Research Specialist',
    goal='Research technical aspects, tools, and implementations',
    backstory="""You are a technology researcher with 8 years of experience 
    in software and tech industry research. You excel at finding technical 
    documentation, understanding complex systems, and explaining technical 
    concepts clearly. You're known for thorough research and accurate 
    technical information.""",
    verbose=True,
    allow_delegation=False
)

market_researcher = Agent(
    role='Market Research Analyst',
    goal='Research market trends, data, and business insights',
    backstory="""You are a market research analyst with 7 years of 
    experience in business intelligence and market analysis. You specialize 
    in finding market data, analyzing trends, and identifying business 
    opportunities. You're skilled at using data to support strategic 
    decisions.""",
    verbose=True,
    allow_delegation=False
)

trend_analyst = Agent(
    role='Trend Analyst',
    goal='Identify current trends, patterns, and emerging topics',
    backstory="""You are a trend analyst with 6 years of experience 
    identifying patterns in technology, culture, and business. You have 
    a keen eye for spotting emerging trends and understanding their 
    implications. You're known for forward-thinking analysis.""",
    verbose=True,
    allow_delegation=False
)

content_writer = Agent(
    role='Senior Content Writer',
    goal='Create comprehensive, engaging content based on research',
    backstory="""You are a senior content writer with 9 years of experience 
    creating high-quality content for technology and business audiences. 
    You excel at synthesizing complex information from multiple sources 
    into clear, engaging narratives. You're known for your ability to 
    balance depth with accessibility.""",
    verbose=True,
    allow_delegation=False
)

# Tasks
tech_research_task = Task(
    description="""Research the technical aspects of artificial intelligence 
    in healthcare. Focus on:
    - Current AI technologies being used
    - Technical implementations
    - Tools and platforms
    - Technical challenges and solutions
    
    Provide a comprehensive technical research summary.""",
    agent=tech_researcher,
    expected_output="""Technical research summary covering:
    - AI technologies in healthcare
    - Implementation details
    - Tools and platforms
    - Technical challenges"""
)

market_research_task = Task(
    description="""Research the market aspects of AI in healthcare. Focus on:
    - Market size and growth
    - Key players and companies
    - Business models
    - Market opportunities
    
    Provide a comprehensive market analysis.""",
    agent=market_researcher,
    expected_output="""Market analysis covering:
    - Market size and trends
    - Key players
    - Business opportunities
    - Market data"""
)

trend_research_task = Task(
    description="""Identify current trends in AI and healthcare. Focus on:
    - Emerging trends
    - Future predictions
    - Pattern analysis
    - Trend implications
    
    Provide a trend analysis summary.""",
    agent=trend_analyst,
    expected_output="""Trend analysis covering:
    - Current trends
    - Future predictions
    - Pattern insights
    - Implications"""
)

content_creation_task = Task(
    description="""Create a comprehensive article about AI in healthcare 
    based on all the research findings. The article should:
    
    1. Synthesize information from all three research sources
    2. Cover technical, market, and trend perspectives
    3. Be well-structured with clear sections
    4. Be engaging and accessible
    5. Include key insights from each research area
    
    Create a 2000+ word comprehensive article.""",
    agent=content_writer,
    context=[tech_research_task, market_research_task, trend_research_task],
    expected_output="""A comprehensive 2000+ word article that synthesizes 
    technical, market, and trend research into a cohesive narrative."""
)

# Create Hierarchical Crew
crew = Crew(
    agents=[
        manager,
        tech_researcher,
        market_researcher,
        trend_analyst,
        content_writer
    ],
    tasks=[
        tech_research_task,
        market_research_task,
        trend_research_task,
        content_creation_task
    ],
    process=Process.hierarchical,
    manager_llm=manager,
    verbose=True
)

# Execute
if __name__ == "__main__":
    print("Starting Hierarchical Content Production Crew...")
    print("="*60)
    
    result = crew.kickoff(inputs={'topic': 'AI in Healthcare'})
    
    print("\n" + "="*60)
    print("CONTENT PRODUCTION COMPLETE")
    print("="*60)
    print(result)
```

---

## Expected Output

Your crew should demonstrate:

1. **Manager Coordination**: Manager receives tasks and coordinates execution
2. **Parallel Research**: Three research tasks execute in parallel
3. **Context Aggregation**: Manager/crew combines research results
4. **Content Creation**: Writer uses all research to create content
5. **Hierarchical Flow**: Clear manager-worker coordination

### Execution Flow

```
Manager receives all tasks
    ↓
Manager plans: "Three researchers work in parallel, then writer creates content"
    ↓
    ├─→ Tech Research (parallel)
    ├─→ Market Research (parallel)
    └─→ Trend Research (parallel)
    ↓
Manager collects research results
    ↓
Manager coordinates: "Writer, create content using all research"
    ↓
Writer creates comprehensive content
    ↓
Final output
```

---

## Bonus Challenges

### Challenge 1: Add Quality Reviewer
Add an agent that reviews the final content for quality before completion.

### Challenge 2: Implement Error Handling
Add retry logic and error handling for failed research tasks.

### Challenge 3: Optimize Context Passing
Summarize research outputs before passing to writer to reduce token usage.

### Challenge 4: Add More Parallel Tasks
Design additional parallel research tasks for different aspects.

### Challenge 5: Manager Decision Making
Have manager make decisions about which research is most relevant.

---

## Tips & Hints

### Development Tips
- **Start simple**: Get basic hierarchical flow working first
- **Test manager**: Verify manager is coordinating properly
- **Check parallel execution**: Ensure research tasks run in parallel
- **Monitor context**: Verify context flows correctly to writer

### Common Issues
- **Manager not coordinating**: Check `manager_llm=manager` is set
- **Tasks not parallel**: Verify tasks are independent
- **Context not passing**: Check `context=[tasks]` syntax
- **Process type**: Ensure `Process.hierarchical` is used

### Debugging
- Use `verbose=True` to see manager coordination
- Check if tasks are actually running in parallel
- Verify manager receives and delegates tasks
- Monitor context aggregation

---

## Submission Checklist

Before considering complete:

- [ ] Manager agent defined and configured
- [ ] 3+ worker agents with distinct roles
- [ ] 4+ tasks with proper dependencies
- [ ] Hierarchical process configured
- [ ] Parallel execution working
- [ ] Context passing correctly
- [ ] Code runs successfully
- [ ] Execution flow documented

---

## What You'll Learn

By completing this project:
- How hierarchical process works
- How managers coordinate workers
- How to enable parallel execution
- How to aggregate multiple context sources
- How to debug complex workflows

---

## Next Steps

After completing:
1. Experiment with different manager strategies
2. Add more parallel tasks
3. Try different coordination patterns
4. Optimize performance
5. Move to Day 5 for real-world projects and best practices!

**Remember**: Focus on getting the hierarchical coordination working. The manager should clearly coordinate parallel research and aggregate results!
