# Project Addendum — TCP/IP Challenge Lab v7

Paste this addendum after the [Reusable Educational App Prompt](Reusable-Educational-App-Prompt.md). The base prompt applies to other classroom apps, while this addendum records the TCP/IP lab requirements developed through the original request and subsequent revisions.

> **App, audience, and persona.** Build **TCP/IP Challenge Lab** for introductory networking and cybersecurity students at Moorpark College. Use **Student Intern Engineer @ Moorpark College** as the lab guide's voice and attribution. Use the supplied *Using TCP_IP Tools in Windows* handout and the current HTML as source material.
>
> **Learning objective.** Put students in the role of a help-desk technician. For each ticket, have them choose a diagnostic tool, interpret the output, identify the likely fault domain, and choose a reasonable next step. Teach when to use a command, what its output tells you, and how it narrows the problem.
>
> **Activities and tools.** Create 12 realistic help-desk tickets with Windows, macOS, and Linux command examples and simulated output. Cover host and interface configuration, `ipconfig /all`, DHCP release and renewal, ARP, common ping options, IPv4 and IPv6, DNS lookups and CNAMEs, traceroute, routing tables, TCP port checks, listening sockets, and HTTPS. Require students to inspect at least one diagnostic output before answering. Include a detailed **Study Guide** and four optional at-home exercises with downloadable observation notes. Keep DHCP release in the simulator.
>
> **Scoring and immediate retries.** Award **2 points per solved ticket**, up to **24 points**. On a miss, show a diagnostic hint, leave the output visible, and offer an immediate full-credit retry. Award credit once per ticket. After a correct answer, show the worked solution and explain the fault domain. Complete the lab after all 12 tickets are solved.
>
> **Encouragement and celebrations.** Give varied coworker-style feedback after correct answers, such as “What a great solution!” or “Your coworkers are glad you're helping out.” Append an encouraging sentence directly after the tickets-solved count in both the active lab and the completion report. Trigger silent fireworks at each multiple of three consecutive first-try solutions and a larger celebration at completion. A wrong answer resets the streak. A correct retry still earns both points. Save the streak across reloads, avoid replaying completed celebrations, and show a static banner for reduced-motion users.
>
> **Progress, time, and Canvas evidence.** Ask students to enter the name they use in Canvas. Save progress, worksheet notes, streak, and approximate active time locally where browser storage is available. Pause timing when the tab is hidden or idle and stop when the final ticket is solved. Show **Lab complete**, student name, score out of 24, tickets solved with encouragement, and active time in one screenshot-ready panel. Include the finish date, time to the second, and local time zone. Preserve the original finish timestamp when a completed attempt is reopened. Students upload a screenshot of the panel to Canvas.
>
> **Delivery and verification.** Return standalone HTML that runs locally, a GitHub Pages-ready ZIP, and instructor setup instructions for Canvas. Verify all three OS paths, immediate retries, single credit per ticket, streak resets, saved progress, and the timestamp after reopening. Check the Canvas embed in Student View when available. When revising the lab, preserve compatible saved progress and the current deployment URL.

## Next revision

Attach the current HTML, paste the reusable prompt and this addendum, then add a short section describing only the requested changes.

> **Changes for v8:** [Describe exactly what students or instructors should be able to do.]

**Linux command path.** Include iproute2, iputils, DNS, route tracing, socket, and HTTPS examples. Explain distribution and network manager differences in the Study Guide. Include Linux commands in each at-home exercise and desktop screenshot guidance for Canvas.
