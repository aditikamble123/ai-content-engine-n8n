# 🚀 AI Content Engine Agent — n8n Workflow

> Turn 1 idea into 10+ ready-to-post content assets across all platforms — fully automated.

![n8n](https://img.shields.io/badge/n8n-workflow-orange) ![OpenRouter](https://img.shields.io/badge/AI-OpenRouter-blue) ![Pollinations](https://img.shields.io/badge/Images-Pollinations.ai-green) ![Free](https://img.shields.io/badge/Cost-~%240.001%2Frun-brightgreen)

---

## 📸 What It Does

One form submission generates:
- 🐦 **Twitter/X Thread** (5 tweets)
- 💼 **LinkedIn Post** (150–300 words)
- 📸 **Instagram Caption** (with hashtags)
- 🎵 **TikTok Script** (15–30 sec)
- 🧵 **Threads Post**
- 📧 **Email Newsletter Snippet**
- 🎨 **AI Generated Post Image**
- 📊 **Logged to Google Sheets**
- ✅ **Approval Email Sent**

---

## 🔧 Tech Stack

| Tool | Purpose | Cost |
|------|---------|------|
| [n8n](https://n8n.io) | Workflow automation | Free (cloud trial / self-host) |
| [OpenRouter](https://openrouter.ai) | Claude Haiku AI model | ~$0.001/run |
| [Pollinations.ai](https://pollinations.ai) | AI image generation | 100% Free, no key needed |
| Gmail OAuth2 | Send approval emails | Free |
| Google Sheets | Log all content runs | Free |

**Total cost per run: ~$0.001** (less than a fraction of a cent)

---

## 🗺️ Workflow Architecture

```
📝 Form Trigger
    ↓
⚙️ Parse & Prepare Input
    ↓
🤖 OpenRouter – Claude Haiku (AI content generation)
    ↓
🔍 Parse AI Output
    ↓
🔗 Merge Image + Content (Pollinations.ai free image)
    ↓
├── 📧 Send Approval Email (Gmail)
└── 📊 Log to Google Sheets
```

---

## ⚡ Quick Setup

### 1. Import the workflow
- Download `ai_content_engine_agent.json`
- In n8n: top-right menu → **Import from file**

### 2. Set up credentials

**OpenRouter API** (for Claude Haiku AI)
```
n8n → Credentials → Add → Header Auth
Name: OpenRouter API
Header Name: Authorization
Header Value: Bearer sk-or-v1-YOURKEY
```
Get your key: [openrouter.ai/keys](https://openrouter.ai/keys) — $1 free credit on signup

**Gmail OAuth2**
```
Click 📧 Send Approval Email node → Credentials → Gmail OAuth2 → Sign in with Google
```

**Google Sheets OAuth2**
```
Click 📊 Log to Google Sheets node → Credentials → Google Sheets OAuth2 → Sign in with Google
```

### 3. Create your Google Sheet
- Go to [sheets.new](https://sheets.new)
- Add these headers in Row 1:

| Run ID | Timestamp | Idea | Hook | LinkedIn Post | Instagram Caption | TikTok Script | Email Subject | Image URL | CTA | Status |

- Copy the sheet URL → paste into the Google Sheets node

### 4. Fill the form & run!
- Click **📝 Form Trigger** → **Test step** → open the form URL
- Fill in your content idea and hit submit
- Check your email for the full content package 🎉

---

## 📋 Form Fields

| Field | Description |
|-------|------------|
| Content Idea | Your core topic or angle |
| Brand Voice | Professional / Casual / Bold / Educational / Witty |
| Target Audience | Who you're writing for |
| Platforms | Which platforms to optimize for |
| Approver Email | Where the content package gets sent |

---

## 🧪 Test Data

```
Content Idea: 5 ways AI is saving small businesses 10 hours a week
Brand Voice: Casual & Conversational
Target Audience: Small business owners, 30-50, want to save time
Platforms: All Platforms
Approver Email: your@email.com
```

---

## 📁 Files

```
├── ai_content_engine_agent.json   # n8n workflow — import this
└── README.md                      # This file
```

---

## 🙌 Credits

Built with [n8n](https://n8n.io), [OpenRouter](https://openrouter.ai), and [Pollinations.ai](https://pollinations.ai).

---

## 📬 LinkedIn Post Template

> Just automated my entire content workflow with n8n + AI.
> 
> One idea → 10+ platform-ready assets in under 60 seconds.
> 
> Thread, LinkedIn post, Instagram caption, TikTok script, email snippet + a generated image — all sent to my inbox for approval automatically.
> 
> Total cost: $0.001 per run. No expensive subscriptions.
> 
> Open source workflow on GitHub 👇
> [link]
> 
> #n8n #AIAutomation #ContentMarketing #NoCode #BuildInPublic

