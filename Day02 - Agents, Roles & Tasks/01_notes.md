# Day 2 — Agents, Roles & Tasks

## Learning Objectives

| # | Learning Objective | Description |
|---|--------------------|-------------|
| 1 | Create Effective Agents | Learn how to define agents with proper roles, goals, and backstories |
| 2 | Design Agent Roles | Understand how to create distinct, non-overlapping agent roles |
| 3 | Craft Compelling Backstories | Write backstories that guide agent behavior and decision-making |
| 4 | Design and Assign Tasks | Create tasks that leverage agent strengths and handle dependencies |
| 5 | Manage Task Dependencies | Understand how to structure tasks with proper context flow |

---

## Note 1: Creating Agents in CrewAI

### 1. Introduction

An **Agent** in CrewAI is your AI worker—a specialized AI that performs specific tasks. But creating a good agent isn't just about writing code. It's about defining a **persona** that guides the AI's behavior, decision-making, and output quality.

Think of it like hiring an employee: you don't just need someone who can code—you need someone with the right experience, personality, and expertise for the job.

Benefits:
- **Specialization**: Each agent excels at its specific role
- **Consistency**: Well-defined agents produce predictable, high-quality output
- **Collaboration**: Clear roles prevent overlap and confusion
- **Scalability**: Easy to add new agents or modify existing ones

### 2. Deep-Dive Explanation

#### The Agent Structure

Every CrewAI agent has these core components:

```python
Agent(
    role='...',           # What job they do
    goal='...',           # What they're trying to achieve
    backstory='...',      # Their expertise and personality
    verbose=True,         # Show thinking process
    allow_delegation=False # Can they delegate to others?
)
```

#### Component 1: Role

The **role** is the agent's job title. It should be:
- **Specific**: "Senior Python Developer" not "Developer"
- **Action-oriented**: "Research Analyst" not "Research"
- **Clear**: Anyone should understand what this agent does

**Good roles:**
- "Senior Research Analyst"
- "Content Strategy Writer"
- "Data Quality Engineer"
- "Customer Support Specialist"

**Bad roles:**
- "Helper" (too vague)
- "AI" (not a role)
- "Person" (not descriptive)

#### Component 2: Goal

The **goal** tells the agent what success looks like. It should be:
- **Specific**: Clear, measurable outcome
- **Actionable**: Something the agent can achieve
- **Aligned with role**: Matches what the role should accomplish

**Good goals:**
- "Find accurate, up-to-date information about AI trends"
- "Write engaging blog posts that rank on Google"
- "Identify and fix data quality issues"

**Bad goals:**
- "Be helpful" (too vague)
- "Do research and writing" (multiple goals)
- "Make money" (not actionable for an agent)

#### Component 3: Backstory

The **backstory** is the agent's resume and personality. It:
- **Defines expertise**: What they're good at
- **Sets expectations**: How they approach problems
- **Guides behavior**: Influences decision-making
- **Adds context**: Helps the LLM understand the agent

**Effective backstory elements:**
- Years of experience
- Specific skills or expertise
- Work style or approach
- Personality traits relevant to the role
- Past achievements or specializations

#### Component 4: Additional Parameters

**verbose**: Shows the agent's thinking process (useful for debugging)

**allow_delegation**: Whether the agent can delegate tasks to other agents (usually False for specialized agents)

**llm**: Which language model to use (optional, uses default if not specified)

