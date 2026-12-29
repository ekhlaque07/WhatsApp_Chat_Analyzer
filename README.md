# 💬 WhatsApp Chat Analyzer

https://whatsappchatanalyzer-45oiertqjzfgaypgu6coia.streamlit.app/

### Analyze, Visualize & Understand Your WhatsApp Conversations

WhatsApp Chat Analyzer is a data analytics application that processes exported WhatsApp chat files and converts raw chat messages into meaningful insights and interactive visualizations.

The project uses **Python, Pandas, Regular Expressions, Streamlit, and Data Visualization** to analyze chat activity, message patterns, users, words, emojis, media sharing, and communication trends.

It can analyze both **individual and group conversations** and provides an interactive dashboard for exploring the chat data.

---

## 🚀 Features

### 📊 Overall Statistics

Get a quick overview of the conversation:

* Total messages
* Total words
* Total media shared
* Total links shared
* Number of participants
* Most active user
* Average messages per day

### 👥 User Analysis

For group conversations, analyze individual participant activity:

* Most active participants
* Messages sent by each user
* User activity percentage
* Participant-wise contribution

### 📅 Timeline Analysis

Understand how conversation activity changes over time:

* Monthly timeline
* Daily timeline
* Messages per day
* Messages per month
* Activity trends

### 🕐 Activity Analysis

Identify when conversations are most active:

* Most active days
* Most active months
* Most active hours
* Weekly activity patterns
* Hour-wise message distribution

### 🔤 Word Analysis

Analyze frequently used words:

* Most common words
* Word frequency
* Common terms used in conversations
* Stop-word filtering

### 😊 Emoji Analysis

Analyze emoji usage:

* Most frequently used emojis
* Emoji frequency
* User-wise emoji usage
* Emoji distribution

### 📎 Media & Link Analysis

Track shared content:

* Media messages
* Links shared
* Media sharing trends
* Link sharing statistics

### 📈 Interactive Visualizations

The application provides charts and visualizations for:

* Monthly activity
* Daily activity
* Weekly activity
* Hourly activity
* User activity
* Word frequency
* Emoji usage

---

# 🏗️ Architecture

```text
                    WhatsApp Exported Chat
                              │
                              ▼
                     TXT Chat File
                              │
                              ▼
                  ┌────────────────────┐
                  │  Chat Preprocessing │
                  │  & Regex Parsing    │
                  └──────────┬─────────┘
                             │
                             ▼
                     Pandas DataFrame
                             │
             ┌───────────────┼────────────────┐
             │               │                │
             ▼               ▼                ▼
         Statistics       Analysis       Visualization
             │               │                │
             └───────────────┼────────────────┘
                             ▼
                    Streamlit Dashboard
```

---

# 🛠️ Tech Stack

### Programming Language

* Python

### Data Analysis

* Pandas
* NumPy

### Data Processing

* Regular Expressions
* Python datetime

### Visualization

* Matplotlib
* Seaborn
* WordCloud
* Streamlit charts

### Web Application

* Streamlit

### Backend / API

* FastAPI
* Python

### Frontend Integration

* React.js
* Axios

---

# 📁 Project Structure

```text
WhatsApp_Chat_Analyzer/
│
├── app.py
├── helper.py
├── preprocessor.py
├── requirements.txt
│
├── backend-python/
│   ├── app/
│   │   ├── main.py
│   │   ├── routes/
│   │   ├── services/
│   │   └── ...
│   │
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── ...
│   └── package.json
│
└── README.md
```

> Update the structure above if your current GitHub folder structure is different.

---

# 🔄 How It Works

The application follows a data-processing pipeline:

```text
WhatsApp Chat Export
        ↓
TXT File Upload
        ↓
Regex-Based Message Parsing
        ↓
Date / Time / User / Message Extraction
        ↓
Pandas DataFrame
        ↓
Data Cleaning & Preprocessing
        ↓
Exploratory Data Analysis
        ↓
Statistical Analysis
        ↓
Visualization
        ↓
Interactive Dashboard
```

---

# 🧹 Data Processing

WhatsApp exported chats are unstructured text files.

For example:

```text
12/08/24, 10:30 AM - Rahul: Hey, how are you?
12/08/24, 10:32 AM - Aman: I'm good!
```

The analyzer converts this raw text into structured data:

| Date     | Time     | User  | Message           |
| -------- | -------- | ----- | ----------------- |
| 12/08/24 | 10:30 AM | Rahul | Hey, how are you? |
| 12/08/24 | 10:32 AM | Aman  | I'm good!         |

This structured DataFrame becomes the foundation for all further analysis.

---

# 📊 Data Analysis Pipeline

### 1. Data Extraction

The exported `.txt` file is read and parsed using Python and Regular Expressions.

### 2. Data Cleaning

The system handles:

* System messages
* Media messages
* Group notifications
* Missing values
* Date/time formatting
* User identification

### 3. Data Transformation

The parsed data is converted into a Pandas DataFrame.

### 4. Exploratory Data Analysis

Different statistical metrics are calculated to understand communication patterns.

### 5. Visualization

The processed data is represented through interactive charts and graphs.

