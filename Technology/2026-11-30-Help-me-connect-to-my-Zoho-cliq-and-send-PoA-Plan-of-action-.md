---
title: "Help me connect to my Zoho cliq and send PoA (Plan of action for the day) messag"
date: 2026-11-30
time: 18:31
category: Technology
source: Claude AI
---

# Help me connect to my Zoho cliq and send PoA (Plan of action for the day) messag

**USER:** Help me connect to my Zoho cliq and send PoA (Plan of action for the day) message to below employees and reporting at the EOD. Morning PoA text at 9am sharp and evening at 6:30pm sharp 
Kajol Pandey
Komal Shirke (At accounts internal group)
Sahil Kshirsagar (At Foxscan marketing group) 
Abhishek Teli (At AI engine group)
Nilove (AI engine group)

**ASSISTANT:** I've written the two reminder scripts, but nothing is sending yet. There's no Zoho Cliq connector, so I can't post to Cliq from here. Instead, you paste the scripts into Zoho Cliq once as **Schedulers**. Zoho then runs them at 9:00 AM and 6:30 PM IST, Monday to Saturday, even when your Mac is off. I haven't been able to run them in Cliq, so the test step below is the real check.

**Files** (in [zoho-cliq-poa](zoho-cliq-poa/)):
- [morning_poa_scheduler.dg](zoho-cliq-poa/morning_poa_scheduler.dg): at 9:00 AM it asks each person for their Plan of Action (top priorities, tasks and expected output, blockers).
- [evening_eod_scheduler.dg](zoho-cliq-poa/evening_eod_scheduler.dg): at 6:30 PM it asks for their EOD report (completed, pending/carried forward, blockers).
- [SETUP.md](zoho-cliq-poa/SETUP.md): step-by-step guide.

**Who gets what:**
- Kajol: direct message
- Komal: Accounts Internal group
- Sahil: Foxscan Marketing group
- Abhishek Teli and Nilove: one message in the AI Engine group

The scripts skip Sundays.

**What you need to do:**
1. **Fill in the IDs.** Replace the placeholders in capitals in both files:
   - Kajol's Cliq email
   - Your own email
   - Each group's name or ID: a channel's "Unique name" from Channel info, or the `CT_...` ID from a group chat's URL. SETUP.md explains how to tell which one a group is.
2. **Create the schedulers.** In Cliq, go to **Bots & Tools → Schedulers → Create**. Make one set to daily at 09:00 (Asia/Kolkata) and one at 18:30, and paste in the matching file.
3. **Test, then go live.** Both scripts start in test mode, so every message comes only to you, labelled with where it would have gone. Set a time a couple of minutes ahead, check what arrives, then put the times back and set `TEST_MODE = false` in both.

The messages are sent from your account, so you need to be a member of each group.

**USER:** Yes, guide me

**ASSISTANT:** I've opened Zoho Cliq in the browser pane beside this chat. It's showing the Zoho sign-in page at **accounts.zoho.com**. Please sign in there yourself; I can't enter your password for you.

Once you're in, I'll take it from there:
1. Look up Kajol's Cliq email and the IDs for the Accounts Internal, Foxscan Marketing and AI Engine groups.
2. Create the 9:00 AM and 6:30 PM schedulers with that code, in test mode so they message only you.
3. Run a test so you can see the messages arrive in your own chat.
4. Ask for your OK before switching to live, when your team starts getting the messages.
