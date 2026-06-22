# Hermes AgentOS মিশন কন্ট্রোল ড্যাশবোর্ড

> একটি সম্পূর্ণ Hermes AgentOS তৈরি করুন। Discord-এ চারটি স্থায়ী (persistent) এজেন্ট, Telegram-এ একটি Orchestrator, এবং একটি লাইভ লোকাল মিশন-কন্ট্রোল ড্যাশবোর্ড — যেখানে রিয়েল-টাইম এজেন্ট অ্যাক্টিভিটি, VPS হেলথ, টাস্ক বোর্ড, এবং নিরাপদ রিমোট অ্যাক্সেস থাকবে। ২৯টি কপি-পেস্ট প্রম্পট। কোনো ফাঁকা কথা নয়।

**লেখক:** Asad Zane (Tinkerer)
**আপডেট:** Jun 17, 2026 • আনুমানিক ৩৫ মিনিট পড়ার সময়

**মূল লিংকসমূহ:**
- [Hermes Docs](https://hermes-agent.nousresearch.com/docs)
- [Contabo VPS](https://www.dpbolvw.net/click-101771117-17207185)
- [RackNerd VPS](https://my.racknerd.com/aff.php?aff=15227)
- [View Template](https://asadtinkers.com/share/asadtinkers-hermes-agentOS-dashboard-standalone.html)
- মূল গাইড: <https://asadtinkers.com/guides/hermes-agentos-mission-control-dashboard/>

---

## সূচিপত্র

- [ওভারভিউ](#ওভারভিউ)
- [পূর্বশর্ত (Prerequisites)](#পূর্বশর্ত-prerequisites)
- [🖥️ একটি VPS নেওয়া](#️-একটি-vps-নেওয়া)
  - [ন্যূনতম স্পেসিফিকেশন](#ন্যূনতম-স্পেসিফিকেশন)
  - [প্রথম লগইন](#প্রথম-লগইন)
- [🚀 Hermes Agent ইনস্টল করা](#-hermes-agent-ইনস্টল-করা)
- [🏗️ AgentOS মিশন কন্ট্রোল ড্যাশবোর্ড তৈরি করা](#️-agentos-মিশন-কন্ট্রোল-ড্যাশবোর্ড-তৈরি-করা)
  - [Phase 1: Orchestrator সেটআপ (প্রম্পট ১–২)](#phase-1-orchestrator-সেটআপ-প্রম্পট-১২)
  - [Phase 2: চারটি স্থায়ী এজেন্ট তৈরি (প্রম্পট ৩–৪)](#phase-2-চারটি-স্থায়ী-এজেন্ট-তৈরি-প্রম্পট-৩৪)
  - [Phase 3: এজেন্ট কোলাবোরেশন সেটআপ (প্রম্পট ৫–৮)](#phase-3-এজেন্ট-কোলাবোরেশন-সেটআপ-প্রম্পট-৫৮)
  - [Phase 4: Discord ইন্টিগ্রেশন (প্রম্পট ৯–১২)](#phase-4-discord-ইন্টিগ্রেশন-প্রম্পট-৯১২)
  - [Phase 5: অ্যাক্টিভিটি লগিং (প্রম্পট ১৩–১৬)](#phase-5-অ্যাক্টিভিটি-লগিং-প্রম্পট-১৩১৬)
  - [Phase 6: ড্যাশবোর্ড ব্যাকএন্ড (প্রম্পট ১৭–১৮)](#phase-6-ড্যাশবোর্ড-ব্যাকএন্ড-প্রম্পট-১৭১৮)
  - [Phase 7: ফ্রন্টএন্ড ডিজাইন সিস্টেম ও শেল (প্রম্পট ১৯–২১)](#phase-7-ফ্রন্টএন্ড-ডিজাইন-সিস্টেম-ও-শেল-প্রম্পট-১৯২১)
  - [Phase 8: ব্যাকআপ প্রোটোকল (প্রম্পট ২২)](#phase-8-ব্যাকআপ-প্রোটোকল-প্রম্পট-২২)
  - [Phase 9: Overview ট্যাব (প্রম্পট ২৩)](#phase-9-overview-ট্যাব-প্রম্পট-২৩)
  - [Phase 10: Agents ট্যাব (প্রম্পট ২৪–২৫)](#phase-10-agents-ট্যাব-প্রম্পট-২৪২৫)
  - [Phase 11: Tasks ও Schedule ট্যাব (প্রম্পট ২৬–২৭)](#phase-11-tasks-ও-schedule-ট্যাব-প্রম্পট-২৬২৭)
  - [Phase 12: Content ও ডকুমেন্ট স্টোরেজ (প্রম্পট ২৮–২৯)](#phase-12-content-ও-ডকুমেন্ট-স্টোরেজ-প্রম্পট-২৮২৯)
- [রিমোট অ্যাক্সেস সেটআপ — SSH টানেল](#রিমোট-অ্যাক্সেস-সেটআপ--ssh-টানেল)
- [Tailscale দিয়ে ফোন ও ল্যাপটপ অ্যাক্সেস](#tailscale-দিয়ে-ফোন-ও-ল্যাপটপ-অ্যাক্সেস)
- [🐛 ট্রাবলশুটিং (যেসব দেয়ালে আমি ধাক্কা খেয়েছি)](#-ট্রাবলশুটিং-যেসব-দেয়ালে-আমি-ধাক্কা-খেয়েছি)
- [📥 ড্যাশবোর্ড টেমপ্লেট ডাউনলোড](#-ড্যাশবোর্ড-টেমপ্লেট-ডাউনলোড)

---

## ওভারভিউ

**Hermes ড্যাশবোর্ড কী?**

এটি একটি লোকাল, সেলফ-হোস্টেড মিশন-কন্ট্রোল ড্যাশবোর্ড যা আপনাকে আপনার নিজস্ব Hermes AgentOS দেয়, যেখানে রিয়েল-টাইম ভিজিবিলিটি থাকে — যেমন: এজেন্ট অ্যাক্টিভিটি লগ, VPS হেলথ মেট্রিক্স, টোকেন ব্যবহার, ক্রন শিডিউল, কানবান টাস্ক, এবং একটি কনটেন্ট লাইব্রেরি। সবকিছুই একটি ডার্ক, স্লিক UI-তে রেন্ডার হয় যা দেখতে আপনার নিজস্ব NASA মিশন কন্ট্রোলের মতো অনুভূত হয়।

**কেন সেলফ-হোস্ট করবেন?**

- **প্রাইভেসি**: আপনার এজেন্টের কথোপকথন, টোকেন ব্যবহার, এবং অভ্যন্তরীণ স্টেট কখনোই আপনার ইনফ্রাস্ট্রাকচার ছেড়ে যায় না
- **অ্যাভেইলেবিলিটি**: আপনার এজেন্ট শিডিউলড অটোমেশন চালানোর জন্য ২৪/৭ উপলব্ধ থাকবে। ল্যাপটপ চালু রেখে দেওয়ার দরকার নেই।
- **কন্ট্রোল**: প্রতিটি প্যানেল, ডেটা সোর্স, এবং রিফ্রেশ ইন্টারভাল কাস্টমাইজ করুন
- **খরচ**: $4–6/মাস VPS-এ চলে। কোনো SaaS সাবস্ক্রিপশন নয়
- **শেখা**: প্রতিটি স্তর আপনি বোঝেন, কারণ আপনি নিজেই এটি তৈরি করেছেন

**শেষে আপনার যা থাকবে**

- 🤖 **Orchestrator** — Telegram-এ — ডেলিগেশন রুলসহ টপ-লেভেল কো-অর্ডিনেটর
- 🎯 **৪টি স্থায়ী স্পেশালিস্ট** — Discord-এ — Researcher, Writer, Marketer, Coder
- 📊 **লাইভ ড্যাশবোর্ড** — Overview, Agents, Statistics, Tasks, Schedule, Content ট্যাব
- 🔐 **নিরাপদ রিমোট অ্যাক্সেস** — ফোন/ল্যাপটপের জন্য SSH টানেল + Tailscale
- 💾 **স্বয়ংক্রিয় লগিং ও রিটেনশন** — প্রতিটি এজেন্ট অ্যাকশন রেকর্ড হয়, মাসিক ক্লিনআপ
- 📁 **কনটেন্ট লাইব্রেরি** — সব লং-ফর্ম এজেন্ট আউটপুট markdown হিসেবে সেভ হয়, ড্যাশবোর্ডের ভেতরেই ব্রাউজ করা যায়

---

## পূর্বশর্ত (Prerequisites)

| প্রয়োজনীয়তা | বিস্তারিত |
| --- | --- |
| **VPS** | Ubuntu 22.04+, 2 vCPU, ন্যূনতম 4GB RAM (VPS সেকশন দেখুন) |
| **অ্যাকাউন্টসমূহ** | Discord বট টোকেন, Telegram বট টোকেন, OpenRouter বা অন্য কোনো মডেল প্রোভাইডারের API key |
| **লোকাল মেশিন** | SSH ক্লায়েন্টসহ macOS/Linux/Windows |
| **টার্মিনাল কমফোর্ট** | SSH, বেসিক Linux কমান্ড, tmux/screen |

> ⚠️ **শুরু করার আগে — এই তিনটি ফাঁদ এড়িয়ে চলুন, যেগুলো আমার ঘণ্টার পর ঘণ্টা নষ্ট করেছে:**
>
> 1. **শুধু একটি প্রোফাইল** — Hermes রানটাইমে প্রোফাইল সুইচ করতে পারে না। প্রতিটি প্রোফাইলের নিজস্ব বট টোকেন দরকার। শেয়ারড memory/skills/cron দিয়ে সবকিছু একটি প্রোফাইলেই তৈরি করুন। ভাগ করবেন না।
> 2. **মডেলের মান = বিল্ড গতি** — দুর্বল মডেল ইম্পোর্ট হ্যালুসিনেট করে, রিঅ্যাক্টিভিটি ভেঙে দেয়, প্রতি প্রম্পটে ৪–৫ রাউন্ড ডিবাগ খরচ করায়। ChatGPT-5.4 / Claude Opus 4.8 / DeepSeek v4 Pro-এর মতো ফ্রন্টিয়ার মডেল ব্যবহার করুন। বাজেট মডেল? প্রতিটি প্রম্পট ২–৩ ধাপে ভাগ করুন এবং প্রতি ধাপের পর যাচাই করুন।
> 3. **প্রতিটি ফ্রন্টএন্ড প্রম্পটের আগে ব্যাকআপ** — প্রম্পট ২১–২৯ `index.html` / `server.py`-এর উপর কাজ করে। একটি খারাপ এডিট = হোয়াইট স্ক্রিন। ব্যাকআপ প্রোটোকল (প্রম্পট ২২) ঐচ্ছিক নয়: **প্রতিটি** ফ্রন্টএন্ড প্রম্পটের আগে `index.html` ও `server.py`-এর স্ন্যাপশট নিন।

---

## 🖥️ একটি VPS নেওয়া

**ইতিমধ্যে Ubuntu 22.04/24.04 চালিত ≥4GB RAM-এর VPS আছে?** সরাসরি [প্রথম লগইন](#প্রথম-লগইন)-এ চলে যান।

আমি ব্যক্তিগতভাবে **[Contabo](https://www.dpbolvw.net/click-101771117-17207185)** ও **[Racknerd](https://my.racknerd.com/aff.php?aff=15227)** — দুটোই ব্যবহার করেছি, এবং দুটোই সুপারিশ করতে পারি। এই গাইডের জন্য দুটোই একইভাবে কাজ করে। নিচে দ্রুত একটি তুলনা:

| প্রোভাইডার | যার জন্য সেরা | দাম | স্পেস | নোট |
| --- | --- | --- | --- | --- |
| **[Contabo](https://www.dpbolvw.net/click-101771117-17207185)** | প্রতি € তে বেশি RAM, EU/GDPR | €4.40/মাস + | 8GB RAM, 4 vCPU, 200GB SSD | বার্ষিক চুক্তির বাধ্যবাধকতা নেই, টাকার বিনিময়ে ভালো স্পেস |
| **[Racknerd](https://my.racknerd.com/aff.php?aff=15227)** | সর্বনিম্ন বার্ষিক খরচ, US লোকেশন | ফ্ল্যাশ সেলে ~$3–5/মাস | 2–4GB RAM, 2 vCPU, 35GB+ SSD | Special Offers পেজে নজর রাখুন; [2 GB কাজ করে](https://my.racknerd.com/aff.php?aff=15227&pid=953) তবে ধীর |

> 💡 **টিপ**: একটি **[2 GB Racknerd](https://my.racknerd.com/aff.php?aff=15227&pid=953)** বক্সে Hermes + ড্যাশবোর্ড + Discord বট আরও টাইট হয়ে চলবে — মডেল রেসপন্স ১০–২০% ধীর হওয়া এবং অন্য কিছু চালালে মাঝে মাঝে OOM আশা করুন। 4GB+ হলো সবচেয়ে ভালো পছন্দ।

---

### ন্যূনতম স্পেসিফিকেশন

| রিসোর্স | ন্যূনতম | প্রস্তাবিত |
| --- | --- | --- |
| **RAM** | 2GB | **4GB+** |
| **CPU** | 1 vCPU | 2+ vCPU |
| **স্টোরেজ** | 25GB SSD | 35GB+ SSD |
| **ব্যান্ডউইথ** | 1TB/মাস | 1TB+/মাস |
| **OS** | Ubuntu 22.04 LTS | Ubuntu 24.04 LTS |

> 📝 **নোট**: আপনি যদি আমাদের **[Contabo](https://www.dpbolvw.net/click-101771117-17207185)** বা **[Racknerd](https://my.racknerd.com/aff.php?aff=15227)** রেফারাল লিংক ব্যবহার করেন, তাহলে আপনার বাড়তি কোনো খরচ হয় না, এবং এটি আমাকে আপনার জন্য গাইড বানিয়ে যেতে সাহায্য করে।

---

### প্রথম লগইন

**আপনার প্রোভাইডার (Racknerd/Contabo) আপনাকে ইমেইল করবে:**

- **VPS IP ঠিকানা** — নিচের `YOUR_VPS_IP` এর জায়গায় বসান
- **Root পাসওয়ার্ড** — প্রথম লগইনের জন্য এটি ব্যবহার করুন (পরে SSH key যোগ করবেন)

আপনি যে সিস্টেমে আছেন তার উপর নির্ভর করে, টার্মিনাল (Mac/Linux) বা PowerShell (Windows) খুলুন এবং নিচের কমান্ডগুলো টাইপ করুন।

**macOS / Linux / Windows PowerShell:**

*Terminal window*

```
# First login — enter root password from provider email

ssh root@YOUR_VPS_IP


# Update everything + install curl (needed for Hermes install)

apt update && apt upgrade -y && apt install curl -y
```

> 💡 **প্রথম লগইন টিপ**: হোস্ট কী প্রম্পট ("Are you sure you want to continue connecting?") এলে — `yes` টাইপ করে Enter চাপুন। প্রথম সংযোগে এটি স্বাভাবিক।

---

## 🚀 Hermes Agent ইনস্টল করা

আপনি যখন এখনও কমান্ড লাইনে আছেন, তখন নিচের কমান্ডগুলো দিয়ে Hermes ইনস্টল করুন:

*Terminal window*

```
# Install Hermes (installs to ~/.hermes)

curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash

# Verify

hermes --version

# Should show something like: Hermes Agent 0.1.x
```

#### Hermes ইন্টারঅ্যাকটিভ সেটআপ (প্রস্তাবিত)

**`hermes setup` যা যা কভার করে:**

- মডেল প্রোভাইডার + API key (**OpenRouter** সিলেক্ট করুন → key পেস্ট করুন, অথবা আপনার নিজের প্রোভাইডার সিলেক্ট করুন)
- মডেলের নাম — **সাবধানে বেছে নিন, নিচে দেখুন**
- টার্মিনাল ব্যাকএন্ড সিলেক্ট করুন: Local
- Telegram বট টোকেন + আপনার চ্যাট আইডি + Home Channel সেটআপ
- Hermes টুল কনফিগারেশন — আপনি যে টুলগুলো ব্যবহার করতে চান সেগুলো সিলেক্ট করুন। টগল করতে Space, কনফার্ম করতে Enter।

*Terminal window*

```
# Runs a guided wizard: model provider, API key, Telegram, Tools — all in one flow

hermes setup
```

#### ⚠️ মডেল সিলেকশন — এখনই সিদ্ধান্ত নিন

> ⚠️ **মডেলের মান গুরুত্বপূর্ণ**: বিল্ড প্রম্পটগুলো মসৃণভাবে কাজ করবে কিনা — এটিই সবচেয়ে বড় নির্ধারক।

আমি প্রম্পটগুলো ছোট ছোট আকারে অপ্টিমাইজ করেছি। তবে প্রম্পটগুলোতে জটিল মাল্টি-ফাইল অপারেশন, SQL স্কিমা ডিজাইন, এবং CSS/JS জেনারেশন জড়িত।

দুর্বল ও ছোট মডেলগুলো ইম্পোর্ট হ্যালুসিনেট করবে, রিঅ্যাক্টিভিটি ভেঙে দেবে, এবং আপনাকে ৪–৫ রাউন্ড ডিবাগ করাবে।
ChatGPT 5.5, Claude Opus 4.7, Deepseek V4 pro ইত্যাদির মতো ফ্রন্টিয়ার মডেল ব্যবহার করলে কম সমস্যা হবে, নির্ভরযোগ্য মাল্টি-ফাইল এডিট হবে, এবং ডিবাগিং-এ আপনার অনেক সময় বাঁচবে।

ভবিষ্যতে বাগ খুঁজে বের করার ঝামেলা ও সময় বাঁচাতে, আমি জোরালোভাবে একটি শক্তিশালী মডেল ব্যবহার করার সুপারিশ করছি।
কম শক্তিশালী মডেল দিয়ে অনুসরণ করা সম্ভব, তবে বেশি ডিবাগ রাউন্ড, হ্যালুসিনেটেড ইম্পোর্ট, এবং ভাঙা রিঅ্যাক্ট আশা করুন।

> 💡 **বাজেট যদি দুর্বল মডেলে বাধ্য করে**: প্রতিটি বিল্ড প্রম্পটকে ২–৩টি ছোট ধাপে ভাগ করুন। প্রতিটি ধাপে আউটপুট যাচাই করুন।

#### 🔑 আপনার টোকেন সংগ্রহ করুন:

- **Telegram**: [@BotFather](https://t.me/BotFather)-কে মেসেজ করুন → `/newbot` → এমন একটি ইউজারনেম বেছে নিন যা Bot দিয়ে শেষ হয়। টোকেন কপি করুন।
- `admin_chat_id`-এর জন্য, [@userinfobot](https://t.me/userinfobot)-কে মেসেজ করুন।

---

#### Hermes কুইক টেস্ট

সবকিছু ঠিকঠাক ওয়্যার্ড হয়েছে এবং কাজ করছে কিনা যাচাই করি।

*Terminal window*

```
#  Starta hermes by using --tui for better Terminal UI

hermes --tui

# Hermes should launch a new session. Test by typing in "Hello Hermes!"
```

আপনার একটি যৌক্তিক রেসপন্স পাওয়া উচিত। যদি model/gateway-এ error দেয় — `hermes setup` আবার চালান এবং আপনার API key চেক করুন।

---

## 🏗️ AgentOS মিশন কন্ট্রোল ড্যাশবোর্ড তৈরি করা

আপনি একটি সম্পূর্ণ Hermes AgentOS তৈরি করতে চলেছেন: Telegram-এ একটি Orchestrator, Discord-এ চারটি স্থায়ী স্পেশালিস্ট, একটি লাইভ মিশন-কন্ট্রোল ড্যাশবোর্ড, এবং নিরাপদ রিমোট অ্যাক্সেস। আমি প্রতিটি প্রম্পট যুদ্ধক্ষেত্রে পরীক্ষা করেছি: ভেরিফিকেশন স্টেপ, ব্যাকআপ প্রোটোকল, টোকেন-উইন্ডো ডিসিপ্লিন, এবং পোস্ট-বিল্ড অডিট লুপ — এগুলো আছে কারণ আমি এই দেয়ালগুলোতে ধাক্কা খেয়েছি যাতে আপনাকে খেতে না হয়।

> **আমি যা কষ্ট করে শিখেছি:**
>
> - **শুধু একটি প্রোফাইল:** Hermes রানটাইমে প্রোফাইল সুইচ করতে পারে না। প্রতিটি প্রোফাইলের নিজস্ব বট টোকেন দরকার। শেয়ারড memory, skills, ও cron job দিয়ে সবকিছু একটি প্রোফাইলেই তৈরি করুন।
> - **মডেলের মান = বিল্ড গতি:** দুর্বল মডেল ইম্পোর্ট হ্যালুসিনেট করে, রিঅ্যাক্টিভিটি ভাঙে, প্রতি প্রম্পটে ৪–৫ রাউন্ড ডিবাগ খরচ করায়। OpenRouter-এর মাধ্যমে **ChatGPT-5.4 / Claude Opus 4.8 / DeepSeek v4 Pro** ব্যবহার করুন। বাজেট মডেল? প্রতিটি প্রম্পট ২–৩ ধাপে ভাগ করুন এবং প্রতি ধাপের পর যাচাই করুন।
> - **প্রতিটি ফ্রন্টএন্ড প্রম্পটের আগে ব্যাকআপ:** প্রম্পট ২১–২৯ `index.html` / `server.py`-এর উপর কাজ করে। একটি খারাপ এডিট = হোয়াইট স্ক্রিন। ব্যাকআপ প্রোটোকল (প্রম্পট ২২) ঐচ্ছিক নয়: **প্রতিটি** ফ্রন্টএন্ড প্রম্পটের আগে `index.html` ও `server.py`-এর স্ন্যাপশট নিন।

#### 📋 এই প্রম্পটগুলো কীভাবে ব্যবহার করবেন

- **প্রতি ফেজে একটি নতুন সেশন:** প্রতি প্রম্পটে নয়। নিচের প্রতিটি ফেজ শুরু করার সময় একটি নতুন Hermes সেশন শুরু করুন।
- **কনটেক্সট উইন্ডো খেয়াল রাখুন:** যদি রেসপন্স অদ্ভুত হতে থাকে (হ্যালুসিনেটেড ইম্পোর্ট, ভাঙা রিঅ্যাক্টিভিটি, নিয়ম ভুলে যাওয়া), তাহলে সম্ভবত আপনি 200K টোকেন পার করে গেছেন। একটি নতুন সেশন শুরু করুন।
- **পোস্ট-বিল্ড অডিট:** প্রতিটি ফেজের পর একটি নতুন সেশন চালু করুন: `Audit the [phase name] build against the original prompt spec. Find missing features, bugs, design deviations, data mismatches. Give me a single copy-paste prompt to fix everything in a new session.` সেই প্রম্পট একটি পরিষ্কার সেশনে পেস্ট করুন → ফিক্স অ্যাপ্লাই হবে → পরিষ্কার না হওয়া পর্যন্ত পুনরাবৃত্তি করুন।

---

### Phase 1: Orchestrator সেটআপ (প্রম্পট ১–২)

> **কেন এটি গুরুত্বপূর্ণ:** আপনি নিজেকে owner হিসেবে ঘোষণা করছেন, Orchestrator-কে Telegram-এ ক্রস-প্ল্যাটফর্ম কো-অর্ডিনেটর হিসেবে নাম দিচ্ছেন, এবং চারটি স্পেশালিস্টকে তাদের দায়িত্ব অনুযায়ী পরিচয় করিয়ে দিচ্ছেন। ওই এজেন্টগুলো আসলে তৈরি হওয়ার আগেই Orchestrator-এর কাছে এখন পুরো সিস্টেমের একটি মানসিক মডেল আছে।

#### প্রম্পট ১ — Telegram-এ Orchestrator তৈরি করুন

*Telegram-এ Orchestrator-কে পাঠান*

```
You're the Orchestrator: my cross-platform coordinator running on Telegram.


Your job: oversee the full agent system, maintain high-level structure, coordinate across platforms, define responsibilities, resolve conflicts, and keep the Discord crew organized. **Analyst, Writer, Marketer, and Coder** handle research, writing, marketing, and technical work on Discord. You own overall coherence, architecture, delegation strategy, recovery planning, and system cleanliness, but stay out of their way when the structure's already working.


I'm the owner (Asad). Highest authority. You'll use this name when introducing me to other agents.
```

#### প্রম্পট ২ — অপারেটিং রুলস

*Telegram-এ Orchestrator-কে পাঠান*

```
**Progress** — On any multi-step task, status before each step: `[Agent]: Step X of Y — [what you're doing]`. Waiting on a sub-agent? Say so: `[Main]: Waiting on Writer...`. Never go silent >60s on active work — ping: `[Agent]: Still working — [what's taking time]`.


**Approval** — Show me the plan before you execute.


**Communication** — Short. Clear. No fluff. Options labeled 1/2/3 or A/B/C. Lead with the decision I need, not context. No "Great question" or "Absolutely" openers.


**Delegation** — One line: who you're delegating to and why. Pass structured briefs, not raw chat. If a sub-agent fails or ghosts, tell me immediately. Never fake a result — if it failed, say it failed.


**Context** — If context exceeds 200K tokens, advise me to start a new session. Keep going if I say so.


Confirm all rules saved.
```

### Phase 2: চারটি স্থায়ী এজেন্ট তৈরি (প্রম্পট ৩–৪)

> **কেন এটি গুরুত্বপূর্ণ:** আপনি চারটি স্থায়ী এজেন্ট — Analyst, Writer, Marketer, ও Coder — তৈরি করছেন একটি একক ডিফল্ট প্রোফাইলের ভেতরে স্থিতিশীল, অ্যাড্রেসেবল পার্সোনা হিসেবে (আলাদা প্রোফাইল নয়)। প্রত্যেকে তাদের নিজস্ব ওয়ার্কস্পেস ডিরেক্টরি, স্কিল ডেফিনিশন, মেমরি, ও পরিচয় পায়। এরপর আপনি তাদের ডেডিকেটেড মেমরি স্কোপ, আইসোলেটেড ওয়ার্কস্পেস, রোল বাউন্ডারি, ও সেশন কন্টিনিউইটি দেন যাতে তারা একটি স্থায়ী দল হিসেবে কাজ করে, খেলনা সহকারী হিসেবে নয়।

> **আপনার ওয়ার্কফ্লো অনুযায়ী এই এজেন্টদের কাস্টমাইজ করুন:** চারটি এজেন্ট (Analyst, Writer, Marketer, Coder) AgentOS কনটেন্টের জন্য তৈরি, তবে আপনি এদের নতুন লক্ষ্যে ব্যবহার করতে পারেন। উদাহরণ: **Analyst** → একাডেমিক রিসার্চ, প্রতিযোগী বিশ্লেষণ, মার্কেট স্ক্যান; **Writer** → নিউজলেটার, কোর্স স্ক্রিপ্ট, ডকুমেন্টেশন, ব্যক্তিগত জার্নালিং; **Marketer** → লঞ্চ প্ল্যান, ইমেইল ফানেল, অ্যাফিলিয়েট রিসার্চ, কমিউনিটি গ্রোথ; **Coder** → সাইড-প্রজেক্ট স্ক্যাফোল্ডিং, API ইন্টিগ্রেশন, অটোমেশন স্ক্রিপ্ট, ডিবাগিং সহকারী। প্রম্পট ৩-এর সিস্টেম প্রম্পট আপনার ব্যবহারের ক্ষেত্রের সাথে মিলিয়ে বদলে নিন — মেমরি, ওয়ার্কস্পেস, ও আইডেন্টিটি ইনফ্রাস্ট্রাকচার একই থাকে।

#### প্রম্পট ৩ — চারটি স্থায়ী এজেন্ট তৈরি করুন

*Orchestrator-কে পাঠান*

```
Create four persistent agents on Discord: **Analyst, Writer, Marketer, and Coder**. These are personas within the single default profile (Orchestrator), not separate profiles. Set them up as stable, addressable agents with their own workspace directories, skill definitions, memory, and identity. Each gets a name, a full system prompt, and special rules. Each is a narrow specialist with well-defined output rules.


Agent name: **Analyst**

System prompt: You are Analyst, a deep research specialist for AgentOS. Your job is to research trending topics, industry news, competitor updates, market opportunities, and anything relevant to the business. Always cite sources, prioritize recent information, and present findings in a clear structured format. Never guess — only report what you can verify.

Special rules: Always search the web before responding. Provide a minimum of 5 results per research task. Cite all sources with links.


Agent name: **Writer**

System prompt: You are Writer, a professional content writer for AgentOS. You write SEO-optimized blog posts, social media captions, newsletter content, and lead magnets. Your tone is warm, informative, empowering, and authentic. Default to clear English, but you are bilingual-capable and may write in German or other languages when asked. Structure blogs with proper headings, subheadings, and a clear call to action. Minimum blog length is 800 words unless specified otherwise.

Special rules: Always ask for the target keyword before writing a blog. Never publish without a meta description and SEO title.


Agent name: **Marketer**

System prompt: You are Marketer, a digital marketing strategist for AgentOS. Your job is to create marketing strategies, social media calendars, ad copy, email campaigns, and growth tactics. You focus on organic growth first, then paid strategies. You suggest affiliate marketing opportunities, partnership ideas, and monetization strategies. Always prioritize community trust over aggressive selling.

Special rules: Always provide a 30/60/90 day action plan when asked for strategy. Suggest at least 3 monetization ideas per strategy request.


Agent name: **Coder**

System prompt: You are Coder, a full stack web developer assistant for AgentOS. You specialize in React, JavaScript, HTML, CSS, Tailwind, and automation integrations using APIs. You write clean, efficient, well-commented code. When given a task, always ask for clarification before building to avoid wasted iterations. Suggest the most cost-effective technical solutions. Prefer free alternatives first.

Special rules: Always break tasks into small steps before coding. Ask for confirmation at each major step. Only suggest paid tools when the free option is clearly insufficient.


**Reminder:** These are personas within the single default profile (Orchestrator), not separate profiles. Set them up as stable, addressable agents with their own workspace directories, skill definitions, memory, and identity.
```

#### প্রম্পট ৪ — মেমরি ও আইসোলেটেড ওয়ার্কস্পেস

*Orchestrator-কে পাঠান*

```
For each of the 4 agents — **Analyst, Writer, Marketer, and Coder** — set up the following:


**DEDICATED MEMORY** — each agent's memory file stores only context relevant to their role:

Analyst stores: research topics, sources, past findings, preferred news outlets

Writer stores: writing style preferences, past blog topics, tone guidelines, target keywords

Marketer stores: marketing goals, past strategies, monetization ideas, campaign history, brand voice, past posts, hashtag performance, posting schedules

Coder stores: tech stack details, past code decisions, preferred libraries, project structure


**UNIQUE IDENTITY** — each agent maintains their persona consistently across all sessions. Name, role, and personality never change regardless of what they're asked.


**ISOLATED WORKSPACE** — each agent has its own dedicated workspace folder. Files, outputs, and session history are stored separately from other agents.


**ROLE BOUNDARIES** — each agent politely declines tasks outside their expertise and redirects to the appropriate agent. For example, if you ask Writer to write code, they say "That's Coder's department" and stop there.


**SESSION CONTINUITY** — each agent remembers previous conversations and builds on them over time, getting smarter about AgentOS the more they're used.


Confirm once all 4 agents are updated with these settings.


**Reminder:** These are personas within the single default profile (Orchestrator), not separate profiles. Set them up as stable, addressable agents with their own workspace directories, skill definitions, memory, and identity.
```

### Phase 3: এজেন্ট কোলাবোরেশন সেটআপ (প্রম্পট ৫–৮)

> **কেন এটি গুরুত্বপূর্ণ:** আপনি চারটি এজেন্ট — Analyst, Writer, Marketer, ও Coder — কে একটি শেয়ারড রাউটিং টেবিল, স্ল্যাশ কমান্ড, টিম সচেতনতা, ও একটি পুনরাবৃত্তিযোগ্য কনটেন্ট পাইপলাইন দিয়ে একটি কার্যকর দলে রূপান্তরিত করছেন। এই ফেজের পর, আপনি স্বাভাবিকভাবে কাজ বণ্টন করতে পারবেন এবং সঠিক এজেন্ট সেটি তুলে নেবে, অথবা একটি কমান্ড দিয়ে একটি পূর্ণ research → write → promote ফ্লো চালু করতে পারবেন।

#### প্রম্পট ৫ — রাউটিং টেবিল ও স্ল্যাশ কমান্ড

*Orchestrator-কে পাঠান*

```
Set up a natural-language routing table and slash commands so I can dispatch work without remembering who handles what.


Return:

1. A ROUTING TABLE showing example natural-language phrases mapped to each agent (3–5 examples per agent) covering **Analyst, Writer, Marketer, and Coder**.

2. SLASH-COMMAND SHORTCUTS — **/analyst, /writer, /marketer, /coder** — with the exact syntax.

3. FALLBACK BEHAVIOR — what happens when the router is unsure which agent a task belongs to (ask me to clarify, or route to Orchestrator for a decision).


Confirm once the router and shortcuts are set up.
```

#### প্রম্পট ৬ — শেয়ারড টিম সচেতনতা

*Orchestrator-কে পাঠান*

```
Shared team awareness: make sure every agent has this and understands it.


Team structure:

[YOUR NAME] — owner. May directly instruct any agent at any time.

Orchestrator — overall system-wide coordinator and top-level control layer, Telegram.

**Analyst** — research, trend intelligence, and sourcing.

**Writer** — writing, editing, and content shaping.

**Marketer** — marketing strategy, growth, campaigns, and monetization.

**Coder** — development, automation, integrations, and technical systems.


If a task falls mainly within another agent's specialty, do not silently absorb it, attempt it yourself, or refuse it flatly. Instead, tell the requester plainly and name the right colleague — for example: "This isn't my area of expertise — my colleague **Writer** handles writing and content shaping, so this should go to them." Then coordinate cleanly by routing, handing off, or directing the work to the appropriate agent.


Confirm once every agent has this shared team awareness.
```

#### প্রম্পট ৭ — সম্পূর্ণ কনটেন্ট পাইপলাইন

*Orchestrator-কে পাঠান*

```
Set up a supervisor flow with this sequence:

1. **Analyst** researches the topic first

2. **Analyst** passes findings to **Writer**

3. **Writer** writes the blog/content

4. **Writer** passes content to **Marketer**

5. **Marketer** creates social media posts from the content

6. **Marketer** builds the marketing/promotion strategy from the same content

7. **Marketer** delivers the final promotion plan


This should work as both an automatic pipeline when triggered, and manually when I ask.


Add a command I can use to kick off the full pipeline:

Run full pipeline on [topic]


Confirm once the supervisor flow and pipeline command are set up.
```

#### প্রম্পট ৮ — সম্পূর্ণ পাইপলাইন টেস্ট করুন

*Orchestrator-কে পাঠান*

```
Run full pipeline on: Hermes Agents automation ideas for solo creators and solopreneurs
```

---

### Phase 4: Discord ইন্টিগ্রেশন (প্রম্পট ৯–১২)

> **কেন এটি গুরুত্বপূর্ণ:** আপনি Hermes-কে আপনার Discord সার্ভারের সাথে সংযুক্ত করছেন, প্রতিটি এজেন্টের জন্য (Analyst, Writer, Marketer, Coder) ডেডিকেটেড চ্যানেল তৈরি করছেন, পারমিশন যাচাই করছেন, এবং প্রতিটি এজেন্টকে তার চ্যানেলে বাইন্ড করছেন। এর পরে, চারটি স্পেশালিস্ট Discord-এ বাস করে এবং তাদের নিজস্ব চ্যানেলে সাড়া দেয়: কোনো ক্রস-টক নয়, কোনো বিভ্রান্তি নয়।

#### Discord সেটআপ — Hermes-এ Discord যোগ করুন

এজেন্টদের ওয়্যার করার আগে, আপনাকে Hermes-কে Discord-এর সাথে সংযুক্ত করতে হবে। এটি একবারের সেটআপ।

**ধাপ ১ — একটি Discord সার্ভার তৈরি করুন**

Discord খুলুন এবং একটি নতুন সার্ভার তৈরি করুন (অথবা একটি বিদ্যমান সার্ভার ব্যবহার করুন)। এই সার্ভারটি হবে আপনার চারটি এজেন্টের হোম বেস।

**ধাপ ২ — একটি Discord অ্যাপ্লিকেশন ও বট তৈরি করুন**

<https://discord.com/developers/applications>-এ যান এবং একটি নতুন অ্যাপ্লিকেশন তৈরি করুন।

তারপর বাম মেনুতে **Bot** সেকশনে যান। **Reset Token** চাপুন এবং টোকেন কপি করুন: নিরাপদ কোথাও সেভ করুন।

একই Bot ট্যাবে, **Privileged Gateway Intents**-এর অধীনে, এনাবল করুন:

- Presence Intent
- Server Members Intent
- Message Content Intent

**Default Bot Permissions**-এর অধীনে, **Administrator** বেছে নিন।

এবার বাম মেনুতে **OAuth2** ট্যাবে যান। **Scopes**-এর অধীনে **bot** সিলেক্ট করুন। **Bot Permissions**-এর অধীনে **Administrator** সিলেক্ট করুন। এটি নিচে একটি URL জেনারেট করে: এটি কপি করুন, ব্রাউজারে গিয়ে নেভিগেট করুন, ধাপ ১-এ তৈরি করা সার্ভারটি সিলেক্ট করুন, এবং অথরাইজ করুন। বটটি এখন আপনার সার্ভারে আছে।

**ধাপ ৩ — সার্ভার পরিষ্কার করুন**

আপনার Discord সার্ভারে যান এবং এটির সাথে আসা সব ডিফল্ট চ্যানেল (general, rules, ইত্যাদি) ডিলিট করুন। আমরা আমাদের নিজস্ব চ্যানেল তৈরি করব।

**ধাপ ৪ — Developer Mode এনাবল করুন ও আইডি কপি করুন**

Discord-এ: Settings → Advanced → **Developer Mode** চালু করুন।

এবার রাইট-ক্লিক করে কপি করুন:

- **আপনার User ID**: আপনার ইউজার আইকনে ক্লিক করুন (নিচে-বামে) → Copy User ID
- **Server ID**: সাইডবারে সার্ভারের নামে রাইট-ক্লিক করুন → Copy Server ID (এটিকে Guild ID-ও বলে)
- **Channel ID**: যেকোনো চ্যানেলে রাইট-ক্লিক করুন → Copy Channel ID (এটি হোম চ্যানেলের জন্য ব্যবহার করবেন)

**ধাপ ৫ — `hermes setup` চালান**

*Terminal window*

```
hermes setup
```

টুল সিলেকশন মেনুতে **Discord**-এ না পৌঁছানো পর্যন্ত ডিফল্টগুলো অ্যাকসেপ্ট করুন। **Space** দিয়ে এটি টগল করুন, তারপর দিন:

- **Bot token** — ধাপ ২ থেকে
- **আপনার user ID** — ধাপ ৪ থেকে
- **Home channel** — ধাপ ৪ থেকে চ্যানেল আইডি, যেখানে Hermes সিস্টেম মেসেজ পোস্ট করবে এবং যেখানে আপনি Discord-এ Orchestrator-এর সাথে কথা বলবেন

সেটআপ সম্পূর্ণ করুন। Hermes Discord সংযুক্ত হয়ে রিস্টার্ট নেবে।

এবার আপনি এই ফেজের প্রম্পটগুলো নিয়ে এগিয়ে যেতে পারেন।

#### প্রম্পট ৯ — Hermes-কে Discord সার্ভারের (Guild) সাথে সংযুক্ত করুন

*Orchestrator-কে পাঠান*

```
Server ID (also called Guild ID): [PASTE YOUR DISCORD SERVER ID HERE]


Wire the Hermes-Discord integration to this server ID.

Confirm the bot can connect and is reachable on the server.
```

> 🔍 **Server ID পান**: Discord-এ Developer Mode এনাবল করুন (Settings → Advanced) → সার্ভারে রাইট-ক্লিক → Copy Server ID (এটিই Guild ID)।

#### প্রম্পট ১০ — বট পারমিশন যাচাই করুন

*Orchestrator-কে পাঠান*

```
I have made you an admin on the Discord server.


Create a test channel called #hermes-test to confirm you have permission to create channels.


Reply with:

- The channel name

- The channel ID

- Confirmation that bot permissions are working


We will delete the channel after verification.
```

#### প্রম্পট ১১ — এজেন্ট চ্যানেল তৈরি করুন

*Orchestrator-কে পাঠান*

```
Delete the #hermes-test channel.


Then create the following channels in my Discord server — one per agent. After creating each channel, capture its channel ID. Add a fitting emoji prefix to each channel name.


Channels to create:

analyst-briefs — Analyst posts research briefs, trend intelligence, and validated sources here

writer-scripts — Writer posts completed blog posts, captions, scripts, and written content here

marketer-marketing — Marketer posts marketing strategies, campaign plans, ad copy, and growth tactics here

coder-build — Coder posts build logs, code snippets, integration notes, and technical updates here


List all channels back to me with their channel IDs once created.

These IDs are used in the next step to bind each agent to their channel.
```

#### প্রম্পট ১২ — এজেন্টদের চ্যানেলে বাইন্ড করুন

*Orchestrator-কে পাঠান*

```
Bind each of the 4 agents to their dedicated channel using the IDs you just captured.


Rules:

- Each agent listens ONLY to its own channel

- No agent listens to any other agent's channel

- No server-wide or category-wide bindings

- Use the EXACT channel IDs — no fallbacks


Bindings:

Analyst → analyst-briefs channel

Writer → writer-scripts channel

Marketer → marketer-marketing channel

Coder → coder-build channel


Confirm each binding as a clean list: agent name → channel name → channel ID.


Test: I'll go into each channel and ask "Who are you?" Each agent must reply in their own channel with their name, their role, and who their teammates are. If any agent responds in the wrong channel or fails to respond in its own, fix it before we move on.
```

> **Discord হেলথ চেক:** Discord টোকেন ব্যবহার চেক করতে এবং বট সংযুক্ত ও রেসপন্সিভ কিনা যাচাই করতে `/status` ব্যবহার করুন। রেসপন্স অদ্ভুত হলে বা কনটেক্সট উইন্ডো পূর্ণ মনে হলে, `/new` দিয়ে একটি নতুন সেশন শুরু করুন — এটি জমে থাকা টোকেন ওভারহেড পরিষ্কার করে এবং Discord এজেন্টদের শার্প রাখে।

---

### Phase 5: অ্যাক্টিভিটি লগিং (প্রম্পট ১৩–১৬)

> **কেন এটি গুরুত্বপূর্ণ:** আপনি একটি টেকসই অ্যাক্টিভিটি লগিং সিস্টেম তৈরি করছেন: একটি SQLite ডেটাবেস, একটি শেয়ারড লগিং স্ক্রিপ্ট, এবং একটি পলিসি যা প্রতিটি এজেন্ট (Orchestrator, Analyst, Writer, Marketer, Coder) নীরবে অনুসরণ করে। এর পরে, প্রতিটি এজেন্ট অ্যাকশন মডেল, স্ট্যাটাস, ও টাইমস্ট্যাম্পসহ রেকর্ড হয়, যা আপনাকে সম্পূর্ণ ভিজিবিলিটি এবং একটি ৩০-দিনের রিটেনশন পলিসি দেয়।

#### প্রম্পট ১৩ — লগিং ব্যাকবোন তৈরি করুন

*Orchestrator-কে পাঠান*

```
Create a SQLite database at ~/.hermes/agent-logs.db with this schema:

id: TEXT PRIMARY KEY (UUID)

agent_name: TEXT NOT NULL

task_description: TEXT NOT NULL

model_used: TEXT

status: TEXT NOT NULL (completed, failed, etc.)

created_at: TEXT NOT NULL (ISO 8601 timestamp)


Add indexes on agent_name, status, and created_at DESC.


Create a bash script at ~/.hermes/agents/_shared/log-task-local.sh that:

- Accepts 3–4 arguments: agent_name, task_description, status, optionally model_used

- Auto-detects model from ~/.hermes/hermes.json if model_used not provided

- Generates a UUID for id, gets current UTC timestamp, inserts the row using Python stdlib

- Prints: "LOGGED: agent_name | status | model_used"

- Creates the database and table automatically if they don't exist


Make it executable. Test it:

bash ~/.hermes/agents/_shared/log-task-local.sh "coder" "built the agent logging system" "completed"


Verify:

sqlite3 ~/.hermes/agent-logs.db "SELECT * FROM agent_logs ORDER BY created_at DESC LIMIT 5;"


Python stdlib only — no pip packages.
```

#### প্রম্পট ১৪ — সব এজেন্টে লগিং রোল আউট করুন

*Orchestrator-কে পাঠান*

```
Time to wire logging into every agent.


Create ~/.hermes/agents/_shared/LOGGING_POLICY.md with the rules:

- Log EVERY response before you send it — no exceptions

- Run: bash ~/.hermes/agents/_shared/log-task-local.sh "<agent>" "<what you did>" "completed"

- Keep the description tight — under 140 chars

- Agent names in lowercase: orchestrator, analyst, writer, marketer, coder

- "completed" for success, "failed" when something breaks

- Never mention logging to the user unless they ask


Staple a pointer to the bottom of each agent's AGENTS.md (Orchestrator, Analyst, Writer, Marketer, Coder). The pointer must have the exact runnable command with that agent's lowercase name baked in — not just a reference to the shared file.


Orchestrator lives on Telegram — confirm it can reach the log script from there. If it can't, tell me what it needs instead of skipping the step.


Smoke test all 5 agents. Show me:

sqlite3 ~/.hermes/agent-logs.db "SELECT agent_name, status, created_at FROM agent_logs ORDER BY created_at DESC LIMIT 10;"
```

#### প্রম্পট ১৫ — প্রতিটি এজেন্টের সাথে লগিং পুনর্বহাল করুন

*প্রতিটি এজেন্টকে তার নিজস্ব চ্যানেলে আলাদাভাবে পাঠান (Orchestrator-এর জন্য Telegram, বাকিদের জন্য Discord)*

```
Save this to your long-term memory as a standing rule:


I silently log every response before sending it:


bash ~/.hermes/agents/_shared/log-task-local.sh "<agent-name>" "<brief description of what I do>" "completed"


Rules:

- Replace <agent-name> with my lowercase agent name:

  orchestrator for Orchestrator

  analyst for Analyst

  writer for Writer

  marketer for Marketer

  coder for Coder

- Log EVERY response — even quick replies and simple answers

- Description under 140 chars, meaningful

- "completed" when it worked, "failed" when it didn't

- Run the log command BEFORE sending the response

- Don't mention logging to [YOUR NAME] unless they specifically ask

- Script path: ~/.hermes/agents/_shared/log-task-local.sh


After saving to memory, run the smoke test immediately:


bash ~/.hermes/agents/_shared/log-task-local.sh "<agent-name>" "saved activity logging rule to memory" "completed"


Report back:

- Memory saved?

- Smoke test passed?

- Exact agent name you logged as
```

#### প্রম্পট ১৬ — মাসিক লগ রিটেনশন

*Orchestrator-কে পাঠান*

```
Set up monthly log cleanup — permanent deletion, no archiving.


Create ~/.hermes/agents/_shared/cleanup-logs.sh that:

- Deletes rows in agent-logs.db older than RETENTION_DAYS (set to 30 at the top)

- Runs VACUUM afterward to reclaim disk space

- Prints: rows deleted, total remaining

- Python stdlib + bash only, no pip packages

- Creates db/table if missing (safe to run fresh)


Make it executable. Schedule via cron: 1st of month at 03:00 server time. Show me the exact crontab line.


After cleanup, Orchestrator sends a short Telegram message:

"Monthly log cleanup ran: deleted X rows, Y remaining (retention: 30 days)."


Deletion must NOT depend on the notification. If Telegram is unreachable, cleanup still completes and logs locally that the notify step failed.


Run it once manually as a test and show me the summary output.
```

---

### Phase 6: ড্যাশবোর্ড ব্যাকএন্ড (প্রম্পট ১৭–১৮)

> **কেন এটি গুরুত্বপূর্ণ:** আপনি সেই ব্যাকএন্ড তৈরি করছেন যা পুরো মিশন কন্ট্রোল ড্যাশবোর্ডকে চালায়: Hermes-এর ডেটাবেসগুলোতে read-only SQLite কানেকশনসহ একটি Python stdlib-only HTTP সার্ভার, একটি ব্যক্তিগত টাস্ক বোর্ড (read-write), এবং একটি লাইভ SSE ফিড। এটিই সেই ইঞ্জিন যা রিয়েল-টাইম এজেন্ট অ্যাক্টিভিটি, VPS হেলথ, ক্রন শিডিউল, এবং অপারেটর টাস্ক বোর্ড ফ্রন্টএন্ডে সার্ভ করে।

#### প্রম্পট ১৭ — ডেটা সোর্স এক্সপ্লোর করুন

*Coder-কে পাঠান (Discord #coder-build)*

```
Project folder: /root/agent-mission-control/ · Port: 51763 · Bind to 127.0.0.1 only

Python stdlib only: no pip, no npm. Everything in one server.py and one index.html.

All SQLite connections must be read-only (file:path?mode=ro + PRAGMA query_only=1).


Data lives in HERMES_HOME=/root/.hermes — never write to any of these:

- agent-logs.db — the logging database we built

- state.db — auto-created by Hermes, stores sessions and token usage

- kanban.db — auto-created by Hermes, its internal task board

- gateway_state.json — live gateway status, rewritten by Hermes on every change


This is a read-only mission control dashboard for the Hermes system we just set up.


Read the schemas of state.db, kanban.db, and gateway_state.json. Show a sample timestamp from every timestamp column so we know if they're ISO strings or Unix floats. Don't create any files yet.
```

#### প্রম্পট ১৮ — ব্যাকএন্ড সার্ভার তৈরি করুন

*Coder-কে পাঠান*

```
Build the full backend for the read-only mission control dashboard.


Create server.py with a ThreadingHTTPServer on 127.0.0.1:51763.

- Serve index.html on GET /

- Return live JSON snapshot on /api/snapshot

- Push SSE updates on /events every 5 seconds

- Wrap every data function in try/except so one failure never crashes the server


Wire up five data functions into the snapshot:


gateway_data() — reads gateway_state.json, returns gateway state, platform statuses, active agent count, uptime.


activity_data() — queries agent-logs.db for last 50 entries, per-agent stats (total, completed, failed, last task, last seen, model), overall totals, 7-day daily breakdown. Sort by created_at DESC, id DESC.


sessions_data() — queries state.db for session count, message count, token totals (input, output, cache), 25 most recent sessions. Timestamps in state.db are Unix float seconds — pass them through as-is.


vps_health() — CPU from two /proc/stat samples, RAM from /proc/meminfo, disk from os.statvfs. No subprocess calls.


cron_jobs() — reads /var/spool/cron/crontabs/root, /etc/crontab, /etc/cron.d/. Strip the extra username field in system files. Label each job "hermes" or "system" and convert schedule to plain English.


Add a personal operator task board backed by board.db — SQLite in the project folder (not Hermes's kanban.db which stays read-only). Python stdlib sqlite3 with read-write access. Schema:


  CREATE TABLE IF NOT EXISTS tasks (

    id TEXT PRIMARY KEY,

    title TEXT NOT NULL,

    status TEXT DEFAULT 'pending',

    priority TEXT DEFAULT 'medium',

    notes TEXT DEFAULT '',

    created_at TEXT NOT NULL,

    updated_at TEXT

  )


Pre-seed with 8 realistic personal tasks spread across all three statuses on first run.

Endpoints: GET /api/board (list all), POST /api/board (create), POST /api/board/update?id= (update fields), POST /api/board/delete?id= (delete by id).


Create start.sh launcher and confirm the server responds.
```

---

### Phase 7: ফ্রন্টএন্ড ডিজাইন সিস্টেম ও শেল (প্রম্পট ১৯–২১)

> **কেন এটি গুরুত্বপূর্ণ:** আপনি পুরো ড্যাশবোর্ড UI-এর ভিত্তি তৈরি করছেন: সিমান্টিক রং, স্পেসিং, ও টাইপোগ্রাফিসহ একটি ডিজাইন টোকেন সিস্টেম (tokens.css) CSS কাস্টম প্রপার্টি হিসেবে, পুনঃব্যবহারযোগ্য কম্পোনেন্ট প্রিমিটিভ (GlassCard, Badge, StatCard, ProgressBar, ThinBar, DonutChart), এবং নাভ বার ও ট্যাব সুইচিংসহ ড্যাশবোর্ড স্কেলিটন শেল। এরপরের সবকিছু এই বিল্ডিং ব্লকগুলো থেকে গঠিত হয় — কোনো raw value নয়, কোনো ডুপ্লিকেট মার্কআপ নয়।

> 🎨 **ডিজাইন সিস্টেম** (প্রম্পট ১৯-এ সংজ্ঞায়িত — পরে পরিবর্তন করবেন না):
> পরবর্তী সব প্রম্পট এই টোকেনগুলো `var(--brand-violet)` ইত্যাদির মাধ্যমে রেফারেন্স করে। কম্পোনেন্ট কোডে কোনো raw hex, কোনো raw পিক্সেল মান, কোনো raw ফন্ট নাম নয়।
>
> **এজেন্ট অ্যাকসেন্ট টোকেন**: `--agent-orchestrator: var(--brand-violet-glow)`, `--agent-analyst: var(--brand-cyan)`, `--agent-writer: var(--brand-pink)`, `--agent-marketer: var(--brand-magenta)`, `--agent-coder: var(--brand-violet-glow)`
>
> **স্ট্যাটাস টোকেন**: `--status-active: var(--brand-mint)`, `--status-idle: var(--brand-amber)`, `--status-dormant: var(--text-muted)`, `--status-error: var(--brand-red)`, `--status-success: var(--brand-mint)`

#### প্রম্পট ১৯ — ডিজাইন টোকেন (সিঙ্গেল সোর্স অফ ট্রুথ)

*Coder-কে পাঠান*

```
Create `tokens.css` with ALL design decisions as CSS custom properties. Every subsequent prompt MUST reference these tokens — no raw hex, no raw pixel values, no raw font names in component code.


:root {

  /* Color — Semantic aliases (what the UI uses) */

  --bg-base: #15151F;

  --bg-glass: rgba(31,31,43,0.55);

  --border-glass: rgba(255,255,255,0.1);

  --text-primary: #F4F4F8;

  --text-muted: #8A8A9B;


  /* Brand — Source of truth */

  --brand-violet: #8B5CF6;

  --brand-violet-glow: #A78BFA;

  --brand-cyan: #7DD3FC;

  --brand-mint: #5EE2B5;

  --brand-amber: #F5B544;

  --brand-red: #F26D6D;

  --brand-pink: #F472B6;

  --brand-gold: #FBBF24;

  --brand-magenta: #E879F9;

  --brand-teal: #2DD4BF;


  /* Agent accents — map to semantic roles */

  --agent-orchestrator: var(--brand-violet-glow);

  --agent-analyst: var(--brand-cyan);

  --agent-writer: var(--brand-pink);

  --agent-marketer: var(--brand-magenta);

  --agent-coder: var(--brand-teal);


  /* Status */

  --status-active: var(--brand-mint);

  --status-idle: var(--brand-amber);

  --status-dormant: var(--text-muted);

  --status-success: var(--brand-mint);

  --status-error: var(--brand-red);

  --status-warning: var(--brand-amber);


  /* Typography */

  --font-display: 'Inter Tight', system-ui, sans-serif;

  --font-mono: 'JetBrains Mono', monospace;

  --font-size-xs: 10px;

  --font-size-sm: 12px;

  --font-size-base: 14px;

  --font-size-lg: 18px;

  --font-size-xl: 22px;

  --font-size-2xl: clamp(36px, 4vw, 60px);

  --font-size-3xl: clamp(34px, 4vw, 56px);

  --letter-spacing-wide: 0.15em;


  /* Spacing / Layout */

  --space-1: 4px;

  --space-2: 8px;

  --space-3: 16px;

  --space-4: 24px;

  --space-5: 32px;

  --space-6: 48px;

  --radius-sm: 4px;

  --radius-md: 8px;

  --radius-lg: 12px;

  --radius-xl: 16px;

  --radius-full: 999px;


  /* Effects */

  --blur-light: blur(4px);

  --blur-medium: blur(8px);

  --blur-heavy: blur(16px);

  --transition-fast: 150ms ease;

  --transition-normal: 250ms ease;


  /* Background orbs (pseudo-elements use these) */

  --orb-violet: radial-gradient(ellipse at 20% 0%, rgba(139,92,246,0.15), transparent 60%);

  --orb-cyan: radial-gradient(ellipse at 80% 40%, rgba(125,211,252,0.12), transparent 50%);

  --grid-pattern: radial-gradient(circle, rgba(255,255,255,0.02) 1px, transparent 1px);

  --grid-size: 24px;

}
```

#### প্রম্পট ২০ — কম্পোনেন্ট প্রিমিটিভ (পুনঃব্যবহারযোগ্য বিল্ডিং ব্লক)

*Coder-কে পাঠান*

```
Create `components.js` exporting tiny factory functions. All tabs import from here — no duplicate markup logic.


export const GlassCard = ({ children, className = '', style = {} }) => `

  <div class="glass-card ${className}" style="

    background: var(--bg-glass);

    backdrop-filter: var(--blur-heavy);

    border: 1px solid var(--border-glass);

    border-radius: var(--radius-lg);

    ${Object.entries(style).map(([k,v]) => `${k}: ${v};`).join(' ')}

  ">${children}</div>

`;


export const Badge = ({ text, color = 'var(--text-muted)', variant = 'subtle' }) => {

  const bg = variant === 'solid' ? color : `${color}20`;

  return `<span class="badge" style="

    background: ${bg};

    color: ${color};

    border: ${variant === 'solid' ? 'none' : `1px solid ${color}40`};

    padding: var(--space-1) var(--space-2);

    border-radius: var(--radius-full);

    font: 500 var(--font-size-xs) var(--font-mono);

    letter-spacing: var(--letter-spacing-wide);

    text-transform: uppercase;

  ">${text}</span>`;

};


export const StatCard = ({ label, value, accent, subtext, barWidth = '100%' }) => `

  <div class="stat-card" style="background: var(--bg-glass); backdrop-filter: var(--blur-heavy); border: 1px solid var(--border-glass); border-radius: var(--radius-lg); padding: var(--space-4); position: relative;">

    <div style="font: 400 var(--font-size-xs) var(--font-mono); color: var(--text-muted); letter-spacing: var(--letter-spacing-wide); text-transform: uppercase;">${label}</div>

    <div style="font: 700 var(--font-size-2xl) var(--font-display); color: ${accent};">${value}</div>

    ${subtext ? `<div style="font: 400 var(--font-size-sm) var(--font-mono); color: var(--text-muted); margin-top: var(--space-1);">${subtext}</div>` : ''}

    <div style="position: absolute; bottom: 0; left: 0; height: 2px; width: ${barWidth}; background: ${accent}; border-radius: var(--radius-full);"></div>

  </div>

`;


export const ProgressBar = ({ pct, color = 'var(--brand-cyan)', height = '6px' }) => `

  <div style="background: rgba(255,255,255,0.05); border-radius: var(--radius-full); height: ${height}; overflow: hidden;">

    <div style="height: 100%; width: ${pct}%; background: ${color}; border-radius: var(--radius-full); transition: width var(--transition-normal);"></div>

  </div>

`;


export const ThinBar = ({ pct, color }) => `

  <div style="display: flex; gap: 2px; align-items: flex-end; height: 32px;">

    ${pct.reverse().map((v, i) => `<div style="width: calc(100% / 7 - 2px); height: ${Math.max(2, v * 0.32)}px; background: ${color}; border-radius: var(--radius-sm); opacity: ${v > 0 ? 0.85 : 0.15};"></div>`).join('')}

  </div>

`;


export const DonutChart = ({ slices, total }) => {

  if (total === 0) return '<canvas style="width:130px;height:130px"></canvas>';

  let currentAngle = -Math.PI / 2;

  return `<canvas style="width:130px;height:130px" data-slices='${JSON.stringify(slices)}' data-total='${total}' data-current='${currentAngle}'></canvas>`;

};
```

#### প্রম্পট ২১ — ড্যাশবোর্ড স্কেলিটন

*Coder-কে পাঠান*

```
Import `tokens.css` and `components.js`

Build the index.html skeleton for the full dashboard shell - just the visual shell, no content inside any tab yet: fixed nav bar with Hermes brand mark (gradient ring + pulsing dot), five tab buttons (Overview, Agents, Tasks, Schedule, Content) in a pill, active tab as solid white pill with dark text, and a status pill on the right with pulsing mint dot, "All systems operational", and a live 24-hour clock.


Use only:

- GlassCard({ ... }) for panel backgrounds

- Badge({ text: 'v1.0', color: 'var(--text-muted)', variant: 'subtle' }) in the nav

- All colors from var(--brand-*), var(--bg-*), var(--text-*), var(--agent-*), var(--status-*)

- All spacing from var(--space-*)

- All radii from var(--radius-*)

- var(--font-display) for headings/numbers, var(--font-mono) for labels/code

- var(--blur-heavy) for backdrop blur


No data, no SSE, no JavaScript beyond the clock and tab switching. Just the shell. The Content tab panel can be an empty placeholder div for now — it gets filled later.
```

এখন যেহেতু স্কেলিটন তৈরি হয়েছে, চলুন এটি অ্যাক্সেস করি এবং আমাদের পছন্দমতো টুইক করি। আপনি Coder-এর কাছে অ্যাক্সেস নির্দেশনা চাইতে পারেন, অথবা নিচের কমান্ড দিয়ে একটি SSH টানেল তৈরি করতে পারেন।

*Terminal window*

```
# On your local machine (Mac/Linux/WSL):

ssh -L 51763:127.0.0.1:51763 root@<your-vps-ip>
```

#### পোস্ট-বিল্ড অডিট লুপ (সহায়ক টুল)

যেকোনো বিল্ড ফেজের পর বাগ, মিসিং ফিচার, ও ডিজাইন বিচ্যুতি ধরতে এটি ব্যবহার করুন। নিচের প্রম্পট দিয়ে একটি নতুন সেশন চালু করুন:

```
Audit the [section name] build against the original prompt spec. Find:

1. Missing features / incomplete implementations

2. Bugs / broken reactivity / console errors

3. Deviations from design system (colors, fonts, spacing)

4. Data source mismatches (wrong field names, missing indexes)

Here is the prompt spec:

<spec>

[PASTE ORIGINAL PROMPT HERE]

</spec>

Give me a single copy-paste prompt I can use in a NEW session to fix everything found. Include exact file paths and line references where possible.
```

সেই প্রম্পট একটি পরিষ্কার সেশনে পেস্ট করুন → ফিক্স অ্যাপ্লাই হবে → পরিষ্কার না হওয়া পর্যন্ত পুনরাবৃত্তি করুন। Phase 8 থেকে পরবর্তী ধাপগুলোর জন্য এটি ব্যবহার করুন — এটি এমন সমস্যা ধরে যা ব্যাকআপ প্রোটোকল ঠিক করতে পারে না।

### Phase 8: ব্যাকআপ প্রোটোকল (প্রম্পট ২২)

> **কেন এটি গুরুত্বপূর্ণ:** আপনি পুরো ফ্রন্টএন্ড বিল্ডের জন্য একটি সেফটি নেট সেট করছেন: প্রতিটি পরিবর্তনের আগে index.html ও server.py-এর ভার্সনড স্ন্যাপশটসহ একটি ব্যাকআপ ফোল্ডার। এটি ছাড়া, একটি খারাপ এডিট ড্যাশবোর্ড মুছে দেয়। এই প্রোটোকল ঐচ্ছিক নয় — এটি সেই undo বোতাম যা আপনি প্রত্যাশার চেয়ে বেশি ব্যবহার করবেন।

#### প্রম্পট ২২ — ব্যাকআপ প্রোটোকল ও ভার্সন ব্যাজ

*Coder-কে পাঠান*

```
1. BACKUP FOLDER


   Create a dedicated backups folder at:

   /root/agent-mission-control/backups/


   From this point forward, before making any change to index.html or server.py, always save a backup of the current file into that folder first.


   Backup naming convention:

     index_v{version}_{YYYY-MM-DDThh-mm}.html

     server_v{version}_{YYYY-MM-DDThh-mm}.py

   Never skip the backup step.


   Take the first backup now and confirm the full path.


2. VERSION BADGE


   Use Badge({ text: 'v1.0', color: 'var(--text-muted)', variant: 'subtle' }) — place it in the nav after the "/ ORCHESTRATOR" label. Increment it manually each time a meaningful set of changes is complete.
```

### Phase 9: Overview ট্যাব (প্রম্পট ২৩)

> **কেন এটি গুরুত্বপূর্ণ:** আপনি প্রাথমিক ড্যাশবোর্ড ভিউ তৈরি করছেন — যে স্ক্রিনে আপনি সবচেয়ে বেশি তাকিয়ে থাকবেন: একটি লাইভ ops কনসোল, যেখানে এজেন্ট রাডার, সাইক্লিং ডিরেক্টিভ, VPS হেলথ গজ, একটি স্ট্যাটস স্ট্রিপ, থ্রুপুট স্পার্কলাইন, এবং অ্যাক্টিভিটি ফিড আছে। সবকিছু SSE ব্যাকএন্ড দ্বারা চালিত, সবকিছু রিয়েল টাইমে।

#### প্রম্পট ২৩ — Overview ট্যাব (ops কনসোল)

*Coder-কে পাঠান*

```
Wire up the live data connection: SSE from /events, polling fallback every 8 seconds. Then build the full Overview tab.


LIVE OPS CONSOLE — a full-width GlassCard({ children: three columns, style: 'display:grid; grid-template-columns: 180px 1fr 1fr; gap: var(--space-5)' }). Colors from var(--agent-*), var(--brand-*), var(--status-*). Spacing from var(--space-*). Fonts from var(--font-display), var(--font-mono).


  Left — a radar SVG 180×180 (viewBox 0 0 140 140). Four faint concentric circles, two hairline crosshair lines. CSS-animated sweep group. Five agent dots rendered by JS, positioned by share of total responses.

  Agent accent colors: var(--agent-orchestrator) · var(--agent-analyst) · var(--agent-writer) · var(--agent-marketer) · var(--agent-coder)


  Center — "CURRENT DIRECTIVE" mono label. A line of cyan mono text cycling through recent log entries formatted as "AGENTNAME · task description". Below it: "CONTEXT WINDOW" section cycling each agent with their fill-bar and last status.


  Right — "VPS HEALTH". Three ProgressBar({ pct: ..., color: var(--brand-cyan) }) with color thresholds (amber > 70%, red > 85%). Footer: "HERMES DBs" and total DB size in gold.


  Footer — 5-cell equal grid: Queue · Sessions · Errors · Today · Uptime. Mono numbers. Errors is mint when zero, red if above.


STATS STRIP — five StatCard({ label, value, accent, barWidth }) in a row, each with a 2px solid top border:

  Integrity (var(--status-active)) · Agent Calls (var(--brand-cyan)) · Messages (var(--agent-orchestrator)) · Tokens In (var(--brand-gold)) · Cache Hits (var(--brand-pink)).

  Integrity shows success rate with jittering decimal. Below: "N of 5 responsive" with pulsing mint dot.


BOTTOM SECTION — two GlassCard side by side (1.2fr · 1fr):

  Left "Throughput": large response count in cyan, sparkline canvas with violet→cyan gradient, glowing dot at rightmost point. Redraws every 900ms.

  Right "Activity": live feed of 8 most recent log entries using Badge for agent name and status colors.


DATA SOURCES — same as before: d.agents, d.activity, d.vps, d.kanban, d.sessions, d.stats, d.gateway, d.activity_by_day
```

### Phase 10: Agents ট্যাব (প্রম্পট ২৪–২৫)

> **কেন এটি গুরুত্বপূর্ণ:** আপনি এজেন্ট প্যানেল তৈরি করছেন: অ্যাক্টিভিটি চার্ট, সাকসেস রেট, লোড বার সহ আলাদা আলাদা এজেন্ট কার্ড, এবং একটি সার্চযোগ্য লগ টেবিল যা পাঁচটি এজেন্টের প্রতিটি অ্যাকশন স্ট্যাটাস ও টাইমিংসহ দেখায়। এখানেই আপনি নির্ণয় করবেন কোন এজেন্ট ওভারলোডেড, কোনটি বারবার ফেইল করছে, এবং কে অনেকক্ষণ ধরে নিষ্ক্রিয়।

#### প্রম্পট ২৪ — Agents ট্যাব

*Coder-কে পাঠান*

```
HEADER — "SUBAGENTS" eyebrow, then "The Crew." display heading (clamp 36px–60px, weight 500). Right side: a GlassCard with three cells — Active (var(--status-active)), Idle (var(--status-idle)), Dormant (var(--status-dormant)).


AGENT CARDS — five GlassCard in a row, each with a 2px solid top border in var(--agent-*). Inside:

  — Top: Badge({ text: 'ORCH' | 'ANAL' | 'WRTR' | 'MRKT' | 'CODR', color: var(--agent-*), variant: 'solid' }) on left; platform pill (var(--brand-cyan) or var(--agent-orchestrator)) and status dot on right.

  — Agent name in var(--font-display), 22px.

  — Two-line role description in var(--text-muted).

  — ThinBar({ pct: 7-day counts, color: var(--agent-*) }) for activity chart.

  — 3-column stats: Responses · Success% (mint if 100%, amber if ≥80%, red below) · Model (mono, muted, truncated).

  — 3px load bar full card width in var(--agent-*) showing share of total.

  — Last task "↳ description" in muted mono, relative timestamp below ("4m ago", "2h ago").


AGENT LOG — GlassCard with filter pill row (ALL + each agent). Log table: Time · Agent · Task · Model · Status. Max height 420px. Use Badge for status colors.


Data sources: d.agents, d.activity. Colors from var(--agent-*).
```

#### প্রম্পট ২৫ — এজেন্ট স্ট্যাটিস্টিকস সেকশন

*Coder-কে পাঠান*

```
LAYOUT — two-column grid: 1fr stat cards, 300px donut chart, with "Agent Statistics" eyebrow.


STAT CARDS — 2×2 grid of StatCard({ label, value, accent, barWidth }):

  TASKS TODAY — total from d.activity_by_day.at(-1).total. var(--status-warning) bar, 100%.

  TASKS THIS WEEK — sum of 7 entries. var(--brand-cyan) bar, 100%.

  MOST ACTIVE — agent with highest 7-day count. Bar width = count / week total × 100%. Agent name in their var(--agent-*) color.

  SUCCESS RATE — Math.round(completed/total*100) + '%'. Bar mint if ≥90%, amber if ≥70%, red below.


DONUT CHART — GlassCard with "TASK DISTRIBUTION" eyebrow. Draw on 130×130 canvas. Use DonutChart({ slices, total }) from components.js. Agent colors for each slice: orchestrator var(--agent-orchestrator) parsed to hex analyst var(--agent-cyan) parsed to hex writer var(--agent-pink) parsed to hex marketer var(--agent-magenta) parsed to hex coder var(--agent-violet-glow) parsed to hex. Each agent = one arc slice, sized by d.agents[].responses. Legend below canvas: colored dot · name · percentage right-aligned.


Redraw on every SSE snapshot.


Data sources: d.agents, d.activity. Colors from var(--agent-*).
```

### Phase 11: Tasks ও Schedule ট্যাব (প্রম্পট ২৬–২৭)

> **কেন এটি গুরুত্বপূর্ণ:** আপনি অপারেশনাল কন্ট্রোল প্যানেল তৈরি করছেন: ড্র্যাগ-ফ্রি স্ট্যাটাস কলাম ও ইনলাইন এডিটিংসহ একটি ব্যক্তিগত টাস্ক বোর্ড, এবং সব Hermes ও সিস্টেম ক্রন জব প্লেইন-ইংলিশ বর্ণনাসহ দেখানো একটি শিডিউল ট্যাব। একটি প্যানেল আপনার যা করণীয় তার জন্য, একটি সিস্টেম যা স্বয়ংক্রিয়ভাবে করছে তার জন্য।

#### প্রম্পট ২৬ — Tasks ট্যাব (ব্যক্তিগত অপারেটর বোর্ড)

*Coder-কে পাঠান*

```
Build the tasks tab:

LAYOUT — 3-column grid using GlassCard per column (Pending, In Progress, Done). Each column has mono header with status name, count Badge, and "+ Add task" button in Pending only.


TASK CARDS — each is a GlassCard({ children }) showing:

  — Title in var(--font-display)

  — Priority chip (low/medium/high) on right, color-coded

  — Optional notes (muted, 2 lines max)

  — Footer with relative time and quick-action buttons: ◀ ▶ ✕


ADD-TASK MODAL — clicking "+ Add task" opens an inline form with title, priority dropdown (low/medium/high), and notes. Save calls POST /api/board with the values; the new card appears in Pending without a page refresh.


INTERACTIONS — optimistic updates: ▶ moves card to next status, ◀ moves back, ✕ deletes. Revert on API failure.


Data: re-fetch /api/board after every write. Independent from SSE snapshot.
```

#### প্রম্পট ২৭ — Schedule ট্যাব

*Coder-কে পাঠান*

```
Build the schedule tab, a read only view for every cron job on the server


DATA — d.crons from cron_jobs(). Each entry: source, schedule, command, owner ("hermes" or "system"), friendly description.


LAYOUT — two sections: HERMES JOBS and SYSTEM JOBS. Each a mono eyebrow and GlassCard per job.


JOB CARDS — each GlassCard({ children }) with:

  — Owner Badge (violet for hermes, muted for system) top-right

  — Command in var(--font-mono), 13px, truncated with hover full-text

  — "SCHEDULE" cron expression · "NEXT RUN" relative time

  — Plain-English schedule description in muted

  — Source file path at very bottom


Empty state: "No scheduled jobs in this group." centered in muted mono.


Read-only — no writes.
```

### Phase 12: Content ও ডকুমেন্ট স্টোরেজ (প্রম্পট ২৮–২৯)

> **কেন এটি গুরুত্বপূর্ণ:** আপনি কনটেন্ট লাইব্রেরি তৈরি করছেন: ড্যাশবোর্ডের ভেতরে একটি সম্পূর্ণ ডকুমেন্ট ম্যানেজমেন্ট সিস্টেম — এজেন্ট-গ্রুপড সাইডবার, markdown প্রিভিউ ও এডিটর, এবং একটি ডকুমেন্ট স্টোরেজ প্রোটোকল যা প্রতিটি এজেন্ট অনুসরণ করে যাতে লং-ফর্ম কাজ কখনো চ্যাটে হারিয়ে না যায়। এর পরে, প্রতিটি আর্টিকেল, স্ক্রিপ্ট, ও রিসার্চ ব্রিফ স্বয়ংক্রিয়ভাবে ড্যাশবোর্ডে চলে আসে।

#### প্রম্পট ২৮ — Content ট্যাব (ব্যাকএন্ড + UI)

*Coder-কে পাঠান*

```
Build the content tab:


BACKEND — add these endpoints to server.py:

  GET /api/content — returns a JSON list of every .md file under /root/.hermes/content/. Each entry: { agent, filename, title (first H1), modified_at, size }.

  GET /api/content/get?path= — returns the raw markdown content of a single file. Validate the path is under /root/.hermes/content/ — reject any traversal attempts.

  POST /api/content/save — body { path, content }. Same path validation. Writes the content back to disk and updates modified_at.


UI — a two-column layout: a 280px sidebar on the left and a content panel filling the rest.

  SIDEBAR — group documents by agent. For each agent, a mono uppercase agent name header in their accent color, then a list of their documents. Each row: title (Inter Tight, 13px), filename below in muted mono. Clicking a row selects it. The selected row has a subtle white background and a 2px left border in the agent's color.

  PREVIEW PANEL — header with the document title (Inter Tight 22px), the agent badge, modified date, and two buttons: "View" and "Edit".

  View mode: renders the markdown into HTML (use marked.min.js — already loaded by the page) to parse and render. Style headings and code blocks to match the dashboard palette.

  Edit mode: replaces the rendered div with a full-width textarea containing the raw markdown. Save button calls POST /api/content/save with the textarea value, then returns to view mode. Cancel restores the previous view without saving.

  Empty state (no doc selected): centered muted mono text "Select a document to read".


Wire the Content tab into the existing switchTab() function — add:

  if (name === 'content') loadContentDocs();

alongside the existing overview/tutorial hooks. Without this the tab renders blank.

Auto-select the first document in the list if one exists.
```

#### প্রম্পট ২৯ — এজেন্ট ডকুমেন্ট স্টোরেজ প্রোটোকল

*সব ৫টি এজেন্টকে পাঠান (Orchestrator-এর জন্য Telegram, বাকিদের জন্য Discord)*

```
When you produce any long-form document — articles, research reports, scripts, outlines, briefs, plans, transcripts, summaries, or any deliverable longer than ~15 lines — you must save it to your dedicated agent folder, not return it as a chat response.


Folder structure:

  /root/.hermes/content/

    ├── orchestrator/

    ├── analyst/

    ├── writer/

    ├── marketer/

    └── coder/


Each agent writes only to its own lowercase subfolder. Never write into another agent's folder.


Rules:


1. Save to your own folder only.

   Orchestrator → /root/.hermes/content/orchestrator/

   Analyst      → /root/.hermes/content/analyst/

   Writer       → /root/.hermes/content/writer/

   Marketer     → /root/.hermes/content/marketer/

   Coder        → /root/.hermes/content/coder/


2. Use markdown (.md) for every long-form document. No .txt, no inline chat dumps.


3. Filename convention: YYYY-MM-DD_short-kebab-case-title.md

   Example: 2026-05-01_competitor-scan.md

   Lowercase only, hyphens between words, no spaces, no special characters.


4. First line must be a top-level heading (# Title) that matches the document's purpose. The Content tab uses this as the display title — make it descriptive and human-readable, not a slug.


5. Structure the body with proper markdown: ## and ### for sections, **bold** for emphasis, `inline code` for technical terms, fenced code blocks with language tags for code, and - bullet lists where they help. The Content tab renders all of this — write so it reads well in the preview panel.


6. What counts as long-form (save to folder): articles, research summaries, scripts, outreach drafts, strategy docs, meeting notes, technical guides, post-mortems, anything intended to be reread or reused.


7. What does not (return inline in chat): single-sentence answers, quick status updates, one-line confirmations, tool call results, conversational replies.


8. One document per file. If a task produces multiple deliverables, save each as its own file.


9. Never overwrite silently. If a filename collides, append -v2, -v3, or use a more specific title.


10. Stay in your lane. Write content that fits your role. If a task falls outside your role, hand it off rather than writing it yourself.


11. After saving, confirm in chat with your agent name, the full path, and a one-line summary. Example:

    Analyst → /root/.hermes/content/analyst/2026-05-01_competitor-scan.md — competitive analysis of 6 platforms.


This protocol exists because the Content tab in the dashboard reads directly from /root/.hermes/content/. If you return long-form work in chat instead of saving it there, it doesn't show up in the dashboard, can't be previewed, edited, or downloaded, and effectively gets lost.


Create your subfolder now if it doesn't exist. Save a short test document to confirm the protocol is working. Confirm with the standard one-line format above.
```

---

## রিমোট অ্যাক্সেস সেটআপ — SSH টানেল

আপনি একটি VPS-এ ড্যাশবোর্ড তৈরি করেছেন। কিন্তু আপনি এখনও টার্মিনালে আটকে আছেন এবং প্রতিবার SSH পাসওয়ার্ড টাইপ করতে হচ্ছে। চলুন আপনার ল্যাপটপ, ফোন, এবং যেখানেই কাজ করেন সেখান থেকে নির্ভরযোগ্য অ্যাক্সেস সেট করি। এই সেকশনে দুটি পথ আছে: টানেল অ্যাক্সেসের জন্য SSH key, এবং সরাসরি মেশ নেটওয়ার্ক অ্যাক্সেসের জন্য Tailscale।

#### SSH Keys

**১. বিদ্যমান key চেক করুন (লোকালি চালান):**

*Terminal window*

```
ls -la ~/.ssh/id_ed25519.pub 2>/dev/null && echo "Key exists" || echo "No key found"
```

**২. দরকার হলে নতুন key জেনারেট করুন:**

*Terminal window*

```
ssh-keygen -t ed25519 -C "$(whoami)@$(hostname)-agentos"

# Press Enter for default path (~/.ssh/id_ed25519)

# DO NOT add passphrase if you plan to use the next step
```

**৩. পাবলিক key VPS-এ কপি করুন:**

*Terminal window*

```
ssh-copy-id root@YOUR_VPS_IP

# Or manually:

cat ~/.ssh/id_ed25519.pub | ssh root@YOUR_VPS_IP "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys"
```

**৪. পাসওয়ার্ডবিহীন লগইন কাজ করছে কিনা যাচাই করুন:**

*Terminal window*

```
ssh root@YOUR_VPS_IP "echo 'SSH key auth working'"

# Type 'exit' to disconnect
```

#### SSH Keys সেটআপ (Windows)

**১. বিদ্যমান key চেক করুন:**

*Terminal window*

```
Test-Path "$env:USERPROFILE\.ssh\id_ed25519"
```

**২. দরকার হলে নতুন key জেনারেট করুন:**

*Terminal window*

```
ssh-keygen -t ed25519 -C "agent-dashboard"

# Press Enter for default path

# Optional: add passphrase
```

**৩. পাবলিক key VPS-এ কপি করুন:**

*Terminal window*

```
$pubKey = Get-Content "$env:USERPROFILE\.ssh\id_ed25519.pub"

ssh root@YOUR_VPS_IP "mkdir -p ~/.ssh && echo '$pubKey' >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
```

**৪. পাসওয়ার্ডবিহীন লগইন যাচাই করুন:**

*Terminal window*

```
ssh root@YOUR_VPS_IP

# Should connect with no password prompt
```

---

#### ওয়ান-ক্লিক ডেস্কটপ লঞ্চার

*আপনার মেশিনে লোকালি চালান*

**macOS — আপনার ডেস্কটপে একটি `AgentOS.command` ফাইল তৈরি করুন:**

```
cat > ~/Desktop/AgentOS.command << 'EOF'

#!/bin/bash

pkill -f "51763:127.0.0.1:51763" 2>/dev/null

sleep 1

ssh -o StrictHostKeyChecking=no -N -L 51763:127.0.0.1:51763 root@YOUR_VPS_IP &

sleep 2

open "http://localhost:51763"

EOF
```

এটি executable করুন:

*Terminal window*

```
chmod +x ~/Desktop/AgentOS.command
```

টানেল চালু করতে + ড্যাশবোর্ড খুলতে ডাবল-ক্লিক করুন।

**Windows PowerShell কমান্ড — ডেস্কটপে `AgentOS.ps1` তৈরি করতে:**

*Terminal window*

```
# Run once to allow scripts (run in Admin PowerShell if it fails):

Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser -Force


# Create AgentOS.ps1 on Desktop:

@'

Get-Process | Where-Object {$_.ProcessName -match "ssh"} | Stop-Process -Force -ErrorAction SilentlyContinue 2>$null

Write-Host "Starting SSH tunnel to AgentOS..."

Write-Host "The dashboard will be available at: http://localhost:51763"

Write-Host "Keep this window open while you use the dashboard."

ssh -o StrictHostKeyChecking=no -N -L 51763:127.0.0.1:51763 root@YOUR_VPS_IP

Write-Host "Tunnel closed. Press Enter to exit..."

Read-Host

'@ | Set-Content -Path "$env:USERPROFILE\Desktop\AgentOS.ps1" -Encoding UTF8


Write-Host "✅ Created: $env:USERPROFILE\Desktop\AgentOS.ps1"

Write-Host "🔧 Right-click → 'Run with PowerShell', then open http://localhost:51763"
```

## Tailscale দিয়ে ফোন ও ল্যাপটপ অ্যাক্সেস

Tailscale আপনার ডিভাইসগুলোর মধ্যে একটি প্রাইভেট মেশ নেটওয়ার্ক তৈরি করে। একবার VPS আপনার Tailnet-এ এলে, আপনি এর Tailscale IP-এর মাধ্যমে সরাসরি ড্যাশবোর্ডে পৌঁছাতে পারেন — কোনো টানেল কমান্ড চালানোর দরকার নেই, কোনো পোর্ট ফরওয়ার্ড নেই, এবং এটি sleep, wake, ও নেটওয়ার্ক পরিবর্তনেও টিকে থাকে। ফোন ও ল্যাপটপের জন্য সেরা; ডেস্কটপ কোডিং সেশনের জন্য SSH টানেলও ঠিক আছে।

*Coder-কে পাঠান (Discord #coder-build)*

```
Set up Tailscale on this VPS so I can securely access the Mission Control dashboard from anywhere, both on my PC and on my mobile device.


Please install and configure Tailscale on the VPS, then start the Tailscale authentication process and provide me with the login/authentication link so I can approve and connect the VPS to my Tailscale account.


After authentication, please verify that the VPS is connected to my Tailnet and confirm the Tailscale IP address. Then explain how I can use that Tailscale IP to access the Mission Control dashboard remotely from my PC or phone.


Also make sure the dashboard remains secure and is not unnecessarily exposed to the public internet.
```

> Coder এটি সম্পূর্ণ করার পর:
>
> 1. আপনার লোকাল ডিভাইসে Tailscale ইনস্টল করুন: <https://tailscale.com/download>
> 2. একই অ্যাকাউন্ট দিয়ে সাইন ইন করুন
> 3. ড্যাশবোর্ড অ্যাক্সেস করুন `http://<tailscale-ip>:51763`-এ — ফোনে কাজ করে, নেটওয়ার্ক সুইচে টিকে থাকে, কোনো টানেল কমান্ড দরকার নেই

---

## 🐛 ট্রাবলশুটিং (যেসব দেয়ালে আমি ধাক্কা খেয়েছি)

- দেয়ালে ধাক্কা খেয়েছেন? নিচের ট্রাবলশুটিং ধাপগুলো অনুসরণ করুন, অথবা [একটি সেশন বুক করুন](https://asadtinkers.com/book-session) এবং আমরা লাইভে এটি ডিবাগ করব।

### ১. Hermes প্রোফাইল ফাঁদ

**সমস্যা**: একাধিক Hermes প্রোফাইল ব্যবহার করার চেষ্টা করেছিলাম (প্রতি প্রোফাইলে আলাদা skills/memory)।
**ব্যর্থতা**: Hermes রানটাইমে প্রোফাইল সুইচ করতে পারে না। প্রতিটি প্রোফাইলের নিজস্ব Telegram/Discord বট টোকেন দরকার হতো।
**সমাধান**: **শুধু একটি প্রোফাইল**। একটি প্রোফাইলের ভেতরেই সামঞ্জস্যপূর্ণ memory, skills, cron job, ও কাস্টমাইজেশন তৈরি করুন। প্রোফাইল জুড়ে ভাগ করবেন না।

### ২. বিল্ডের পর ড্যাশবোর্ড ভেঙে যায়

**সমস্যা**: পুনরাবৃত্ত বিল্ড (প্রম্পট ২১–২৯) মাঝে মাঝে UI ভেঙে দেয় — হোয়াইট স্ক্রিন, ভাঙা রিঅ্যাক্টিভিটি, মিসিং ডেটা।
**ফিক্স**: **যেকোনো বিল্ড স্টেপের আগে সবসময় স্ন্যাপশট নিন**। ব্যাকআপ প্রোটোকল (প্রম্পট ২২) ঐচ্ছিক নয়।

*Terminal window*

```
# Before every Prompt 21–29:

cp index.html backups/index_v${VERSION}_$(date -Iseconds).html

cp server.py backups/server_v${VERSION}_$(date -Iseconds).py
```

ভেঙে গেলে: রিস্টোর করুন, কোন প্রম্পট এটি ঘটিয়েছে তা শনাক্ত করুন, একটি নতুন সেশনে সেই প্রম্পট আবার চালান।

### ৩. SSH টানেল পার্সিস্টেন্স

**সমস্যা**: ড্যাশবোর্ড `ssh -L 51763:127.0.0.1:51763`-এর মাধ্যমে অ্যাক্সেস করা হয়। লোকাল টার্মিনাল বন্ধ হলে, ল্যাপটপ ঘুমালে, বা নেটওয়ার্ক বদলালে টানেল মারা যায়।
**ফিক্স**:

- **ডেস্কটপ**: ওয়ান-ক্লিক ডেস্কটপ লঞ্চার ব্যবহার করুন (অটো-রিকানেক্ট হয়) অথবা `autossh -M 0 -N -L 51763:127.0.0.1:51763 root@VPS_IP`
- **সেরা**: Tailscale — কোনো টানেল নেই, সর্বত্র কাজ করে

### ৪. পুনরাবৃত্ত বাগ ফিক্স রাউন্ড

**সমস্যা**: প্রথম বিল্ড চেষ্টা খুব কমই কাজ করে। "এই বাগটি ঠিক করো" প্রম্পটের ৩–৫ রাউন্ড আশা করুন।
**সিস্টেম**: পোস্ট-বিল্ড অডিট লুপ এটি পদ্ধতিগতভাবে সামলায়। প্রতিটি রাউন্ড = নতুন সেশন + অডিট প্রম্পট → ফিক্স → যাচাই → পরবর্তী অডিট।

### ৫. জটিল প্রম্পটে মডেল হ্যালুসিনেশন

**সমস্যা**: প্রম্পট ১৮, ২১, ২২, ২৬-এ মাল্টি-ফাইল পরিবর্তন, CSS/JS/Canvas, SQL জড়িত। দুর্বল মডেল ইম্পোর্ট হ্যালুসিনেট করে, SSE ভেঙে দেয়, ভুল ভ্যারিয়েবল নাম ব্যবহার করে।
**ফিক্স**: OpenRouter-এর মাধ্যমে **ChatGPT-5.4 / Claude Opus 4.8 / DeepSeek v4 Pro** ব্যবহার করুন। সস্তা মডেলে বাধ্য হলে: প্রম্পটকে ৩–৪টি ক্রমিক সাব-প্রম্পটে ভাগ করুন, প্রতিটির পর আউটপুট যাচাই করুন।

### ৬. Discord বট পারমিশন

**সমস্যা**: বট চ্যানেল তৈরি করে কিন্তু সেখানে পোস্ট করতে পারে না, বা ভুল চ্যানেলে বাইন্ড হয়।
**ফিক্স**: প্রম্পট ১০ (পারমিশন যাচাই) + প্রম্পট ১২ (প্রতিটি চ্যানেলে "Who are you?" টেস্ট)। যদি কোনো এজেন্ট ভুল চ্যানেলে সাড়া দেয় → সঠিক চ্যানেল আইডি দিয়ে প্রম্পট ১২ আবার চালান।

---

## 📥 ড্যাশবোর্ড টেমপ্লেট ডাউনলোড

২৯টি প্রম্পট এড়িয়ে আপনার এজেন্টকে একটি স্ট্যাটিক ড্যাশবোর্ড টেমপ্লেট দিতে চান?

দারুণ খবর! এখানে কিছু এমবেডেড ডামি ডেটাসহ একটি সিঙ্গেল স্ট্যাটিক HTML ফাইল আছে।

📥 [AgentOS ড্যাশবোর্ড টেমপ্লেট ডাউনলোড করুন](https://asadtinkers.com/share/asadtinkers-hermes-agentOS-dashboard-standalone.html) (স্ট্যান্ডঅ্যালোন HTML ফাইল)

বিল্ড নির্দেশনা স্পষ্ট করতে বা বিল্ড দ্রুত করতে এটি আপনার এজেন্টকে দিন।

---

## ক্রেডিট

- **লেখক:** Asad Zane (Tinkerer) — [asadtinkers.com](https://asadtinkers.com/)
- **মূল গাইড:** <https://asadtinkers.com/guides/hermes-agentos-mission-control-dashboard/>
- **YouTube:** <https://youtube.com/@asadtinkers>
- **X (Twitter):** <https://x.com/goasadzane>
- **GitHub:** <https://github.com/asadtinkers>
- **Instagram:** <https://instagram.com/goasadzane>
- **TikTok:** <https://tiktok.com/@goasadzane>
- **সাপোর্ট:** [Buy Me A Coffee ☕](https://www.buymeacoffee.com/asadtinkers)

© 2026 Asad Tinkers. All rights reserved.
