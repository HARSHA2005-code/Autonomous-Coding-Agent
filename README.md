
<div align="center">

# 🤖 Autonomous Coding Agent with Sandbox

### An AI-powered autonomous software development agent

Give it a GitHub repository URL and a coding task. The agent independently plans, writes, edits, and executes code inside an isolated cloud sandbox while streaming its progress in real time.

**Built with Next.js, TypeScript, Vercel AI SDK, E2B Cloud Sandbox, and multiple LLM providers.**

[![Next.js](https://img.shields.io/badge/Next.js-16-black?logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-blue?logo=typescript)](https://www.typescriptlang.org/)
[![E2B](https://img.shields.io/badge/E2B-Cloud%20Sandbox-purple)](https://e2b.dev/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?logo=tailwindcss)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)

</div>

---

## 🚀 Project Overview

The Autonomous Coding Agent is an AI-powered software development system that automates coding tasks using large language models and isolated cloud execution environments.

Users provide a GitHub repository URL and describe a coding task. The agent analyzes the repository, creates an execution plan, modifies source files, executes terminal commands, and verifies changes inside an isolated E2B cloud sandbox.

A streaming Next.js interface displays the agent's activities, command outputs, file changes, and execution progress in real time.

The project demonstrates how autonomous AI agents can assist developers with software engineering tasks.

## ✨ Key Features

### 1. Autonomous Coding
- Clones GitHub repositories.
- Understands existing project files.
- Generates and modifies source code.
- Installs required packages.
- Executes terminal commands.

### 2. AI Task Planning
- Creates step-by-step execution plans.
- Tracks task progress.
- Updates individual task statuses.
- Displays progress through an interactive Plan tab.

### 3. Isolated Cloud Sandbox
- Uses E2B cloud sandbox infrastructure.
- Executes code inside isolated Linux environments.
- Provides filesystem and terminal access.
- Automatically cleans up idle sandboxes after 10 minutes.

### 4. Multiple AI Model Providers
Supports multiple LLM providers:

- Anthropic Claude
- OpenAI GPT
- Google Gemini
- Cerebras

Users can switch providers and models through the application interface.

### 5. Fast Apply
- Performs targeted code modifications.
- Regenerates only the required code regions.
- Reduces unnecessary file rewriting.

### 6. Real-Time Streaming Interface
- Displays agent activities live.
- Shows terminal commands and outputs.
- Displays file modifications and code diffs.
- Provides an interactive workspace.

### 7. MCP Integration
- Connects external Model Context Protocol servers.
- Supports custom MCP server configuration.
- Includes pre-configured Linear integration through environment variables.

### 8. Live Application Preview
- Exposes application ports through public preview URLs.
- Displays running applications inside an embedded iframe.
- Supports real Chrome browser preview through noVNC.
- Uses a separate desktop sandbox for browser preview.

### 9. Vision Recognition
- Uses Cerebras and Gemma 4.
- Analyzes application screenshots.
- Generates Playwright tests based on visual input.
- Connects generated tests to the coding agent workflow.

### 10. Interactive Workspace
Includes three major workspace tabs:

- **Plan:** View task breakdown and progress.
- **Files:** Browse and inspect modified files.
- **Preview:** View the running application.

---

## 🏗️ System Architecture

The application follows an agent-based architecture.

```text
             USER
               |
               v
       GitHub Repository URL
               |
               v
        Coding Task Input
               |
               v
       +---------------+
       | Next.js UI    |
       |               |
       | Task Interface|
       +-------+-------+
               |
               v
       +---------------+
       | Agent API     |
       |               |
       | Vercel AI SDK |
       +-------+-------+
               |
               v
       +---------------+
       | LLM Router    |
       |               |
       | Claude / GPT  |
       | Gemini /      |
       | Cerebras      |
       +-------+-------+
               |
               v
       +---------------+
       | Agent Planning|
       |               |
       | Task Breakdown|
       +-------+-------+
               |
               v
       +---------------+
       | E2B Sandbox   |
       |               |
       | Clone Repo    |
       | Execute Code  |
       | Modify Files  |
       | Run Commands  |
       +-------+-------+
               |
               v
       +---------------+
       | Live Streaming|
       |               |
       | Commands      |
       | File Changes  |
       | Execution Logs|
       +-------+-------+
               |
               v
       +---------------+
       | Final Result  |
       |               |
       | Code Changes  |
       | Preview       |
       +---------------+
```

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Next.js 16 | Frontend and backend framework |
| TypeScript | Type-safe development |
| Vercel AI SDK v6 | AI agent and streaming integration |
| E2B SDK | Isolated cloud sandbox execution |
| Anthropic Claude | AI coding provider |
| OpenAI GPT | AI coding provider |
| Google Gemini | AI coding provider |
| Cerebras | Fast AI inference |
| Gemma 4 | Vision recognition |
| Tailwind CSS v4 | UI styling |
| MCP | External tool integration |
| Playwright | Browser automation and testing |
| Vitest | Unit and integration testing |

---

## 📂 Project Structure

```text
Autonomous-Coding-Agent/
│
├── app/
│   ├── api/
│   │   ├── agent/
│   │   │   └── route.ts
│   │   ├── config/
│   │   ├── mcp/
│   │   ├── preview/
│   │   └── vision/
│   │
│   ├── recognize/
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
│
├── components/
│   ├── AgentLog.tsx
│   ├── Composer.tsx
│   ├── Header.tsx
│   ├── Icon.tsx
│   ├── ToolCallCard.tsx
│   └── Workspace.tsx
│
├── lib/
│   ├── fastApply.ts
│   ├── mcp.ts
│   ├── playwrightRunner.ts
│   ├── preview.ts
│   ├── router.ts
│   ├── sandbox.ts
│   ├── tools.ts
│   ├── types.ts
│   └── vision.ts
│
├── docs/
│   ├── demo.gif
│   └── demo.mp4
│
├── public/
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
├── next.config.ts
├── tsconfig.json
├── vitest.config.ts
├── LICENSE
└── README.md
```

---

## ⚙️ Installation and Setup

### Prerequisites

Install the following before running the application:

- Node.js 18 or higher.
- npm.
- Git.
- E2B API key.
- At least one supported LLM provider API key.

### Step 1: Clone the repository

```bash
git clone https://github.com/HARSHA2005-code/Autonomous-Coding-Agent.git
```

### Step 2: Navigate into the project

```bash
cd Autonomous-Coding-Agent
```

### Step 3: Install dependencies

```bash
npm install
```

### Step 4: Configure environment variables

Create a `.env.local` file in the project root.

Use the following configuration:

```env
# Required
E2B_API_KEY=your_e2b_api_key
E2B_PLAYWRIGHT_TEMPLATE=qualitymax-playwright

# At least one AI provider is required
ANTHROPIC_API_KEY=your_anthropic_key
OPENAI_API_KEY=your_openai_key
GOOGLE_GENERATIVE_AI_API_KEY=your_google_key
CEREBRAS_API_KEY=your_cerebras_key

# Optional
LINEAR_API_KEY=your_linear_key

# Optional model configuration
ANTHROPIC_MODEL=claude-opus-4-8
OPENAI_MODEL=gpt-5
GOOGLE_MODEL=gemini-3.1-pro-preview

# Optional provider priority
ROUTER_ORDER=anthropic,openai,google,cerebras
```

**API key resources:**

- E2B: https://e2b.dev/
- Anthropic: https://console.anthropic.com/
- OpenAI: https://platform.openai.com/
- Google AI: https://aistudio.google.com/
- Cerebras: https://cloud.cerebras.ai/

Never upload `.env.local` or actual API keys to GitHub.

### Step 5: Start the development server

```bash
npm run dev
```

### Step 6: Open the application

Visit:

http://localhost:3000

---

## 💻 How to Use

1. Start the application.
2. Configure your E2B and AI provider credentials.
3. Select an AI model from the provider selector.
4. Enter a public GitHub repository URL.
5. Describe the coding task.
6. Click the Run button.
7. Watch the agent create its execution plan.
8. Monitor commands and file modifications.
9. Inspect updated files in the Files tab.
10. View the running application using the Preview tab.

---

## 🧪 Testing

The project uses Vitest for testing.

Run the test suite:

```bash
npm test
```

Run tests in watch mode:

```bash
npm run test:watch
```

The existing tests cover:

- Security validation.
- URL safety checks.
- Command injection protection.
- Preview API functionality.
- Playwright execution.
- Sandbox preview lifecycle.
- Vision processing.

Some live sandbox tests require E2B credentials.

---

## 🌐 Live Demo

The original project provides a hosted demonstration:

https://autonomous-coding-agent-five.vercel.app

**Note:** This is the original project's hosted demo, not a deployment owned by this repository. It uses a Bring Your Own Key (BYOK) approach.

---

## 🚀 Deployment

The application supports deployment using Vercel.

Run:

```bash
npx vercel
```

Configure the required environment variables in your Vercel project settings.

For public deployment, the application supports BYOK, allowing visitors to provide their own credentials through the interface.

---

## 🔒 Security Considerations

- Sandbox execution uses E2B cloud infrastructure.
- API credentials should never be committed to Git.
- `.env.local` is excluded through `.gitignore`.
- The application includes URL validation and command-injection safeguards.
- Public deployments should use appropriate credential and execution controls.
- Cloud sandbox and AI provider usage may incur charges.

---

## 🔮 Future Enhancements

- [ ] Add persistent project history.
- [ ] Improve multi-agent collaboration.
- [ ] Add support for additional AI providers.
- [ ] Improve automated code quality analysis.
- [ ] Add advanced debugging capabilities.
- [ ] Introduce GitHub pull request integration.
- [ ] Add enhanced project-level analytics.
- [ ] Improve sandbox resource monitoring.

---

## 📚 Learning Outcomes

This project demonstrates practical implementation of:

- Autonomous AI agents.
- Large Language Model integration.
- Agent planning and execution.
- Cloud sandbox environments.
- Full-stack Next.js development.
- TypeScript programming.
- Real-time streaming interfaces.
- Model Context Protocol integration.
- AI-powered code generation.
- Browser automation and testing.

---

## 👨‍💻 Original Project and Attribution

This repository is a personal GitHub copy of the original open-source project.

**Original Author:** Ruslan Strazhnyk (QualityMax)

**Original Repository:**
https://github.com/Quality-Max/autonomous-coding-agent

**Original Ecosystem:**
https://github.com/Quality-Max/qualitymax

The original MIT license and attribution are retained in the `LICENSE` file.

Please refer to the original license for redistribution and modification requirements.

---

<div align="center">

### 🤖 Autonomous Coding Agent

**Customized GitHub Repository by Harsha**

GitHub: https://github.com/HARSHA2005-code

*Exploring the future of autonomous AI-powered software development.*

</div>
