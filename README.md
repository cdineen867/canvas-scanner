# Canvas Scanner

A Claude skill that goes through your Canvas courses in Chrome, lists every deadline, flags announcements, and downloads your lecture files sorted by course. The first scan of a course downloads everything; after that it only picks up new files.

Built for the Claude Builder Club at UCC "Studying with Claude" workshop.

## What it does

- Asks which modules you want scanned (or scans the one you name, e.g. "just IS3329")
- Checks Modules, Files, Assignments and Announcements in each course
- Asks once per course before downloading, then names files `Week N – Title`
- Reports a deadline table for the semester (next 14 days first), what it downloaded, and announcements worth reading
- Read-only: never submits, posts or changes anything in Canvas, and never handles your password

## You need

- A paid Claude plan (Claude in Chrome is on paid plans)
- Google Chrome with the [Claude in Chrome](https://claude.com/chrome) extension installed and signed in
- To be logged in to Canvas in Chrome

## Install

1. Download the `canvas-scanner` folder (or zip it).
2. In Claude, add it as a skill (upload the zipped folder in your skills settings).
3. Open Canvas in Chrome, open the Claude side panel, and say **"run my Canvas Scanner"**.

## Notes

- On the first run Claude asks for your Canvas address and remembers it.
- If Chrome blocks the downloads, the skill lists direct links to the files instead.
- Always check the deadline table against Canvas.
