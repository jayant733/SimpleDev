# Antigravity for PMs & CEOs (Spec Driven Development)

## Vision
A specialized version of Devin/Claude Code designed specifically for non-technical users (CEOs and PMs). The UI will provide simple, understandable error messages and straightforward communication to abstract away technical complexity.

## Tech Stack
- **Backend**: Node.js
- **Frontend**: React (Vite / Next.js)
- **Database**: PostgreSQL
- **ORM**: Prisma
- **Styling**: Tailwind CSS & shadcn/ui
- **Sandbox Engine**: E2B
- **Agent Intelligence**: Gemini Pro (via Antigravity logic)

## Core Architecture & Workflows

### 1. Organization Setup
- **Access**: Anyone can create an organization.
- **Developer Role**: Developers sign up, link GitHub (granting repo access), and provide setup instructions to start the project locally.
- **PM/CEO Role**: Invited via link or email. Once joined, they can view projects set up by developers.
- **Billing/Token Handling**: Every team member links their Antigravity/Gemini account (assuming Gemino Pro subscription). Tokens are stored securely in the database and utilized to navigate sessions.

### 2. Project Setup (One-Time)
- **Environment**: Developers supply test `.env` files, agent project context, and specific commit patterns for the organization.
- **E2B Sandbox Template**: Clicking "Setup" creates an E2B sandbox template tailored for the project (e.g., pulling in Postgres or other dependencies). Each project gets its customized template.
- **Gate**: Session creation and LLM interactions are locked until project setup completes successfully.

### 3. Session Management (Post-Setup)
- **Initialization**: Clicking "Start Session" for a repository spins up the respective E2B template.
- **Layout**: Chat interface on the left, Live Preview on the right.
- **Networking**: E2B exposes ports appropriately. The backend URL is automatically injected as an environment variable into the frontend preview.
- **Agent Layer**: Antigravity/Gemini runs within every E2B sandbox template. It manages running the project, tracking changes, and processing non-technical instructions into technical executions. The model's output is parsed into user-friendly responses for the chat.

### 4. Completion & Commit
- When the PM/CEO is satisfied with the preview on the right, they have two actions:
  - **Create PR**
  - **Commit directly to main**
- Executing either action will finalize the changes, execute git workflows, and subsequently terminate/stop the E2B sandbox.

## Frontend Pages
1. **Signup/Signin Page**: Supports OAuth via Google and GitHub.
2. **Organization Creation Page**: Interface to manage GitHub repo access and invite team members.
3. **Dashboard / Project List**:
   - Displays all projects and repos within the organization.
   - Actions per repo: `Start New Session`, `Re-configure` (re-initialize E2B template).
4. **Chat / Studio Page**: The main workspace containing the Chat window and E2B visual preview.
