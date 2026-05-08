# Pydantic AI - Python Course Outline

A comprehensive beginner to advanced course on building robust AI agents with Pydantic AI, focusing on type safety and structured outputs.

---

## Module 1: Getting Started with Pydantic AI

### 01_demo.py - **Your First Pydantic AI Agent**
- Create your first agent with Pydantic AI
- Define structured output types with Pydantic models
- Configure OpenAI models (OpenAIResponsesModel vs OpenAIChatModel)
- Set model parameters (temperature, top_p, max_tokens, etc.)
- Access usage statistics (tokens, costs, requests)
- Use model settings for fine-tuned control
- **Key Concepts:** Agent creation, structured outputs, model configuration, usage tracking

### 02_demo.py - **Embeddings & Vector Operations**
- Use the `Embedder` class for text embeddings
- Embed single queries with `embed_query()`
- Embed multiple documents with `embed_documents()`
- Calculate embedding costs
- Monitor token usage for embeddings
- **Use Cases:** Semantic search, similarity matching, RAG systems
- **Key Concepts:** Embeddings, vectors, cost calculation

### 03_demo.py - **Multi-Turn Conversations**
- Manage conversation history with `message_history`
- Continue conversations across multiple runs
- Maintain context without re-sending full history
- Use async/await with agents
- **Key Concepts:** Conversation continuity, message history, stateful interactions

### 04_demo.py - **Basic Tools & Dependencies**
- Create tools using decorators (`@agent.tool` and `@agent.tool_plain`)
- Access context with `RunContext`
- Pass dependencies to agents with `deps`
- Compare decorator-based vs explicit tool definitions
- Understand tool execution flow
- **Key Concepts:** Tools, decorators, context, dependencies

### 05_demo.py - **MCP Server Tools**
- Connect to Model Context Protocol (MCP) servers
- Use external tools via MCP integration
- Query remote knowledge bases (DeepWiki example)
- **Key Concepts:** MCP integration, external tools, remote services

### 06_demo.py - **Multiple Toolsets**
- Combine multiple function toolsets
- Organize tools with `FunctionToolset`
- Override and manage tool conflicts
- **Key Concepts:** Toolsets, tool organization, composition

### 07_demo.py - **Toolsets with Custom Instructions**
- Add custom instructions to toolsets
- Prioritize tool usage with instructions (e.g., "Always use search first")
- Mix multiple toolsets with different guidelines
- **Key Concepts:** Tool-specific instructions, tool prioritization

### 08_demo.py - **Conditional Tools**
- Dynamically include/exclude tools based on dependencies
- Use async tool preparation
- Implement conditional tool logic
- Built-in web search and image generation tools
- **Key Concepts:** Conditional tools, dynamic capability loading

### 09_demo.py - **Built-in Tools Configuration**
- Configure `WebSearchTool` with location context
- Set up `ImageGenerationTool` with quality parameters
- Block/allow specific domains
- Use partial image generation
- **Key Concepts:** Built-in tools, configuration, search context

### 10_demo.py - **Pydantic AI Evaluations**
- Create test datasets with `Dataset` and `Case`
- Define evaluation metrics with `EqualsExpected`
- Use `Contains` evaluator for string matching
- Run synchronous evaluations
- Generate evaluation reports
- **Key Concepts:** Testing, evaluation, quality metrics

---

## Module 2: Advanced Tool Integration

### 11_demo.py - **HTTP MCP Servers**
- Connect to MCP servers via HTTP
- Use `MCPServerStreamableHTTP` for tool integration
- Execute remote tools through agents
- **Key Concepts:** MCP HTTP, remote tool execution

### 12_demo.py - **Server-Sent Events (SSE) MCP**
- Stream tool updates using SSE protocol
- Use `MCPServerSSE` for streaming tool responses
- Real-time tool communication
- **Key Concepts:** SSE, streaming, real-time updates

### 13_demo.py - **MCP Configuration Files**
- Load multiple MCP servers from configuration
- Use `load_mcp_servers()` for batch loading
- Manage complex tool ecosystems
- **Key Concepts:** Configuration, tool management, scalability

### 14_demo.py - **Code Mode & Execution**
- Enable `CodeMode` capability for code execution
- Let agents run code to solve problems
- Weather conversion example
- **Key Concepts:** Code execution, computational tools

