# n8n Full Beginner Course

This repository contains a comprehensive collection of n8n workflow projects, designed to help you learn automation and integration using n8n from beginner to advanced levels.

## Repository Structure

- `/*.json` - n8n workflow files for each project
- `/Google Sheets/` - CSV templates for Google Sheets integration
  - `Form Onboarding - responses.csv` - Template for form responses and email tracking
  - `RSS Feed - feed.csv` - Template for RSS Feed Trigger (1st Project)

## Course Projects

1. **RSS Feed Trigger** (Project 1)
   - Introduction to n8n Cloud
   - Working with RSS feeds
   - Integration with Google Sheets
   - Basic data transformation

2. **Logic Gmail** (Project 2)
   - Email automation with Gmail
   - Logic operations and conditional workflows
   - Data processing and filtering

3. **Basic LLM Chain** (Project 3)
   - Introduction to Language Model integration
   - Building AI-powered workflows
   - Chain operations and data processing

4. **Web Scraping HTTP Requests** (Project 4)
   - Web scraping fundamentals
   - Working with HTTP requests
   - Data extraction and processing
   - Integration with Airtable

5. **Vector Database AI Chatbot** (Project 5)
   - Advanced AI integration
   - Vector database operations
   - Building intelligent chatbots
   - Data persistence and retrieval

6. **Receipt Analyzer** (Project 6)
   - Frontend:
     - User interface for receipt submission
     - Form handling and data collection
     - Response visualization
   - Backend:
     - Document processing workflow
     - Data extraction from receipts
     - Backend automation and processing
     - Integration with frontend components

7. **Social Media Integration** (Project 7)
   - Multi-platform social media automation
   - Subflows for X (Twitter) and LinkedIn
   - Content generation and scheduling
   - Workflow modularity with subflows

8. **Telegram Google Calendar Assistant** (Project 8 & 9)
   - Telegram bot integration
   - Google Calendar automation
   - Building interactive assistants
   - Event management and scheduling

9. **MCP Integration** (Project 10)
   - Advanced server integration
   - Chatbot client implementation
   - System architecture and deployment

## Getting Started

1. Clone this repository
2. Import the workflows into your n8n instance
3. Configure the necessary credentials and API keys
4. Import CSV templates from the Google Sheets folder into your Google Sheets
5. Follow the project progression from 1 to 10

## Models in these workflows that are retired or retiring

Some workflows were exported with models that have since been shut down or have a shutdown date. They import fine, but the model node fails when it runs (or will, after the date) until you pick a current model in it:

| Workflow file | Node | Model in the file | Status | Pick instead |
| --- | --- | --- | --- | --- |
| `Project_3 Basic LLM Chain.json` | Anthropic Chat Model | `claude-3-7-sonnet-20250219` | retired 2026-02-19 | `claude-sonnet-5-5` |
| `Project_5 Vector Database AI Chatbot.json` | Anthropic Chat Model | `claude-3-7-sonnet-20250219` | retired 2026-02-19 | `claude-sonnet-5-5` |
| `Project_7 Social Media Generation.json` | Anthropic Chat Model | `claude-3-7-sonnet-20250219` | retired 2026-02-19 | `claude-sonnet-5-5` |
| `Project_7 LinkedIn Subflow.json` | Anthropic Chat Model | `claude-3-7-sonnet-20250219` | retired 2026-02-19 | `claude-sonnet-5-5` |
| `Project_7 X Subflow.json` | Anthropic Chat Model | `claude-3-7-sonnet-20250219` | retired 2026-02-19 | `claude-sonnet-5-5` |
| `Project_10 MCP Chatbot Client.json` | Anthropic Chat Model | `claude-3-7-sonnet-20250219` | retired 2026-02-19 | `claude-sonnet-5-5` |
| `Project_8&9 Telegram Google Calendar Assistant.json` | OpenAI Chat Model | `o3-mini` | shut down 2026-10-23 | `gpt-5.6-sol` |
| `Project 6 - Receipt Analyzer/Project_6 Receipt Analyzer Backend.json` | OpenAI (Analyze Image) | `gpt-4o` | shuts down 2027-01-14 | `gpt-5.4-mini` |
| `Project 6 - Receipt Analyzer/Project_6 Receipt Analyzer Backend.json` | OpenAI1 (Message a Model) | `gpt-4o` | shuts down 2027-01-14 | `gpt-5.4-mini` |

