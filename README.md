# 📅 Daily Planner

A simple checklist for building a daily routine. No account needed.

**[🌐 Open the web app](https://aditya2025-code.github.io/daily-planner/)** · **[📱 Download for Android](https://github.com/aditya2025-code/daily-planner/releases/latest)**

## Features
- ✅ Daily checklist with day, week and month progress
- 🔥 Streaks, plus a skip button for rest days
- 🎨 Retro and modern themes
- ✏️ Your own tasks, times and days
- 💾 Backup and restore
- 🔔 Task reminders (Android app only)

## Web or Android?
| | Web app | Android app |
|---|---|---|
| Works on | Any modern browser | Android 5.0 and newer |
| Reminders | No | Yes |
| Works offline | Only as a downloaded file | Yes |

## Install on Android
1. Download `DailyPlanner.apk` from the latest release.
2. Open the file on your phone.
3. If asked, allow installation from that source.

## Make it yours
Open **Customize** and tap **Edit routine** to add, change or delete tasks.

### Optional
use this prompt to create your own planner.json from any AI or LLM
```
Help me create a planner-backup.json file for my Daily Planner app.

First, ask me about my wake and sleep times, fixed commitments (school, work, travel), the activities I want to do, how many days a week for each, and which days are rest days. Wait for my answers. Then suggest a realistic schedule with breaks, and let me change it before you create the file.

When I approve it, reply with only valid JSON in this format:

{
  "tasks": [
    {
      "id": "t1",
      "time": "07:00",
      "name": "🏃 Morning exercise",
      "note": "7:00 – 7:30 AM. Walk or stretch.",
      "days": [0, 2, 4]
    }
  ],
  "done": {},
  "theme": "modern"
}

Rules:
- "id" must be unique for each task: t1, t2, t3 and so on.
- "time" is the start time in 24-hour HH:MM format.
- "days" uses numbers: 0 = Monday, 1 = Tuesday, 2 = Wednesday, 3 = Thursday, 4 = Friday, 5 = Saturday, 6 = Sunday.
- "done" must stay as {}.
- "theme" must be one of: paper, green, amber, dos, gameboy, type, synth, c64, frost, modern, moderndark.
- Do not add comments or extra fields.
```

## Your data
Your routine and progress are stored on your own device and are not uploaded. The web app and Android app do not sync. Use **Export backup** and **Import backup** to move your data. Clearing browser data or uninstalling the app erases it.
