# 📊 Telegram Student Grade Tracker (n8n + Google Sheets + Google Gemini)

A fully automated **Telegram-based student grade tracking system** built in **n8n**, powered by:

- **Telegram Bot API**  
- **Google Sheets Integration** (append/update student exam entries)  
- **Google Gemini** (AI logic + natural language interpretation)  
- **LangChain Memory** (context management)  

This bot allows teachers to **add daily exam results**, **store feedback**, **retrieve student history**, and **manage student profiles**, all through a simple Telegram chat interface.

---

## ✨ Features

### 🧑‍🏫 **Teacher Verification**
- Only authorized teachers (Default: **Kashif**) can add or update exam results.
- Unverified users receive a polite rejection message.

### 🆔 **Student Management**
- Each student has a permanent **4-digit unique ID** (e.g., 8145).
- If an ID does not exist:
  - The bot **creates a new student record**
  - Assigns a new **unique ID**
  - Inserts the first grade entry

### 📝 **Daily Exam Recording**
- Every exam day creates a **new row** in Google Sheets:
  - `unique_id`
  - `student_name`
  - `date_iso` (YYYY-MM-DD)
  - `date_text` (human-friendly)
  - `grade`
  - `feedback`
  - `teacher_name`
  - `input_source`
  - `added_at` (timestamp)

✔ No overwriting — **each date = new entry**.

### 🔍 **Student Query Tool**
Teachers or admins may request:
- Latest grade
- Full grade history
- Performance trend summary

The bot formats results in a clean Telegram-friendly summary.

### 🤖 **Smart Unified AI Agent**
The agent automatically:
- Understands teacher commands
- Extracts grade / feedback / student ID / date
- Calls the correct tool:
  - **Grade Update Tool**  
  - **Student Query Tool**  

### 💬 **Human-friendly responses**
Examples:
```

✅ Added today’s grade for Aigerim (ID: 8145)
Grade: 7.5
Feedback: “Improved coherence.”

🆕 Created new student record:
ID: 8146 — Nursultan
First Grade: 7.0
Feedback: “Good start!”

```

---

## 🧱 Workflow Architecture

### 1. **Telegram Trigger**
Receives any message from the Telegram bot.

### 2. **Unified AI Agent**
The core AI logic:
- Reads the user message
- Checks teacher verification
- Extracts student ID, grade, feedback
- Determines whether the intent is:
  - Add daily grade → Grade Update Tool  
  - Query student → Student Query Tool  
- Maintains conversation context through **LangChain Memory**

### 3. **Google Gemini Chat Model**
Provides reasoning, interpretation, and intent extraction.

### 4. **Grade Update Tool**  
Google Sheets node that:
- Appends a new row for daily exam results
- Uses `unique_id` as the matching column

### 5. **Student Query Tool**  
Searches the Google Sheet for:
- Matching student entries  
- Full history  
- Latest grade

### 6. **Send a text message**
Sends formatted output back to the Telegram user.

---

## 📄 Data Format (Google Sheets)

Every new exam entry follows:

| unique_id | student_name | date_iso | date_text | grade | feedback | teacher_name | input_source | added_at |
|-----------|--------------|----------|-----------|-------|----------|--------------|--------------|----------|
| 8145 | Aigerim | 2025-10-22 | 22 Oct 2025 | 7.5 | Improved fluency | Kashif | Telegram | 2025-10-22T17:10 |

---

## 🚀 Getting Started

### 1. Prerequisites
- n8n instance  
- Telegram Bot Token (from **@BotFather**)  
- Google Sheets API access  
- Google Gemini API key

---

### 2. Import Workflow
1. Save the workflow JSON.
2. In n8n:
   - **Workflows → Import from File**
   - Select `grade-tracker.json`

---

### 3. Configure Credentials

#### Telegram
Used by:
- `Telegram Trigger`
- `Send a text message`

#### Google Sheets OAuth
Used by:
- `Grade Update Tool`
- `Student Query Tool`

#### Google Gemini API
Used by:
- `Google Gemini Chat Model`

---

### 4. Connect Telegram Webhook
1. Open the **Telegram Trigger** node in n8n.
2. Copy the webhook URL shown.
3. In Telegram (`@BotFather`):
   - Run `/setwebhook`
   - Paste the webhook URL

---

### 5. Activate Workflow
Turn the workflow **Active** in n8n.

Now send:
- “Update grade for student 8145 to 8.0. Feedback: Excellent improvement.”
- “Show me student 8145 grades.”

---

## 💬 Example Conversations

### ➕ Add grade
Teacher:
```

Update grade for student 8145.
Grade: 8.0
Feedback: Excellent improvement today.

```

Bot:
```

✅ Added today’s grade for Aigerim (ID: 8145)
Score: 8.0
Feedback: “Excellent improvement today.”

```

---

### 📊 Query student
User:
```

Show me student 8145 results.

```

Bot:
```

📊 Aigerim (ID: 8145)
Oct 20 — 7.0 (“Good start”)
Oct 22 — 7.5 (“Improved fluency”)
Oct 23 — 8.0 (“Excellent improvement today”)

Trend: Positive progress.

```

---

## 🛠 Tools Summary

### **Grade Update Tool**
- Appends new exam records
- Requires teacher verification
- Uses `unique_id` as matching key

### **Student Query Tool**
- Fetches existing data
- Summarizes performance

### **Unified AI Agent**
- Controls logic, routing, validation

---

## 👨‍🏫 Author
**Kashif Khan**  
Automation Engineer • n8n Developer • Education Tools Creator  

