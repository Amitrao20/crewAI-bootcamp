# Day 2 — Mini Project: Build a Research Crew

## Project Overview

In this mini project, you'll design and implement a complete **Research Crew** using CrewAI. This crew will have multiple specialized agents working together to research a topic, analyze findings, and produce a comprehensive report.

**Goal**: Create a working CrewAI crew with 3-4 agents that collaborate to produce research output.

**Time Estimate**: 2-3 hours

---

## Project Requirements

### 1. Crew Composition

Your research crew must include:

- **Research Specialist**: Finds and gathers information
- **Analyst**: Analyzes and synthesizes research findings
- **Report Writer**: Creates the final report
- **Optional**: Quality Reviewer or Editor

### 2. Implementation Requirements

You must create:

1. **Agent Definitions**: 3-4 agents with:
   - Specific roles
   - Clear goals
   - Detailed backstories
   - Proper configuration

2. **Task Definitions**: 4-6 tasks with:
   - Clear descriptions
   - Proper agent assignments
   - Dependencies (context)
   - Expected outputs

3. **Crew Configuration**: 
   - Proper agent and task assignment
   - Process type selection
   - Execution setup

4. **Working Code**: A runnable Python script

---

## Step-by-Step Instructions

### Step 1: Setup Environment (10 minutes)

1. Install CrewAI (if not already installed):
```bash
pip install crewai
```

2. Set up your API keys (OpenAI, Anthropic, etc.):
```bash
export OPENAI_API_KEY="your-key-here"
# or
export ANTHROPIC_API_KEY="your-key-here"
```

3. Create a new Python file: `research_crew.py`

### Step 2: Define Agents (30 minutes)

Create 3-4 specialized agents for your research crew:

```python
from crewai import Agent

# Example structure - customize for your crew
research_specialist = Agent(
    role='Research Specialist',
    goal='Find accurate and comprehensive information on the given topic',
    backstory="""You are an expert researcher with 10 years of experience 
    in academic and industry research. You excel at finding reliable sources, 
    verifying information, and gathering comprehensive data. You're known for 
    your thoroughness and ability to identify key information from various 
    sources.""",
    verbose=True,
    allow_delegation=False
)

# Add your other agents here...
```

**Requirements:**
- Each agent must have a distinct role
- Goals should be specific and aligned with roles
- Backstories should be detailed (3-4 sentences minimum)
- Set `verbose=True` for debugging

### Step 3: Define Tasks (30 minutes)

Create tasks that build on each other:

```python
from crewai import Task

# Task 1: Research (no dependencies)
research_task = Task(
    description="""Research the topic: [YOUR TOPIC HERE]
    
    Find information about:
    - Key concepts and definitions
    - Recent developments or trends
    - Important facts and statistics
    - Relevant examples or case studies
    
    Use reliable sources and document your findings.""",
    agent=research_specialist,
    expected_output="""A comprehensive research summary containing:
    - Key concepts and definitions
    - Recent developments
    - Important facts and statistics
    - Relevant examples
    - List of sources used"""
)

# Task 2: Analysis (depends on research)
analysis_task = Task(
    description="""Analyze the research findings and identify:
    - Main themes and patterns
    - Key insights
    - Important connections
    - Potential implications
    
    Synthesize the information into clear, actionable insights.""",
    agent=analyst,  # Your analyst agent
    context=[research_task],  # Uses research output
    expected_output="""An analysis document with:
    - Main themes identified
    - Key insights
    - Connections between findings
    - Implications and recommendations"""
)

# Add more tasks...
```

**Requirements:**
- First task should have no dependencies
- Subsequent tasks should use `context=[previous_task]`
- Descriptions should be detailed and specific
- Expected outputs should be clear

### Step 4: Create Crew (15 minutes)

Assemble your crew:

```python
from crewai import Crew, Process

crew = Crew(
    agents=[research_specialist, analyst, report_writer],  # Your agents
    tasks=[research_task, analysis_task, writing_task],    # Your tasks
    process=Process.sequential,  # or Process.hierarchical
    verbose=True
)
```

**Choose process type:**
- **Sequential**: Tasks run one after another (good for dependencies)
- **Hierarchical**: Manager coordinates workers (good for parallel work)

### Step 5: Execute and Test (30 minutes)

1. Run your crew:
```python
result = crew.kickoff()
print(result)
```

2. Test with different topics
3. Observe the execution flow
4. Check if dependencies work correctly
5. Verify output quality

### Step 6: Refine and Document (30 minutes)

1. Review the output
2. Refine agent backstories if needed
3. Adjust task descriptions for clarity
4. Add error handling
5. Document your crew

---

## Example Implementation

Here's a complete example to guide you:

