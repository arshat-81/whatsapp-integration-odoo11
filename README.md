# whatsapp-integration-odoo11
WhatsApp Cloud API integration for Odoo 11 with template management, category support, message sending, logs, and Meta sync.

# WhatsApp Integration for Odoo 11

WhatsApp Cloud API integration for **Odoo 11**, enabling businesses to send WhatsApp template messages directly from Odoo using Meta’s official WhatsApp Cloud API.

This module supports template creation, category handling (Utility / Marketing / Authentication), template sync from Meta, message sending, delivery logs, and configuration management.

---

## ✨ Features

- Official WhatsApp Cloud API (Meta) integration
- Send WhatsApp **template messages** from Odoo 11
- Message template management inside Odoo
- Supported template categories:
  - Utility
  - Marketing
  - Authentication
- Header / Body / Footer support (based on category rules)
- Sync template status and category from Meta
- Fetch existing templates from Meta into Odoo
- Outgoing message logs
- Multiple WhatsApp configurations with **active / inactive** control
- Clean, maintainable Odoo 11–compatible codebase

---

## 📁 Module Structure

whatsapp_integration/
│
├── models/
│ ├── whatsapp_config.py
│ ├── whatsapp_message.py
│ ├── whatsapp_template.py
│ └── whatsapp_log.py
│
├── views/
│ ├── whatsapp_config_view.xml
│ ├── whatsapp_message_view.xml
│ ├── whatsapp_template_view.xml
│ └── whatsapp_log_view.xml
│
├── security/
│ └── ir.model.access.csv
│
├── init.py
└── manifest.py

## 🧩 Requirements

- Odoo 11 Community Edition
- Python 3
- Meta Business Manager account
- WhatsApp Cloud API enabled
- Approved WhatsApp message templates

---

## 🚀 Installation

1. Copy the module into your Odoo addons directory:
2. Restart the Odoo server.
3. Go to **Apps → Update Apps List**.
4. Install **WhatsApp Integration**.

---

## ⚙️ Configuration

1. Navigate to: WhatsApp → Configuration
2. Create a new WhatsApp configuration:
- **Name**
- **Access Token**
- **Phone Number ID**
- **WhatsApp Business Account ID (WABA ID)**
- Enable **Active**

3. Use:
- **Test Credentials** → verify API access
- **Send Test Message** → confirm message delivery

> ⚠️ Only configurations marked as **Active** are used for sending messages.

## 📝 Message Templates

### Create Template in Odoo

1. Go to: WhatsApp → Message Templates
2. Fill in:
- Template Name
- Category (Utility / Marketing / Authentication)
- Header (optional, category dependent)
- Body (required)
- Footer (optional)
- Language

3. Click **Submit Template**  
→ Template is submitted to Meta and moves to **In Review**.

## 💬 Send WhatsApp Messages

1. Navigate to: WhatsApp → Send Messages
2. Enter:
- Recipient phone number (international format)
- Select approved template
- Select WhatsApp configuration

3. Click **Send Message**

## 📊 Outgoing Logs

- Every message attempt is logged
- View under: WhatsApp → Outgoing Logs
- Tracks:
- Phone number
- Message
- Status (Sent / Failed)

---

## ⚠️ Important Notes

- Only **approved templates** can be sent
- Authentication templates do **not support headers**
- Phone numbers must be in international format: 919XXXXXXXXX
- Message API may return `accepted` before final delivery

---

## 🧪 Tested Environment

- Odoo 11 Community
- WhatsApp Cloud API v24.0
- Meta Business Manager

---

## 🔒 Security

- Access controlled via `ir.model.access.csv`
- Tokens are stored securely inside Odoo

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch
3. Submit a pull request

For major changes, please open an issue first.

---

## 📜 License

This project is licensed under the **MIT License**.

---

## 👤 Author

**Arshat Ali**

GitHub: https://github.com/ArshatAli5

---

## ⭐ Support

If this project helped you, please ⭐ the repository.





