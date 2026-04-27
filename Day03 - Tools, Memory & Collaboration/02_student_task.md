# Day 3 — Student Assignment

Now that you understand tools, memory, and collaboration, let's practice implementing them! These tasks will help you master these advanced CrewAI features.

---

## Task 1: Equip Agents with Tools

### Objective
Practice adding tools to agents and understanding how they extend capabilities.

### Instructions
1. Create **3 agents** for a content creation crew
2. Equip each agent with **appropriate tools**:
   - Research agent: Web search tool
   - Writer agent: File read/write tools
   - Editor agent: File read tool
3. Explain why each tool is appropriate for each agent

### Expected Output
A document showing:
- Agent definitions with tools
- Tool assignments with justifications
- Explanation of how tools extend agent capabilities

### Example Format
```python
from crewai import Agent
from crewai_tools import SerperDevTool, FileReadTool

search_tool = SerperDevTool()
read_tool = FileReadTool()

researcher = Agent(
    role='Research Specialist',
    goal='Find accurate information',
    backstory='...',
    tools=[search_tool]  # Web search for research
)

# Justification: Researcher needs to search the web for 
# current information, so SerperDevTool is essential.
```

### Hints
- Match tools to agent roles
- Consider what each agent needs to accomplish their goals
- Use built-in tools from `crewai_tools`

---

## Task 2: Create a Custom Tool

### Objective
Learn to build custom tools for specific use cases.

### Instructions
1. Design a **custom tool** for one of these scenarios:
   - Weather checker
   - Calculator
   - Text formatter
   - Data validator
   - API caller (conceptual)
2. Implement the tool using the `@tool` decorator
3. Add the tool to an appropriate agent
4. Explain the tool's purpose and usage

### Expected Output
A Python file or document containing:
- Custom tool implementation
- Tool description and parameters
- Agent using the tool
- Example usage

### Example Format
```python
from crewai_tools import tool

@tool("Text Formatter")
def format_text(text: str, format_type: str = "markdown") -> str:
    """Format text according to specified format type.
    
    Args:
        text: The text to format
        format_type: Type of formatting (markdown, html, plain)
        
    Returns:
        Formatted text string
    """
    if format_type == "markdown":
        return f"# {text}"
    elif format_type == "html":
        return f"<h1>{text}</h1>"
    else:
        return text

# Use in agent
formatter_agent = Agent(
    role='Content Formatter',
    tools=[format_text],
    ...
)
```

---

## Task 3: Implement Task Context Flow

### Objective
Practice creating information flow between agents through task context.

### Instructions
1. Design a **3-agent workflow** (e.g., Research → Analyze → Report)
2. Create **3 tasks** with proper dependencies:
   - Task 1: No dependencies
   - Task 2: Depends on Task 1
   - Task 3: Depends on Task 2 (and optionally Task 1)
3. Document the information flow
4. Explain how context enables collaboration

### Expected Output
A document showing:
- Task definitions with context dependencies
- Visual flow diagram
- Explanation of information flow
- How each agent uses previous outputs

### Example Format
```
Task Flow:
Research → Analysis → Report

Task 1: Research Topic
- Agent: Researcher
- Context: None
- Output: Research findings

Task 2: Analyze Findings
- Agent: Analyst
- Context: [Task 1]  # Receives research findings
- Output: Analysis results

Task 3: Create Report
- Agent: Writer
- Context: [Task 1, Task 2]  # Receives both outputs
- Output: Final report

Information Flow:
Research findings → Analyst uses → Analysis results
Research findings + Analysis → Writer uses → Final report
```

---

## Task 4: Design Memory Strategy

### Objective
Understand when and how to use memory in crews.

### Instructions
1. Choose **2 scenarios**:
   - Scenario A: Needs short-term memory only
   - Scenario B: Needs long-term memory
2. For each scenario:
   - Explain why that memory type is needed
   - Design the memory implementation
   - Show how agents would use memory

### Expected Output
A document with 2 scenarios, each containing:
- Scenario description
- Memory type needed (short-term vs long-term)
- Implementation approach
- Usage examples

### Example Format
```
Scenario A: One-Time Content Creation
Memory Type: Short-term only

Why: Content is created once, no need to remember across sessions
Implementation: Use task context (context=[task])
Usage: Writer receives research context, creates content, done.

Scenario B: Customer Support Assistant
Memory Type: Long-term

Why: Need to remember past conversations, user preferences, solutions
Implementation: Enable memory=True, use vector store
Usage: Agent recalls previous interactions, learns user preferences
```

---

## Task 5: Multi-Agent Information Sharing

### Objective
Design effective information sharing between multiple agents.

### Instructions
1. Create a **4-agent crew** with different roles
2. Design **5-6 tasks** that require information sharing
3. Show how information flows:
   - From single source to multiple agents
   - From multiple sources to single agent
   - Circular dependencies (if any)
4. Create a visual diagram of information flow

### Expected Output
A document containing:
- Agent definitions
- Task definitions with dependencies
- Information flow diagram
- Explanation of sharing patterns

### Example Format
```
Agents: Researcher A, Researcher B, Analyst, Writer

Tasks:
1. Research Tech (Researcher A) → Output A
2. Research Market (Researcher B) → Output B
3. Analyze Both (Analyst) → Uses Output A + B
4. Write Report (Writer) → Uses Output A + B + Analysis

Information Flow:
    Researcher A ──┐
                   ├──→ Analyst ──→ Writer
    Researcher B ──┘
    
Pattern: Multiple sources → Single agent → Final output
```

---

## Task 6: Build Tool-Enabled Workflow

### Objective
Create a complete workflow combining tools, memory, and collaboration.

### Instructions
1. Design a **complete crew** with:
   - 3-4 agents with different tools
   - 4-5 tasks with dependencies
   - Memory strategy (short-term or long-term)
   - Clear information flow
2. Implement the crew (code or detailed design)
3. Document:
   - Tool assignments
   - Memory usage
   - Collaboration patterns
   - Expected workflow

### Expected Output
A complete crew design/implementation showing:
- All agents with their tools
- All tasks with dependencies
- Memory configuration
- Execution flow
- Expected outputs

### Example Structure
```
Crew: Research & Analysis Pipeline

Agents:
1. Web Researcher (tools: SerperDevTool)
2. File Analyst (tools: FileReadTool)
3. Report Writer (tools: FileWriteTool)

Tasks:
1. Web Research → Web Researcher → Research data
2. Analyze Files → File Analyst → Analysis data
3. Write Report → Report Writer (context: [Task 1, Task 2]) → Final report

Memory: Short-term (task context)

Flow: Research + Analysis → Combined → Report
```

---

## General Guidelines

- **Match tools to roles**: Each agent should have tools relevant to their role
- **Design clear dependencies**: Make information flow obvious
- **Use memory appropriately**: Short-term for single sessions, long-term for persistence
- **Document thoroughly**: Explain your design decisions

## Submission Checklist

Before moving to the mini project:
- [ ] Task 1: Agents equipped with appropriate tools
- [ ] Task 2: Custom tool created and implemented
- [ ] Task 3: Task context flow designed
- [ ] Task 4: Memory strategy designed for 2 scenarios
- [ ] Task 5: Multi-agent information sharing designed
- [ ] Task 6: Complete tool-enabled workflow built

## Next Steps

Once completed, you'll be ready for the **Mini Project** where you'll build a complete tool-enabled knowledge crew!
