# Work tracker

Turns meeting notes into tracked work, then drafts the follow-up email.

![Meeting notes on the right, with the tasks, decisions and risks found in them on the left](screenshot.jpg)

## Why I built it

When you run several client projects at once, the work gets lost between the call and the to-do list. Someone agrees to something, a new request slips in, and nobody writes it down. I wanted one place that catches it, without trusting AI blindly.

## Try it in two minutes

1. Open the live site and go to **Notes**.
2. Click **Find the tasks**. The sample result includes one item that is wrong on purpose.
3. Look at the three flags: a request outside the agreed scope, a duplicate, and an item the notes don't support.
4. Save the good ones, then click **Draft the follow-up email**.

## What it does

- **Finds the work in your notes:** tasks, decisions, risks and time spent, filed under the meeting they came from.
- **Checks every item:** each one has to match a sentence in the notes. If it doesn't, it gets flagged and left unticked.
- **Watches the scope:** requests that aren't in the statement of work are marked as extra.
- **Keeps a person in charge:** nothing is saved until you approve it.
- **Drafts emails:** meeting follow-ups, weekly updates and reminders, written only from what's in the tracker.

## How it works

- One HTML file with plain JavaScript. No server, no sign-up and nothing to install.
- Your data is saved in your own browser and isn't sent anywhere.
- **This version** finds tasks by matching common phrases. The sample result was made in advance and is labelled that way.
- **A second version runs inside Claude.** There, Claude reads the notes and can polish the emails. The code checks its work: quotes must appear in the notes, and changed numbers or dates in an email trigger a warning.

## Limits

- Phrase matching misses things that are worded in unusual ways.
- The quote check proves a sentence exists in the notes. It doesn't prove the item was understood correctly, which is why a person approves each one.
- Data doesn't sync between devices.

All companies, people and numbers are made up.

Built by Vishnu Sunil with Claude.