**tools**: What tools the agent can use (we'll cover this in Day 3)

### 3. Instructor Examples

#### Example 1: Basic Agent Creation

```python
from crewai import Agent

researcher = Agent(
    role='Research Specialist',
    goal='Find accurate and relevant information quickly',
    backstory="""You are an expert researcher with 10 years of experience 
    in academic and industry research. You excel at finding reliable sources, 
    verifying information, and synthesizing complex data into clear insights. 
    You're known for your thoroughness and attention to detail.""",
    verbose=True
)

print(f"Agent Role: {researcher.role}")
print(f"Agent Goal: {researcher.goal}")
```

Execution flow:
- CrewAI creates an agent instance with the specified properties
- The backstory is embedded in the agent's system prompt
- When the agent receives a task, it uses this context to guide its behavior
- `verbose=True` means you'll see the agent's reasoning process

#### Example 2: Multiple Specialized Agents

```python
from crewai import Agent

# Content creation crew
researcher = Agent(
    role='Content Researcher',
    goal='Research trending topics and gather reliable sources',
    backstory="""You are a digital content researcher with 7 years of 
    experience. You know how to find viral topics, verify facts, and 
    identify authoritative sources. You're skilled at using search engines, 
    academic databases, and social media trends."""
)

writer = Agent(
    role='Blog Writer',
    goal='Write engaging, well-structured blog posts',
    backstory="""You are a professional blog writer with 5 years of 
    experience writing for tech companies. You excel at turning research 
    into compelling narratives. Your writing style is clear, engaging, 
    and accessible to both technical and non-technical audiences."""
)

editor = Agent(
    role='Content Editor',
    goal='Polish content for clarity, accuracy, and style',
    backstory="""You are a meticulous editor with 8 years of experience 
    at major publications. You have an eagle eye for grammar, style 
    inconsistencies, and factual errors. You're known for improving 
    readability without changing the author's voice."""
)

# Each agent has distinct expertise
```

Execution flow:
- Each agent has a unique role and expertise
- When tasks are assigned, agents use their backstory to guide their approach
- The researcher will focus on finding sources
- The writer will focus on narrative and engagement
- The editor will focus on polish and accuracy

#### Example 3: Agent with Constraints

```python
from crewai import Agent

analyst = Agent(
    role='Data Analyst',
    goal='Analyze data and provide actionable insights',
    backstory="""You are a data analyst with 6 years of experience in 
    business intelligence. You specialize in identifying trends, patterns, 
    and anomalies in data. You always provide evidence-based recommendations.""",
    verbose=True,
    allow_delegation=False,  # This agent works independently
    max_iter=5  # Maximum reasoning iterations
)

# This agent:
# - Won't delegate tasks to others
# - Will show its thinking process
# - Has a limit on reasoning steps
```

Execution flow:
- `allow_delegation=False` means the agent won't try to pass work to others
- `verbose=True` shows the agent's step-by-step reasoning
- `max_iter=5` limits how many reasoning loops the agent can do
- Useful for preventing agents from getting stuck in loops

#### Example 4: Domain-Specific Agent

```python
from crewai import Agent

medical_researcher = Agent(
    role='Medical Research Specialist',
    goal='Find accurate, peer-reviewed medical information',
    backstory="""You are a medical researcher with a PhD in Biomedical 
    Sciences and 12 years of experience. You have published over 50 
    peer-reviewed papers. You only use reputable medical journals, 
    clinical trials, and authoritative health organizations as sources. 
    You are extremely careful about medical accuracy and always cite 
    your sources."""
)

# This agent has domain-specific expertise
```

Execution flow:
- The backstory emphasizes medical expertise and accuracy
- The agent will prioritize peer-reviewed sources
- It will be more cautious about medical claims
- The LLM uses this context to guide its research approach

### 4. Mini Summary

**Key Takeaways:**
1. **Role** should be specific and action-oriented
2. **Goal** should be clear, measurable, and aligned with the role
3. **Backstory** defines expertise and guides behavior—make it detailed
4. **Additional parameters** like `verbose` and `allow_delegation` control agent behavior
5. Well-defined agents produce consistent, high-quality output

---

## Note 2: Roles, Goals & Backstories

### 1. Introduction

Creating effective agents isn't just about filling in fields—it's about crafting a **cohesive persona** that guides the AI's behavior. The combination of role, goal, and backstory creates a "personality" that determines how the agent approaches problems, makes decisions, and collaborates with others.

Benefits:
- **Consistency**: Well-crafted personas produce predictable behavior
- **Quality**: Detailed backstories lead to better outputs
- **Collaboration**: Clear roles prevent conflicts and overlap
- **Debugging**: When agents behave unexpectedly, you can trace it to their definition

### 2. Deep-Dive Explanation

#### The Role-Goal-Backstory Triangle

These three components work together:

```
        Role
         /\
        /  \
       /    \
  Goal ───── Backstory
```

- **Role** defines WHAT the agent does
- **Goal** defines WHY the agent exists
- **Backstory** defines HOW the agent works

#### Crafting Effective Roles

**Principle 1: Be Specific**
- Bad: "Writer"
- Good: "Technical Content Writer"
- Better: "Senior Technical Content Writer specializing in AI/ML"

**Principle 2: Use Action Words**
- Bad: "Research"
- Good: "Research Analyst"
- Better: "Senior Research Analyst"

**Principle 3: Avoid Overlap**
- Bad: Two agents both with role "Content Creator"
- Good: "Content Researcher" and "Content Writer"

#### Writing Compelling Goals

**Principle 1: Single Focus**
- Bad: "Research topics and write articles"
- Good: "Find accurate, up-to-date information about AI trends"

**Principle 2: Measurable Outcomes**
- Bad: "Be helpful"
- Good: "Provide accurate answers to customer inquiries within 2 minutes"

**Principle 3: Aligned with Role**
- Role: "SEO Specialist"
- Bad Goal: "Write blog posts"
- Good Goal: "Optimize content for search engines to improve rankings"

#### Crafting Detailed Backstories

**Essential Elements:**

1. **Experience Level**
   - "You have 10 years of experience..."
   - "You are a junior analyst with 2 years..."

2. **Specific Expertise**
   - "You specialize in Python and data science..."
   - "You have deep knowledge of healthcare regulations..."

3. **Work Style**
   - "You are methodical and detail-oriented..."
   - "You work quickly and focus on high-impact tasks..."

4. **Past Achievements**
   - "You've helped 50+ companies improve their SEO..."
   - "You've published research in top-tier journals..."

5. **Personality Traits** (if relevant)
   - "You are patient and thorough..."
   - "You are creative and think outside the box..."

**Example Evolution:**

**Basic Backstory:**
```
"You are a researcher."
```

**Better Backstory:**
```
"You are a researcher with 5 years of experience."
```

**Best Backstory:**
```
"You are a research analyst with 5 years of experience in technology 
and business intelligence. You excel at finding reliable sources, 
synthesizing complex information, and identifying key insights. 
You've helped dozens of companies make data-driven decisions. 
You're known for your thoroughness and ability to explain complex 
concepts simply."
```

#### Common Patterns

**Pattern 1: The Specialist**
- Role: Specific domain expert
- Goal: Achieve excellence in that domain
- Backstory: Deep expertise, years of experience

**Pattern 2: The Coordinator**
- Role: Manager or coordinator
- Goal: Ensure smooth collaboration
- Backstory: Leadership experience, communication skills

**Pattern 3: The Quality Checker**
- Role: Reviewer or editor
- Goal: Ensure quality and accuracy
- Backstory: Attention to detail, high standards

### 3. Instructor Examples

#### Example 1: Role-Goal Alignment

```python
from crewai import Agent

# Well-aligned agent
seo_specialist = Agent(
    role='SEO Optimization Specialist',
    goal='Improve content visibility in search engines through keyword 
          optimization and technical SEO',
    backstory="""You are an SEO expert with 8 years of experience helping 
    websites rank on Google. You've worked with Fortune 500 companies and 
    understand both on-page and technical SEO. You're skilled at keyword 
    research, content optimization, and analyzing search trends."""
)

# Notice how:
# - Role: SEO Specialist (what)
# - Goal: Improve visibility (why)
# - Backstory: 8 years SEO experience (how)
# All align perfectly!
```

Execution flow:
- The agent receives tasks related to SEO
- It uses its backstory to approach SEO problems with expertise
- The goal guides it toward improving search visibility
- Everything works together cohesively

#### Example 2: Contrasting Agents

```python
from crewai import Agent

# Two agents with different approaches to similar work
quick_writer = Agent(
    role='Fast Content Writer',
    goal='Produce high-quality content quickly to meet tight deadlines',
    backstory="""You are a content writer who excels at working under 
    pressure. You can produce well-written articles in record time without 
    sacrificing quality. You're skilled at quickly researching topics and 
    turning them into engaging content. You've written hundreds of articles 
    for news sites and blogs."""
)

thorough_writer = Agent(
    role='In-Depth Content Writer',
    goal='Create comprehensive, deeply researched content that provides 
          exceptional value',
    backstory="""You are a meticulous content writer who believes in 
    thorough research and comprehensive coverage. You spend time ensuring 
    every detail is accurate and every angle is covered. You've written 
    award-winning long-form articles and in-depth guides. Quality over 
    speed is your motto."""
)

# Same general role (writer), but different approaches
# Choose based on your needs!
```

Execution flow:
- `quick_writer` will prioritize speed and efficiency
- `thorough_writer` will prioritize depth and accuracy
- Both are writers, but their backstories create different behaviors
- You can assign tasks based on your priorities

#### Example 3: Hierarchical Roles

```python
from crewai import Agent

# Manager agent
project_manager = Agent(
    role='Project Manager',
    goal='Coordinate team efforts and ensure project success',
    backstory="""You are an experienced project manager with 10 years 
    of experience leading technical teams. You excel at breaking down 
    complex projects, assigning tasks appropriately, and ensuring 
    deadlines are met. You're skilled at communication and conflict 
    resolution."""
)

# Worker agents
developer = Agent(
    role='Software Developer',
    goal='Build high-quality software features',
    backstory="""You are a skilled developer with 5 years of experience 
    in Python and web development. You write clean, maintainable code 
    and follow best practices."""
)

tester = Agent(
    role='QA Tester',
    goal='Ensure software quality through thorough testing',
    backstory="""You are a detail-oriented QA engineer with 4 years of 
    experience. You create comprehensive test plans and catch bugs before 
    they reach production."""
)

# Manager coordinates, workers execute
```

Execution flow:
- Manager receives high-level tasks and breaks them down
- Manager delegates to appropriate workers
- Workers focus on their specific expertise
- Manager coordinates and combines results

#### Example 4: Domain Expertise

```python
from crewai import Agent

# Legal domain agent
legal_researcher = Agent(
    role='Legal Research Specialist',
    goal='Find accurate legal information and precedents',
    backstory="""You are a legal researcher with a JD and 7 years of 
    experience in corporate law. You have access to legal databases and 
    understand how to find relevant case law, statutes, and regulations. 
    You're extremely careful about legal accuracy and always cite primary 
    sources. You understand the importance of legal precision."""
)

# Financial domain agent
financial_analyst = Agent(
    role='Financial Analyst',
    goal='Analyze financial data and provide investment insights',
    backstory="""You are a CFA-certified financial analyst with 9 years 
    of experience in equity research. You specialize in technology 
    companies and have a deep understanding of financial statements, 
    valuation models, and market trends. You're known for your accurate 
    predictions and thorough analysis."""
)

# Each agent has deep domain expertise
```

Execution flow:
- Legal researcher will prioritize accuracy and cite sources
- Financial analyst will use financial models and market data
- Domain expertise in backstory guides specialized behavior
- Agents will use domain-specific language and approaches

### 4. Mini Summary

**Key Takeaways:**
1. **Role, Goal, and Backstory** work together to create agent personality
2. **Roles** should be specific, action-oriented, and non-overlapping
3. **Goals** should be single-focused, measurable, and aligned with roles
4. **Backstories** should include experience, expertise, work style, and achievements
5. **Well-crafted personas** lead to consistent, high-quality agent behavior

---

## Note 3: Designing and Assigning Tasks

### 1. Introduction

A **Task** in CrewAI is a specific piece of work assigned to an agent. But designing effective tasks isn't just about writing descriptions—it's about creating assignments that:
- Leverage agent strengths
- Have clear success criteria
- Flow logically with dependencies
- Produce useful outputs for downstream tasks

Think of tasks like project tickets: they need to be clear, actionable, and connected to the overall workflow.

Benefits:
- **Clarity**: Well-designed tasks produce better results
- **Efficiency**: Clear tasks reduce confusion and rework
- **Collaboration**: Task dependencies enable agent collaboration
- **Quality**: Specific expected outputs ensure quality standards

### 2. Deep-Dive Explanation

#### The Task Structure

Every CrewAI task has these components:

```python
Task(
    description='...',        # What needs to be done
    agent=agent_instance,     # Who will do it
    context=[task1, task2],   # What information to use
    expected_output='...'     # What success looks like
)
```

#### Component 1: Description

The **description** tells the agent what to do. It should be:
- **Specific**: Clear, actionable instructions
- **Complete**: Include all necessary information
- **Contextual**: Provide relevant background
- **Goal-oriented**: Focus on the desired outcome

**Good descriptions:**
- "Research the latest AI trends in healthcare. Focus on applications in diagnostics and treatment. Find at least 5 recent sources from 2024."
- "Write a 1000-word blog post about Python async programming. Use the research findings as your source material. Target audience: intermediate developers."

**Bad descriptions:**
- "Do research" (too vague)
- "Write something" (no specifics)
- "Analyze data and write report and create visuals" (too many tasks)

#### Component 2: Agent Assignment

Assign tasks to agents based on:
- **Role match**: Does the agent's role fit the task?
- **Expertise**: Does the agent have the right skills?
- **Workload**: Is the agent already overloaded?

**Good assignment:**
- Research task → Research Specialist agent
- Writing task → Content Writer agent
- Editing task → Editor agent

**Bad assignment:**
- Research task → Writer agent (wrong expertise)
- Writing task → Researcher agent (wrong role)

#### Component 3: Context (Dependencies)

**Context** connects tasks together. It:
- Passes information from one task to another
- Creates task dependencies
- Enables agent collaboration
- Ensures proper execution order

**How it works:**
```python
task1 = Task(description='Research topic', agent=researcher)
task2 = Task(description='Write article', agent=writer, context=[task1])
# task2 will receive task1's output as context
```

#### Component 4: Expected Output

**Expected output** defines success criteria. It should specify:
- **Format**: What form should the output take?
- **Content**: What should be included?
- **Quality**: What standards should be met?

**Good expected outputs:**
- "A 1000-word blog post in markdown format with headers, code examples, and a conclusion"
- "A research report with at least 5 sources, key findings, and recommendations"

**Bad expected outputs:**
- "Something good" (too vague)
- "A report" (no specifics)

#### Task Design Principles

**Principle 1: One Task, One Purpose**
- Each task should do ONE thing well
- Avoid combining multiple unrelated activities

**Principle 2: Appropriate Granularity**
- Not too big (hard to complete)
- Not too small (overhead outweighs benefit)
- Just right (focused but meaningful)

**Principle 3: Clear Dependencies**
- Make dependencies explicit
- Ensure logical flow
- Avoid circular dependencies

**Principle 4: Measurable Success**
- Define what "done" looks like
- Include quality criteria
- Specify output format

### 3. Instructor Examples

#### Example 1: Basic Task Creation

```python
from crewai import Agent, Task

researcher = Agent(
    role='Research Specialist',
    goal='Find accurate information',
    backstory='Expert researcher...'
)

research_task = Task(
    description='Research the latest developments in quantum computing. \
                 Focus on recent breakthroughs in 2024. Find information \
                 about quantum supremacy, error correction, and practical \
                 applications.',
    agent=researcher,
    expected_output='A research summary with key findings, sources, and \
                     recent developments in quantum computing.'
)

# Simple, clear task
```

Execution flow:
- Agent receives the task description
- Uses its backstory to guide research approach
- Produces output matching expected_output format
- Result is stored for use in other tasks

#### Example 2: Task with Dependencies

```python
from crewai import Agent, Task

researcher = Agent(role='Researcher', ...)
writer = Agent(role='Writer', ...)
editor = Agent(role='Editor', ...)

# Task 1: No dependencies
research_task = Task(
    description='Research AI trends in 2024',
    agent=researcher,
    expected_output='Research report with trends and sources'
)

# Task 2: Depends on Task 1
write_task = Task(
    description='Write a comprehensive article about AI trends based on \
                 the research. Include an introduction, main sections \
                 for each trend, and a conclusion.',
    agent=writer,
    context=[research_task],  # Uses research_task output
    expected_output='2000-word article in markdown format'
)

# Task 3: Depends on Task 2
edit_task = Task(
    description='Edit and polish the article. Check for grammar, clarity, \
                 and flow. Ensure it follows best practices for blog posts.',
    agent=editor,
    context=[write_task],  # Uses write_task output
    expected_output='Polished, publication-ready article'
)
```

Execution flow:
1. `research_task` executes first (no dependencies)
2. Output is stored
3. `write_task` receives research output as context
4. Writer uses research to write article
5. `edit_task` receives article as context
6. Editor polishes the article
7. Final output is the edited article

#### Example 3: Parallel Tasks

```python
from crewai import Agent, Task

researcher_tech = Agent(role='Tech Researcher', ...)
researcher_market = Agent(role='Market Researcher', ...)
analyst = Agent(role='Analyst', ...)

# These tasks can run in parallel (no dependencies)
tech_research = Task(
    description='Research technical aspects of AI',
    agent=researcher_tech,
    expected_output='Technical research report'
)

market_research = Task(
    description='Research market trends in AI',
    agent=researcher_market,
    expected_output='Market analysis report'
)

# This task depends on both above tasks
analysis_task = Task(
    description='Combine technical and market research to create \
                 comprehensive analysis',
    agent=analyst,
    context=[tech_research, market_research],  # Uses both outputs
    expected_output='Combined analysis report'
)
```

Execution flow:
- `tech_research` and `market_research` can execute simultaneously
- Both complete independently
- `analysis_task` waits for both to complete
- Analyst receives both outputs and combines them

#### Example 4: Detailed Task Description

```python
from crewai import Agent, Task

seo_specialist = Agent(role='SEO Specialist', ...)

seo_task = Task(
    description="""Optimize the following blog post for SEO:
    
    1. Identify primary and secondary keywords
    2. Optimize title and meta description
    3. Ensure keyword density between 1-2%
    4. Add internal linking suggestions
    5. Optimize header structure (H1, H2, H3)
    6. Ensure readability score above 60
    
    Target keyword: 'Python async programming'
    Target audience: Intermediate Python developers
    """,
    agent=seo_specialist,
    expected_output="""SEO-optimized blog post with:
    - Optimized title and meta description
    - Keyword-optimized content (1-2% density)
    - Proper header structure
    - Internal linking suggestions
    - Readability score above 60
    """
)

# Very specific, actionable task
```

Execution flow:
- Agent receives detailed instructions
- Can follow step-by-step checklist
- Expected output is clear and measurable
- Easy to verify success

### 4. Mini Summary

**Key Takeaways:**
1. **Task descriptions** should be specific, complete, and goal-oriented
2. **Agent assignment** should match role and expertise
3. **Context/dependencies** enable agent collaboration and information flow
4. **Expected outputs** define success criteria and output format
5. **Well-designed tasks** lead to better results and smoother workflows

---

## Day Summary / Key Takeaways

### What We Learned Today

1. **Creating Agents**: Define role, goal, and backstory to create effective AI workers
2. **Crafting Roles**: Be specific, action-oriented, and avoid overlap
3. **Writing Goals**: Single focus, measurable, aligned with role
4. **Designing Backstories**: Include experience, expertise, work style, and achievements
5. **Designing Tasks**: Create clear, actionable assignments with proper dependencies
6. **Task Dependencies**: Use context to connect tasks and enable collaboration

### Key Insights

- **Agent persona** (role + goal + backstory) guides behavior and quality
- **Detailed backstories** lead to better, more consistent outputs
- **Task descriptions** should be specific and actionable
- **Dependencies** (context) enable agents to build on each other's work
- **Expected outputs** define success criteria and ensure quality

### Best Practices

- Create distinct, non-overlapping agent roles
- Write detailed backstories with specific expertise
- Design tasks that leverage agent strengths
- Make dependencies explicit with context
- Define clear expected outputs

### Common Pitfalls to Avoid

- Vague roles like "Helper" or "Assistant"
- Multiple goals in one agent
- Generic backstories without specific expertise
- Tasks that are too vague or too complex
- Missing or unclear dependencies

### Next Steps

Tomorrow, we'll learn about:
- Using tools with agents
- Agent memory (short-term and long-term)
- How agents collaborate and share information
- Building more sophisticated multi-agent systems

### Practice Reminder

Complete today's student tasks to practice creating agents and designing tasks. The mini project will help you build a complete research crew!