```python
from crewai import Agent, Task, Crew, Process

# Define agents
research_specialist = Agent(
    role='Senior Research Analyst',
    goal='Find accurate, comprehensive information on any given topic',
    backstory="""You are a research analyst with 10 years of experience 
    in academic and industry research. You excel at finding reliable 
    sources, verifying information, and synthesizing complex data. 
    You've helped hundreds of organizations make data-driven decisions.""",
    verbose=True,
    allow_delegation=False
)

data_analyst = Agent(
    role='Data Analyst',
    goal='Analyze research data and identify key insights and patterns',
    backstory="""You are a data analyst with 8 years of experience in 
    business intelligence and data science. You specialize in identifying 
    trends, patterns, and insights from complex datasets. You're known for 
    your analytical thinking and ability to explain complex data simply.""",
    verbose=True,
    allow_delegation=False
)

report_writer = Agent(
    role='Technical Report Writer',
    goal='Create comprehensive, well-structured research reports',
    backstory="""You are a technical writer with 7 years of experience 
    writing research reports and documentation. You excel at organizing 
    complex information into clear, structured documents. You've written 
    hundreds of reports for academic and industry audiences.""",
    verbose=True,
    allow_delegation=False
)

# Define tasks
research_task = Task(
    description="""Research the topic: The Impact of AI on Modern Healthcare
    
    Find information about:
    - Current AI applications in healthcare
    - Benefits and challenges
    - Recent case studies or examples
    - Future trends and predictions
    
    Use reliable sources and document your findings with citations.""",
    agent=research_specialist,
    expected_output="""A research summary containing:
    - Current AI applications in healthcare
    - Benefits and challenges identified
    - Recent case studies
    - Future trends
    - List of reliable sources"""
)

analysis_task = Task(
    description="""Analyze the research findings on AI in healthcare and identify:
    - Main themes and patterns across the research
    - Key insights and takeaways
    - Important connections between different applications
    - Potential implications for the healthcare industry
    
    Synthesize the information into clear, actionable insights.""",
    agent=data_analyst,
    context=[research_task],
    expected_output="""An analysis document with:
    - Main themes and patterns
    - Key insights and takeaways
    - Connections between applications
    - Industry implications and recommendations"""
)

writing_task = Task(
    description="""Write a comprehensive research report based on the research 
    and analysis. The report should include:
    
    1. Executive Summary
    2. Introduction to the topic
    3. Current Applications (with examples)
    4. Benefits and Challenges
    5. Key Insights and Analysis
    6. Future Trends
    7. Conclusions and Recommendations
    
    The report should be well-structured, professional, and suitable for 
    a business or academic audience.""",
    agent=report_writer,
    context=[research_task, analysis_task],
    expected_output="""A comprehensive research report (2000+ words) with:
    - Executive summary
    - Well-structured sections
    - Clear conclusions
    - Professional formatting"""
)

# Create crew
crew = Crew(
    agents=[research_specialist, data_analyst, report_writer],
    tasks=[research_task, analysis_task, writing_task],
    process=Process.sequential,
    verbose=True
)

# Execute
if __name__ == "__main__":
    result = crew.kickoff()
    print("\n" + "="*50)
    print("FINAL RESULT")
    print("="*50)
    print(result)
```

---

## Expected Output

Your crew should produce:

1. **Research Summary**: Comprehensive information gathering
2. **Analysis**: Key insights and patterns identified
3. **Final Report**: Well-structured, professional document

### Example Output Structure

```
Research Task Output:
- Found 15+ sources on AI in healthcare
- Identified 5 main application areas
- Documented benefits and challenges
- Listed recent case studies

Analysis Task Output:
- Identified 3 main themes
- Found 5 key insights
- Connected different applications
- Provided implications

Final Report:
- Executive Summary
- Introduction
- Current Applications
- Benefits & Challenges
- Key Insights
- Future Trends
- Conclusions
```

---

## Bonus Challenges

### Challenge 1: Add a Quality Reviewer
Add a fourth agent that reviews the final report for quality, accuracy, and completeness.

### Challenge 2: Implement Hierarchical Process
Convert your crew to use hierarchical process with a manager agent coordinating the work.

### Challenge 3: Add Error Handling
Implement try-catch blocks and error handling for API failures or task errors.

### Challenge 4: Customize Output Format
Modify tasks to produce output in specific formats (Markdown, JSON, HTML, etc.).

### Challenge 5: Add Parallel Research
Design tasks so multiple research agents can work on different aspects simultaneously.

---

## Tips & Hints

### Development Tips
- **Start simple**: Begin with 3 agents and 3 tasks, then expand
- **Test incrementally**: Test each task individually before combining
- **Use verbose mode**: Set `verbose=True` to see what agents are thinking
- **Check dependencies**: Ensure task context flows correctly

### Common Issues
- **API Key Errors**: Make sure your API keys are set correctly
- **Import Errors**: Ensure CrewAI is installed: `pip install crewai`
- **Task Dependencies**: Verify context is passed correctly: `context=[task1]`
- **Agent Confusion**: Make sure agent roles are distinct and clear

### Debugging
- Use `verbose=True` to see execution flow
- Print intermediate results to verify context passing
- Test with simple topics first
- Check agent outputs individually

---

## Submission Checklist

Before considering your project complete:

- [ ] 3-4 agents defined with detailed backstories
- [ ] 4-6 tasks with proper dependencies
- [ ] Crew configured and executable
- [ ] Code runs without errors
- [ ] Output is coherent and complete
- [ ] Code is well-commented
- [ ] README or documentation included

---

## What You'll Learn

By completing this project, you'll:
- Understand how to create effective agents
- Learn to design tasks with dependencies
- Practice building complete crews
- See how agents collaborate in practice
- Gain experience debugging multi-agent systems

---

## Next Steps

After completing this project:
1. Experiment with different topics
2. Try adding more agents or tasks
3. Test different process types
4. Refine based on output quality
5. Move to Day 3 to learn about tools and memory!

**Remember**: The goal is to build a working crew. Don't worry if the output isn't perfect—focus on understanding the structure and flow!
