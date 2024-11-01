## **Wiki Page Structure for Smart Composer**

1. **Home**
   - Introduction to Smart Composer
   - Key features overview
   - Quick links to wiki pages

2. **Getting Started**
   - **2.1 Installation**
     - Beta Quickstart (Recommended)
     - Manual Installation
   - **2.2 Initial Setup**
     - Obtaining API Keys
       - OpenAI
       - Anthropic
       - Groq
     - Setting Up Your API Key in Obsidian
   - **2.3 Commands and Hotkeys**
     - List of available commands
     - Setting custom hotkeys
     - Preferred hotkey suggestions

3. **Features and Usage Guides**
   - **3.1 Contextual Chat**
     - Overview
     - Using `@<fname>` to select context
     - Adding website links as context
     - YouTube link support
     - Upcoming features (images, external files)
   - **3.2 Apply Edit**
     - Getting AI-suggested edits
     - Applying edits to your document
     - Performance notes and future improvements
   - **3.3 Vault Search (RAG)**
     - Enhancing AI responses with Vault Search
     - Using semantic search
     - Relevant hotkeys and commands
   - **3.4 Prompt Templates**
     - Creating and using templates
     - Accessing templates in chat
     - Creating templates from selected text
   - **3.5 Additional Features**
     - Custom Model Selection
     - Local Model Support with Ollama
     - Custom System Prompts

4. **Troubleshooting**
   - Common issues and solutions
   - Plugin not loading properly
   - Updating Obsidian Installer
   - Rebuilding the vault index

---

### **Details for Each Page**

#### **1. Home**

- **Introduction to Smart Composer**
  - Welcome message and brief description.
  - Emphasize how it integrates AI with your Obsidian vault.
- **Key Features Overview**
  - Summarize main features with brief descriptions.
- **Quick Links to Wiki Pages**
  - Direct links to Getting Started, Features, and Troubleshooting.

#### **2. Getting Started**

##### **2.1 Installation**

- **Beta Quickstart (Recommended)**
  - Step-by-step instructions with screenshots for installing via the BRAT plugin.
- **Manual Installation**
  - Detailed steps for manual installation.
  - Links to download `main.js`, `manifest.json`, and `styles.css`.

##### **2.2 Initial Setup**

- **Obtaining API Keys**
  - Instructions for getting API keys from:
    - **OpenAI**
      - Link: [ChatGPT API Keys](https://platform.openai.com/api-keys)
    - **Anthropic**
      - Link: [Claude API Keys](https://console.anthropic.com/settings/keys)
    - **Groq**
      - Link: [Groq API Keys](https://console.groq.com/keys)
  - Tips on creating accounts and securing API keys.
- **Setting Up Your API Key in Obsidian**
  - Navigate to `Settings > Smart Composer`.
  - Enter your API key in the designated field.
  - Include screenshots to illustrate the steps.

##### **2.3 Commands and Hotkeys**

- **List of Available Commands**
  - Provide a table:

    | Command                         | Description                                                 |
    | ------------------------------- | ----------------------------------------------------------- |
    | Open Chat View                  | Opens the AI chat interface                                 |
    | Add Selection to Chat           | Adds the selected text to the current chat                  |
    | Rebuild Entire Vault Index      | Rebuilds the RAG embedding index for all files in the vault |
    | Update Index for Modified Files | Updates the RAG embedding index for recently modified files |

- **Setting Custom Hotkeys**
  - Instructions on how to assign hotkeys:
    - Go to `Settings > Hotkeys`.
    - Search for "Smart Composer" commands.
    - Assign preferred hotkeys.
- **Preferred Hotkey Suggestions**
  - Recommend efficient hotkeys, e.g.:
    - `Cmd+Shift+L` for Open Chat View
    - `Cmd+L` for Add Selection to Chat

#### **3. Features and Usage Guides**

##### **3.1 Contextual Chat**

- **Overview**
  - Explain the benefits of Contextual Chat.
  - Mention inspiration from Cursor AI.
- **Using `@<fname>` to Select Context**
  - Guide on selecting specific files or folders.
  - Examples demonstrating usage.
- **Adding Website Links as Context**
  - Instructions for including website URLs.
  - Explain automatic content extraction.
- **YouTube Link Support**
  - Guide on using YouTube video links.
  - Explain how transcripts are fetched and used.
- **Upcoming Features**
  - Briefly mention future support for images and external files.

##### **3.2 Apply Edit**

- **Getting AI-Suggested Edits**
  - How to prompt the AI for edits.
  - Tips on selecting text for editing.
- **Applying Edits to Your Document**
  - Steps to apply suggested changes.
  - Include a GIF or screenshots.
- **Performance Notes**
  - Acknowledge current speed limitations.
  - Mention ongoing improvements.

##### **3.3 Vault Search (RAG)**

- **Enhancing AI Responses with Vault Search**
  - Explain how relevant notes are used.
- **Using Semantic Search**
  - Instructions on triggering a vault search (`Cmd+Shift+Enter`).
  - Examples showing improved responses.
- **Relevant Hotkeys and Commands**
  - List commands related to Vault Search.
  - Instructions on customizing hotkeys.

##### **3.4 Prompt Templates**

- **Creating and Using Templates**
  - How to create a new template.
  - Examples of useful templates.
- **Accessing Templates in Chat**
  - Using `/` in the chat view to access templates.
- **Creating Templates from Selected Text**
  - Step-by-step guide.
  - Illustrate with screenshots.

##### **3.5 Additional Features**

- **Custom Model Selection**
  - Guide on setting your own model.
  - Benefits of using a custom API key.
- **Local Model Support with Ollama**
  - Instructions for running models locally.
  - Link to [Ollama](https://ollama.ai).
  - Discuss privacy and offline benefits.
- **Custom System Prompts**
  - How to define system prompts.
  - Examples of effective prompts.

#### **4. Troubleshooting**

- **Common Issues and Solutions**
  - FAQs addressing typical problems.
- **Plugin Not Loading Properly**
  - Steps to resolve loading issues.
  - Emphasize the need to update Obsidian.
- **Updating Obsidian Installer**
  - Detailed instructions:
    - Check for updates in Obsidian.
    - Manually update if necessary.
    - Include links and screenshots.
- **Rebuilding the Vault Index**
  - Guide on when and how to rebuild.
  - Commands and hotkeys involved.

---

This structure provides a clear and concise organization of the content, making it easy for users to find the information they need. By grouping related topics together and providing detailed sub-sections, users can:

- **Quickly get started** with installation and initial setup.
- **Customize their experience** by setting up commands and hotkeys early on.
- **Deep dive into features** with comprehensive usage guides.
- **Troubleshoot effectively** with a dedicated section addressing common issues.