# Discord Moderator Handover

Turns rough shift notes into a clear handover for the next moderator on duty.

A skill for Claude. It works with pasted or exported text, so no bot is required.

**Created by [infamouskun](https://linktr.ee/infamouskun)**

## Features

- Puts urgent items first, each with a next step
- Tracks promises made to members
- Separates finished actions from planned ones

## Install

### Claude on the web or desktop

1. Download [discord-mod-handover.zip](discord-mod-handover.zip) from this repository. Do not unzip it.
2. In Claude, open **Plugins › Add › Upload plugin** and choose the file. Some organizations show **Customize › Skills** instead.
3. Turn the skill on.

### Claude Code

Unzip `discord-mod-handover.zip` into `~/.claude/skills/`.

## What's new in 1.1.0

- Reads text copied from Discord correctly, including grouped messages, server tags and edits
- Marks exposed bot tokens and safety risks as urgent, and protects younger members' details
- Output fits Discord: no tables, and long text is split at the 2,000-character limit

## Try it

> Turn my notes into a handover for the next mod.

Then paste the messages, notes or rules you want Claude to work from.

## Responsible use

- Post handovers only in a staff channel, and never include passwords or bot tokens.
- Share only messages you are allowed to share, and remove private details first.

This is an independent project. It is not affiliated with or endorsed by Discord or Anthropic.

## Links

More from the creator: [linktr.ee/infamouskun](https://linktr.ee/infamouskun)
