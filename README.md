# WhatsApp CRM

A powerful, self-hosted Customer Relationship Management (CRM) system built for WhatsApp. Manage your contacts, track sales pipelines, send broadcasts, and automate responses—all from a single, unified dashboard.

## 🚀 Features

- **Shared Inbox**: Multiple agents can collaborate on a single WhatsApp Business number.
- **Sales Pipelines (Kanban)**: Track deals visually and link them directly to customer conversations.
- **Automations**: Build no-code visual workflows triggered by inbound messages or keywords.
- **Contact Management**: Keep track of customers with custom fields and tags.
- **Broadcasts**: Send Meta-approved template messages with read tracking.
- **Real-Time Analytics**: Monitor response times, daily volume, and pipeline value.

## 🛠️ Tech Stack

- **Frontend**: Next.js (App Router), React, Tailwind CSS
- **Backend & Database**: Supabase (PostgreSQL, Auth, Storage, RLS)
- **Integration**: Official WhatsApp Business API (Meta Cloud API)

## 📦 Getting Started

### Prerequisites
- Node.js (v18+)
- A [Supabase](https://supabase.com/) project
- A [Meta Developer](https://developers.facebook.com/) account with WhatsApp Business API setup

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Pranesh003/whatsapp-CRM.git
   cd whatsapp-CRM
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   Copy the example file and add your Supabase and Meta credentials:
   ```bash
   cp .env.local.example .env.local
   ```

4. Run the development server:
   ```bash
   npm run dev
   ```

5. Open [http://localhost:3000](http://localhost:3000) in your browser to see the app.

## 📝 License
This project is licensed under the MIT License.