The replacements are the ones Anthropic and OpenAI list on their deprecation pages ([Anthropic](https://docs.anthropic.com/en/docs/about-claude/model-deprecations), [OpenAI](https://developers.openai.com/api/docs/deprecations)), except for Project 6. OpenAI lists `gpt-6-luna` as the GPT-4o replacement, but `gpt-6-luna` reasons at medium effort by default, and the Analyze Image operation caps the reply at 300 tokens (its **Max Tokens** option), so reasoning can use up the budget before any text comes back. `gpt-5.4-mini` reads images and does not reason unless you ask it to ([model page](https://developers.openai.com/api/docs/models/gpt-5.4-mini)).

To fix one: open the workflow, double-click the model node, and choose the new model from the **Model** list. Then save.

### Project 8 & 9 voice nodes

The Telegram assistant uses two OpenAI audio nodes that have no newer model to pick:

| Node | What it does | Model it sends | Shuts down |
| --- | --- | --- | --- |
| OpenAI1 (Generate Audio) | turns every agent reply into speech before **Send Telegram Voice** | `tts-1` (n8n's default; the node offers only `tts-1` and `tts-1-hd`) | 2027-01-06 |
| OpenAI (Transcribe a Recording) | turns incoming voice messages into text | `whisper-1` (fixed in the node) | 2027-02-26 |

After 2027-01-06 none of the models OpenAI's Speech endpoint (`/v1/audio/speech`) offers today (`tts-1`, `tts-1-hd`, `gpt-4o-mini-tts`) will be running. Their replacement, `gpt-realtime-2.1-mini`, runs on the Realtime API instead ([text-to-speech guide](https://developers.openai.com/api/docs/guides/text-to-speech)), and n8n's OpenAI node (`@n8n/n8n-nodes-langchain` 3.4.1) has no option for it. Every reply in this workflow goes through OpenAI1, so the bot stops answering text messages as well as voice ones.

To keep it answering, replace **OpenAI1** and **Send Telegram Voice** with one Telegram node set to **Send Message**, with the same Chat ID expression (`{{ $('Listen for incoming events').first().json.message.from.id }}`) and the text `{{ $json.output }}`. Voice input keeps working until 2027-02-26.

## Prerequisites

- Basic understanding of APIs and automation
- n8n instance (cloud or self-hosted)
- Required API keys and credentials for various services
- Google Workspace account for Sheets integration

## Notes

- Each project builds upon the knowledge from previous ones
- Projects are designed to showcase different aspects of n8n
- Credentials and sensitive data should be properly configured in your n8n instance
- CSV templates are provided for standardized data structure

## Helpful Resources

### General n8n Documentation
- [n8n Official Documentation](https://docs.n8n.io/)
- [n8n Community Forum](https://community.n8n.io/)
- [n8n Quickstart Guide](https://docs.n8n.io/try-it-out/)
- [Data Transformation Guide](https://docs.n8n.io/data/transforming-data/)

### Project-Specific Resources

#### Project 1: RSS & Google Sheets
- [RSS Node Documentation](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.rssfeedreadtrigger)
- [Google Sheets Integration](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlesheets/)
- [Working with JSON](https://docs.n8n.io/data/data-structure/)

#### Project 2: Gmail & Logic
- [Gmail Node Documentation](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.gmail/)
- [IF Node Guide](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.if/)
- [Switch Node Guide](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.switch/)

#### Project 3: LLM Integration
- [AI Nodes Overview](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.openai/)
- [HTTP Request Node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.httprequest/)
- [Expression Editor Guide](https://docs.n8n.io/code-examples/expressions/)

#### Project 4: Web Scraping
- [HTTP Request Node Examples](https://docs.n8n.io/build/code-in-n8n/cookbook/http-request-node)
- [Airtable Integration](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.airtable/)
- [HTML Extract Node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.htmlextract/)

#### Project 5: Vector Database & AI
- [AI Nodes Documentation](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.openai/)
- [Webhook Node](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.webhook/)
- [Database Nodes](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.postgres/)

#### Project 6: Document Processing
- [Binary Data Handling](https://docs.n8n.io/data/binary-data/)
- [Extract From File (PDF)](https://docs.n8n.io/integrations/builtin/core-nodes/n8n-nodes-base.extractfromfile)
- [Image Analysis (OpenAI node)](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-langchain.openai)

#### Project 7: Social Media
- [Twitter/X Integration](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.twitter/)
- [LinkedIn Node](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.linkedin/)
- [Subflows Guide](https://docs.n8n.io/build/flow-logic/convert-to-sub-workflows)

#### Project 8 & 9: Telegram & Calendar
- [Telegram Node Documentation](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.telegram/)
- [Google Calendar Node](https://docs.n8n.io/integrations/builtin/app-nodes/n8n-nodes-base.googlecalendar/)
- [Date & Time Helpers](https://docs.n8n.io/build/work-with-data/handle-special-data-types/work-with-dates-and-times)

#### Project 10: MCP & Advanced Integration
- [n8n API](https://docs.n8n.io/connect/n8n-api)
- [Error Handling](https://docs.n8n.io/workflows/error-handling/)
- [Security Best Practices](https://docs.n8n.io/hosting/security/)

### Additional Resources
- [n8n Blog](https://blog.n8n.io/)
- [n8n Workflow Templates](https://n8n.io/workflows/)
- [Credentials Guide](https://docs.n8n.io/build/understand-workflows/create-and-edit-credentials)
- [Expression Syntax Guide](https://docs.n8n.io/code-examples/expressions/)
