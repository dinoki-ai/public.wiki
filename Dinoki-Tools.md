
# 🧰 Dinoki Tools Overview

Dinoki's power comes from its comprehensive suite of tools. These tools enable both Chat Mode interactions and Agent Mode automation.

> **Note**: All tools except character control require a Premium license.

---

## 🎮 Character Control Tool  
**Available in**: Chat & Agent Mode | **Premium Required**: No

Controls Dinoki's appearance and behavior on your desktop.

### Capabilities
- `show_caption` — Display message bubbles above character
- `show` / `hide` — Toggle character visibility
- `switch_character` — Change between Dinoki, Tomatoboy, and Pigpig
- `toggle_control_mode` — Enable keyboard control (arrow keys)
- `quit` — Exit the application

### Example Usage
```
"Show a caption saying 'Hello World!' for 10 seconds"
"Hide yourself for now"
"Switch to Tomatoboy"
```

---

## 📬 Gmail Tools  
**Available in**: Chat & Agent Mode | **Premium Required**: Yes

Automate Gmail tasks natively from your desktop.

### Features
- Read inbox threads
- Draft and send emails
- Apply and manage labels
- Auto-reply to messages
- Gmail OAuth integration (secure and local)

### Example Usage
```
"Read my latest emails"
"Label all unread threads as 'Work'"
"Reply to John's email with 'Thanks, I'll take a look'"
```

---

## 💬 Slack Tools  
**Available in**: Chat & Agent Mode | **Premium Required**: Yes

Native Slack integration to automate your workspace.

### Features
- Send messages
- React to Slack messages
- Auto-reply to threads
- Create and manage reminders
- Slack OAuth integration

### Example Usage
```
"Send a message to #general saying 'Morning everyone!'"
"Remind me in 2 hours to check back with Sarah"
"React to the last message in #dev with a thumbs up"
```

---

## ⏰ Reminder Tool  
**Available in**: Chat & Agent Mode | **Premium Required**: Yes

Create smart reminders and calendar events with natural language scheduling.

### Features
- Natural language date parsing
- Integration with macOS Reminders
- Smart default scheduling
- Calendar permissions handling
- Multiple reminder formats

### Supported Time Formats
- Relative: `in 30 minutes`, `in 2 hours`
- Specific: `tomorrow at 2pm`, `next Monday at 9am`
- Today: `today at 5pm`, `this evening`
- Time only: `14:30`, `2:30pm`

### Example Usage
```
"Remind me to call mom in 2 hours"
"Set a reminder for tomorrow at 2pm to finish the report"
"Create a reminder for next Monday at 9am"
```

---

## 🌐 Web Search Tool  
**Available in**: Chat & Agent Mode | **Premium Required**: Yes

AI-optimized web search with deep content extraction capabilities.

### Features
- Multiple search engines (DuckDuckGo, Google, etc.)
- Deep search mode
- Smart article extraction
- Result ranking
- Date filtering

### Parameters
- `query`
- `deep_search`
- `max_results`
- `content_type`: `general`, `news`, `academic`, `technical`, `product`

### Example Usage
```
"Search for the latest SwiftUI tutorials"
"Deep search for React 19 features with 5 results"
"Find academic papers about transformer models"
```

---

## 🌍 Browser Tool  
**Available in**: Chat & Agent Mode | **Premium Required**: Yes

JavaScript-enabled web scraping and content extraction.

### Capabilities
- Full page rendering
- Screenshot support
- Form detection
- Custom JavaScript
- Structured data extraction

### Features
- Ad blocking
- Link analysis
- Cookie handling

### Example Usage
```
"Get the content from example.com"
"Take a screenshot of apple.com"
"Extract all links from this page"
```

---

## 💾 Save File Tool  
**Available in**: Chat & Agent Mode | **Premium Required**: Yes

Save content to files in your Downloads folder.

### Formats Supported
- `.txt`, `.md`, `.json`, `.html`, `.csv`, `.xml`, `.log`

### Features
- Auto file naming
- Append support
- Format conversion
- Metadata preservation

### Example Usage
```
"Save this conversation as markdown"
"Create a JSON file with this data"
"Append this log entry to today's log file"
```

---

## 📈 Stock Tool  
**Available in**: Chat & Agent Mode | **Premium Required**: Yes

Real-time stock data and financial performance.

### Data Provided
- Price, % change
- Volume, market cap
- 52-week high/low
- Dividend, P/E
- Pre/Post market data

### Example Usage
```
"Get AAPL stock price"
"Show Tesla's performance this week"
"Check Microsoft's dividend yield"
```

---

## 💰 Crypto Tool  
**Available in**: Chat & Agent Mode | **Premium Required**: Yes

Cryptocurrency insights and market data.

### Capabilities
- Multi-currency prices
- 24h, 7d, 30d change
- Market cap, volume, supply
- ATH/ATL info
- Project summaries

### Example Usage
```
"What's the current Bitcoin price?"
"Show Ethereum details in EUR"
"Get Dogecoin's market cap"
```

---

## ☀️ Weather Tool  
**Available in**: Chat & Agent Mode | **Premium Required**: Yes

Local weather and forecast info.

### Information
- Current conditions
- Temp (real & feels like)
- Humidity, wind, pressure
- Sunrise/sunset
- Alerts and forecasts

### Example Usage
```
"What's the weather like?"
"Show me today's forecast"
"When is sunset today?"
```

---

## 🔧 API Tool  
**Available in**: Agent Mode | **Premium Required**: Yes

Flexible HTTP client for custom REST endpoints.

### Capabilities
- GET, POST, PUT, DELETE
- Custom headers and auth
- Request body support
- Response parsing

### Example Usage
```
"Make a GET request to api.example.com/status"
"POST this JSON data to my webhook"
"Check if the API is responding"
```

---

## 🌐 CURL Tool  
**Available in**: Agent Mode | **Premium Required**: Yes

Advanced HTTP request tool with full diagnostics.

### Features
- Verbose debug output
- SSL and redirect support
- Localhost and proxy testing

### Example Usage
```
"Debug why this API call is failing"
"Test my localhost:3000 server"
"Check response headers from this URL"
```

---

## 🛠️ Web Tool  
**Available in**: Agent Mode | **Premium Required**: Yes

Quick, lightweight HTML fetching tool.

### Use Cases
- API endpoints
- Static content
- Simple websites

---

## 🔍 Tool Selection Guide

**Web Content**  
- Search Tool — General purpose discovery  
- Browser Tool — JS-heavy websites  
- Web Tool — Simple HTML fetch

**Data**  
- API Tool — For structured APIs  
- CURL Tool — For debugging  
- Save File Tool — For writing to disk

**Information**  
- Stock Tool — Financial markets  
- Crypto Tool — Digital currencies  
- Weather Tool — Local forecast  
- Reminder Tool — Time-based tasks

**Control**  
- Character Tool — UI manipulation and personality

---

_Use these tools in Chat Mode for interactive tasks, or Agent Mode for automated workflows._