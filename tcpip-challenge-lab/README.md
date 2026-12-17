# TCP/IP Challenge Lab v7

## Run locally

Open the standalone HTML file in Chrome, Edge, Firefox, or Safari. The GitHub-ready package uses `index.html`. The application uses plain HTML, CSS and JavaScript, with no installation or build step.

## Publish to GitHub Pages

1. Unzip the project. Create a repository such as `tcpip-challenge-lab` and commit `index.html` and this README to the root of the `main` branch.
2. In the repository, open **Settings → Pages**. Under **Build and deployment**, use **Deploy from a branch**, select **main** and **/(root)**, then save.
3. Open the published HTTPS link from the Pages settings. Test it in a private window using a sample student name. Link to the demo from your profile or portfolio.

[GitHub Pages publishing instructions](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## Use in Canvas

1. In **Modules**, add an **External URL** item with the GitHub Pages link. Leave **Load in a new tab** unchecked to try the embedded version. If the campus browser or Canvas configuration limits downloads or saved progress inside the frame, enable **Load in a new tab**.
2. Create a Canvas assignment with **Online → File Uploads** as the submission type. Test the workflow from Student View, including opening the lab, completing it and uploading a screenshot.
3. Use the Canvas submission for the record of completion. The browser keeps the name, score, active lab time and notes on the current device when local storage is available. Scores and time are self-reported browser data. The app has no Canvas gradebook integration or identity verification.

[Canvas External URL instructions](https://community.instructure.com/en/instructure/kb/articles/660907-unknown)

### Copy into your Canvas assignment

Solve all 12 tickets in the TCP/IP Challenge Lab using the name you use in Canvas. For each ticket, examine at least one diagnostic output before submitting your diagnosis. Each solved ticket earns 2 points. If you miss a question, use the hint and retry it immediately for full credit. Review the worked solution after you solve the ticket. Use the Study Guide for command examples and troubleshooting tips.

Open **Score & screenshot** when all 12 tickets are answered. Capture the panel showing **Lab complete**, your name, points earned, tickets solved, active lab time, and finish timestamp. Use **Win + Shift + S** on Windows or **Shift + Command + 4** on Mac. Save the capture as an image and upload it to this assignment. For the screenshot, capture the score panel only.

### What the evidence measures

The screenshot documents completion and the score earned in simulated help-desk tickets. The optional at-home worksheet offers four command exercises in the student's own shell. If you also want to grade hands-on competency, ask for the downloaded worksheet or a brief demonstration of one command, its result, and the resulting troubleshooting decision. Students can describe findings without submitting home IP addresses or device identifiers.

The timer measures approximate active time in the lab. It pauses when the tab is hidden or after about two minutes without interaction, resumes on activity and stops when the final ticket is solved. Closing the browser preserves the latest saved sample when storage is available. Embedded and standalone sessions can have separate browser storage, so students should finish and capture the score in the same context where they started.

## Build similar labs

1. Define the skill and decide what evidence counts. A completed screenshot works for participation. A live observation with a justified next step helps assess practical competence.
2. Write each ticket as a user symptom, tool choice, sample output, diagnosis and explanation. Give plausible incorrect choices that expose misunderstandings. Make each scenario answerable with the evidence supplied.
3. Keep the content easy to edit. In `index.html`, edit the `cases` array for tickets and `homeTasks` for live practice. If you change the number of tickets, update the introductory instructions, progress element maximum, and the per-ticket hints alongside the data. Use a new storage key for incompatible revisions.
4. Before publishing, test both command paths, scoring, reload and resume, screenshot readability, narrow screens, keyboard controls, and Student View. Keep simulated addresses and sample names in the public repository.

### Reuse the prompt

Combine [Reusable-Educational-App-Prompt.md](Reusable-Educational-App-Prompt.md) with [TCPIP-Challenge-Lab-Prompt-Addendum.md](TCPIP-Challenge-Lab-Prompt-Addendum.md).

## Version 3 feedback

Correct answers receive a ticket-specific coworker comment. The active session and screenshot report both show encouragement alongside the solved count. Version 2 saved progress is compatible.

## Version 2 scoring and saved progress

Existing correct answers count as 2 points each. Questions marked incorrect in version 1 are available to retry. A version 1 session with misses resumes as in progress until those tickets are solved.

## Command references

- [Microsoft ipconfig reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)
- [Microsoft ping reference](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ping)
- [Apple DHCP lease renewal](https://support.apple.com/en-us/guide/mac-help/mchlp1545/mac)
- On macOS, see `man ifconfig`, `man ping`, `man ping6`, `man traceroute`, `man arp`, `man dig` and `man scutil` for the installed command syntax.

## Version 4 celebrations

Silent fireworks play at each multiple of three consecutive first-try solutions and when the lab is completed. A wrong answer resets the streak. A correct retry still earns the usual points. The streak is saved across reloads, and existing sessions start tracking from zero when opening version 4. Students who prefer reduced motion receive a static banner.

## Version 5 finish timestamp

The completion panel shows the recorded finish date, time to the second, and the browser’s local time zone. Reopening a completed attempt keeps its original finish time.

## Linux command path

Select Linux before starting or cycle platforms in the lab. All 12 tickets, the Study Guide, and the at-home exercises include Linux examples. The DHCP release and request examples assume an ISC dhclient-managed lab interface and run as simulations. Linux students can use their desktop screenshot tool for the Canvas upload.