---

## Module 3: Evaluation & Quality Assurance

### 15_demo.py - **LLM as Judge Evaluations**
- Use `LLMJudge` for subjective evaluation
- Define evaluation rubrics
- Compare different agent implementations
- Aggregate evaluation results
- **Key Concepts:** LLM evaluation, rubrics, quality assessment

### 16_demo.py - **Golden Dataset Testing**
- Create golden datasets with detailed test cases
- Multi-criteria evaluation with complex rubrics
- Evaluate customer service responses
- Test for specific behaviors (empathy, accuracy, policy adherence)
- **Key Concepts:** Golden datasets, comprehensive testing

### 17_demo.py - **Real-time Online Evaluation**
- Evaluate agents during runtime
- Use `OnlineEvaluation` capability
- Background judge execution
- Continuous quality monitoring
- **Key Concepts:** Online evaluation, background testing, continuous quality

### 18_demo.py - **Web Deployment with Uvicorn**
- Deploy agents as web services
- Use `agent.to_web()` for FastAPI integration
- Configure available models
- Run API server
- **Key Concepts:** Web deployment, API endpoints, FastAPI

### 19_demo.py - **Function-Level Evaluation**
- Evaluate individual functions with `@evaluate` decorator
- Use `wait_for_evaluations()` for async completion
- Monitor function quality over time
- **Key Concepts:** Function evaluation, decorators, async evaluation

### 20_demo.py - **Advanced Evaluation Pipelines**
- Combine multiple evaluation strategies
- Evaluate with custom rubrics
- Aggregate and analyze results
- Report generation
- **Key Concepts:** Evaluation pipelines, quality metrics, reporting

---

## Module 4: Real-World Projects

### customer_service/ - **Full-Featured Customer Service Agent**
*Complete production-ready customer service system*

#### main.py - Agent Orchestration
- Main entry point for the customer service application
- Multi-agent coordination
- Response generation with type safety
- Message history management

#### 1_agent.py through 5_agent.py - Progressive Complexity
**1_agent.py:** Basic customer service responses
**2_agent.py:** Tool integration for order lookup
**3_agent.py:** Multi-turn conversation handling
**4_agent.py:** Context-aware responses with dependencies
**5_agent.py:** Advanced features and optimizations

#### utils/mark_down.py - Response Formatting
- Convert structured data to markdown
- Format agent responses for display

#### data/ - Sample Queries
- **invoice_query.json:** Billing inquiry examples
- **product_query.json:** Product information requests
- **shipping_query.json:** Order tracking and shipping questions

**Real-World Skills:**
- Customer support automation
- Multi-turn dialogue
- Context management
- Response formatting

---

### fitness_advisor/ - **AI Fitness Training Application**

#### main.py - FastAPI Application
- Web API for fitness advisor
- FastAPI integration with Pydantic AI
- Endpoint setup and routing

#### controller.py - Request Routing
- Handle incoming fitness queries
- Route requests to appropriate agents
- Manage user sessions

#### service.py - Core Logic
- Fitness assessment algorithms
- Workout plan generation
- Nutrition recommendation logic

#### models.py - Data Models
- User fitness profile schema
- Workout plan structure
- Meal plan data model
- Goal tracking models

#### README.md - Project Documentation
- Setup instructions
- Feature overview
- Usage examples

**Real-World Skills:**
- Domain-specific AI applications
- REST API design
- Complex data models
- Multi-step reasoning

**Features:**
- Personalized workout plans
- Nutritional guidance
- Motivational support
- Progress tracking

---

### banking/ - **Financial Services Agent**

#### 1_agent.py - Banking Operations
- Account inquiries
- Transaction history
- Fund transfers
- Balance updates

**Real-World Skills:**
- Financial data handling
- Security considerations
- Transaction validation
- Regulatory compliance

---

### health_care/ - **Healthcare Assistant**

#### 1_agent.py - Medical Information Agent
- Patient information management
- Health history tracking
- Appointment scheduling
- Symptom assessment

**Real-World Skills:**
- HIPAA compliance considerations
- Medical terminology
- Patient privacy
- Health data management

---

## Module 5: Advanced Patterns & Features

### Key Advanced Topics

**Structured Outputs**
- Pydantic models for type-safe responses
- Field descriptions and constraints
- Nested model validation
- Custom serialization

