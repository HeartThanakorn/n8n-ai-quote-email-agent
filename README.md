# n8n AI Quote Email Agent

![Workflow Diagram](workflow-screenshot.png)

🤖 An intelligent n8n workflow that uses Google Gemini AI to fetch inspirational quotes and send personalized daily emails with creative formatting.

## ✨ Features

- 🧠 **AI-Powered**: Uses Google Gemini to intelligently format and personalize emails
- 📧 **Smart Email Composition**: AI generates creative subject lines and message formatting
- 🌐 **Quote Integration**: Fetches random quotes from ZenQuotes.io API
- ⚡ **Flexible Execution**: Manual trigger or schedule-based automation
- 🎨 **Dynamic Content**: Each email is uniquely formatted by AI

## 🔧 How It Works

This workflow combines several powerful components:

1. **Manual Trigger** - Initiates the workflow
2. **AI Agent** - Orchestrates the entire process using Google Gemini
3. **HTTP Request Tool** - Fetches quotes from ZenQuotes API
4. **Gmail Tool** - Sends personalized emails
5. **Google Gemini Chat Model** - Provides AI intelligence

The AI agent intelligently:
- Fetches a random quote using the HTTP tool
- Creates an engaging subject line
- Formats the email content beautifully
- Sends the email using Gmail integration

## 🚀 Setup Instructions

### 1. Prerequisites

- n8n instance (self-hosted or cloud)
- Google account with Gmail access
- Google Cloud account with Gemini API access

### 2. Required API Keys

#### Google Gemini API
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Enable the Generative AI API
3. Create an API key
4. Note: **This API has usage costs** - check pricing before use

#### Gmail OAuth2
1. Create Gmail OAuth2 credentials in Google Cloud Console
2. Configure authorized redirect URIs for your n8n instance

### 3. Import Workflow

1. Download `ai-quote-agent-workflow.json`
2. In n8n interface: **Workflows** > **Import from File**
3. Upload or paste the JSON content

### 4. Configure Credentials

#### Gmail Credential
1. Go to **Credentials** in n8n
2. Create **Gmail OAuth2** credential
3. Complete the authentication flow
4. Update the credential ID in the "Gmail Tool" node

#### Google Gemini Credential
1. Create **Google PaLM API** credential in n8n
2. Enter your Google Gemini API key
3. Update the credential ID in the "Google Gemini Chat Model" node

### 5. Customize Settings

- **Email Recipient**: Update `your-email@example.com` in both:
  - AI Agent prompt text
  - Gmail Tool sendTo parameter
- **Prompt Customization**: Modify the AI agent instructions if needed

## 📋 Usage

### Manual Execution
1. Open the workflow in n8n
2. Click **"Execute Workflow"**
3. The AI will fetch a quote and send a personalized email

### Automated Scheduling
1. Replace Manual Trigger with **Cron** node
2. Set desired schedule (e.g., `0 8 * * *` for 8 AM daily)
3. Activate the workflow

## 💰 Cost Considerations

### ⚠️ Important: API Costs

- **Google Gemini API**: Pay-per-use model
- **ZenQuotes API**: Free tier available
- **Gmail API**: Free for reasonable usage

**Always monitor your API usage** to avoid unexpected charges!

## 🛠️ Troubleshooting

### Common Issues

**AI Agent Not Working**
- Verify Google Gemini API key is valid
- Check API quotas and billing in Google Cloud Console
- Ensure Generative AI API is enabled

**Gmail Authentication Failed**
- Confirm OAuth2 credentials are properly configured
- Check if Gmail API is enabled in Google Cloud Console
- Verify authorized redirect URIs include your n8n instance

**Quote Not Fetched**
- ZenQuotes.io API might be temporarily down
- Check network connectivity from your n8n instance
- API returns array format: `[{"q": "quote", "a": "author"}]`

**High API Costs**
- Monitor Google Cloud billing dashboard
- Set up billing alerts
- Consider rate limiting or usage quotas

## 🎨 Customization Ideas

### Email Enhancements
- 🎭 Request specific quote themes (motivation, success, happiness)
- 🎨 Add HTML formatting with colors and images
- 📊 Include quote analytics or statistics
- 🌍 Multi-language quote support

### AI Improvements
- 🧠 Add personality to the AI agent
- 📝 Generate additional motivational content
- 🎯 Personalize based on recipient preferences
- 📅 Context-aware quotes (Monday motivation, Friday celebration)

### Automation Extensions
- 📱 Send to multiple recipients
- 💬 Integration with Slack/Discord
- 📊 Store quotes in database for history
- 🔄 Fallback quote sources

## 🔄 Alternative Configurations

### Without AI Agent (Cost-Effective)
For a simpler, cost-free version:
1. Remove AI Agent and Gemini nodes
2. Use direct HTTP Request → Gmail connection
3. Use static email templates
4. See our [simple workflow version](../n8n-daily-email-quotes)

### Different AI Models
Replace Google Gemini with:
- OpenAI ChatGPT
- Anthropic Claude
- Local LLM models

## 🤝 Contributing

Contributions welcome! Ideas for improvements:

- 📈 Better error handling and retry logic
- 🎨 Email template gallery
- 📊 Quote analytics and tracking
- 🔧 Configuration management
- 🧪 Testing frameworks

## 📄 License

This workflow is provided as-is for educational and personal use. Please respect:
- ZenQuotes.io API terms of service
- Google Cloud API usage policies
- Gmail API usage guidelines

## ⚠️ Security Notice

This template uses placeholder credentials. **Never commit real API keys or credentials to version control.** Always:
- Use environment variables for production
- Regularly rotate API keys
- Monitor API usage and costs
- Follow principle of least privilege

---

**💡 Tip**: Start with the manual trigger to test the workflow before setting up automation. Monitor your Google Cloud billing to understand AI API costs!