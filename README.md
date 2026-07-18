# 🤖 n8n Weather & AI WhatsApp Agent

An automated low-code workflow built using **n8n** that fetches daily tasks and current weather information, passes it through an AI Language Model, and sends a highly motivating morning assistant message straight to WhatsApp!

## 🚀 How It Works
1. **Schedule Trigger:** Fires automatically every morning at a set time.
2. **Data Ingestion:** Retrieves today's to-do list from a **Google Sheet** and fetches current weather stats from the **Open-Meteo API**.
3. **Data Transformation:** Merges the inputs and processes them via a JavaScript code node.
4. **AI Processing:** Passes the clean text to **Groq AI (Llama 3.1)** to generate a friendly, conversational 3-line morning greeting.
5. **Notification:** Sends the dynamic prompt response to the user's phone via the **Twilio WhatsApp API**.

## 🛠️ Setup Instructions
1. Download the `weather-ai-agent.json` file from this repository.
2. Import it into your **n8n** instance.
3. Configure your own credentials for:
   - Google Sheets OAuth2 API
   - Groq API
   - Twilio API
4. Update the **To** phone number field in the Twilio node with your verified WhatsApp number.
5. Activate the workflow!
