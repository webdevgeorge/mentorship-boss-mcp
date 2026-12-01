# Mentorship Boss MCP server: Instagram & YouTube for Claude and ChatGPT

[![MCP Badge](https://lobehub.com/badge/mcp/webdevgeorge-mentorship-boss-mcp)](https://lobehub.com/mcp/webdevgeorge-mentorship-boss-mcp)

A hosted **Instagram and YouTube MCP server**. Add one address to Claude or ChatGPT, sign in with Instagram or Google, and run your accounts by asking. You can post and schedule Reels, Stories and YouTube Shorts, set up comment-to-DM, answer DMs, and see which posts brought leads.

It runs on Meta's and Google's official APIs. There's nothing to install and no API key.

```
https://mcp.mentorshipboss.com
```

- **Transport:** remote, streamable HTTP
- **Auth:** OAuth (dynamic client registration). Instagram connects through Meta's own login and YouTube through Google's own sign-in.
- **Official MCP Registry:** `com.mentorshipboss/mentorship-boss`
- **Website:** [mentorshipboss.com/social-media-mcp](https://www.mentorshipboss.com/social-media-mcp)

> This repository holds the listing (this README and `server.json`). The server itself is hosted, and its source is not public.

## Add it

**ChatGPT:** Mentorship Boss is in ChatGPT's plugin directory. Install it there and sign in. It works in the ChatGPT phone app too.

**Claude:** add a custom connector under **Customize → Connectors** and paste `https://mcp.mentorshipboss.com`. Claude's Free plan allows one custom connector.

Then say **"connect my Instagram"** or **"connect my YouTube"**. You get the platform's own login link.

**Other MCP clients:** any client that supports a remote MCP server with OAuth can try the same address. We support Claude and ChatGPT and haven't tested others.

## What you can ask

| You type | What happens |
|---|---|
| "Post this Reel tomorrow at 9am with a caption about my free guide." | It writes the caption, books the post on your calendar and posts it at 9. |
| "Post this video to Instagram and YouTube on Friday at noon." | It books the video for both, with a YouTube title written from your caption. |
| "When someone comments GUIDE, DM them the link and ask for their email." | You see the rule and the DM first. It goes live when you say yes. |
| "Which of my posts brought leads this month?" | Views, comments, DMs sent and leads, post by post. |
| "Who's waiting for a reply in my DMs?" | Your unread DMs, and whether Instagram still lets you reply to each one. |

## What it does

**Post and schedule (Instagram and YouTube)**
- Instagram: Reels, photos, carousels of up to ten, and Stories, now or at a time you pick, with a cover for Reels.
- YouTube: videos and Shorts with a title, description and cover. YouTube decides from the file: a vertical or square video up to three minutes long is a Short.
- Everything sits on one calendar, where you can move or cancel it.
- Tools: `publish_post`, `publish_video`, `schedule_post`, `schedule_video`, `list_scheduled_posts`, `reschedule_post`, `cancel_scheduled_post`

**Comment-to-DM (Instagram)**
- Someone comments a word, and they get a public reply and a DM with your link.
- You can require a follow, an email or a phone number first.
- Every new rule comes back as a preview before it's saved.
- Tools: `plan_dm_automation_change`, `apply_dm_automation_change`, `list_dm_automations`

**DM inbox (Instagram)**
- Unread conversations in one list.
- Your assistant drafts a reply, you approve the exact words, and it sends.
- Tools: `list_inbox`, `get_social_conversation`, `reply_to_dm`

**Results**
- Per post and per rule: views, comments, DMs, leads and booked calls, plus follower growth.
- Tool: `get_social_stats`

**After the DM**
- The email it collects goes into follow-up emails and texts.
- Calls get booked on a calendar that syncs with Google Calendar.
- Tools: `plan_social_sequence_change`, `list_social_leads`, `book_appointment`

**Make a video**
- Motion-graphic videos from a script. You see each one before anything is posted, and they use credits.
- Tools: `make_motion_video`, `video_status`

## What it doesn't do

- **Instagram account type:** it needs a professional account (Business or Creator). A personal account can switch for free in the Instagram app.
- **Meta's messaging rules:** it can't get around them. There's one private reply per comment, within seven days of it, and more messages only after the person replies.
- **YouTube:** it posts and schedules only. It doesn't read YouTube analytics, reply to YouTube comments, or edit or delete videos already on YouTube. It doesn't download videos or fetch transcripts either.
- **Other platforms:** no TikTok, X, LinkedIn, Threads or Pinterest.
- **Scraping:** it doesn't scrape other people's profiles or hashtags. It only works in the accounts you connect.

## Pricing

| Plan | Price | Includes |
|---|---|---|
| **Free** | $0, no card | Instagram and YouTube posting, 1 live comment-to-DM automation, follow-ups, 250 leads, and 150 video credits a month |
| **Starter** | $97 a month | No limits on automations or leads |

Details: [mentorshipboss.com/pricing](https://www.mentorshipboss.com/pricing)

## More

- [Instagram MCP server](https://www.mentorshipboss.com/instagram-mcp)
- [YouTube MCP server](https://www.mentorshipboss.com/youtube-mcp)
- [Social media MCP server](https://www.mentorshipboss.com/social-media-mcp)
- [Guide: using Instagram from Claude and ChatGPT](https://www.mentorshipboss.com/blog/instagram-mcp-claude-chatgpt)

Questions or problems: open an issue here, or write to hello@mentorshipboss.com.
