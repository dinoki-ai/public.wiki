# Getting Started with Dinoki

Welcome! This guide will help you install Dinoki and get your AI companion up and running.

## 📋 System Requirements

Before installing, ensure your Mac meets these requirements:

- **macOS 14.0 or later** (Sonoma)
- **Apple Silicon** (M1, M2, M3) or **Intel processor**
- At least 5MB free disk space
- Internet connection (for updates and cloud features)

## 📦 Installation

### Step 1: Download Dinoki

1. Visit the [[Releases page](https://github.com/dinoki-ai/public/releases)](https://github.com/dinoki-ai/public/releases)
2. Download the latest `.dmg` file
3. **⚠️ IMPORTANT: Verify the download before opening**

### Step 2: Verify the Build

Always verify the authenticity of your download:

1. Check the release notes for the file's SHA256 checksum
2. Open Terminal and run:
   ```bash
   shasum -a 256 /path/to/Dinoki.dmg
   ```
3. Compare the output with the checksum in the release notes

### Step 3: Install Dinoki

1. Open the verified `.dmg` file
2. Drag **Dinoki** into your **Applications** folder
3. Eject the DMG disk image

### Step 4: First Launch

1. Open **Dinoki** from your Applications folder
2. If macOS shows a security warning:
   - Go to **System Preferences > Privacy & Security**
   - Click **"Open Anyway"** next to the Dinoki message
3. Dinoki will appear in your menu bar and a dinosaur companion will appear on your screen!

## 🎯 First Steps

### 1. Meet Your Companion
- Dinoki will appear on your desktop with a welcome message
- Click and drag to move Dinoki around
- Right-click or use the menu bar icon for options

### 2. Open Chat (⌘⇧C)
- Press **Cmd+Shift+C** or click the chat bubble
- Start with simple questions to get familiar
- Try: "What can you help me with?"

### 3. Configure AI Provider
- **Ollama** (Free) - For local, private AI
- **OpenRouter** (Premium) - For 300+ AI models
- **Dinoki API** (Premium) - For best performance

### 4. Explore the Menu Bar
Click the Dinoki icon in your menu bar to:
- Show/hide character
- Select screen (for multi-monitor setups)
- Adjust character size
- Access settings

## 🔧 Initial Configuration

### Setting Up Ollama (Free, Local AI)

1. Install Ollama from [[ollama.ai](https://ollama.ai/)](https://ollama.ai)
2. Open Terminal and run:
   ```bash
   ollama pull qwen3
   ```
3. In Dinoki, select Ollama as your AI provider
4. Enjoy completely private, local AI!

### Activating Premium

1. Click the menu bar icon
2. Select **"Activate Premium"**
3. Enter your license key
4. Restart Dinoki to enable all features

## ⚡ Quick Tips

- **Resize Character**: Use the "Character Size" menu option
- **Multiple Monitors**: Select which screen Dinoki appears on
- **Hide Temporarily**: Press **Cmd+Shift+D** to hide/show
- **Reset Chat**: Press **Cmd+Shift+R** to start fresh

## 🚨 Troubleshooting

### Dinoki won't launch
- Ensure you're running macOS 14.0+
- Check Security & Privacy settings
- Try downloading again and reverifying

### Character not visible
- Check if hidden (Cmd+Shift+D)
- Select correct screen in menu
- Restart Dinoki

### Chat won't open
- Ensure character is visible first
- Try clicking the chat bubble
- Check for conflicting hotkey apps

## 🎉 Ready to Go!

You're all set!
---

*Need help? Join our [[Discord community](https://discord.gg/dinoki)](https://discord.gg/dinoki) or [[report an issue](https://github.com/dinoki-ai/public/issues)](https://github.com/dinoki-ai/public/issues).*