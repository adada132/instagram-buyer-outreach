# instagram-buyer-outreach

A Claude skill that finds people on Instagram who are already asking to buy — "link?", "how much?", "where can I get this?" — and drafts friendly replies that point them to your Shopify store.

Built for small dropshipping / e-commerce sellers who sell through Reels.

## What it does
- Reads comments on your own Reels in your browser (Claude in Chrome), no paid API needed. vidIQ is optional.
- Searches hashtags for similar product Reels and reads their comments too.
- Sorts comments by buying intent (high / medium / skip).
- Writes short English reply and DM drafts with your product link.
- Optionally posts public replies for you, but **only the exact text you approve**, max 5 per run, 60s apart, and it stops at any Instagram warning.

## What it won't do
- Send DMs for you, or cold-message people who never showed interest.
- Like, follow, or collect personal info.

This keeps your account away from Instagram's spam limits.

## Install
1. Download `SKILL.md`.
2. In Claude, add it as a skill (Settings → Skills), or put it in your skills folder.
3. Say "find people who might buy" or run `/instagram-buyer-outreach`.

You need: an Instagram business/creator account, and Claude in Chrome (or the Claude desktop app's browser) signed in to Instagram. A Shopify connector is optional for product links.

## Note
The skill instructions are written in Korean; Claude follows them in any language and the drafted replies are in English.

## License
MIT
