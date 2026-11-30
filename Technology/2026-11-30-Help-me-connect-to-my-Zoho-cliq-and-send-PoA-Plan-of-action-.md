---
title: "Help me connect to my Zoho cliq and send PoA (Plan of action for the day) messag"
date: 2026-11-30
time: 18:35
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

**USER:** Signed in

**ASSISTANT:** Found the Accounts Internal group ID; now loading the full chat list to find Foxscan Marketing and AI Engine.

**ASSISTANT:** Foxscan Marketing found. Now searching for the AI Engine group.

**ASSISTANT:** Got everything. Filling the real IDs into both scripts:

**ASSISTANT:** Both scripts now have the real IDs. Next I'm opening Cliq's Schedulers page to create the first scheduler.

**ASSISTANT:** The pane is too short to scroll. Reading the rest of the form directly:

**ASSISTANT:** The time zone is already IST. Setting it to 09:00 AM:

**ASSISTANT:** The summary still says 07:00, so the hour may not have registered. Checking:

**ASSISTANT:** Typing didn't update the summary. Trying the arrow buttons instead:

**ASSISTANT:** The summary now says "Repeats every day at 09:00 AM". Saving and opening the code editor:

**ASSISTANT:** The scheduler is created. Now I'm putting the code into the editor:

**ASSISTANT:** Code is in. Looking for the Save and Run buttons:

**ASSISTANT:** "Save & Execute" saves the code and runs it once right now. Test mode is on, so it only messages you:

**ASSISTANT:** It ran without errors. Checking that the test messages actually reached you:

**ASSISTANT:** I've set up the morning reminder in Cliq, but I need you to confirm the test worked before I do the evening one.

**What's done**
- I found the Cliq IDs for all four places:
  - Kajol's direct chat
  - Accounts Internal
  - Foxscan Marketing
  - FoxScan AI Engine & Hardware

  All of them are group chats, not channels. I've put the real IDs into both scripts.
- I created the **Morning PoA** scheduler: every day at 09:00 AM India Standard Time, with Sundays skipped in the code. I pasted the code in and ran it once with "Save & Execute". Cliq said it ran successfully.

**What I couldn't confirm**
Test mode sends all four messages to you only, each starting with "[TEST → chat: …]". Nothing went to Kajol or the groups. Cliq's debug log for the run was empty, and I can't see whether a message sent to yourself shows up in Cliq. If nothing arrived, I'll send the test to a different place instead.

Once the test is confirmed, I'll create the **Evening EOD** scheduler for 6:30 PM the same way. I'll ask for your OK before turning off test mode.
