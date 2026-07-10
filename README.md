# 🎣 Phishing Awareness Analysis

A hands-on security analysis project examining 4 real emails pulled directly from a personal Gmail spam folder — identifying which were genuine phishing attempts and which were legitimate (but unwanted) marketing email.

> Project 3 of my Cybersecurity Internship at Decode Labs 🚀

## 🎯 Goal

To analyze real-world sample emails and identify phishing attempts by examining sender legitimacy, suspicious links, red flags, and social engineering tactics — then clearly explain *why* each email is or isn't a threat.

## 🧠 Methodology

Each of the 4 emails was evaluated against a consistent set of criteria:
- ✅ Sender domain legitimacy (verified vs. spoofed/free-email)
- ✅ Presence of urgency or emotional manipulation
- ✅ Requests for credentials, payment, or sensitive data
- ✅ Suspicious links or attachments
- ✅ Presence of a genuine unsubscribe mechanism

No links were clicked and no attachments were opened at any point — analysis was done purely through visual inspection of headers, sender addresses, and content.

## 📊 Results

| # | Email Subject | Sender | Verdict |
|---|---|---|---|
| 1 | Cyber Security Internship Offer Letter | archtechnologies.pk@gmail.com | 🔴 **Phishing** |
| 2 | The market has new trends, these changes are worth a look | noreply@email.alibaba.com | 🟢 Legitimate Spam |
| 3 | We've missed you ❤️ | noreply@member.alibaba.com | 🟢 Legitimate Spam |
| 4 | AIMode is live — find products, compare suppliers | noreply@email.alibaba.com | 🟢 Legitimate Spam |

## 🔑 Key Learnings

- **Not everything in a spam folder is phishing.** Gmail's spam filter also catches high-volume legitimate marketing email — correctly telling the two apart is itself a core triage skill.
- **Sender domain verification is the strongest first check.** A mismatched or free-email-provider sender (e.g. Gmail used for a supposed company communication) is a stronger red flag than wording alone.
- **Real phishing attempts stack multiple weak signals** — unsolicited context, urgency, a suspicious attachment, vague sender details — rather than relying on just one.
- **A working, genuine unsubscribe link is a fairly reliable signal of legitimacy**, since phishing operators have no incentive to let victims opt out.

## 🛠️ Skills Demonstrated

Threat analysis & triage, awareness of social engineering and common cyberattack patterns, sender/domain verification, and structured security thinking applied to real, unfiltered email data.

## 📄 Full Report

See [`Phishing_Awareness_Analysis.pdf`](./Phishing_Awareness_Analysis.pdf) for the complete detailed breakdown of all 4 emails, including red flags identified and reasoning for each verdict.

---
👤 Built by [Muhammad Rayan](https://github.com/rayan-407)
