# Day 4 — Student Assignment

Now that you understand workflows and orchestration, let's practice designing and debugging complex multi-agent systems!

---

## Task 1: Design Execution Flow

### Objective
Practice mapping out how crews execute tasks.

### Instructions
1. Create a **crew design** with 4-5 tasks and dependencies
2. Draw the **execution flow** showing:
   - Task execution order
   - Dependencies between tasks
   - Context flow
   - Parallel opportunities (if any)
3. Explain the execution phases (planning, execution, completion)

### Expected Output
A document with:
- Crew design (agents and tasks)
- Visual execution flow diagram
- Explanation of execution phases
- Identification of parallel opportunities

### Example Format
```
Crew: Content Creation Pipeline

Tasks:
1. Research (no dependencies)
2. Outline (depends on 1)
3. Write (depends on 2)
4. Edit (depends on 3)

Execution Flow:
Task1 → Task2 → Task3 → Task4

Phases:
1. Planning: Analyze dependencies, plan order
2. Execution: Execute tasks sequentially
3. Completion: Return final result
```

---

## Task 2: Compare Process Types

### Objective
Understand when to use Sequential vs Hierarchical processes.

### Instructions
1. Design **2 scenarios**:
   - Scenario A: Best suited for Sequential
   - Scenario B: Best suited for Hierarchical
2. For each scenario:
   - Design the crew
   - Choose process type
   - Justify your choice
   - Show execution flow
   - Explain advantages

### Expected Output
A document with 2 scenarios, each containing:
- Scenario description
- Crew design
- Process type choice
- Justification
- Execution flow
- Advantages of chosen process

### Example Format
```
Scenario A: Blog Post Creation
Process: Sequential

Crew: Researcher → Writer → Editor
Flow: Linear, clear dependencies

Why Sequential:
- Tasks have clear linear dependencies
- Each step builds on previous
- Simple coordination needed
- Predictable execution

Advantages:
- Easy to understand and debug
- Predictable execution order
- Simple to implement
```

---

## Task 3: Debug a Crew

### Objective
Practice debugging multi-agent systems.

### Instructions
1. Find or create a **crew with issues** (or use provided example)
2. Identify **3-5 problems**:
   - Missing dependencies
   - Incorrect context passing
   - Agent/task mismatches
   - Process type issues
   - Other bugs
3. Fix each problem
4. Explain the fixes

### Expected Output
A document showing:
- Original problematic crew
- List of identified issues
- Fixed crew
- Explanation of fixes

### Example Format
```
Issue 1: Missing Context
Problem: Task2 needs Task1 output but context not specified
Fix: Add context=[task1] to Task2
Explanation: Without context, Task2 can't access Task1 results

Issue 2: Wrong Process Type
Problem: Using Sequential for independent parallel tasks
Fix: Change to Hierarchical with manager
Explanation: Independent tasks can run in parallel for speed
```

---

## Task 4: Optimize Execution

### Objective
Learn to optimize crew performance.

### Instructions
1. Take a **sequential crew** with 4-5 tasks
2. Identify **optimization opportunities**:
   - Tasks that can run in parallel
   - Unnecessary dependencies
   - Redundant tasks
   - Context optimization
3. Create an **optimized version**
4. Explain improvements

### Expected Output
A document showing:
- Original crew design
- Identified optimization opportunities
- Optimized crew design
- Performance improvements
- Explanation of optimizations

### Example Format
```
Original: Sequential, 4 tasks, ~20 minutes total

Optimizations:
1. Tasks 1-3 are independent → Can run in parallel
2. Task 4 depends on all → Use hierarchical process
3. Reduce context size → Summarize instead of full output

Optimized: Hierarchical, parallel tasks 1-3, ~8 minutes total

Improvement: 60% faster execution
```

---

## Task 5: Design Complex Workflow

### Objective
Design a complex multi-agent workflow.

### Instructions
1. Design a **complex workflow** with:
   - 5+ agents
   - 6+ tasks
   - Mixed dependencies (some parallel, some sequential)
   - Multiple context sources
2. Choose appropriate **process type**
3. Document:
   - Workflow structure
   - Execution flow
   - Context passing
   - Expected performance

### Expected Output
A complete workflow design with:
- Agent definitions
- Task definitions with dependencies
- Process type selection
- Execution flow diagram
- Context flow documentation
- Performance estimates

### Example Structure
```
Complex Workflow: Product Development Pipeline

Agents: 6 (Manager, Designer, Developer, Tester, Writer, Reviewer)
Tasks: 8 (Design, Dev1, Dev2, Test1, Test2, Write, Review, Deploy)

Process: Hierarchical (manager coordinates)

Flow:
    Design ──┐
    Dev1 ───┼──→ Test1 ──┐
    Dev2 ───┘            ├──→ Review → Deploy
    Write ────────────────┘
    Test2 ────────────────┘

Context: Multiple sources feed into testing and review
```

---

## Task 6: Error Handling Strategy

### Objective
Design error handling for robust crews.

### Instructions
1. Design a **crew with error handling**:
   - Retry logic for failed tasks
   - Fallback behaviors
   - Error logging
   - Recovery strategies
2. Document:
   - Error scenarios
   - Handling strategies
   - Retry configuration
   - Fallback plans

### Expected Output
A document showing:
- Crew design with error handling
- Error scenarios identified
- Handling strategies for each
- Retry and fallback configurations
- Error recovery flow

### Example Format
```
Error Scenarios:
1. API failure in research task
2. Agent timeout
3. Invalid output format
4. Context missing

Handling:
1. Retry 3 times, then use cached data
2. Increase timeout, retry once
3. Validate output, request correction
4. Skip dependent tasks, log error

Retry Config:
- max_iter: 3
- timeout: 300s
- fallback: Use previous results
```

---

## General Guidelines

- **Think systematically**: Map out execution flows
- **Consider performance**: Look for optimization opportunities
- **Plan for errors**: Design robust error handling
- **Document clearly**: Explain your design decisions

## Submission Checklist

Before moving to mini project:
- [ ] Task 1: Execution flow designed
- [ ] Task 2: Process types compared for 2 scenarios
- [ ] Task 3: Crew debugged and fixed
- [ ] Task 4: Execution optimized
- [ ] Task 5: Complex workflow designed
- [ ] Task 6: Error handling strategy designed

## Next Steps

Once completed, you'll be ready for the **Mini Project** where you'll build a hierarchical content production crew!
