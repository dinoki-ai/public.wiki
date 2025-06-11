Dinoki's power comes from its comprehensive suite of tools. These tools enable both Chat Mode interactions and Agent Mode automation.

> **Note**: All tools except character control require a Premium license.

## 🎮 Character Control Tool

**Available in**: Chat & Agent Mode | **Premium Required**: No

Controls Dinoki's appearance and behavior on your desktop.

### Capabilities
- **show_caption** - Display message bubbles above character
- **show/hide** - Toggle character visibility
- **switch_character** - Change between Dinoki, Tomatoboy, and Pigpig
- **toggle_control_mode** - Enable keyboard control (arrow keys)
- **quit** - Exit the application

### Example Usage
```
"Show a caption saying 'Hello World!' for 10 seconds"
"Hide yourself for now"
"Switch to Tomatoboy"
```

---

## ⏰ Reminder Tool

**Available in**: Chat & Agent Mode | **Premium Required**: Yes

Create smart reminders and calendar events with natural language scheduling.

### Features
- Natural language date parsing
- Integration with macOS Reminders app
- Smart default scheduling (1 hour from now)
- Calendar permissions management
- Multiple reminder formats

### Supported Time Formats
- **Relative**: "in 30 minutes", "in 2 hours", "in 3 days"
- **Specific**: "tomorrow at 2pm", "next Monday at 9am"
- **Today**: "today at 5pm", "this evening"
- **Time only**: "14:30", "2:30pm"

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
- Multiple search engines (DuckDuckGo, Google, Bing, Brave)
- Deep search mode - follows links for full content
- Smart content extraction
- Result ranking by relevance
- Date filtering options

### Parameters
- `query` - Search terms
- `deep_search` - Follow links for full content
- `max_results` - Number of results (default: 10)
- `content_type` - general, news, academic, technical, product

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
- Fetch web pages with JavaScript rendering
- Wait for dynamic content loading
- Execute custom JavaScript
- Take screenshots
- Extract structured data
- Smart article extraction

### Features
- Ad blocking
- Multiple extraction modes
- Form detection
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

### Supported Formats
- **Text** (.txt) - Plain text files
- **Markdown** (.md) - Formatted documents
- **JSON** (.json) - Structured data
- **HTML** (.html) - Web pages
- **CSV** (.csv) - Spreadsheet data
- **XML** (.xml) - XML documents
- **Log** (.log) - Log files

### Features
- Automatic filename generation
- Append to existing files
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

Real-time stock market data and analysis.

### Data Provided
- Current price and changes
- Day/Week/Month/Year performance
- Volume and market cap
- 52-week high/low
- P/E ratio and dividends
- Pre/Post market data

### Features
- Real-time quotes
- Historical data
- Market hours detection
- Multiple exchanges

### Example Usage
```
"Get AAPL stock price"
"Show me Tesla's performance this week"
"Check Microsoft's dividend yield"
```

---

## 💰 Crypto Tool

**Available in**: Chat & Agent Mode | **Premium Required**: Yes

Cryptocurrency price tracking and information.

### Capabilities
- Current prices in multiple currencies
- 24h/7d/30d price changes
- Market cap and volume
- Supply information
- All-time high/low data
- Project descriptions

### Supported Queries
- Symbol lookup (BTC, ETH, etc.)
- Full names (Bitcoin, Ethereum)
- Price conversions
- Market rankings

### Example Usage
```
"What's the current Bitcoin price?"
"Show Ethereum details in EUR"
"Get Dogecoin's market cap"
```

---

## ☀️ Weather Tool

**Available in**: Chat & Agent Mode | **Premium Required**: Yes

Local weather information and forecasts.

### Information Provided
- Current conditions
- Temperature (actual/feels like)
- Humidity and pressure
- Wind speed and direction
- Visibility
- Sunrise/sunset times
- Weather descriptions

### Features
- Automatic location detection
- Multiple temperature units
- Real-time updates
- Weather alerts

### Example Usage
```
"What's the weather like?"
"Show me today's forecast"
"When is sunset today?"
```

---

## 🔧 API Tool

**Available in**: Agent Mode | **Premium Required**: Yes

