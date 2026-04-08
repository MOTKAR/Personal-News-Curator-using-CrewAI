# 📰 Personal News Curator using CrewAI

> An intelligent AI-powered application that automatically curates, researches, and summarizes the latest tech news from across the internet.

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](https://www.gnu.org/licenses/gpl-3.0)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

---

## 🎯 Overview

Personal News Curator is a sophisticated news aggregation and summarization tool built on **CrewAI**. It leverages multiple AI agents working together to research trending topics, synthesize information from diverse sources, and deliver concise, actionable news summaries. Perfect for staying informed on the latest technology trends without information overload.

---

## 🔥 Problem Statement

In today's information-rich world, keeping up with breaking news across multiple tech domains is overwhelming. Existing news aggregators:
- Provide too much raw information
- Lack intelligent synthesis across sources
- Don't prioritize recent developments
- Require extensive manual filtering

**Personal News Curator** solves this by using AI-powered agents to automatically research, filter, and summarize news from the past 24 hours, delivering only what matters.

---

## ✨ Key Features

- **Multi-Topic Support**: 7 curated technology topics including AI, Blockchain, Quantum Computing, Space Exploration, Biotechnology, Cybersecurity, and Renewable Energy
- **Real-Time News Search**: Integrates with SerperAPI to fetch the latest news articles published within the last 24 hours
- **Intelligent Research Agent**: Autonomous agent that searches and synthesizes information from multiple sources
- **Smart Summarization**: Specialized agent that condenses findings into clear, factual summaries (under 250 words)
- **Source Attribution**: Complete citation of all referenced articles with direct links
- **Beautiful UI**: Professional dark-themed Streamlit interface with intuitive controls
- **Structured Output**: JSON-formatted results with summary and source metadata
- **Multi-Agent Orchestration**: Sequential agent workflow using CrewAI's Process management

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| **AI Framework** | CrewAI |
| **LLM Model** | Google Gemini 2.5 Flash |
| **Frontend** | Streamlit |
| **News Search API** | SerperAPI (News variant) |
| **Language** | Python 3.8+ |
| **Configuration** | TOML, .env |
| **License** | GNU General Public License v3 |

---

## 📋 Architecture

### Agent Structure

```
┌─────────────────────────────────────────────────────┐
│         News Topic Selection (Streamlit UI)         │
└────────────────────┬────────────────────────────────┘
                     │
┌────────────────────▼─────────────────────┐
│ News Researcher Agent (Senior Researcher)│
│  ├─ Search Tool (SerperAPI)              │
│  ├─ Goal: Collect latest 24hr news       │
│  └─ Output: Research findings with URLs  │
└────────────────────┬─────────────────────┘
                     │
┌────────────────────▼──────────────────────┐
│  News Summarizer Agent (Summary Writer)   │
│  ├─ Goal: Create concise summary          │
│  ├─ Input: Research findings              │
│  └─ Output: Final summary + sources       │
└────────────────────┬──────────────────────┘
                     │
┌────────────────────▼──────────────────────┐
│ Display Results (Tabs: Summary & Sources) │
└───────────────────────────────────────────┘
```

### Project Structure

```
Personal-News-Curator-using-CrewAI/
├── agents.py              # Define News Researcher & Summarizer agents
├── task.py                # Define research & summarization tasks
├── tools.py               # SerperAPI integration for web search
├── crew.py                # CrewAI orchestration & execution
├── streamlit_app.py       # Frontend UI with Streamlit
├── config.toml            # Streamlit theming configuration
├── background.png         # Custom UI background image
├── .env                   # API keys (excluded from VCS)
├── LICENSE                # GNU General Public License v3
└── README.md              # This file
```

---

## 🚀 Installation

### Prerequisites
- Python 3.8 or higher
- pip or conda package manager
- API Keys: Google Gemini API, SerperAPI

### Step 1: Clone the Repository

```bash
git clone https://github.com/yourusername/Personal-News-Curator-using-CrewAI.git
cd Personal-News-Curator-using-CrewAI
```

### Step 2: Create a Virtual Environment

```bash
# Using venv
python -m venv venv

# Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

**Key Packages:**
- `crewai` - Multi-agent orchestration framework
- `streamlit` - Web UI framework
- `crewai-tools` - SerperAPI and web scraping integrations
- `python-dotenv` - Environment variable management
- `google-generativeai` - Google Gemini API client

### Step 4: Set Up Environment Variables

Create a `.env` file in the project root with your API keys:

```env
GOOGLE_API_KEY=your_google_gemini_api_key_here
SERPER_API_KEY=your_serper_api_key_here
```

**How to get the API keys:**
1. **Google Gemini API**: Visit [Google AI Studio](https://makersuite.google.com/app/apikey) and create a free API key
2. **SerperAPI**: Register at [SerperAPI](https://serper.dev/) and obtain your API key

⚠️ **Security Warning**: Never commit the `.env` file to version control. Add it to `.gitignore`.

---

## 📖 Usage Instructions

### Method 1: Streamlit Web Interface (Recommended)

Launch the interactive web application:

```bash
streamlit run streamlit_app.py
```

This will open a browser window at `http://localhost:8501` with:

1. **Sidebar Controls**:
   - Topic dropdown with 7 categories
   - "Summarize News" button
   - "How it works" information panel

2. **Main Interface**:
   - Welcome message when idle
   - Processing spinner during execution
   - Results displayed in two tabs:
     - **Summary Tab**: Concise 24-hour news synthesis
     - **Sources Tab**: Clickable links to original articles

### Method 2: Direct Python Execution

For backend integration or CLI usage:

```bash
python crew.py
```

**Modify the topic** by editing the `topics` list or the `crew.kickoff()` call:

```python
result = crew.kickoff(inputs={'topic': 'Your Topic Here'})
print("Crew Execution Result:", result)
```

### Example Workflow

```
1. Open the app: streamlit run streamlit_app.py
2. Select "Artificial Intelligence" from dropdown
3. Click "Summarize News" button
4. Wait for agents to research (30-60 seconds typically)
5. View AI-generated summary in the Summary tab
6. Click source links in the Sources tab
```

---

## 📊 Example Output

### Input
- **Topic**: "Artificial Intelligence"
- **Time Range**: Last 24 hours

### Expected Output Structure

```json
{
  "final_summary": "Recent developments in AI include... [concise synthesis of developments from multiple sources]. Key innovations include... [specific breakthroughs with source attribution].",
  "final_sources": [
    {
      "title": "Article Title From NEWS Outlet",
      "url": "https://example.com/article"
    },
    {
      "title": "Another Article Title",
      "url": "https://example2.com/article"
    }
  ]
}
```

### Display Output
- **Summary Tab**: Human-readable 200-250 word synthesis
- **Sources Tab**: Organized list of clickable source links with titles

---

## 🔧 Configuration

### Streamlit Theme (`config.toml`)

Customize the UI appearance:

```toml
[theme]
primaryColor="#4A90E2"        # Accent color for buttons/highlights
backgroundColor="#0E1117"    # Main background
secondaryBackgroundColor="#262730"  # Container backgrounds
textColor="#FAFAFA"           # Text color
font="sans serif"             # Font family

[browser]
gatherUsageStats=false        # Disable analytics
toolbarMode="minimal"         # Minimal toolbar
```

### Agent Customization

Modify agent behavior in `agents.py`:

```python
llm = LLM(
    model="google/gemini-2.5-flash",  # Change model version
    temperature=0.5,                   # Adjust creativity (0-1)
    api_key=os.getenv("GOOGLE_API_KEY")
)
```

- **Temperature**: Lower = more factual, Higher = more creative
- **Model**: Can be changed to other LLMs supported by CrewAI

---

## 🚦 Workflow Details

### Research Task (`task.py` - `research_task`)

1. **Input**: Topic (e.g., "Cryptocurrency")
2. **Actions**:
   - Searches 3-4 recent news articles using SerperAPI
   - Extracts key information from search result snippets
   - Synthesizes findings without making external calls
3. **Output**: Structured data with summary and sources

### Summarization Task (`task.py` - `write_task`)

1. **Input**: Research findings from previous agent
2. **Actions**:
   - Condenses research into 250-word summary
   - Removes redundancy while preserving key information
   - Maintains source attribution
3. **Output**: Final polished summary with source list

### Process Execution

Tasks execute **sequentially** using `Process.sequential`:
- Research agent completes first
- Results passed to summarizer
- Ensures accurate context and dependencies

---

## 🎓 Technologies Deep Dive

### CrewAI Framework
Multi-agent orchestration system enabling:
- Role-based agent definitions
- Task dependency management
- Agent memory and vector storage
- Tool integration framework

### Google Gemini 2.5 Flash
Ultra-fast LLM optimized for:
- Quick news analysis and synthesis
- Factual summarization
- Structured output generation

### SerperAPI
News search specialization providing:
- Last 24-hour news filtering
- High-quality snippet extraction
- Direct source attribution
- Comprehensive internet coverage

---

## 📈 Future Improvements

- [ ] **Multi-Language Support**: Expand to non-English news sources
- [ ] **Custom Topic Creation**: Allow users to define custom topics dynamically
- [ ] **News Sentiment Analysis**: Analyze positive/negative bias in coverage
- [ ] **Trending Topics Auto-Detection**: Automatically identify trending tech topics
- [ ] **Email Newsletter**: Daily or weekly news digest delivery
- [ ] **PDF Export**: Generate downloadable news summaries
- [ ] **Source Quality Scoring**: Rank sources by credibility
- [ ] **User Preferences**: Save favorite topics and alert thresholds
- [ ] **Cache & History**: Store previous summaries for quick retrieval
- [ ] **Parallel Agent Processing**: Use `Process.parallel` for faster execution
- [ ] **Advanced Filtering**: Date range, source type, keyword filters
- [ ] **Multi-Model Support**: Toggle between different LLM providers
- [ ] **Docker Containerization**: Simplified deployment
- [ ] **CI/CD Pipeline**: Automated testing and deployment

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit changes (`git commit -m 'Add AmazingFeature'`)
4. Push to branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

**Areas for contribution:**
- Additional news topics
- UI/UX improvements
- Performance optimizations
- Bug fixes
- Documentation enhancements

---

## 📝 License

This project is licensed under the **GNU General Public License v3.0**. See the [LICENSE](LICENSE) file for details.

Permissions:
- ✅ Commercial use
- ✅ Modification
- ✅ Distribution
- ✅ Private use

Conditions:
- ⚠️ License and copyright notice required
- ⚠️ State changes made
- ⚠️ Disclose source code
- ⚠️ Use same license

---

## 📞 Support & Contact

### Troubleshooting

**Issue**: API key errors
- **Solution**: Verify `.env` file exists and keys are correctly set

**Issue**: "News not found" or empty results
- **Solution**: Check internet connection, API quota limits, or try different topic

**Issue**: Slow response
- **Solution**: Normal for first run (~30-60s). Subsequent calls may be faster if cached

**Issue**: Background image not displaying
- **Solution**: Ensure `background.png` exists in project root directory

---

## 📚 Resources

- [CrewAI Documentation](https://docs.crewai.com/)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [Google Gemini API Guide](https://ai.google.dev/)
- [SerperAPI Reference](https://serper.dev/docs)
- [Python dotenv](https://github.com/theskumar/python-dotenv)

---

## 👨‍💻 Authors

**Swapnil Motkar**  
MIT WORLD PEACE UNIVERSITY  
📧 Email: motkarswapnil@gmail.com 

**Om Patni**
MIT WORLD PEACE UNIVERSITY
📧 Email: ompatni1908@gmail.com

**Pranav Mode**
MIT WORLD PEACE UNIVERSITY
📧 Email: pranav16mode@gmail.com

---

## 🙏 Acknowledgments

- **CrewAI Team**: For the excellent multi-agent framework
- **Streamlit**: For the intuitive web UI toolkit
- **Google AI**: For the powerful Gemini LLM
- **SerperAPI**: For reliable news search capabilities
- **Open Source Community**: For countless libraries and tools

---

## ⭐ Show Your Support

If you find this project helpful, please consider:
- ⭐ Starring the repository
- 🔀 Forking for your own use
- 💬 Sharing feedback and suggestions
- 🐛 Reporting issues
- 📢 Recommending to others

---

**Last Updated**: April 2026  
**Version**: 1.0.0
