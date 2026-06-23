# n8n-database-sync-messaging-hub
Flexible Data Sync Hub built on n8n. Seamlessly connects Notion and Google Sheets to WhatsApp and Telegram for automated lead capturing and instant data retrieval.
# 📊 Automated Data Sync & Messaging Hub (Notion + Google Sheets + WhatsApp/Telegram)

A versatile, production-ready data orchestration workflow built using **n8n**. This system bridges cloud databases (**Notion** & **Google Sheets**) with instant messaging platforms (**WhatsApp** & **Telegram**), enabling seamless bidirectional data flow for lead generation, customer support, and internal alerts.

## 🚀 Key Features

- **Bidirectional Data Flow:** Automatically writes new messaging leads directly into Notion databases and Google Sheets, while allowing users to query existing database records via chat.
- **Cross-Platform Sync:** Ensures that updates made in a Google Sheet are instantly reflected inside Notion (and vice versa) via smart data mapping.
- **Multi-Channel Delivery:** Supports automated status alerts, notifications, and customer updates pushed to either WhatsApp or Telegram dynamically.
- **Flexible Lead Management:** Acts as a centralized, lightweight CRM setup perfect for small businesses and startups looking to automate operations without expensive software.

## 🛠️ Built With

- **n8n** (Advanced Logic Routing & Data Transformation)
- **Notion API** (For workspace database management)
- **Google Sheets API** (For cloud spreadsheet logging)
- **WhatsApp Cloud API / Telegram Bot API** (For user-facing messaging and webhooks)

## 📦 How to Deploy This Workflow

1. **Import Workspace:** Download the `database-messaging-hub.json` file from this repository and upload it to your n8n canvas.
2. **Setup Credentials:** Connect your Google Service Account, Notion Integration Token, Telegram Bot Token, and WhatsApp credentials in n8n.
3. **Database Mapping:** Adjust the properties inside the Notion and Google Sheets nodes to match your specific database columns and headers.
4. **Test & Activate:** Trigger the workflow via a database update or a message webhook to ensure all fields sync correctly across platforms.

---
*Developed by Ahmed Tamer - AI Automation Engineer*