Generic HTTP API client for any REST endpoint.

### Capabilities
- All HTTP methods (GET, POST, PUT, DELETE, etc.)
- Custom headers
- Authentication (Bearer, Basic, API Key)
- Request body support
- Response parsing
- Timeout configuration

### Use Cases
- API testing
- Webhook triggers
- Data fetching
- Service monitoring

### Example Usage
```
"Make a GET request to api.example.com/status"
"POST this JSON data to my webhook"
"Check if the API endpoint is responding"
```

---

## 🌐 CURL Tool

**Available in**: Agent Mode | **Premium Required**: Yes

Advanced HTTP debugging and testing tool.

### Features
- Full request/response details
- Redirect following
- SSL verification options
- Performance metrics
- Header inspection
- Multiple auth methods
- Verbose debugging output

### Capabilities
- Localhost testing
- Cookie handling
- Custom user agents
- Proxy support
- Request timing

### Example Usage
```
"Debug why this API call is failing"
"Test my localhost:3000 server"
"Check response headers from this URL"
```

---

## 🛠️ Web Tool

**Available in**: Agent Mode | **Premium Required**: Yes

Simple web fetching without JavaScript rendering.

### Use Cases
- Quick HTML fetching
- API responses
- Static content
- Lightweight operations

### When to Use
- When JavaScript rendering isn't needed
- For faster response times
- For simple HTML parsing
- For API endpoints

---

## 🔍 Tool Selection Guide

### For Web Content
- **Search Tool** - Finding information
- **Browser Tool** - JavaScript-heavy sites
- **Web Tool** - Simple HTML fetching

### For Data
- **API Tool** - REST API calls
- **CURL Tool** - HTTP debugging
- **Save File Tool** - Data persistence

### For Information
- **Stock Tool** - Market data
- **Crypto Tool** - Cryptocurrency
- **Weather Tool** - Weather updates
- **Reminder Tool** - Time management

### For Control
- **Character Tool** - UI manipulation

---

## 🎯 Character Features

### 🦕 Character Selection (Premium)
Switch between multiple desktop companions:
- **Dinoki** - The classic friendly dinosaur
- **Tomatoboy** - A playful tomato character  
- **Pigpig** - An adorable pig companion

Access via: Menu Bar → Select Character

### 🎮 Control Modes

#### Default Mode
- Dinoki roams autonomously with AI-driven behavior
- Makes random decisions and movements
- Reacts to environment and time of day

#### Control Mode ⌨️
- **Hotkey**: ⌘⇧K (customizable)
- Take manual control using arrow keys:
  - **←→** Move left/right
  - **↑** Jump
  - **↓** Sit down
- Character becomes your controllable pet

#### Character Mode (Experimental) 🤖
- **Premium Feature** - AI-powered autonomous behavior
- Dinoki acts independently with personality
- Responds to interactions with custom behavior
- Experimental feature for research purposes

### ✨ Personality Customization (Premium)
Customize how Dinoki behaves in Character Mode:

#### General Behavior
- Define Dinoki's core personality traits
- Set mood tendencies and behavioral patterns
- Customize reactions to different situations

#### User Interactions
- Configure responses to clicks and drags
- Set double-click behavior
- Define interaction acknowledgments

Access via: Menu Bar → Character Mode Settings → Customize Personality...

### ⌨️ Hotkey Customization
Customize all keyboard shortcuts:
- **Show/Hide Character** (Default: ⌘⇧D)
- **Open Chat** (Default: ⌘⇧C)  
- **Reset Chat** (Default: ⌘⇧R)
- **Control Mode** (Default: ⌘⇧K)

Access via: Menu Bar → Change Hotkeys... or ⌘,

---

## 💡 Pro Tips

1. **Combine Tools**: Chain tools for complex tasks
2. **Agent Automation**: Let tools run periodically
3. **Error Handling**: Tools report detailed errors
4. **Performance**: Some tools are faster than others
5. **Rate Limits**: Be mindful of API limits

---

*Learn how to use these tools effectively in [Chat Mode](https://claude.ai/chat/Chat-Mode) or set up automation with [Agent Mode](https://claude.ai/chat/Agent-Mode).* 