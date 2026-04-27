# Day 1 — Student Assignment

Welcome to your first hands-on assignment! These tasks will help you understand multi-agent systems and CrewAI's core concepts through practice.

---

## Task 1: Compare Single vs Multi-Agent Approaches

### Objective
Understand when multi-agent systems provide value over single-agent systems.

### Instructions
1. Think of a complex problem that requires multiple steps (e.g., writing a research paper, planning a trip, analyzing a business)
2. Describe how a **single agent** would approach this problem
3. Describe how a **multi-agent system** would approach the same problem
4. List the advantages and disadvantages of each approach

### Expected Output
- A written comparison (2-3 paragraphs) showing:
  - The problem you chose
  - Single-agent approach with its limitations
  - Multi-agent approach with its benefits
  - When you would choose each approach

### Hints
- Consider problems that require different types of expertise
- Think about tasks that can be parallelized
- Consider quality vs speed trade-offs

---

## Task 2: Identify CrewAI Use Cases

### Objective
Recognize real-world scenarios where CrewAI would be beneficial.

### Instructions
1. List **5 real-world problems** that would benefit from CrewAI
2. For each problem, identify:
   - What agents would be needed (roles)
   - What tasks each agent would perform
   - How agents would collaborate
   - What the expected output would be

### Expected Output
A document with 5 use cases, each containing:
- Problem description
- List of agents with roles
- List of tasks per agent
- Collaboration flow diagram (text-based is fine)
- Expected final output

### Example Format
```
Use Case 1: Content Creation Pipeline
- Agents: Researcher, Writer, Editor, SEO Specialist
- Tasks:
  * Researcher: Find trending topics
  * Writer: Create article draft
  * Editor: Polish content
  * SEO Specialist: Optimize for search
- Flow: Researcher → Writer → Editor → SEO Specialist
- Output: SEO-optimized blog post
```

---

## Task 3: Design Your First Crew Structure

### Objective
Create a conceptual design for a CrewAI crew without writing code.

### Instructions
1. Choose a problem domain (e.g., customer support, content creation, data analysis)
2. Design a crew with:
   - **3-4 agents** (define their roles, goals, and backstories conceptually)
   - **3-5 tasks** (describe what each task does)
   - **Task dependencies** (which tasks depend on others)
   - **Process type** (Sequential or Hierarchical) and why

### Expected Output
A structured document showing:
- Problem domain
- Agent definitions (role, goal, backstory for each)
- Task definitions (description, assigned agent, dependencies)
- Process choice with justification
- Visual flow diagram (ASCII art or text description)

### Example Structure
```
Domain: E-commerce Product Research

Agents:
1. Market Researcher
   - Role: Research market trends
   - Goal: Find competitive products and pricing
   - Backstory: 10 years in market research

2. Product Analyst
   - Role: Analyze product features
   - Goal: Compare features and quality
   - Backstory: Former product manager

Tasks:
1. Research competitors (Market Researcher)
2. Analyze product features (Product Analyst) → depends on Task 1
3. Create comparison report (Product Analyst) → depends on Task 2

Process: Sequential (tasks have clear dependencies)
```

---

## Task 4: Map Concepts to Real-World Analogies

### Objective
Deepen understanding by connecting CrewAI concepts to familiar real-world scenarios.

### Instructions
Create analogies for each CrewAI concept:

1. **Agent** → Real-world equivalent
2. **Task** → Real-world equivalent
3. **Crew** → Real-world equivalent
4. **Process (Sequential)** → Real-world equivalent
5. **Process (Hierarchical)** → Real-world equivalent

For each analogy, explain:
- What makes it similar
- What makes it different
- When you'd see this pattern in real life

### Expected Output
A document with 5 analogies, each containing:
- The CrewAI concept
- The real-world analogy
- Similarities (3-4 points)
- Differences (2-3 points)
- Real-world examples

### Example
```
Concept: Agent
Analogy: Employee with a job title

Similarities:
- Both have specific roles and responsibilities
- Both have expertise in their domain
- Both work towards defined goals
- Both can use tools to accomplish tasks

Differences:
- Agents are AI-powered, employees are human
- Agents can be instantiated multiple times
- Agents don't need breaks or motivation

Real-world examples:
- Software engineer at a tech company
- Chef at a restaurant
- Doctor at a hospital
```

---

## Task 5: Identify Process Type Scenarios

### Objective
Understand when to use Sequential vs Hierarchical processes.

### Instructions
For each scenario below, determine whether it should use **Sequential** or **Hierarchical** process and explain why:

1. **Scenario A**: Research → Write → Edit → Publish (content pipeline)
2. **Scenario B**: Three analysts independently analyzing different datasets, then combining results
3. **Scenario C**: Customer inquiry → Route to specialist → Generate response → Send email
4. **Scenario D**: Multiple developers working on different features, coordinated by a tech lead
5. **Scenario E**: Data collection → Data cleaning → Data analysis → Report generation

### Expected Output
A table or list showing:
- Scenario name
- Recommended process type
- Justification (2-3 sentences)
- Key factors that influenced your decision

### Format
```
Scenario A: Sequential
Justification: Tasks have clear dependencies - writing needs research, editing needs writing, publishing needs editing. Each step builds on the previous one.
Key factors: Linear dependency chain, no parallelization possible
```

---

## Task 6: Create a Problem-Solution Mapping

### Objective
Practice identifying problems that CrewAI can solve and designing solutions.

### Instructions
1. Think of **3 problems** you face in your daily work or life
2. For each problem, design a CrewAI solution:
   - What agents would solve this?
   - What would each agent do?
   - How would they work together?
   - What would success look like?

### Expected Output
A document with 3 problem-solution pairs, each containing:
- Problem statement
- CrewAI solution design
- Agent roles and responsibilities
- Task breakdown
- Success criteria

### Example
```
Problem: I spend too much time researching and writing emails

Solution: Email Assistant Crew

Agents:
- Email Analyzer: Understands the email context and intent
- Research Assistant: Finds relevant information quickly
- Response Writer: Crafts professional responses
- Tone Checker: Ensures appropriate tone

Tasks:
1. Analyze incoming email (Email Analyzer)
2. Research needed information (Research Assistant) → uses Task 1
3. Draft response (Response Writer) → uses Tasks 1 & 2
4. Review tone and style (Tone Checker) → uses Task 3

Success: Professional, accurate email responses in under 2 minutes
```

---

## General Guidelines

- **No code required**: These are conceptual exercises to build understanding
- **Be creative**: There are no "wrong" answers, only better or worse designs
- **Think practically**: Consider real-world constraints and use cases
- **Document clearly**: Your explanations should be clear enough for someone else to understand

## Submission Checklist

Before moving to the mini project, ensure you've completed:
- [ ] Task 1: Single vs Multi-Agent comparison
- [ ] Task 2: 5 CrewAI use cases identified
- [ ] Task 3: First crew structure designed
- [ ] Task 4: Concept analogies created
- [ ] Task 5: Process type scenarios analyzed
- [ ] Task 6: 3 problem-solution mappings

## Next Steps

Once you've completed these tasks, you'll be ready for the **Mini Project** where you'll design a complete multi-agent system blueprint!
