---
name: rankorg
description: "Run an SEO blog with the RankOrg MCP server. Read the blog's business profile and topical map, research keywords, plan, write, edit, schedule and publish posts, merge duplicate posts, and report Google Search Console and reader numbers. Use whenever RankOrg, rankorg.com, the user's RankOrg blog, its posts, topics, keyword research or publishing calendar come up, or when the user wants a free topical content map for any website."
license: MIT
metadata:
  author: RankOrg
  short-description: Research, write, schedule and publish SEO blog posts with RankOrg
---

# RankOrg

RankOrg finds the searches a website can win, writes and schedules posts for them, and
publishes them on a hosted blog that Google can index. The `rankorg` MCP server bundled
with this plugin (`https://rankorg.com/api/mcp`) acts as the signed-in member of one
RankOrg workspace, with that member's role. Full reference:
[rankorg.com/docs/mcp](https://rankorg.com/docs/mcp).

## Before you act

1. **Know the blog first.** Call `getSiteContext` once per session. It returns the
   business profile, the plan, the posts left this month, whether new paid work can run
   and what the user's role allows. When the workspace has several blogs, call
   `listSites` and pass `site` (slug, address or id) on every later call.
2. **Never guess ids.** Post ids come from `listContent`. Search and topic ids come from
   `getTopicalMap` or from the answer of `addSearches`.
3. **Read before you write.** Call `getContent` before `updateContent`: `content`
   replaces the whole HTML body. Call `previewArticle` before publishing.
4. **Confirm before anything public or paid.** Write tools change posts, the calendar or
   the live blog, or spend from the plan. Say what you are about to do and get a clear
   yes first. This always applies to `publishContent`, `mergeContent`, `unmergeContent`,
   `updateContent` on a live post, `researchKeywords` (paid research) and
   `generateArticle` (uses one post from the month's balance).
5. **Do not ask for research twice.** After `researchKeywords` or `addSearches`, follow
   progress with `getResearchStatus`. The searches show in `getTopicalMap` when it is
   done.
6. **Dates are `YYYY-MM-DD`** in the blog's time zone.

## Choosing a tool

| You want to | Use |
|---|---|
| See which blogs the workspace has | `listSites` |
| Learn the business, plan, posts left and your role | `getSiteContext` |
| List posts: waiting, scheduled, live, failed, today | `listContent` (`filter`, `query`, `page`) |
| Read one post in full | `getContent` |
| See a post as readers will | `previewArticle` |
| See topics, searches, difficulty and what has no post yet | `getTopicalMap` (`topic`, `only`, `page`) |
| Check what is live, what is next and what needs the owner | `getPublishStatus` |
| Report Google clicks, impressions, CTR and position | `getSearchPerformance` (`days`, up to 90) |
| Report page views, visitors and call-to-action clicks | `getBlogMetrics` (`days`, `post`) |
| Follow research that is running | `getResearchStatus` |
| Have new topics researched (paid) | `researchKeywords` (`topic` or `topics`, up to 5) |
| Add searches the user already knows (free) | `addSearches` (`topic`, `searches`) |
| Put a post on the calendar for RankOrg to write | `planPost` (`title`, optional `search`, `date`, `outline`, `evidence`) |
| Have a planned post written now | `generateArticle` (`post` or `search`) |
| Add a post the user already wrote | `createPost` (`title`, `content` as HTML) |
| Edit a title, description, body or address | `updateContent` |
| Publish now, or approve for its scheduled day | `publishContent` (`when: now` or `on_schedule`) |
| Move, skip or restore a scheduled post | `rescheduleContent` (`action`, `newDate`) |
| Fold duplicate live posts into one with 301 redirects | `mergeContent`, undo with `unmergeContent` |
| Map the content of any website (competitors, prospects) | `generateContentMap` (`url`) |

## Common jobs

- **Weekly check.** `getSiteContext`, then `listContent` with `filter: waiting` and
  `filter: scheduled`, then `getPublishStatus`. Report what needs the owner first.
- **Research and plan.** `getTopicalMap` with `only: no_post` to find searches the blog
  can win and has not answered. Offer `planPost` for the best ones. Use
  `researchKeywords` only when the user wants new topics and agrees to the paid research.
- **Write and publish.** `generateArticle` for a planned post, `previewArticle` to show
  it, then `publishContent` once the user says yes.
- **Edit a post.** `getContent`, change the HTML, send the full body back with
  `updateContent`. A post's address can change only before it has ever been live.
- **Performance report.** `getSearchPerformance` and `getBlogMetrics` for the same
  number of days. If Search Console is not connected, the tool says so: pass that on.
- **Clean up duplicates.** Find overlapping live posts with `listContent`, ask which one
  to keep, then `mergeContent`.
- **Competitor or prospect research.** `generateContentMap` with the site's URL. A new
  site takes about a minute. When the answer has status `pending`, call it again with
  the same URL.

## Roles, plans and limits

- Any member can run the read tools. An editor can approve a waiting post
  (`publishContent` with `when: on_schedule`). Other write tools need an admin or owner.
- Tools that publish or cost money need an active plan. Without one they answer with a
  link to Plan & billing and change nothing. Give the user that link and do not retry.
- `generateContentMap` is free for every member: up to 3 new sites a day.
- Each connection may make 120 requests a minute, a workspace 600. On HTTP 429 wait for
  `Retry-After` and do not loop.

## Connecting

The server uses OAuth sign-in: on first use the user logs in to RankOrg, picks the
workspace and approves. Clients without OAuth send an organisation API key
(Settings, API keys in RankOrg) as `Authorization: Bearer rko_...`. A key in the URL is
not accepted. Never print or store the user's key.
