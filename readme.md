# Sequential Tasks Agents

## Overview
This project represents a **multi-agent, sequential task execution workflow** built using **Langflow / LFX components** and **LangChain-based agents**. The system is defined entirely through a JSON graph that describes agents, prompts, tools, and their interconnections.

The workflow is designed to:
- Accept a user query
- Perform research and data gathering
- Execute financial analysis
- Refine and edit results
- Deliver a final, high-quality response

This architecture is ideal for complex tasks that benefit from **specialized agents working in sequence** rather than a single monolithic prompt.

---

## Architecture Summary

The system is composed of:
- **3 Core Agents** (Research, Finance, Analysis & Editor)
- **Prompt Nodes** to control agent behavior
- **Tool Components** for external data access and computation
- **Chat Input / Output Nodes** for user interaction
- **Directed Edges** defining execution flow and data passing

Each agent performs a specific responsibility and passes its output to the next stage.

---

## Agents

### 1. Research Agent
**Purpose:**
- Performs factual research and information gathering
- Uses web search tools to retrieve up-to-date or external knowledge

**Key Characteristics:**
- Accepts user input from ChatInput
- Uses Tavily Search as a tool
- Outputs structured research findings

---

### 2. Finance Agent
**Purpose:**
- Handles financial data analysis and market-related queries
- Fetches stock, company, or market data

**Key Characteristics:**
- Uses Yahoo Finance tool
- Receives processed research input
- Produces finance-specific insights

---

### 3. Analysis & Editor Agent
**Purpose:**
- Acts as the final reasoning and polishing layer
- Validates claims
- Improves clarity, structure, and readability

**Key Characteristics:**
- Uses a Calculator tool when needed
- Applies strict editorial standards
- Produces the final response shown to the user

---

## Tools Used

| Tool | Description |
|----|----|
| Tavily Search | Web search for research tasks |
| Yahoo Finance | Financial and stock market data |
| Calculator | Mathematical and numerical calculations |
| Current Date Tool | Injects real-time date context |

---

## Execution Flow

1. **User Input**
   - User enters a query via ChatInput

2. **Research Phase**
   - Research Agent gathers background information

3. **Finance Phase**
   - Finance Agent processes financial or market-related aspects

4. **Synthesis Phase**
   - Outputs from Research and Finance are merged

5. **Analysis & Editing Phase**
   - Final agent verifies, restructures, and refines content

6. **Final Output**
   - Response is delivered via ChatOutput

---

## JSON Structure Explanation

### Nodes
- Define components such as Agents, Prompts, Tools, Inputs, and Outputs
- Each node contains metadata, configuration fields, and runtime behavior

### Edges
- Represent data flow between nodes
- Define which output feeds into which input

### Handles
- Specify exact input/output fields being connected
- Enable type-safe message passing

---

## Key Features

- Modular agent design
- Tool-augmented reasoning
- Sequential task execution
- Schema-based structured output support
- Memory-enabled conversational context

---

## Use Cases

- Financial research reports
- Market analysis workflows
- Multi-step reasoning tasks
- Editorial content generation
- AI-assisted decision support systems

---

## Requirements

- Python 3.9+
- Langflow / LFX
- LangChain
- Pydantic v2
- API keys for:
  - Google Generative AI / OpenAI / Anthropic (configurable)

---

## How to Use

1. Import the JSON into Langflow
2. Configure API keys for selected LLM providers
3. Enable required tools
4. Run the flow
5. Interact via ChatInput

---

## Customization

- Swap LLM providers per agent
- Add or remove tools
- Modify system prompts
- Extend agents for domain-specific tasks

---

## License

This configuration is intended for educational and experimental use. Modify and extend freely.

---

## Author Notes

This setup demonstrates a **production-style multi-agent pipeline** where responsibility is clearly separated and outputs are iteratively improved for quality and reliability.

