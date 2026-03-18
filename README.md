# AI-Collaborative Engineering (AICE)

## What is AICE?
AICE or AI-Collaborative Engineering is a framework or a guideline to use AI for Software Development or in the context of Problem Solving. It minimizes the AI hallucinations because it has
* Mission Driven Development
* Task Driven Development
* Technical Context Development
* Continuous-Iterative Refinements

## How Is AICE Architecture?
The architecture of AICE is suppossed to be something closer like

Mission => System Design => Implementation Plan => 
Task Execution => Iteration Loop => Review & Refactoring

## Why AICE Uses Many Structured Architecture?
AI/LLM can perform the best when they have 
1. Clear objective
2. Structured context
3. Small/medium tasks
4. Continuous Iteration and Development

So the best workflow for AICE is actually Roadmap => Context => Task => Iteration => Review
While strictly on the "Review" side needed to be reviewed by literal human-reviewed analysis. Because it's prone to AI reiterate the same answers to you

## The "Artifact" System
You can create a specialized folder for the uses for certain project with AI if you're going to be using AI for big and itterative developmental of a project. Creating the "artifact" here is needed to be as specific and context-based as possible, and would be recommend that you need to understand how each statements and contexts work. 
I would advise to use [IT Glossary](https://www.dataprise.com/it-glossary/) concise and clear language for the AI to understand what you mean, and if you have difficulties to give name about some process or feature, spelt it out and describe it in detail. Also ask AI what information or context needed to understand the context, but do not give the AI data, env, etc. or any sensitive information from production information and data, you could start it with 

> "This is not a production data, but an extended example of structurized production data that's very different from this, but mimics the logics of it ...". 

The good practice of an example for the repository used should be closer to look like this

```bash
project_name
|
├── mission_control.md
├── system_architecture.md
├── implementation_plan.md
├── tech_stack.md
|
├── tasks/
|   ├── task_001.md
|   ├── task_002.md
|   ...
|
├── decisions/
|   ├── adr_001_auth_strategy.md
|   ├── adr_002_api_strategy.md
|   ...
|
├── research/
|   ├── problem_latency.md
|   ├── sql_injection.md
|   ...
|
└── notes/
    └── ai_conv_log.md
```

## "Artifact" Core Principles
There are 5 principles for the "Artifact" to be helpful for development

### Persistent Context
When developing a long-term or legacy project context, give the AI the context and what should be using and not to be use or develop there

Example: 
**Bad**
> How do I build a finance dashboard?
The AI only gave generic and common advice

**Good**
> Context : Finance Desktop App, WinForms, SQL Server, Budgeting + Investments
The AI would gave relevant and specialized answers

**Use Case File** => **project_context.md, tech_stack.md, architecture.md, ...**

### Task Granularity
LLM/AI performs best when tasks were breaks down into small, precise, and concise tasks

**Bad**
> Build my finance application

**Good**
> Design database schema for expense tracking

**Excellent**
> Design SQL schema for expense tracking including categories, recurring expenses, and monthly aggregation

### Iterative Collaboration
LLM/AI would work best in loops, not on single prompts, the easiest example is **Prompt => Generate => Review => Improve**
The example can be described to be something closest to
1. Generate initial architecture
2. Ask AI the negative or make it to "attack" or critique it
3. Improve the design
4. Implement module
5. Refactor

### Role Separation
Instruct AI to take different "roles" for precise and objective answers, example
#### Architect
Designs the system
#### Engineer
Helps the implementation
#### Reviewer
Attacks, review, and suggest the code

**Example**
> Act as a Senior Software Architect, Quality Assurance, and Senior Red Team Coder. Could you review this system design and identify the weaknesses on it?

### Decision Recording
Ask AI/LLM for track the decisions or the project becames chaotic, and to record Architecture Decision Records (ADR) to prevent architectural drift hallucinations

**Example**
> ADR-001   : Database Choice
> Decision  : SQL Server
> Reason    : Strong C# integration

