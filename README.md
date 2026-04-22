# code_summarizer_n8n
# 🤖 n8n Code Summarizer Workflow

An automated workflow built with [n8n](https://n8n.io) that monitors your Gmail for code-related emails, then **simultaneously** generates a plain-language summary and adds inline comments to the code — all powered by Google Gemini AI.

---

## 📌 Workflow Overview

| Step | Node | Description |
|------|------|-------------|
| 1 | **Gmail Trigger** | Polls inbox every minute for emails from a specific sender |
| 2a | **Comments Addition** | Uses LLM to add inline comments to every line of code |
| 2b | **Code Summary** | Uses LLM to generate a plain-language summary of the code |
| 3 | **Merge** | Combines both outputs (runs in parallel) |
| 4 | **Aggregate** | Aggregates the merged results into a single output |

---

## 🔁 Workflow Logic

```
Gmail Trigger (polls every minute)
            │
     ┌──────┴──────┐
     │             │
     ▼             ▼
Comments        Code
Addition       Summary
(Gemini)       (Gemini)
     │             │
     └──────┬──────┘
            ▼
          Merge
            │
            ▼
         Aggregate
```

> ⚡ **Step 2a and 2b run in parallel** — both LLM chains process the code at the same time, making the workflow faster.

---

## 🧠 AI Prompts Used

### Comments Addition
- **Role:** Python expert that understands code and writes helpful comments
- **Task:** Add inline comments to every line of code without modifying the existing code

### Code Summary
- **Role:** Python expert that summarises code in simple language
- **Task:** Generate a concise summary covering all important details for a quick understanding

---

## 🚀 How to Use This Workflow

### Prerequisites
- n8n instance (Cloud or self-hosted)
- Gmail account with OAuth2 credentials configured in n8n
- Google Gemini API key (free at [aistudio.google.com](https://aistudio.google.com))

### Setup Steps

**1. Import the Workflow**
- Open your n8n instance
- Go to **Workflows → Import**
- Upload `Code_Summarizer.json`

**2. Set Up Gmail Trigger**
- Open the **Gmail Trigger** node
- Connect your Gmail OAuth2 credentials
- Update the **sender filter** to the email address you want to monitor
- Set polling interval (default: every minute)

**3. Set Up Google Gemini**
- Get a free API key from [aistudio.google.com](https://aistudio.google.com)
- In n8n go to **Credentials → Add → Google Gemini API**
- Paste your API key
- Open both **LLM Chain nodes** and connect the Gemini credential
- Recommended model: `models/gemini-2.5-flash`

**4. Connect the Model Sub-nodes**
- Make sure the **Gemini Chat Model** node is connected to the **bottom** of each Basic LLM Chain node
- `Comments Addition` → connected to Gemini node
- `Code Summary` → connected to Gemini node

**5. Activate the Workflow**
- Click the toggle to set the workflow as **Active**
- Send an email with code to your monitored inbox
- The workflow will automatically trigger and process it ✅

---

## 📊 Example Output

Given this input code in an email:
```python
def add(a, b):
    return a + b
```

**Comments Addition Output:**
```python
# Function to add two numbers
def add(a, b):
    return a + b  # Returns the sum of a and b
```

**Code Summary Output:**
```
This code defines a simple function called `add` that takes two 
parameters (a and b) and returns their sum. It performs basic 
arithmetic addition.
```

---

## 🛠️ Tech Stack

- **n8n** v1.x
- **Google Gemini API** — `models/gemini-2.5-flash` (free tier)
- **Gmail API** (OAuth2)
- **n8n LangChain nodes** — Basic LLM Chain

---

## ⚠️ Important Notes

- Replace the sender email filter in the Gmail Trigger with your own email
- The workflow polls **every minute** — adjust this in the Gmail Trigger node to avoid hitting API rate limits
- Make sure **both** Gemini model nodes are connected to their respective LLM Chain nodes or you will get a `"Model sub-node must be connected"` error

---

## 📄 License

MIT License — feel free to use and modify this workflow.
