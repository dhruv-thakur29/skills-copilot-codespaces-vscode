# How to Access GitHub Copilot Chat on the Web

A beginner-friendly, step-by-step guide to opening GitHub Copilot Chat from the GitHub website, selecting AI models (Claude Opus, GPT-4, and more), and troubleshooting common access issues.

---

## Table of Contents

1. [Requirements](#requirements)
2. [Important Note About the `/copilot/c` Link](#important-note-about-the-copilotc-link)
3. [Correct URLs for Copilot Chat](#correct-urls-for-copilot-chat)
4. [Method 1 — Navigation Bar (Easiest)](#method-1--navigation-bar-easiest)
5. [Method 2 — GitHub Dashboard](#method-2--github-dashboard)
6. [Method 3 — Your Profile Menu](#method-3--your-profile-menu)
7. [Method 4 — Direct URL](#method-4--direct-url)
8. [Interface Overview](#interface-overview)
9. [Selecting an AI Model](#selecting-an-ai-model)
10. [Troubleshooting](#troubleshooting)

---

## Requirements

Before you can use GitHub Copilot Chat on the web, make sure you meet **all** of the following:

| Requirement | Details |
|---|---|
| **GitHub account** | Must be signed in at github.com |
| **Copilot subscription or free tier** | Individual, Business, Enterprise plan **or** GitHub Free (students / verified open-source maintainers qualify for free Copilot) |
| **Student plan** | Enroll via [GitHub Education](https://education.github.com/students) — Copilot is included at no cost |
| **Supported browser** | Chrome, Firefox, Edge, or Safari (latest versions recommended) |
| **Region availability** | Most regions are supported; a small number may still have limited rollout |

> **Tip for students:** Go to [https://education.github.com/students](https://education.github.com/students) and click **"Get Student Benefits"** to activate the free Copilot plan tied to your `.edu` email address.

---

## Important Note About the `/copilot/c` Link

You may have seen the URL `https://github.com/copilot/c` referenced in documentation or AI chat responses. **This URL is not a stable, publicly guaranteed path** — it may redirect, return a 404, or simply not work depending on:

- Your GitHub plan
- Your geographic region
- The current GitHub rollout phase

**Do not rely on `https://github.com/copilot/c`.** Use the methods described below instead — they work for all supported accounts.

---

## Correct URLs for Copilot Chat

| URL | What it does |
|---|---|
| `https://github.com/copilot` | Opens the main Copilot landing page; chat interface loads automatically if you have access |
| `https://github.com/` *(then use the nav bar)* | Most reliable entry point — see Method 1 |

> If `https://github.com/copilot` also gives you a 404, use Method 1 or Method 2 below — they do not depend on a specific URL path.

---

## Method 1 — Navigation Bar (Easiest)

This is the most reliable method for all users.

**Steps:**

1. Open your browser and go to **[https://github.com](https://github.com)**.
2. Sign in with your GitHub account if you are not already signed in.
3. Look at the **top navigation bar** (the dark bar that runs across the top of every GitHub page).
4. Find the **Copilot icon** — it looks like a small robot head or sparkle/star icon (✨ or 🤖) and is typically located to the **left of the search bar** or **between the search bar and the notification bell**.
5. Click the **Copilot icon**.
6. A **Copilot Chat panel** or full-page chat interface will open in your browser.

```
+------------------------------------------------------------------+
|  GitHub logo  [Search...]  [Copilot ✨]  🔔  (+)  [Avatar]      |
+------------------------------------------------------------------+
                             ↑
                    Click this icon
```

> **Don't see the icon?** Your plan may not include web Copilot Chat, or the feature may be rolling out to your account. See [Troubleshooting](#troubleshooting).

---

## Method 2 — GitHub Dashboard

1. Go to **[https://github.com](https://github.com)** and sign in.
2. You land on your **personal dashboard** (the page with your activity feed and repositories).
3. In the **left sidebar**, look for a **"Copilot"** link or a panel labelled **"GitHub Copilot Chat"**.
4. Click **"Copilot"** or **"Open Copilot Chat"**.

```
LEFT SIDEBAR (Dashboard)
┌────────────────────────┐
│ 🏠 Home                │
│ 🔔 Notifications       │
│ ✨ Copilot  ←── click  │
│ 📁 Repositories        │
│ 🔖 Saved               │
│ ...                    │
└────────────────────────┘
```

---

## Method 3 — Your Profile Menu

1. Click your **profile avatar** (your photo or initials) in the **top-right corner** of any GitHub page.
2. A dropdown menu appears.
3. Look for **"Copilot"** or **"GitHub Copilot"** in the menu list.
4. Click it to open Copilot Chat.

```
         +-------------------------+
         |  Signed in as @you      |
         +-------------------------+
         |  Your profile           |
         |  Your repositories      |
         |  Your codespaces        |
         |  ✨ Copilot  ←── click  |
         |  Your organizations     |
         |  Settings               |
         |  Sign out               |
         +-------------------------+
```

---

## Method 4 — Direct URL

Try navigating directly to:

```
https://github.com/copilot
```

If you have Copilot access, this page will load the chat interface immediately. If it redirects or shows an error, fall back to Method 1.

---

## Interface Overview

Once you have successfully opened Copilot Chat, the web interface looks like this:

```
+------------------------------------------------------------------+
|  GitHub Copilot Chat                         [Model: GPT-4.1 ▾] |
+------------------------------------------------------------------+
|                                                                  |
|   (conversation history appears here)                           |
|                                                                  |
|                                                                  |
+------------------------------------------------------------------+
|  [Model picker ▾]   Type a message...              [Send ➤]     |
+------------------------------------------------------------------+
```

Key elements:

| UI Element | Description |
|---|---|
| **Conversation area** | Messages between you and the AI appear here |
| **Message input box** | Where you type your question or code |
| **Model picker** | Drop-down to switch between AI models (see next section) |
| **Send button** | Submits your message (or press `Enter`) |
| **New chat button** | Starts a fresh conversation |
| **History sidebar** | (If visible) Lists your previous Copilot Chat sessions |

---

## Selecting an AI Model

GitHub Copilot Chat supports multiple AI models. You can switch between them at any time during a conversation.

### How to Switch Models

1. Open Copilot Chat using any method above.
2. Look for the **model name or picker** near the **bottom-left of the input area** or in the **top-right corner** of the chat window. It shows the currently active model (e.g., `GPT-4.1`).
3. Click the **model name / dropdown arrow (▾)**.
4. A list of available models appears.
5. Click the model you want to use.

### Available Models (as of 2026)

| Model | Provider | Best for |
|---|---|---|
| **GPT-4.1** | OpenAI | General coding, reasoning |
| **GPT-5.1 / 5.2 / 5.3 Codex** | OpenAI | Advanced code generation |
| **Claude Haiku 4.5** | Anthropic | Fast, lightweight tasks |
| **Claude Sonnet 4 / 4.5** | Anthropic | Balanced performance |
| **Claude Opus 4.5** | Anthropic | Deep reasoning, complex tasks |
| **Gemini 2.5 Pro / Flash** | Google | Multi-modal, fast responses |
| **Grok Code Fast 1** | xAI | Zero-data-retention tasks |

> **Note:** Not all models are available on every plan. Students on the GitHub Education plan can typically access Claude Sonnet and select OpenAI models. Claude Opus may require a higher-tier plan or may be in limited preview.

### Plan vs. Model Availability

| Plan | OpenAI Models | Claude Sonnet | Claude Opus |
|---|---|---|---|
| GitHub Free / Student | ✅ (limited quota) | ✅ (limited quota) | ⚠️ May be restricted |
| Copilot Individual | ✅ | ✅ | ✅ (subject to rollout) |
| Copilot Business | ✅ | ✅ | ✅ |
| Copilot Enterprise | ✅ | ✅ | ✅ |

---

## Troubleshooting

### The Copilot icon is not in the navigation bar

- **Check your plan:** Go to **Settings → Billing and Plans** (or [https://github.com/settings/billing](https://github.com/settings/billing)) and confirm Copilot is listed as **Active**.
- **Verify student status:** Visit [https://education.github.com](https://education.github.com) and confirm your student benefit is approved.
- **Wait for rollout:** GitHub is gradually rolling out web Copilot Chat. Your account may receive access in the coming weeks.

### I get a 404 error on `github.com/copilot`

- Use **Method 1** (navigation bar) instead — the icon-based approach does not depend on a URL path.
- Make sure you are **signed in** before navigating to the URL.

### The chat opens but I cannot find Claude Opus in the model picker

- Claude Opus may not be available on your current plan tier. Check the [Plan vs. Model Availability](#plan-vs-model-availability) table above.
- It may be in **limited preview** — check [GitHub Changelog](https://github.blog/changelog/) for the latest model rollout announcements.
- Try a different model (Claude Sonnet 4.5 offers similar capability for most tasks).

### I can open Copilot Chat in the browser, but it only shows OpenAI models

- This is expected for some plans. Claude and Gemini models appear in the dropdown only once your plan tier includes them.
- Consider upgrading from GitHub Free to **Copilot Individual** for access to the full model catalog.

### The page keeps loading or shows a blank screen

1. **Hard refresh:** Press `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (Mac).
2. **Clear cache:** Press `Ctrl+Shift+Delete` → clear cached images and cookies → reload.
3. **Try a different browser:** Chrome, Firefox, or Edge are best supported.
4. **Disable browser extensions:** Ad-blockers and privacy extensions can interfere with GitHub features. Temporarily disable them and reload.
5. **Check GitHub Status:** Visit [https://githubstatus.com](https://githubstatus.com) to see if there is an ongoing incident.

### I don't see a model picker inside the chat

- Ensure you are using the **latest version** of your browser.
- The model picker may be hidden if you only have access to one model. It appears automatically once multiple models are available on your account.

---

## Summary

| Goal | Action |
|---|---|
| Open Copilot Chat | Click the ✨ Copilot icon in GitHub's top nav bar |
| Use Claude Opus | Open the model picker inside chat → select Claude Opus 4.5 |
| Use GPT-4 | Open model picker → select GPT-4.1 |
| Activate student plan | [https://education.github.com/students](https://education.github.com/students) |
| Check Copilot billing | [https://github.com/settings/billing](https://github.com/settings/billing) |
| Report a bug | [https://github.com/orgs/community/discussions](https://github.com/orgs/community/discussions) |

> **Remember:** The link `https://github.com/copilot/c` is **not a guaranteed URL**. Always use the navigation bar icon as your primary entry point to GitHub Copilot Chat.

---

*Last updated: April 2026. GitHub features change frequently — check the [GitHub Changelog](https://github.blog/changelog/) for the most recent updates.*
