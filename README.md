# Phishing Awareness Simulation (Gophish + MailHog)

A controlled phishing simulation built in an isolated home lab to
understand how phishing attacks work from the attacker's side, and
how to recognize and defend against them.

> ⚠️ **Disclaimer:** This project was built entirely in a local,
> isolated lab environment. No real people were targeted, no emails
> left the local machine, and all recipients are fictional
> (`@local.test` addresses). This project is for educational
> purposes only.

## Goal
The goal was to learn how a phishing campaign is built end to end —
including the email, landing page, and tracking — and to document
the warning signs and defenses from a security awareness
perspective.

## Tools used
- **Gophish** — phishing campaign framework
- **MailHog** — local email catcher (emails never leave the machine)
- **Kali Linux** — running both tools in Docker

## What I did
I set up Gophish and MailHog in Docker on Kali Linux, then created a
sending profile connecting Gophish to MailHog. After that, I built a
phishing email template with a fake "security test" subject, and
made a landing page that reveals the test and explains the risk. I
also created a group of fictional recipients and launched the
campaign while tracking results through the Gophish dashboard.

## Red flags a real recipient should notice
- Urgent, security-themed subject lines meant to prompt a quick click
- Generic greetings instead of a personal name
- A link whose destination isn't visible before clicking
- Pressure to act right away instead of verifying through another
  channel

## How organizations defend against this
- Email authentication: SPF, DKIM, DMARC
- Email filtering and attachment/link scanning
- Regular phishing-awareness training and simulated campaigns (like
  this one)
- Encouraging a "verify before you click" culture

## What I learned
I think I get how Gophish works now. The clipboard, HSTS, and HTTPS
parts of getting the landing page to load correctly were a real
challenge, and troubleshooting that taught me more about how
browsers and local servers handle secure connections than the
phishing simulation itself did. Next time, I'd set up the landing
page server differently from the start to avoid that issue.

## Full report
See [Raporti.pdf](Raporti.pdf) for the complete write-up with
screenshots.
