# sahilhussain-glitch-AI-Code-Review-Assistant
# AI Code Review Assistant 🚀

An AI-powered code review tool built with **Node.js**, **React**, **GitHub REST API**, and **Claude (Anthropic)**. Detects bugs, security vulnerabilities, performance issues, and provides natural-language explanations.

---

## 🏗️ Architecture

```
ai-code-review/
├── backend/          # Node.js + Express API
│   ├── server.js     # Main server (GitHub API + Claude integration)
│   ├── .env.example  # Environment variable template
│   └── package.json
└── frontend/         # React app
    ├── src/
    │   ├── App.jsx   # Main UI component
    │   ├── index.js
    │   └── index.css
    └── package.json
```

---

## ⚙️ Tech Stack

| Layer     | Technology                          |
|-----------|-------------------------------------|
| Frontend  | React 18, custom CSS                |
| Backend   | Node.js, Express                    |
| AI        | Anthropic Claude (claude-opus-4-5) |
| GitHub    | GitHub REST API v3 (diffs + PR meta)|
| Rate Limiting | express-rate-limit               |

---

## 🚀 Quick Start

### 1. Clone & Install

```bash
# Backend
cd backend
npm install

# Frontend
cd ../frontend
npm install
```

### 2. Configure Environment

```bash
cd backend
cp .env.example .env
```

Edit `.env`:
```env
ANTHROPIC_API_KEY=sk-ant-your-key-here
GITHUB_TOKEN=ghp_your-token-here   # Optional but recommended
PORT=3001
FRONTEND_URL=http://localhost:3000
```

**Get your keys:**
- Anthropic API key: https://console.anthropic.com/
- GitHub token: https://github.com/settings/tokens → New token (no scopes needed for public repos)

### 3. Start the App

**Terminal 1 — Backend:**
```bash
cd backend
npm run dev
# Server running on http://localhost:3001
```

**Terminal 2 — Frontend:**
```bash
cd frontend
npm start
# App running on http://localhost:3000
```

---

## ✅ Features

### Code Review (Paste Mode)
- Paste any code snippet, function, class, or full file
- Supports Python, JavaScript, TypeScript, Java, Go, Rust, Ruby, C/C++, and git diffs
- Language auto-detection

### GitHub PR Review
- Enter any public GitHub PR URL
- Automatically fetches the diff and PR metadata
- Shows PR title, author, files changed, additions/deletions

### AI Analysis
- **Bug Detection** — null errors, logic bugs, resource leaks, race conditions
- **Security Analysis** — SQL injection, XSS, CSRF, hardcoded secrets, insecure auth
- **Performance** — N+1 queries, blocking I/O, algorithmic complexity
- **Code Style** — DRY violations, naming, complexity, documentation
- **Natural Language Explanation** — what the code does and design assessment

### Results Dashboard
- Quality score (0–100) with animated ring
- Expandable finding cards with severity badges
- Code fix suggestions with syntax highlighting
- What's working well section (positives)

---

## 🔌 API Endpoints

### `POST /api/review/code`
Review pasted code.

**Request:**
```json
{
  "code": "def divide(a, b): return a / b",
  "language": "python",
  "focusAreas": ["bugs", "security", "performance", "style", "explanation"]
}
```

### `POST /api/review/github`
Review a GitHub Pull Request.

**Request:**
```json
{
  "prUrl": "https://github.com/owner/repo/pull/123",
  "focusAreas": ["bugs", "security"]
}
```

### `GET /api/health`
Health check endpoint.

---

## 🔧 Configuration

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_API_KEY` | ✅ Yes | Your Anthropic API key |
| `GITHUB_TOKEN` | ○ Optional | GitHub PAT — increases rate limits from 60 to 5000 req/hr |
| `PORT` | No | Backend port (default: 3001) |
| `FRONTEND_URL` | No | CORS origin (default: http://localhost:3000) |

---

## 🌐 Deployment

### Backend (Railway / Render / Fly.io)
```bash
cd backend
# Set environment variables in your platform dashboard
# Deploy via Git or Docker
```

### Frontend (Vercel / Netlify)
```bash
cd frontend
npm run build
# Deploy the /build folder
# Set REACT_APP_API_URL to your backend URL
```

Update `frontend/package.json` proxy for production:
```json
// Remove the proxy line and use environment variable instead
```

Update `frontend/src/App.jsx` fetch calls:
```js
const API_BASE = process.env.REACT_APP_API_URL || "";
// Change: fetch("/api/review/code", ...)
// To:     fetch(`${API_BASE}/api/review/code`, ...)
```

---

## 📝 Example Usage

**Python code with vulnerabilities:**
```python
def get_user(user_id):
    conn = sqlite3.connect('app.db')
    query = "SELECT * FROM users WHERE id = " + user_id  # SQL Injection!
    cursor.execute(query)
    return cursor.fetchone()  # Connection never closed!
```

**Expected findings:**
- 🔴 CRITICAL: SQL Injection vulnerability
- 🔴 HIGH: Database connection leak
- 🟡 MEDIUM: Missing input validation