**Retry Mechanisms**
- Built-in retry policies
- Custom retry logic
- Error handling strategies

**Streaming & Real-Time**
- Streaming responses from agents
- Real-time event handling

**Logging & Monitoring**
- Logfire integration
- HTTPX instrumentation
- Performance tracking
- Cost analysis

**Multi-Model Support**
- OpenAI models (gpt-4, gpt-5.2, gpt-4o-mini)
- Model-specific configurations
- Fallback strategies

---

## Utilities & Helpers

### server.py - MCP Server Setup
- Configure and start MCP server
- Handle tool routing
- Manage server lifecycle

### sse_server.py - SSE Server Implementation
- Server-Sent Events server
- Streaming tool responses
- Event management

### mcp_config.json - MCP Configuration
- Server definitions
- Tool specifications
- Connection settings

---

## Learning Path Recommendations

### Beginner Track (Weeks 1-2)
1. Start with **01_demo.py** - Basic agent creation
2. Learn **04_demo.py** - Add tools to agents
3. Explore **02_demo.py** - Work with embeddings
4. Try **03_demo.py** - Multi-turn conversations

### Intermediate Track (Weeks 3-4)
1. Master **06_demo.py & 07_demo.py** - Advanced toolsets
2. Work through **10_demo.py** - Testing and evaluation
3. Learn **15_demo.py** - Quality assessment
4. Build with **customer_service/** project

### Advanced Track (Weeks 5-6)
1. Deploy with **18_demo.py** - Web services
2. Implement **fitness_advisor/** - Full application
3. Use **11_demo.py, 12_demo.py, 13_demo.py** - MCP integration
4. Monitor with **17_demo.py, 19_demo.py** - Advanced evaluation

### Production Track (Weeks 7-8)
1. Study **banking/** & **health_care/** - Domain applications
2. Combine all skills with **customer_service/** project
3. Deploy and monitor with evaluation pipelines
4. Implement security and compliance patterns

---

## Key Concepts Recap

- **Type Safety:** Structured outputs with Pydantic models
- **Tools:** Decorators, dependencies, and execution
- **Toolsets:** Organization and composition of tools
- **MCP Integration:** External tool connectivity
- **Evaluation:** Quality assurance with LLM judges
- **Streaming:** Real-time tool and response streaming
- **Deployment:** Web services and API integration
- **Monitoring:** Logging, cost tracking, performance metrics
- **Structured Data:** JSON, embeddings, and complex types

---

## What You'll Build

By completing this course, you'll be able to:

✅ Create type-safe AI agents with Pydantic
✅ Build custom tools with decorators and context
✅ Organize tools with toolsets and instructions
✅ Integrate external services via MCP
✅ Evaluate agent quality with LLM judges
✅ Deploy agents as web APIs
✅ Build multi-turn conversational experiences
✅ Create domain-specific applications (fitness, customer service, finance, healthcare)
✅ Monitor and optimize agent performance
✅ Track costs and usage metrics

---

## Project Showcase

### Production-Ready Applications Included

1. **Customer Service Agent** - Multi-agent system for support automation
2. **Fitness Advisor** - Personalized AI fitness trainer with FastAPI
3. **Banking Application** - Financial services agent
4. **Healthcare Assistant** - Medical information and scheduling

---

## Technologies & Tools

- **Pydantic AI** - Agent framework
- **OpenAI API** - LLM backend
- **FastAPI** - Web framework
- **MCP Protocol** - Tool integration
- **Logfire** - Monitoring and observability
- **HTTPX** - Async HTTP client

---

## Prerequisites

- Python 3.9+
- OpenAI API key
- Basic understanding of async/await
- Familiarity with Pydantic models (helpful but covered)
- FastAPI knowledge (helpful for deployment section)

---

## Additional Resources

- Pydantic AI Documentation
- OpenAI API Reference
- FastAPI Documentation
- Model Context Protocol (MCP)
- Logfire Documentation
- Pydantic Documentation

---

## Course Features

✨ **Structured Learning:** From basics to production
📊 **Real Projects:** Build 4 complete applications
🧪 **Quality Focus:** Comprehensive evaluation frameworks
🚀 **Deployment:** Web services and APIs included
📈 **Monitoring:** Built-in cost and performance tracking
🔒 **Best Practices:** Production-ready patterns
