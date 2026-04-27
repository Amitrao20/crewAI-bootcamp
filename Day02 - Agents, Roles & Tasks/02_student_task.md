# Day 2 — Student Assignment

Now that you understand agents, roles, and tasks, let's practice creating them! These hands-on tasks will help you master CrewAI agent and task design.

---

## Task 1: Create Three Specialized Agents

### Objective
Practice creating agents with distinct roles, goals, and backstories.

### Instructions
1. Choose a domain (e.g., content creation, customer support, data analysis)
2. Create **3 agents** for this domain, each with:
   - A specific, non-overlapping role
   - A clear, single-focused goal
   - A detailed backstory (3-4 sentences) that includes:
     - Years of experience
     - Specific expertise
     - Work style or approach
     - Relevant achievements

### Expected Output
A document with 3 agent definitions, each containing:
- Role name
- Goal statement
- Backstory (detailed)
- Brief explanation of why this agent is needed

### Example Format
```python
Agent 1: Research Specialist
Role: Senior Research Analyst
Goal: Find accurate, up-to-date information from reliable sources
Backstory: You are a research analyst with 8 years of experience in 
technology and business intelligence. You excel at finding reliable 
sources, verifying information, and synthesizing complex data into 
clear insights. You've helped dozens of companies make data-driven 
decisions. You're known for your thoroughness and ability to explain 
complex concepts simply.

Why needed: Provides the foundation of accurate information for 
downstream tasks.
```

### Hints
- Make roles distinct (no overlap)
- Goals should be specific and measurable
- Backstories should guide behavior, not just describe

---

## Task 2: Design Task Dependencies

### Objective
Understand how to structure tasks with proper dependencies and context flow.

### Instructions
1. Using your 3 agents from Task 1, create **4-5 tasks**
2. For each task, specify:
   - Task description (detailed and actionable)
   - Assigned agent
   - Dependencies (which tasks must complete first)
   - Expected output format
3. Create a visual flow diagram showing task dependencies

### Expected Output
A document containing:
- List of tasks with full details
- Dependency graph (text-based or visual)
- Explanation of why dependencies exist
- Expected execution order

### Example Format
```
Task 1: Research Topic
- Agent: Research Specialist
- Description: Research the latest trends in [domain]. Find at least 
  5 recent sources from 2024. Focus on [specific aspects].
- Dependencies: None
- Expected Output: Research report with key findings and sources

Task 2: Create Outline
- Agent: Content Strategist
- Description: Create a detailed outline for an article based on the 
  research findings. Include introduction, main sections, and conclusion.
- Dependencies: Task 1 (needs research results)
- Expected Output: Article outline with section headings and key points

[Visual Flow]
Task 1 → Task 2 → Task 3 → Task 4
```

### Hints
- Dependencies should be logical and necessary
- Each task should build on previous tasks
- Consider parallel execution opportunities

---

## Task 3: Refine Agent Backstories

### Objective
Learn to write effective backstories that guide agent behavior.

### Instructions
1. Take these **basic agent definitions** and enhance them:

**Basic Version 1:**
```
Role: Writer
Goal: Write content
Backstory: You are a writer.
```

**Basic Version 2:**
```
Role: Analyst
Goal: Analyze data
Backstory: You have experience analyzing data.
```

**Basic Version 3:**
```
Role: Researcher
Goal: Do research
Backstory: You research things.
```

2. For each, create an **enhanced version** with:
   - Specific role name
   - Detailed goal
   - Comprehensive backstory (4-5 sentences) including:
     - Years of experience
     - Specific expertise areas
     - Work style/approach
     - Past achievements
     - Personality traits (if relevant)

### Expected Output
A before/after comparison showing:
- Original basic definition
- Enhanced definition
- Explanation of improvements
- How the enhancements guide behavior

### Example
```
BEFORE:
Role: Writer
Goal: Write content
Backstory: You are a writer.

AFTER:
Role: Technical Content Writer
Goal: Create engaging, well-structured technical articles that help 
developers learn new concepts
Backstory: You are a technical content writer with 6 years of 
experience writing for developer audiences. You specialize in 
explaining complex technical concepts in accessible ways. You've 
written over 200 articles for major tech blogs and have a talent 
for using code examples and analogies. You're known for your clear 
writing style and ability to balance depth with readability.

Improvements:
- Specific role (Technical Content Writer vs generic Writer)
- Detailed goal with target audience
- Experience level (6 years)
- Specialization (technical content for developers)
- Quantifiable achievements (200+ articles)
- Work style (clear, accessible)
```

---

## Task 4: Create Task Descriptions

### Objective
Practice writing clear, actionable task descriptions.

### Instructions
1. Write **5 task descriptions** for different scenarios:
   - A research task
   - A writing task
   - An analysis task
   - A review/editing task
   - A creative task