---

# 📈 Key Analytics

## Most Active Users

Identify which participants send the most messages.

```text
User A  ████████████████████
User B  ███████████████
User C  █████████
User D  █████
```

## Monthly Timeline

Shows how messaging activity changes over time.

## Daily Activity

Identifies the days with the highest communication activity.

## Hourly Activity

Shows the hours during which users are most active.

## Word Frequency

Identifies the most frequently used words after removing common stop words.

## Emoji Analysis

Identifies the most commonly used emojis in the conversation.

---

# 🖥️ Streamlit Dashboard

The project includes an interactive Streamlit dashboard where users can upload a WhatsApp chat export and explore the analysis.

Typical workflow:

```text
Upload WhatsApp .txt File
          ↓
Select User
          ↓
Generate Analysis
          ↓
Explore Dashboard
```

The dashboard displays:

* Statistics
* Charts
* Timelines
* User activity
* Word analysis
* Emoji analysis
* Media statistics
* Link statistics

---

# 🔌 React + FastAPI Integration

The project can also be integrated into a larger web application using a React frontend and FastAPI backend.

```text
React Frontend
      │
      │ HTTP Request
      ▼
FastAPI Backend
      │
      ▼
Python Analysis Engine
      │
      ▼
Pandas DataFrame
      │
      ▼
Analysis Results
      │
      ▼
React Dashboard
```

This architecture separates:

* Frontend presentation
* API layer
* Data processing
* Analytics logic

---

# ⚙️ Installation

## 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/WhatsApp-Chat-Analyzer.git

cd WhatsApp-Chat-Analyzer
```

---

## 2. Create Virtual Environment

```bash
python -m venv venv
```

### Windows

```bash
venv\Scripts\activate
```

### Linux / macOS

```bash
source venv/bin/activate
```

---

## 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

# ▶️ Run Streamlit Application

```bash
streamlit run app.py
```

The application will open in your browser.

Usually:

```text
http://localhost:8501
```

---

# 🚀 Run FastAPI Backend

If using the FastAPI version:

```bash
uvicorn app.main:app --reload --port 8000
```

API:

```text
http://localhost:8000
```

---

# 📱 How to Export WhatsApp Chat

### Android

1. Open the WhatsApp conversation.
2. Open the three-dot menu.
3. Select **More**.
4. Select **Export chat**.
5. Choose **Without Media**.
6. Save the exported `.txt` file.

### iPhone

1. Open the WhatsApp conversation.
2. Open the contact/group information.
3. Select **Export Chat**.
4. Choose **Without Media**.
5. Save the exported chat file.

Upload the exported `.txt` file to the application.

---

# 🔒 Privacy

The analyzer works with the WhatsApp chat file provided by the user.

For privacy and security:

* Do not upload sensitive conversations to public repositories.
* Do not commit exported WhatsApp `.txt` files to GitHub.
* Add chat exports to `.gitignore` if necessary.

Example:

```gitignore
*.txt
*.zip
.env
venv/
__pycache__/
```

If you need to keep sample data in the repository, use **synthetic or anonymized chat data**.

---

# 📊 Example Insights

After processing a conversation, the analyzer can answer questions such as:

* Who sent the most messages?
* Which month had the highest activity?
* What are the most active days?
* At what time is the group most active?
* What are the most frequently used words?
* Which emojis are used the most?
* How many media messages were shared?
* How many links were shared?
* How has messaging activity changed over time?

---

# 🎯 Project Objectives

The main objectives of this project are:

* Learn practical data preprocessing
* Work with real-world unstructured text data
* Convert raw text into structured datasets
* Perform exploratory data analysis
* Build meaningful data visualizations
* Create an interactive analytics dashboard
* Understand API-based integration between frontend and Python backend

---

# 💡 What I Learned

Through this project, I worked with:

* Python data processing
* Pandas DataFrames
* Regular expressions
* Data cleaning
* Exploratory Data Analysis
* Statistical analysis
* Data visualization
* Streamlit
* FastAPI
* REST API integration
* React integration
* Handling real-world unstructured data

---

# 🔮 Future Improvements

* Sentiment analysis
* Emotion detection
* Conversation topic modeling
* Toxicity detection
* AI-powered conversation summaries
* Chat search
* User behavior analysis
* Predictive activity analysis
* Multi-format chat support
* Advanced React dashboard
* Deployment as a full-stack application

---

# 📸 Screenshots

Add screenshots of the application here.

Recommended screenshots:

```text
1. Dashboard
2. Overall Statistics
3. User Activity
4. Monthly Timeline
5. Daily / Hourly Activity
6. WordCloud
7. Emoji Analysis
8. React Dashboard
```

Example:

```markdown
![WhatsApp Chat Analyzer Dashboard](screenshots/dashboard.png)
```

---

# 👨‍💻 Author

**Ekhlaque Ahmed**

B.Tech Computer Science & Engineering (AIML)
Techno Main Salt Lake, Kolkata

### Interests

* Full-Stack Development
* Machine Learning
* Data Analytics
* Artificial Intelligence
* Problem Solving

---

# ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.
