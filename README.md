<p align="center">
  <a href="https://langmail.me/?ref=skills">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/langmail/.github/main/assets/wordmark-dark.svg">
      <img alt="Langmail" src="https://raw.githubusercontent.com/langmail/.github/main/assets/wordmark-light.svg" width="120">
    </picture>
  </a>
</p>

<h1 align="center">skills</h1>

<p align="center">
  <b>Agent skills for handling email and calendar in Langmail.</b><br>
  The <code>langmail</code> skill tells an agent to mark mail as read or starred by importance, archive finished to-dos, add invitations the user attends to the calendar and point out attendees who have not answered.
  It works in Claude Code, Codex, Gemini CLI and other agents that load skills, with your Langmail account connected.
</p>

<p align="center">
  <a href="https://github.com/langmail/skills/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/langmail/skills?style=flat-square"></a>
</p>

<p align="center">
  <a href="https://discord.gg/CabhN3xuyk"><img alt="Join us on Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<p align="center">
  <a href="#installation">Install</a> ·
  <a href="#available-skills">Skills</a> ·
  <a href="https://docs.langmail.me">Docs</a> ·
  <a href="https://langmail.me/?ref=skills">Hosted version</a>
</p>

```bash
npx skills add langmail/skills --skill langmail
```

## Installation

```bash
npx skills add langmail/skills --skill SKILLNAME
```

## Available Skills

### langmail

Rules for working with emails, calendar appointments, and contacts in a langmail environment: marks emails as read or starred by importance, archives finished todos, adds invitations to the calendar, and flags attendees who haven't answered.

```bash
npx skills add langmail/skills --skill langmail
```

Or in Claude Code:

```
/plugin install langmail --marketplace langmail/skills
```