2. For each task description, ensure it includes:
   - Clear objective
   - Specific instructions
   - Context or background information
   - Success criteria

### Expected Output
5 task descriptions, each with:
- Full task description text
- Breakdown of key elements (objective, instructions, context, criteria)
- Explanation of why it's effective

### Example Format
```
Task: Research Latest AI Developments

Description:
Research the latest developments in artificial intelligence from 
January 2024 to present. Focus on three areas:
1. Large language model advancements
2. AI applications in healthcare
3. Regulatory changes affecting AI

Find at least 10 recent sources from reputable publications, 
academic journals, or industry reports. For each development, 
note the date, source, key points, and potential impact.

Breakdown:
- Objective: Research AI developments (Jan 2024 - present)
- Instructions: Focus on 3 specific areas, find 10+ sources
- Context: Recent timeframe, reputable sources
- Success Criteria: 10+ sources with dates, key points, impact

Why Effective:
- Specific timeframe and focus areas
- Clear instructions on what to find
- Quality criteria (reputable sources)
- Structured output format
```

---

## Task 5: Design Agent-Task Matching

### Objective
Learn to match tasks to the right agents based on roles and expertise.

### Instructions
1. Create **4 agents** with different specializations
2. Create **6 tasks** that require different expertise
3. Match each task to the most appropriate agent
4. For mismatches, explain why they wouldn't work

### Expected Output
A matching exercise showing:
- List of agents with their roles and expertise
- List of tasks with requirements
- Task-to-agent matches with justifications
- Examples of poor matches and why they fail

### Example Format
```
Agents:
1. Data Scientist - Expert in statistical analysis and ML
2. Business Analyst - Expert in market research and strategy
3. Technical Writer - Expert in documentation and tutorials
4. UX Designer - Expert in user experience and design

Tasks:
A. Analyze customer behavior data to identify trends
B. Write API documentation for a new service
C. Research competitor pricing strategies
D. Design user flow for mobile app
E. Build predictive model for sales forecasting
F. Create user onboarding tutorial

Matches:
A → Data Scientist (requires statistical analysis)
B → Technical Writer (requires documentation expertise)
C → Business Analyst (requires market research)
D → UX Designer (requires design expertise)
E → Data Scientist (requires ML modeling)
F → Technical Writer (requires tutorial creation)

Poor Match Example:
Task A (data analysis) → UX Designer
Why it fails: UX Designer lacks statistical analysis expertise. 
They focus on user experience, not data modeling.
```

---

## Task 6: Build a Complete Task Chain

### Objective
Design a complete workflow with multiple agents and tasks.

### Instructions
1. Choose a complex problem that requires multiple steps
2. Design a complete task chain with:
   - **4-6 tasks** minimum
   - **3-4 agents** minimum
   - Clear dependencies
   - Logical flow
3. Document:
   - Overall workflow goal
   - Each task in detail
   - Agent assignments
   - Dependency chain
   - Expected final output

### Expected Output
A complete workflow design document containing:
- Problem statement
- Workflow overview
- Detailed task breakdown
- Agent assignments
- Dependency diagram
- Execution flow
- Expected outcomes

### Example Structure
```
Workflow: Content Creation Pipeline

Problem: Create high-quality, SEO-optimized blog content

Agents:
1. Research Specialist
2. Content Writer
3. SEO Specialist
4. Editor

Tasks:
1. Research Topic (Research Specialist)
   → Output: Research report
   
2. Create Outline (Content Writer, uses Task 1)
   → Output: Article outline
   
3. Write Draft (Content Writer, uses Task 2)
   → Output: Article draft
   
4. Optimize SEO (SEO Specialist, uses Task 3)
   → Output: SEO-optimized article
   
5. Edit & Polish (Editor, uses Task 4)
   → Output: Final article

Dependency Chain:
Task 1 → Task 2 → Task 3 → Task 4 → Task 5

Expected Final Output:
Publication-ready, SEO-optimized blog article
```

---

## General Guidelines

- **Be specific**: Vague definitions lead to poor results
- **Think practically**: Consider real-world constraints
- **Focus on quality**: Better to have fewer, well-defined agents/tasks
- **Document clearly**: Your designs should be understandable to others

## Submission Checklist

Before moving to the mini project, ensure you've completed:
- [ ] Task 1: Created 3 specialized agents
- [ ] Task 2: Designed task dependencies
- [ ] Task 3: Refined agent backstories
- [ ] Task 4: Created 5 task descriptions
- [ ] Task 5: Matched tasks to agents
- [ ] Task 6: Built a complete task chain

## Next Steps

Once you've completed these tasks, you'll be ready for the **Mini Project** where you'll build a complete research crew with multiple agents and tasks!
