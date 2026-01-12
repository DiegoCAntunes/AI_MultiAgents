# AI MultiAgents

This repository contains three projects related to multi-functional AI agents, developed as part of a study on intelligent agent systems.

## Projects

### 1. MCP Server (`mcp_server/`)
An MCP (Model Context Protocol) server that provides tools for calendar and email management. The server is named "secretaria" and uses the Model Context Protocol SDK.

**Technologies:**
- Node.js
- TypeScript
- @modelcontextprotocol/sdk
- @google/genai
- Zod

**Features:**
- Calendar tools
- Email tools

### 2. MultiAgents (`multiagents/`)
A multi-agent system built with LangChain and LangGraph. It implements a supervisor that routes tasks to specific specialists.

**Technologies:**
- Node.js
- TypeScript
- LangChain
- LangGraph
- Google Generative AI

**Specialists:**
- Financial Specialist
- Scheduling Specialist
- Communications Specialist

### 3. Secretaria (`secretaria/`)
A secretary-type AI agent that uses calendar and email tools, interacting via command line.

**Technologies:**
- Node.js
- JavaScript
- Google Generative AI

**Features:**
- Command-line chat interface
- Integration with calendar and email tools

## Installation

### Prerequisites
- Node.js >= 14.0.0
- npm >= 6.0.0
- Google Generative AI API Key

### Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/DiegoCAntunes/AI_MultiAgents.git
   cd AI_MultiAgents
   ```

2. Configure the Google Generative AI API key in a `.env` file:
   ```
   GOOGLE_GENAI_API_KEY=your_key_here
   ```

### Installing Dependencies

For each project:

```bash
# MCP Server
cd mcp_server
npm install

# MultiAgents
cd ../multiagents
npm install

# Secretaria
cd ../secretaria
npm install
```

## Usage

### MCP Server
```bash
cd mcp_server
npm run dev
```

### MultiAgents
```bash
cd multiagents
npx tsx index.ts
```

### Secretaria
```bash
cd secretaria
node src/secretaria.js
```

## License

AGPL-version-3.0

## Author

Diego C. Antunes