# Multilingual Customer Support and Sales Agent (n8n)

A chat agent built in [n8n](https://n8n.io) that answers customer questions in the customer's own language. It looks up product details and company policies in two Google Sheets, so answers come from your data and not from guesswork.

The example persona is a fictional e-commerce shop ("Just Organic & Naturals"). Replace the system message and the two sheets with your own business.

## How it works

1. **When chat message received**: starts the workflow.
2. **Multilingual Support Agent**: an AI Agent node. Its system message tells it to understand the message in any language, choose the right tool, and answer in the customer's language.
3. **Google Gemini Chat Model**: the language model.
4. **Conversation Memory**: keeps the recent chat history, so follow-up questions work.
5. **Tools** (Google Sheets):
   - `Product_Catalogue`: price, availability and product details.
   - `Knowledge_Base_FAQ`: policies such as refunds, shipping, returns and warranty.

## Files

`Multilingual Customer Support and Sales Agent.zip` contains:

- the workflow file (`.json`) to import into n8n,
- `How to setup.docx`, step-by-step setup,
- `README.docx`, a short overview.

## Quick start

1. Unzip the archive.
2. In n8n choose **Workflows → Import from file** and select the `.json` file.
3. Create credentials in your own n8n: a **Google Gemini (PaLM) API** key and **Google Sheets OAuth2**. The workflow stores only credential names, never keys.
4. Make two Google Sheets named like the tools (`Product_Catalogue`, `Knowledge_Base_FAQ`), put your own rows in them, and select them in the two Google Sheets nodes.
5. Open the chat window of the trigger node and ask a question in any language.

## Notes

- Check the answers against your real policies before using it with customers. The agent is only as accurate as the sheets and the model.
- Do not put private customer data in the sheets unless you are allowed to share it with Google and the model provider.
