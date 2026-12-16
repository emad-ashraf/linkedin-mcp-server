# MCP Server for LinkedIn

<!-- mcp-name: io.github.stickerdaniel/linkedin-mcp-server -->

<p align="left">
  <a href="https://pypi.org/project/mcp-server-linkedin/" target="_blank"><img src="https://img.shields.io/pypi/v/mcp-server-linkedin?color=blue" alt="PyPI"></a>
  <a href="https://github.com/stickerdaniel/linkedin-mcp-server/actions/workflows/ci.yml" target="_blank"><img src="https://github.com/stickerdaniel/linkedin-mcp-server/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI Status"></a>
  <a href="https://github.com/stickerdaniel/linkedin-mcp-server/actions/workflows/release.yml" target="_blank"><img src="https://github.com/stickerdaniel/linkedin-mcp-server/actions/workflows/release.yml/badge.svg?branch=main" alt="Release"></a>
  <a href="https://github.com/stickerdaniel/linkedin-mcp-server/blob/main/LICENSE" target="_blank"><img src="https://img.shields.io/badge/License-Apache%202.0-%233fb950?labelColor=32383f" alt="License"></a>
</p>

> **Disclaimer:** This is an independent, community project. It is not affiliated with, authorized by, endorsed by, or sponsored by LinkedIn Corporation or Microsoft. "LinkedIn" is a registered trademark of LinkedIn Corporation and is used here only descriptively to identify the third-party service this software interoperates with.

An MCP server that lets AI assistants like Claude read LinkedIn data through your own logged-in browser session. Access profiles and companies, search for jobs, or get job details.

## Sponsor

<p align="center">
  <a href="https://golink.onl/unipile-banner" target="_blank">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github.com/user-attachments/assets/c2e7f3b4-6812-4f28-8728-10f882a44e0e">
      <img src="https://github.com/user-attachments/assets/89ab8932-ae79-41c2-8416-a699e924218b" alt="Unipile, one API for every LinkedIn feature" width="100%">
    </picture>
  </a>
</p>

This MCP server is **free** and **open source**, supported by [**Unipile**](https://golink.onl/unipile-link). It runs locally with your own browser session. Unipile is the fully managed cloud alternative: a hosted LinkedIn API for Classic, Sales Navigator, and Recruiter that handles auth, sessions, and infrastructure for you. [Try it free for 7 days →](https://golink.onl/unipile-free-trial)

---

<a id="installation-methods"></a>

## Installation Methods - MCP Server for LinkedIn

[![uvx](https://img.shields.io/badge/uvx-Quick_Install-de5fe9?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDEiIGhlaWdodD0iNDEiIHZpZXdCb3g9IjAgMCA0MSA0MSIgZmlsbD0ibm9uZSIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj4KPHBhdGggZD0iTS01LjI4NjE5ZS0wNiAwLjE2ODYyOUwwLjA4NDMwOTggMjAuMTY4NUwwLjE1MTc2MiAzNi4xNjgzQzAuMTYxMDc1IDM4LjM3NzQgMS45NTk0NyA0MC4xNjA3IDQuMTY4NTkgNDAuMTUxNEwyMC4xNjg0IDQwLjA4NEwzMC4xNjg0IDQwLjA0MThMMzEuMTg1MiA0MC4wMzc1QzMzLjM4NzcgNDAuMDI4MiAzNS4xNjgzIDM4LjIwMjYgMzUuMTY4MyAzNlYzNkwzNy4wMDAzIDM2TDM3LjAwMDMgMzkuOTk5Mkw0MC4xNjgzIDM5Ljk5OTZMMzkuOTk5NiAtOS45NDY1M2UtMDdMMjEuNTk5OCAwLjA3NzU2ODlMMjEuNjc3NCAxNi4wMTg1TDIxLjY3NzQgMjUuOTk5OEwyMC4wNzc0IDI1Ljk5OThMMTguMzk5OCAyNS45OTk4TDE4LjQ3NzQgMTYuMDMyTDE4LjM5OTggMC4wOTEwNTkzTC01LjI4NjE5ZS0wNiAwLjE2ODYyOVoiIGZpbGw9IiNERTVGRTkiLz4KPC9zdmc+Cg==)](#-uvx-setup-recommended---universal)
[![Install MCP Bundle](https://img.shields.io/badge/Claude_Desktop_MCPB-d97757?style=for-the-badge&logo=anthropic)](#-claude-desktop-mcp-bundle-formerly-dxt)
[![Codex Plugin](https://img.shields.io/badge/Codex-Plugin-24292f?style=for-the-badge&logo=openai&logoColor=white)](#-codex-plugin)
[![Docker](https://img.shields.io/badge/Docker-Universal_MCP-008fe2?style=for-the-badge&logo=docker&logoColor=008fe2)](#-docker-setup)
[![Development](https://img.shields.io/badge/Development-Local-ffdc53?style=for-the-badge&logo=python&logoColor=ffdc53)](#-local-setup-develop--contribute)

> [!IMPORTANT]
> Local Python installations require ARM64 (Apple silicon) on macOS and 64-bit Windows.
> `cryptography` 49 and later no longer publish Intel macOS or 32-bit Windows wheels.
> The "Universal" labels describe client and setup compatibility, not CPU architecture.
> Docker images remain supported on Linux AMD64 and ARM64.

| Tool | Description |
|------|-------------|
| `get_person_profile` | Get profile info with explicit section selection (experience, education, interests, honors, volunteering, languages, certifications, skills, projects, contact_info, posts). Returns `public_profile_url` from the loaded public profile; opaque member IDs also require a matching top-card member URN. |
| `get_my_profile` | Get the authenticated user's own LinkedIn profile (same sections as get_person_profile) |
| `connect_with_person` | Send a connection request or accept an incoming one, with optional note |
| `withdraw_invitations` | Withdraw pending sent invitations older than `older_than_days` (default 30; age read from "Sent 3 weeks ago" text; unreadable ages are never withdrawn). Supports `exclude_usernames`, `max_withdrawals` (1-50, default 20) and `dry_run` (default true: lists what would be withdrawn and withdraws nothing; it still scrolls the list to load every invitation). Counts toward the hourly cap, is refused outside working hours, always returns `rows_seen` (invitations read from the page; `stopped_reason` `no_rows_found` when there are none, so an empty result is never ambiguous), and returns a partial result with `stopped_reason` on a cooldown, the cap or the call deadline |
| `get_sidebar_profiles` | Extract profile URLs from sidebar recommendation sections ("More profiles for you", "Explore premium profiles", "People you may know") on a profile page |
| `get_inbox` | List recent conversations without changing their read/unread state |
| `get_conversation` | Read a conversation by username or thread ID without marking it read |
| `search_conversations` | Search messages by keyword without changing read/unread state |
| `send_message` | Compose/send a new message to a LinkedIn user (requires confirmation; profile-based targeting may open a separate DM instead of replying in an existing thread — use `reply_to_conversation` for that) |
| `reply_to_conversation` | Reply inside an existing thread by thread ID, InMail included (requires confirmation; verifies the thread and its composer first and never clicks quick-reply buttons) |
| `get_company_profile` | Extract company information with explicit section selection (posts, jobs); about-section references may include a `company_urn` entry carrying the numeric id used by LinkedIn's people-search `currentCompany` URL facet |
| `get_company_posts` | Get recent posts from a company's LinkedIn feed, with optional `max_scrolls` (1-50, default 10) to read further back |
| `search_companies` | Search for companies by keywords and/or Clay-style facets: `industry` (LinkedIn numeric id, or a known name such as "Software Development"), `size` (headcount bucket like `51-200` or facet letter `A`-`I`), `hq_location` (country/city, resolved like `search_people`'s location) and `has_jobs`, with `max_pages` pagination (1-10, 10 companies per page). Facets narrow at search time, so `enrich_companies` only pays for the shortlist. The `industry` and `size` parameter names/values are unverified against live LinkedIn; a wrong name is ignored, so cross-check results. Returns `companies` rows (`name`, `industry`, `location`, `tagline`, `followers`, `url`) parsed from the page text plus `result_count`, alongside the raw text |
| `get_company_employees` | List employees at a company from the /people/ page, with optional keyword filter |
| `list_recent_connections` | Your 1st-degree connections made on or after `since` (YYYY-MM-DD) or in the last `days`, newest first, from LinkedIn's own connections page ("Recently added"): `name`, `headline`, `profileId` (the id `invite_to_follow_page` takes), `publicIdentifier`, `profileUrl` and `connectedOn`. LinkedIn shows only "Connected on <date>", so `connectedOn` is a day (`connectedOnPrecision: "day"`) and `connectedText` keeps the raw text; the date is read in en-US only. One page load plus one per further 10 connections, stopping at the first one older than `since`; `limit` 1-500, default 100. Read-only |
| `list_page_follow_candidates` | For a company page you administer: the 1st-degree connections its "Invite to follow" dialog offers (`profileId`, name, headline, profile URL, `invitable`) and the page's monthly invitation credits. Optional `keywords` (the dialog's name search) and `limit` (1-200, default 20). Read-only; any other page is reported as not administered |
| `invite_to_follow_page` | Invite exactly the `people` passed (1-20, as a `profileId`, profile URL or username, Sales Navigator lead id, URN or URL, or `urn:li:member` URN) to follow a page you administer; each is matched to the dialog by member id or public profile name, never by display name, and someone who is not a 1st-degree connection, already follows or was already invited is reported `not_invitable` for that person alone. `confirm_send` is required: false ticks and sends nothing and reports who would be invited and the credits it would use; when the credits cannot be read, a dry run returns `credits` null with `section_errors.credits` and `would_invite` is not limited by credits, while a send refuses with `credits_unavailable`. Stops at the page's remaining credits and at `PAGE_INVITES_MAX`; reports a status per person and never resends an invitation whose outcome is unknown |
| `search_jobs` | Search for jobs with keywords and location filters. The location is resolved to LinkedIn's geo id through its own location dropdown, once per place per server process; a place the dropdown does not know is sent as free text and reported under `section_errors.location` (`location_unresolved`). Returns `job_ids` plus `applied_location` (the place LinkedIn's heading says it searched, when a location was given), `total` (`{count, exact}`, the result count LinkedIn advertises; `exact` is false for a lower bound such as "500+"), `promoted_job_ids` (the subset of `job_ids` shown as promoted; present only when every page could be read) and `pagination` (`{pages_fetched, next_offset, reason}`: why paging stopped, one of `complete`, `max_pages`, `time_budget` or `no_new_ids`; absent when a failure stopped the search), alongside the raw text |
| `get_saved_jobs` | List the authenticated user's jobs at one job-tracker stage: `stage` is `saved` (default), `in_progress`, `applied` or `archived` |
| `search_people` | Search for people by keywords (Boolean `AND`/`OR`/`NOT`, quotes, parentheses) and/or Clay-style facets: `location`, `network` (1st/2nd/3rd), `current_company` and `past_company` (one or a list; name, `/company/` slug URL, or numeric URN), `title` (sent as `titleFreeText`, which LinkedIn's current results page ignores; put the title in `keywords` as a quoted phrase instead. Refused as the only criterion, since that would return an unfiltered list), `industry` (numeric id or a known name, same table as `search_companies`), `school` (numeric id only: people search -> All filters -> School, then read `schoolFilter=["<id>"]` from the URL), `first_name`, `last_name`, `profile_language` (ISO 639-1 codes), with `max_pages` pagination (1-10, 10 people per page). Only `current_company` and `first_name` are measured live; the `past_company`, `industry`, `school`, `last_name` and `profile_language` parameter names/values are unverified against live LinkedIn, and a wrong name is ignored, so cross-check results. Returns `people` rows (`name`, `degree`, `headline`, `location`, `snippet`, `url`) parsed from the page text plus `result_count`, alongside the raw text. Funnel: `search_companies` -> `enrich_companies(about=True)` -> `query_company_cache` -> `search_people(current_company=[...], keywords='"<title>"')` |
| `get_job_details` | Get detailed information about a specific job posting, plus `apply` (`{type, url?}`: `applied`, `closed`, `easy_apply`, `external` or `unknown`, read from the loaded posting without clicking; `url` is the employer's application link for external postings, never opened by the server) |
| `get_feed` | Get recent posts from the authenticated user's home feed |
| `search_posts` | Search posts/content globally by keyword (the "Posts" tab) with an optional recency filter (past-24h/past-week/past-month) and content-type filter (documents/images/videos/live_videos/job_posts), scrolling until `max_posts` results (1-50, default 10); author `/in/` references make it usable as a prospect list. Breaking change: `max_pages` was removed and replaced by `max_posts` (default 10) |
| `list_ad_accounts` | List the Campaign Manager ad accounts the member can open, including the personal boost account that boosted posts run in (marked `boost: true`). Read-only |
| `list_campaigns` | List an ad account's campaign groups (UI "Campaigns") and campaigns (UI "Ad sets") with status, objective and budgets. Read-only |
| `get_campaign` | Get one campaign (UI "Ad set") with its targeting, run schedule, campaign group and creatives (UI "Ads"). Read-only |
| `get_campaign_analytics` | Performance per campaign group, campaign or creative (`level`) for the period Campaign Manager shows, or for `start_date`/`end_date`, with optional `demographics` breakdowns. When Campaign Manager's table asks only for some entities (it follows its status filter), the rows cover those, `section_errors.analytics` is a `page_limit` saying how many were left out, and `uncovered` lists them (`{kind, id, name, status}`); drafts never run and are never counted as left out. Read-only |
| `search_targeting_entities` | Targeting values (job titles, industries, places, ...) Campaign Manager offers for a word on one campaign (UI "Ad set"), with the URN `update_campaign_targeting` takes and whether the value can be added. Read-only |
| `list_audiences` | An ad account's matched audiences (uploaded lists, retargeting) and saved audiences, with their status. Read-only |
| `list_sponsorable_posts` | The company posts a campaign's (UI "Ad set") content library offers: the post URN `add_post_to_campaign` takes, a short excerpt, content type, last change and whether it can be sponsored (with LinkedIn's reasons when not). Says when more posts exist than were read. Read-only |
| `update_campaign` | Change a campaign's (UI "Ad set") daily or lifetime budget amount, or its start and end dates. Never switches the budget or schedule type. `confirm_send` (default false: a dry run) |
| `set_campaign_status` | Pause an active campaign (UI "Ad set") or resume a paused one. Never launches a draft. `confirm_send` |
| `update_campaign_targeting` | Add (by URN from `search_targeting_entities`, as an include or an exclude) and remove targeting values on a campaign (UI "Ad set"). `confirm_send` |
| `create_campaign_draft` | Create a draft campaign (UI "Ad set") with an objective and a name in an existing campaign group (UI "Campaign"). Never creates a group. `confirm_send`, `political_ad` |
| `add_post_to_campaign` | Add a company page post (its share or ugcPost URN, as `list_sponsorable_posts` lists it, or its link) to a draft or paused campaign (UI "Ad set") as a creative (UI "Ad"). A feed activity id is refused: Campaign Manager doesn't link it to the post. `confirm_send` |
| `create_company_list_audience` | Upload a list of companies (name, and optionally website and LinkedIn page) as a matched audience. Confirming accepts LinkedIn's Ads Agreement for the upload. `confirm_send` |
| `create_saved_audience` | Save a campaign's (UI "Ad set") targeting as a named saved audience (1 to 25 characters). `confirm_send` |
| `search_sales_navigator_accounts` | Search Sales Navigator accounts (companies) by keywords, industry (in or not in), headquarters location, headcount and headcount growth; one page of 25 per call (`page` 1 to 40). When Sales Navigator drops a filter to find anything, its near matches are not reported: the result is empty and `section_errors.accounts` names the dropped filter. Needs a Sales Navigator seat. Read-only |
| `search_sales_navigator_leads` | Search Sales Navigator leads (people) by keywords, title, seniority, current company (in or not in), location, company headquarters location (`company_hq_location`), industry (in or not in), connection degree (`network`), function, company headcount, years in the current role or at the current company, account lists and lead lists (in or not in); one page of 25 per call. Each lead carries its Sales Navigator `id`, a `profileUrl` link and its connection `degree`. Leads who opted out of third-party data sharing are left out and counted in `withheld`. When Sales Navigator drops a filter to find anyone, its near matches are not reported: the result is empty and `section_errors.leads` names the dropped filter. Lead rows carry no Open Profile flag (the search does not ask for one); the send tools read Open Profile themselves. Needs a Sales Navigator seat. Read-only |
| `get_sales_navigator_account` | One company's Sales Navigator account page: description, industry, website, headquarters, revenue range, headcount and headcount growth. Needs a Sales Navigator seat. Read-only |
| `list_sales_navigator_account_lists` | Every Sales Navigator account list of the member, with its size. Needs a Sales Navigator seat. Read-only |
| `get_sales_navigator_account_list` | One Sales Navigator account list and every company in it. Needs a Sales Navigator seat. Read-only |
| `list_sales_navigator_lead_lists` | Every Sales Navigator lead list of the member, with its size. Needs a Sales Navigator seat. Read-only |
| `get_sales_navigator_lead_list` | The leads of one Sales Navigator lead list, read as a lead search filtered to the list (up to 1,000), with the same lead records and ids as lead search. Needs a Sales Navigator seat. Read-only |
| `get_sales_navigator_inbox` | Recent Sales Navigator inbox conversations (1 to 1,000), in any inbox view: all, unread, sent, InMail awaiting response, accepted or declined, archived. Unread conversations stay unread. Needs a Sales Navigator seat. Read-only |
| `get_sales_navigator_conversation` | One Sales Navigator conversation by `thread_id`, or by `lead_id` (matched on the lead id only, never by name), with up to 40 of its newest messages. Unread stays unread. Needs a Sales Navigator seat. Read-only |
| `search_sales_navigator_conversations` | Search Sales Navigator messages by keyword through the inbox's own search box (up to 50 conversations). Unread stays unread. Needs a Sales Navigator seat. Read-only |
| `send_sales_navigator_message` | Send a new Sales Navigator message to one lead by lead id, a connection (free) or not (an InMail: needs a `subject` and, unless the lead has an Open Profile, one InMail credit (a TeamLink colleague's cost is not yet confirmed, so it is treated as unknown), which needs `spend_inmail_credit` on top of `confirm_send`). A dry run types nothing and reports `delivery` (`kind`, `creditCost`, `creditsRemaining`; `creditCost` is null when the page does not show the cost). Needs a Sales Navigator seat |
| `reply_to_sales_navigator_conversation` | Reply inside an existing Sales Navigator conversation by its thread id (requires confirmation; verifies the conversation and its reply box first, and a dry run leaves an unread conversation unread; a reply in an InMail the lead has not accepted or answered also needs `spend_inmail_credit`). Needs a Sales Navigator seat |
| `create_sales_navigator_account_list` | Create a Sales Navigator account list, optionally with up to 25 accounts (the company ids account search returns). `confirm_send: false` is a dry run. Needs a Sales Navigator seat |
| `add_accounts_to_sales_navigator_list` | Add up to 25 accounts to one Sales Navigator account list in one request, with a status per account. `confirm_send: false` is a dry run. Needs a Sales Navigator seat |
| `delete_sales_navigator_account_list` | Delete one Sales Navigator account list by its id, only when its name is exactly `expected_name`. `confirm_send: false` is a dry run. Needs a Sales Navigator seat |
| `save_sales_navigator_search` | Save a lead or account search (`kind: "leads"` or `"accounts"`, the same filters as the matching search tool) under a name through Sales Navigator's own Save search, confirmed by reading it back. `confirm_send: false` is a dry run reporting the planned search URL and name. Counts against `sales_list_writes`. Needs a Sales Navigator seat |
| `start_enrichment_job` | Queue a resumable bulk profile-enrichment job from a list of usernames or profile URLs |
| `run_enrichment_bunch` | Visit the next few profiles in a job, paced with randomized delays, a rolling 24h action budget and working hours; returns when to call it again. A bunch that loses its browser relaunches it and retries once; a profile that never loaded is left pending and is not charged |
| `get_enrichment_status` | Progress and collected results for an enrichment job, or list all jobs |
| `enrich_companies` | Firmographics for a list of companies, cache-first and paced; one company-search reveals ~10 companies at once, all cached. With `about=true` each resolved company's About tab is read too (industry, headcount band, HQ, website, founded, company type, specialties) at one extra navigation per company. Cache TTLs are set in days via `COMPANY_FIRMOGRAPHICS_TTL_DAYS` (default 90) and `COMPANY_JOBS_TTL_DAYS` (default 14) |
| `enrich_company_deep` | Deep firmographics (About tab: industry, headcount band, HQ, website, founded, company type, specialties) plus live open roles for one company; cache-first, open roles on the shorter jobs TTL |
| `get_company_cache` | Read a cached company record (with per-half freshness), or list everything cached |
| `query_company_cache` | Filter cached companies by industry, headquarters, headcount band, hiring status, and founding year; pure disk read, no LinkedIn access |
| `close_session` | Close browser session and clean up resources |

<br/>
<br/>

### Structured messaging output

`get_conversation` preserves `url`, rendered `sections.conversation` and
`references.conversation`, and adds a `conversation` object:

```json
{
  "id": "2-example",
  "participants": [{"name": "Ada Lovelace", "profileUrl": "/in/ada/"}],
  "participantCoverage": {"status": "resolved", "sourceCount": 1, "unresolvedCount": 0},
  "messages": [{"id": "urn:li:msg_message:example", "sentAt": "2026-10-19T14:00:00.123+00:00", "body": "Hello", "sender": {"profileUrl": "/in/ada/"}}],
  "timestampSource": "deliveredAt_unix_ms",
  "history": {"scope": "bounded_thread", "exhaustion": "unknown", "stopReason": "short_batch", "pagesFetched": 1, "messageCount": 1, "pageSize": 20, "maxOlderPages": 3}
}
```

The ID comes from the verified conversation's thread URL. Participant fields
come only from its participant records; `sender` comes from the message's own
sender. `providerIdentity` is included when a participant record supplies a
provider URN. Message IDs are the first supplied nonblank `entityUrn`,
`backendUrn` or `messageUrn`, unchanged. Unknown fields are omitted; IDs are
never derived from message text. The message list may contain partial records,
and unsupported participant records remain empty objects (`{}`), preserving
the captured participant count without inventing identity.
`participantCoverage` reports `status` (`resolved`, `partial` or `unavailable`),
with `sourceCount` and `unresolvedCount` when the provider supplied a list.
Unresolved counts include unsupported records and name-only participants.
This describes the captured participant records; `partial`/`unavailable` cannot
establish a two-person conversation. Attachment
links and conversation titles do not establish membership. Only the provider's
message body becomes `body`; fallback event text remains in the rendered section.

`sentAt` represents LinkedIn's `deliveredAt` Unix milliseconds, converted to UTC
with millisecond precision. It does not infer the sender's local timezone or a
separate authoring time. Conversation references from passive inbox/search
payloads also include `last_activity_at` when a valid `lastActivityAt` is present,
using the same UTC representation.

History reports successful fetched batches (including an empty older batch),
returned message count, and the existing acquisition limits: one initial batch
and at most three older requests with `countBefore=20`. `pageSize` is the
older-request size and the threshold for considering history; it does not prove
that the initial provider batch contained 20 messages. `stopReason` is `short_batch`,
`empty_batch`, `history_template_unavailable`, `no_timestamp`, `no_progress`, or
`page_limit`. None proves provider history exhaustion: `exhaustion` remains
`unknown`, and these per-thread bounds establish no inbox population coverage.

A confirmed `send_message` (`status: "sent"` or `"sent_flattened"`) also returns `thread_id`: the
conversation the confirmation observed the message in, which `get_conversation`
accepts, or `null` when the page stayed on the compose route. Other results
carry no `thread_id`; `retry_safe` still decides whether a retry is safe.
Line breaks in a message are typed as real Shift+Enter key presses. After a send
is confirmed, the delivered text is compared with the message line by line. If
only the line breaks differ, the status is `sent_flattened`: `sent` is true,
`retry_safe` is false, and the message must not be sent again.
With LinkedIn's Press Enter to Send setting on, the composer has no Send button
and these tools never press plain Enter, so `send_message` and
`reply_to_conversation` answer `enter_to_send_enabled` (a dry run too) before
typing anything. Turn the setting off in LinkedIn messaging to send.
The reader never discovers history by opening a row. Automatic read-flag and
badge POSTs are blocked for the duration of inbox, conversation and search reads.
The two route handlers are registered once per page and reused across reads.
Read cleanup avoids interception reconfiguration against busy frames. Protection
remains latched for late request events until the existing writer verifies an
explicit compose target. A POST already observed while protected stays blocked
even if its route callback runs after that transition. GETs always fall through.
An interrupted registration is completed once without duplicate handlers; an
unsuccessful registration fails closed on that page.

### Campaign Manager

The Campaign Manager tools are named after LinkedIn's API entities, not its UI
labels, which changed in 2026: an API campaign group is a "Campaign" in the UI,
an API campaign is an "Ad set" and an API creative is an "Ad". Every entity in
a result carries `kind` and `uiLabel`, so both names are at hand.

The read tools only read. They take their data from the responses Campaign Manager
itself loads in your browser. The one request of their own is a repeat of
Campaign Manager's own analytics query with another date range or demographic
pivot, when you ask for one the page did not load; nothing else in it changes.
While a Campaign Manager read is active, the app's own writes are blocked: on
an ad account without an active campaign, Campaign Manager opens its campaign
setup page and creates a billing configuration by itself, and that request is
aborted. From that setup page the tools change the app's route once, in place,
to reach the list (charged as a page load); when that still shows no list, the
result says so under `section_errors` (`account_setup_redirect`).

Only the `MEMBER_JOB_FUNCTION` demographic was seen answering. The others
(`MEMBER_SENIORITY`, `MEMBER_INDUSTRY`, `MEMBER_COMPANY_SIZE`,
`MEMBER_COUNTRY_V2`) are unverified; one LinkedIn refuses is reported under
`section_errors` and does not fail the call.

### Campaign Manager writes

`update_campaign`, `set_campaign_status`, `update_campaign_targeting`,
`create_campaign_draft`, `add_post_to_campaign`,
`create_company_list_audience` and `create_saved_audience` change your ad
account. Call each with `confirm_send` false first: that dry run opens the
record, checks the change against it and returns the full planned change, and
sends nothing. Confirm only the change you approved.

They work through Campaign Manager's own page, as you would by hand, and send
no request of their own. While a write runs, every request the app makes is
inspected before it leaves the browser: reads pass, and a write passes only
when it is exactly the planned change. Anything else, such as an autosave of
another value or the app creating a billing configuration or a campaign group
by itself, is aborted and listed under `refused`. After saving, the tool reads
the record again and compares it with the plan, so `updated` (or `paused`,
`created`, ...) means LinkedIn answered and the record shows the change.

Every result carries `retry_safe`. It is true only when none of the app's
writes left the browser, so calling again cannot apply anything twice. When
it is false, check Campaign Manager before calling again.

No tool launches a campaign or touches billing: a draft is never set active,
and status changes are only active to paused and back.

On an ad set that targets the EU, Campaign Manager asks on saving whether its
ads are political (EU political advertising rules). That answer is a legal
declaration you make for the advertiser, so the tools never choose it: pass
`political_ad` true (the ads are political) or false (they are not) to
`update_campaign` or `update_campaign_targeting` only once you have decided.
Without it, a save that asks closes the question, sends nothing and returns
`declaration_required`; with it, the tool gives exactly that answer and lets
through only the matching declaration. The dry run says in
`planned.politicalAdQuestion` whether the save `will` ask (the targeting
includes an EU country or region) or `may` (a place inside one is not
recognisable from the record).
Campaign Manager also changes the declaration without asking. Saving an ad
set whose targeting has no EU location sets it to "not declared": that is let
through when the ad set has no declaration, and otherwise stops with
`declaration_would_clear` (the save would clear it). With `political_ad`,
such a save stops with `declaration_cleared_by_linkedin`, because Campaign
Manager keeps no declaration there; nothing is sent either way. The newer
editor fills in "not political" on its own: that passes only with
`political_ad` false, stops with `declaration_required` without it and with
`declaration_not_offered` with true (that editor offers no political choice
there). `create_campaign_draft` creates the draft by the new ad set's Save and
exit, which asks nothing; when that create fills in "not political" on its
own, it passes only with `political_ad` false and otherwise stops with
`declaration_required`, creating nothing. A new ad set cannot be created as
political (`political_ad` true stops with `declaration_not_offered`): create
it without, then declare it in Campaign Manager.
`create_company_list_audience` clicks LinkedIn's agree-and-upload button,
which accepts LinkedIn's Ads Agreement for that upload; the dry run returns
the terms link as `planned.termsUrl`. Other limits: `create_campaign_draft` never creates a campaign
group, `add_post_to_campaign` refuses an active campaign (an ad on a running
campaign starts spending at once) and only finds the company posts the
content library loads first (up to the 100 most recent), and `update_campaign` never switches between a daily and a lifetime
budget or between a continuous and a fixed schedule. Targeting a matched
audience is unverified: it works only when Campaign Manager's own search
offers the audience for the word you pass.

Campaign Manager writes are counted against `CAMPAIGN_WRITES_MAX` (30 per
rolling 24 h) when one left the browser, a dry run never is, and they are
refused outside working hours like invitations and messages.

### Sales Navigator

The Sales Navigator tools need a Sales Navigator seat on the signed-in
account. Without one, LinkedIn shows another page and the tool says so.

The read tools only read. Each call opens a Sales Navigator page in your browser and
takes its data from the responses that page loads. The one request of their
own is `get_sales_navigator_conversation` asking for older messages: it repeats
the page's own older-messages request, with the page's own headers, for at
most three batches of 10 (when the page made no such request itself, the
request it was measured sending, with the headers of its conversation request). No tool opens a lead's page, so nobody sees a
profile view from you. The three account-list writes are described below.

The inbox tools leave read state alone. Sales Navigator opens the top
conversation of every inbox view (and of every search) by itself, and marks a
conversation read once its newest message is on screen. While an inbox tool
runs, every POST under the app's conversation resource (mark read or unread
and archive among them) and its message sends are blocked in the browser, so an
unread conversation stays unread; the app's other requests are left alone.
Each result carries `marked_read`, true only if LinkedIn confirmed a mark-read
anyway; a conversation read by `lead_id` also carries `scan_marked_read` for a
mark-read confirmed while the inbox was scanned for it. Opening a conversation, including the one the inbox opens by itself,
also loads that participant's Sales Navigator profile, as it does in the
browser. That is a data request, not a visit to the lead's page, so it is not a
profile view.

`get_sales_navigator_inbox` scrolls the list (20 conversations a scroll) and
says in `paging.reason` why it stopped. `search_sales_navigator_conversations`
types the keywords into the inbox's search box, because Sales Navigator has no
search address, and clicks no result. A `lead_id` passed to
`get_sales_navigator_conversation` is looked for in the 200 most recent
conversations of the inbox, not in archived ones.

`send_sales_navigator_message` and `reply_to_sales_navigator_conversation`
write as you. A new message opens Sales Navigator's message box for the lead
(`/sales/inbox/mobile-compose/<lead>`, a Sales Navigator page, not a lead
page), and a reply opens the conversation. Until a confirmed send, the
conversation's read state is left alone, and the page's own data must name
exactly that lead or conversation. Both need `confirm_send`; call with it
false first to see who the message goes to and what it costs. A message to a
connection is free; anyone else gets an InMail, which needs a one-line
`subject` and uses one InMail credit unless the lead has an Open Profile
(`kind: open_profile`, from the message box's own profile data, never from
a lead search row, which carries no Open Profile flag because the search does not ask for one) or is a TeamLink colleague (`kind: teamlink`, from the
profile's `teamlink`; its cost is not yet confirmed, so `creditCost` is null and
it needs `spend_inmail_credit` like any unknown cost). Spending a credit also needs
`spend_inmail_credit=true`, and without it the answer is
`inmail_credit_required` with the credits left. The balance comes from Sales
Navigator itself; when it is zero the answer is `no_inmail_credits`, and when
the page did not report it, `inmail_credits_unknown`. If Sales Navigator keeps
Send disabled for an Open Profile message while no credits are
left, the answer is `send_blocked_no_credits` and nothing was sent.

A message into an existing conversation is free only when the page shows it
is: the lead is a connection, the conversation holds no InMail, or the lead
accepted or answered the InMail (an `INMAIL_ACCEPT` or `INMAIL_REPLY` message
from them). Otherwise the cost is unknown: `creditCost` is null, never 0. Such
a send is treated as one that may spend a credit: it needs
`spend_inmail_credit=true` and a known balance, and without the flag the
answer is `inmail_reply_cost_unknown`. A reply to an InMail you received and
have not answered counts as unknown too. A send is confirmed only by Sales
Navigator's own answer to its send request. A reply box that asks for a
subject would start a new InMail and is refused. While typing and sending,
the conversation's read state is still protected: only the click on Send lets
one send request through. Sales Navigator sends are counted against
`SALES_NAVIGATOR_MESSAGES_MAX` (50 per rolling 24 h), separate from
`MESSAGES_MAX`, and wait for working hours like other messages.

Each search page counts against `SEARCH_PAGES_MAX`, the same cap as classic
people and company search. Other Sales Navigator pages are counted but have no
cap of their own. A location or company passed by name costs extra page loads
to look up; pass numeric ids to avoid them.

A Sales Navigator search shows at most 1,000 results (40 pages of 25). When a
search reports more, split it into narrower searches that each stay under
1,000, for example by region (`hq_location` or `location`) or by company size
(`size`), and page through each one. The searches check the request the
Sales Navigator page sent: a filter the page drops or rewrites is an error,
not unfiltered results. That check cannot show that LinkedIn applied the
filter or that an id is right: a list id Sales Navigator does not know is not
an error and may return no leads.

Leads who asked LinkedIn not to share their data with third-party tools are
left out of lead search results. The result only counts them, under
`withheld`, so the numbers still add up.

`list_sales_navigator_account_lists` and `get_sales_navigator_account_list`
read lists and the companies in a list one page of 25 at a time, and each page
counts as a page load. One call stops at 1,000 rows, or earlier when its next
page would not finish within the call's time limit; it then returns what it
read with `next_page`, and the next call continues from there. The companies of a list can be passed, by
name, to `create_company_list_audience` to target them in Campaign Manager.

`list_sales_navigator_lead_lists` reads lead lists the same way.
`get_sales_navigator_lead_list` reads a list's leads as a lead search filtered
to that list, so each page of 25 counts against `SEARCH_PAGES_MAX` and at most
1,000 leads of one list can be read. One call reads at most 20 pages (500
leads, a fifth of the default daily search cap); pass `next_page` to continue.
A pacing cap that refuses a later page keeps the leads already read and names
the cap and `resume_at` under `section_errors.leads`. A page Sales Navigator
answered by dropping the list filter ends the read with no leads and
`section_errors.leads` (`filters_relaxed`). The result confirms the
list (its name and size under `lead_list`) only when the page also sent the
list's own record; otherwise a list id Sales Navigator does not know returns
0 leads, so check the id against `list_sales_navigator_lead_lists`.

To build an audience from an ideal customer profile, narrow
`search_sales_navigator_leads` with its filters, or save the people to a lead
list in Sales Navigator and read it with `get_sales_navigator_lead_list`. The
`account_list` filter finds the people at the companies of an account list.
To search inside companies you found, build an account list from them:
`create_sales_navigator_account_list` with the `id`s of
`search_sales_navigator_accounts` rows as `accounts`, then pass the new list's
id as `account_list`. Every lead row carries:

- `id`: the Sales Navigator profile id (an `ACw...` id), which the Sales
  Navigator tools take;
- `profileUrl`: `https://www.linkedin.com/in/<id>`, a link to open the
  profile in a browser. Neither it nor the id is a public identifier.
  `send_message` accepts the id as `linkedin_username`: it messages the
  member the profile page opens, read from that page and its Message action.
  `connect_with_person` accepts the id or `profileUrl` too: it opens
  `/in/<id>/`, which LinkedIn redirects to the member's public address, and
  invites there only when the page's profile URN is that member (else
  `identity_unconfirmed`, with nothing sent);
- `memberUrn`: `urn:li:member:<n>`;
- `degree`: 1, 2 or 3 for the connection degree. Filter with `network: ["F"]`
  for 1st-degree connections only, for example to invite them to follow a
  company page.

#### Saved searches

`save_sales_navigator_search` saves a lead or account search under a name, as
Sales Navigator's own Save search does, so it shows under Saved searches and
Sales Navigator alerts on new results; nobody else is notified. It takes the
filters of `search_sales_navigator_leads` (`kind: "leads"`) or
`search_sales_navigator_accounts` (`kind: "accounts"`) and builds the same
search URL. With `confirm_send: false` nothing is sent and the result gives
the planned search URL and name. With `confirm_send: true` it loads the
search, checks the page searched exactly those filters, turns on the page's
Save search switch, renames the new search in the Saved searches panel and
reads it back; only those two requests may leave your browser. Both count
against `SALES_LIST_WRITES_MAX`, and the save waits for working hours.

#### Account-list writes

`create_sales_navigator_account_list`, `add_accounts_to_sales_navigator_list`
and `delete_sales_navigator_account_list` change your own Sales Navigator
lists; nobody else is notified. Each one opens one Sales Navigator page to
check its target first: an add or a delete needs an account list (a lead list
is refused), and a delete goes ahead only when the list's current name is
exactly `expected_name`. With `confirm_send: false` nothing is sent and the
result says what would be. With `confirm_send: true` exactly one request per
step leaves your browser; every other change the page tries while the tool
runs is stopped in the browser. A create fills in and submits Sales
Navigator's own create-list form, lets through only the request the app then
sends when it is exactly the planned one, and reads the new list back from its
page. An add or a delete has no such form for an arbitrary list or set of
accounts, so the tool sends a request shaped like the app's own (the same
endpoint, body and headers) from your browser. A create with `accounts` is two
requests, the list, then the accounts, and is refused up front unless the
daily cap has room for both; the result stays `created` whatever happens to
the accounts, with `accounts_status` saying how the add went. Adding
accounts also saves them, as Sales Navigator's own Save to list does, and each account's status comes from
Sales Navigator's answer for it (`added`, `already_in_list`, `refused` with
its reason, or `unconfirmed`). Deleting a list leaves its accounts saved.
A list name is at most 75 characters and a description 350, the limits of
Sales Navigator's own form.

Success is only reported from Sales Navigator's own answer to that request
(and, for a create, the read-back; for an add whose answer names no
account, one read of the list's first page). For an add that answer says Sales
Navigator accepted it, not what the list now holds: read the list back with
`get_sales_navigator_account_list` for that. When no answer arrives, or the
tool stops on an error after the request left, the result is
`*_unconfirmed` with `retry_safe: false`: check the
lists before calling again, as a repeat could create a second list. Each
request that left the browser counts against `SALES_LIST_WRITES_MAX` (30 per
rolling 24 h) and the hourly cap, a dry run never does, and they wait for
working hours like the other writes.

### Company page follow invites

`list_page_follow_candidates` and `invite_to_follow_page` work on a company
page the signed-in account administers. Both open the page's own "Invite to
follow" dialog (`/company/<id>/admin/dashboard/?invite=true`, one page load)
and read the candidates, whether each can be invited and the page's monthly
credits from the responses that dialog loads. On any other page LinkedIn opens
`/company/no-access/` instead, and the tools say the account is not an admin.

Each invitation costs the page one credit (LinkedIn refunds it when the
invitation is accepted; credits are shared by all admins and granted
monthly). `invite_to_follow_page` invites only the people you pass, found in the
dialog's candidate list by paging through it (up to 300 candidates, never by
typing) and matched by member id or public profile name. It takes the
identifiers the other tools return, including Sales Navigator lead results.
The dialog lists only about the oldest 100 connections, so pass `names` (one
per person) for anyone else: a person not among the candidates is looked up
once with the dialog's own name search, and a result counts only when its id is
theirs, never by name alone. The search is given the name cleaned of bracketed
parts, emoji, honorifics, suffixes and anything after a comma or a separator
such as " | ", and a person the search does not return is reported `not_found`
with detail `name_search_no_match`. With
`confirm_send` false it ticks nothing and reports what it would do. With
`confirm_send` true it ticks those rows, checks that the dialog's selection is
exactly that list, and only then presses Invite; the browser lets through a
single invitation request, and only one naming exactly those people. People
past the page's remaining credits or the account's `PAGE_INVITES_MAX` are not
invited, and every person gets their own status. A person the call ran out of
time to search for is reported `not_checked`, not `not_found`: they were never
looked up and never ticked, and the result's `not_checked` count and message
say to call again with them. When LinkedIn does not show
the credits, `credits` is null and `section_errors.credits` says why: a dry run
still reports each person, with `would_invite` not limited by credits, and a
send refuses with `credits_unavailable` and invites no one. A result with `retry_safe`
false may have sent invitations: check the page before calling again.
Sends are refused outside working hours, the server's own schedule rather than a
LinkedIn limit; a dry run then still plans everyone under the caps and its
`schedule` note says when sends resume. Only `WORKING_HOURS_DISABLED=1` lifts
this: the tool has no `ignore_schedule`.


## 🚀 uvx Setup (Recommended - Universal)

**Prerequisites:** [Install uv](https://docs.astral.sh/uv/getting-started/installation/).

### Installation

**Client Configuration**

```json
{
  "mcpServers": {
    "mcp-server-linkedin": {
      "command": "uvx",
      "args": ["mcp-server-linkedin@latest"],
      "env": { "UV_HTTP_TIMEOUT": "300" }
    }
  }
}
```

The `@latest` tag turns on automatic updates, which keep the server working with LinkedIn's current page structure. The server starts quickly, prepares the shared Patchright Chromium browser cache in the background under `~/.linkedin-mcp/patchright-browsers`, and opens a LinkedIn login browser window on the first tool call that needs authentication.

AI agent? Get a quick confirmation from the user before enabling automatic updates.

> [!NOTE]
> Early tool calls may return a setup/authentication-in-progress error until browser setup or login finishes. If you prefer to create a session explicitly, run `uvx mcp-server-linkedin@latest --login`.

### uvx Setup Help

<details>
<summary><b>🔧 Configuration</b></summary>

<details>
<summary>Transport modes</summary>

- **Default (stdio)**: Standard communication for local MCP servers
- **Streamable HTTP**: For a web-based MCP server
- If no transport is specified, the server defaults to `stdio`
- An interactive terminal without explicit transport shows a chooser prompt

</details>

<details>
<summary>CLI options</summary>

**Session:**

- `--login` - Open a browser to sign in and save the session
- `--import-from-browser [BROWSER]` - Reuse a session from a locally signed-in Chromium browser (`chrome`, `chromium`, `brave`, `edge`, `arc`, `vivaldi`, `helium`, `yandex`, `whale`, `auto`). Bare flag picks `auto`, the most recently used browser with a live LinkedIn session.
- `--auto-import` / `--no-auto-import` - Import a session from a signed-in local browser on the first tool call that needs one, before falling back to manual login (default: on). Skipped in Docker, behind a proxy, and on a non-loopback HTTP bind. On macOS the keychain may prompt once.
- `--logout` - Clear the stored session
- `--login-viewer` - Docker only: show the `--login` browser at a token-protected URL on port 6080 (see [Authentication](#authentication))
- `--user-data-dir PATH` - Browser profile directory (default: ~/.linkedin-mcp/profile). Rotating or clearing a session deletes this directory *and its parent*, which holds the stored cookies and derived profiles.
- `--claim-profile-root` - Take over a profile directory the server will not claim on its own, such as one whose parent already holds other files. Needed once per directory.

**Transport:**

- `--transport {stdio,streamable-http}` - Force the transport mode (default: stdio)
- `--host HOST` / `--port PORT` / `--path PATH` - HTTP server address (defaults: 127.0.0.1, 8000, /mcp)

**Timeouts:**

- `--timeout MS` - Timeout for a single page operation (default: 5000)
- `--tool-timeout SECONDS` - Timeout for a whole tool call (default: 180). Raise it for heavy scrapes, slow networks, or a cold-start browser.
- `--login-timeout SECONDS` - How long the login browser waits for you to finish signing in (default: 1800; 0 = no limit). `--login-viewer` ends the session after 30 minutes either way.
- `--login-inline-wait SECONDS` - How long a tool call waits for a login to finish before telling the model to retry (default: 25, max 45; 0 = return at once)

**Shared browser:**

- `--browser-wait SECONDS` - How long to wait for another server process on the same version to hand over the shared browser (default: 25, max 45; 0 = report busy at once). A holder on another version is refused at once, naming its pid and version. Only matters with several MCP clients running at once.
- `--browser-min-hold SECONDS` - Shortest time this process keeps the shared browser before handing it over (default: 20). Clamped to 3 seconds below `--browser-wait`, so raise that one along with it. Higher means fewer browser restarts but longer waits for other clients.
- `--browser-idle-timeout SECONDS` - Close an idle browser and release the profile after this long without a tool call (default: 600; 0 = keep it open)

**Browser:**

- `--no-headless` - Show the browser window (useful for debugging)
- `--chrome-path PATH` - Path to a Chrome/Chromium executable
- `--proxy-server URL` - Route browser traffic through a proxy, as `scheme://host:port`. Set it up **before** `--login`; see [Using a proxy](#using-a-proxy).

**Other:**

- `--log-level {DEBUG,INFO,WARNING,ERROR}` - Logging level (default: WARNING)

</details>

<details>
<summary>Import a session from your everyday browser</summary>

If you are already signed into LinkedIn in Chrome, Chromium, Brave, Edge, Arc, Vivaldi, Helium, Yandex, or Naver Whale, you can skip the manual `--login` step and reuse that session:

```bash
# Auto-pick the most recently used browser with a live LinkedIn session
uvx mcp-server-linkedin@latest --import-from-browser
# Or target a specific browser
uvx mcp-server-linkedin@latest --import-from-browser brave
```

This reads the browser's LinkedIn cookies, validates them against your feed, and saves them to `~/.linkedin-mcp/profile/`, the same place `--login` writes to. Notes:

- With several signed-in browsers, the most recently used live LinkedIn session is tried first. If LinkedIn rejects it (revoked or remote-logged-out), the next most recent is tried automatically; the first the server accepts is imported. There is no prompt to pick. Pass a browser name to target one specifically.
- On macOS the OS keychain may prompt to allow access to the browser's Safe Storage. Close the source browser first for the most reliable read.
- Cookies protected by Chrome 127+ app-bound encryption (`v20`) cannot be decrypted without OS elevation; in that case use `--login` instead.
- Imported cookies match a real login's on-disk set. The local server reads them back in full from the saved profile; the Docker bridge narrows to the same minimal auth subset it uses for a normal session.

</details>

<details>
<summary>HTTP mode and debugging</summary>

**Basic Usage Examples:**

```bash
# Run with debug logging
uvx mcp-server-linkedin@latest --log-level DEBUG
```

**HTTP Mode Example (for web-based MCP clients):**

```bash
uvx mcp-server-linkedin@latest --transport streamable-http --host 127.0.0.1 --port 8080 --path /mcp
```

When the direct HTTP server listens on a non-loopback address, requests cannot
open an interactive sign-in window or retire a failed profile. Stop polling
on an authentication error. An operator must use `--login` on the same profile
from an interactive session. A successful new login lets the server resume.
Keep the listener private and authenticate clients separately. This safeguard
only controls login attempts. It does not grant or restrict access to tools.

To limit retained session backups, set `LINKEDIN_MCP_QUARANTINE_LIMIT=5` for
the process that performs **explicit login**. After a successful rotation the
provider keeps the current rollback and up to four older backups in the claimed
root. This includes incomplete profiles parked during rollback. Older
provider-created backups are deleted. Leave the variable unset to
preserve them. The setting does not clean up idle directories in the background.

Runtime server logs are emitted by FastMCP/Uvicorn.

Tool calls are serialized to protect the shared LinkedIn browser session, both
within one server process and across separate ones. If you run several MCP
clients at once, each starts its own server process, and only one of them uses
the browser at a time; the others wait briefly and take over as soon as it
finishes a call. A client that waits too long gets a "browser is busy" message
and can simply retry. Use `--log-level DEBUG` to see the wait/acquire/release
logs.

This covers processes on the same machine and in the same runtime. It does not
extend between the host and a Docker container sharing the same
`~/.linkedin-mcp` directory, so do not run `--login` or `--logout` on the host
while a container is running.

**Test with mcp inspector:**

1. Install and run mcp inspector ```bunx @modelcontextprotocol/inspector```
2. Click pre-filled token url to open the inspector in your browser
3. Select `Streamable HTTP` as `Transport Type`
4. Set `URL` to `http://localhost:8080/mcp`
5. Connect
6. Test tools

</details>

</details>

<details>
<summary><b>❗ Troubleshooting</b></summary>

<details>
<summary>Installation issues</summary>

- Ensure you have uv installed: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- Check uv version: `uv --version` (should be 0.4.0 or higher)
- On first run, `uvx` downloads all Python dependencies. On slow connections, uv's default 30s HTTP timeout may be too short. The recommended config above already sets `UV_HTTP_TIMEOUT=300` (seconds) to avoid this.
- *Windows, `DLL load failed while importing _greenlet`*: move to greenlet 3.5.5 or newer, whose published Windows wheels carry the C++ runtime inside the extension again. A fresh `uvx` run resolves that on its own; an environment that pins its dependencies needs `uv lock --upgrade-package greenlet`. Only greenlet 3.3.1 through 3.5.4 need `MSVCP140.dll`, which neither the python.org installer nor the `uv`-managed builds carry, and a greenlet built from source can need it at any version. Where the version cannot be moved, the [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist) supplies that DLL. Reported as [greenlet#525](https://github.com/python-greenlet/greenlet/issues/525), fixed in [greenlet#526](https://github.com/python-greenlet/greenlet/pull/526).
- *Windows, browser setup reports an AppContainer or other permission grant under `AppData`*: the installer retries in a private directory under your home, with the same ownership and permission checks. If both locations are refused, create a dedicated directory outside the shared ancestry and set `INSTALLER_TEMP_DIR` or `--installer-temp-dir PATH` in the MCP server configuration. The configured directory must already exist and pass those checks; it is used without fallback. Keep existing AppContainer and shared-folder permissions intact.

</details>

<details>
<summary>Session issues</summary>

- Browser profile is stored at `~/.linkedin-mcp/profile/`
- Managed browser downloads are cached at `~/.linkedin-mcp/patchright-browsers/`
- *The browser cache keeps growing*: a server upgrade can bring a new Chromium revision, and Patchright keeps the old one for as long as any installed version still references it. `uvx` keeps one archive per version you have ever run, so every one of them holds such a reference and the old revisions stay. The server logs a warning naming the revisions it is holding and how much space they take. To reclaim it, stop every LinkedIn MCP Server instance, delete `~/.linkedin-mcp/patchright-browsers/`, and let the next launch download the current browser.

</details>

<details>
<summary>Login issues</summary>

- Make sure you have only one active LinkedIn session at a time
- LinkedIn may require a login confirmation in the LinkedIn mobile app for `--login`
- LinkedIn may show a captcha challenge during login. Run `uvx mcp-server-linkedin@latest --login` which opens a browser where you can solve it manually.

</details>

<details>
<summary>Timeout issues</summary>

- *Page operations failing* (elements not found, navigation hangs): increase the browser page-op timeout: `--timeout 10000` or `TIMEOUT=10000` (milliseconds, default 5000).
- *Entire tool calls timing out* (e.g. multi-section profiles, cold-start Chromium, slow containers): increase the per-tool execution timeout: `--tool-timeout 300` or `TOOL_TIMEOUT=300` (seconds, default 180).
- *First tool call with no session*: if a locally logged-in browser has a live LinkedIn session, the server auto-imports it (see `AUTO_IMPORT_FROM_BROWSER` / `--auto-import`) instead of forcing a manual login. On macOS the keychain may prompt once for Safe Storage access. If no importable browser session exists, it falls back to opening a login window and waits up to `LOGIN_INLINE_WAIT` seconds (default 25, max 45; `--login-inline-wait`) so a quick sign-in resolves in one call. If the wait elapses, the tool returns a pending signal and the model retries in about 30 seconds. Neither the auto-import nor the inline wait applies under Docker or when the server is bound to a non-loopback HTTP host. Create the session on the host with `--login`, or use the explicit Docker `--login --login-viewer` command.
- Users on slow connections may need higher values for either.

</details>

<details>
<summary>Rate limiting (HTTP 429)</summary>

- LinkedIn answers a burst of page loads with HTTP 429. It arrives as a failed navigation rather than a readable status, so the symptom is a tool call that reports being refused, or a session that suddenly cannot open pages it opened a minute ago.
- The server spaces consecutive tool calls apart by a random 8–20 s for reads and 20–60 s for writes (`TOOL_CALL_GAP_SECONDS` sets the read minimum and scales the rest; `0` disables), refuses calls once 40 actions have happened in an hour, and pauses the whole account after LinkedIn pushes back. Raise the gap if you scrape steadily — published limits for comparable tools are on the order of one action a minute. Every other pacing limit is tunable too; see [Pacing limits](#pacing-limits).
- Images, fonts and media are not fetched (`BLOCK_SUBRESOURCES`, on by default), which cuts each page from 100+ requests to the handful that carry text. Set it falsy only if you need those resources; expect 429s sooner if you do.
- When a limit is hit the server backs off before reporting, and honours LinkedIn's `Retry-After` when one is sent. Wait it out rather than retrying immediately — a retry is one more request into a live limit.

</details>

<details>
<summary>Told to run <code>--login</code> on the host when you already did</summary>

- If tool calls answer "No valid LinkedIn session is available in Docker" on a machine that is *not* a container, the runtime was misdetected. This happened on Linux hosts running a Docker daemon for unrelated services. Set `LINKEDIN_MCP_CONTAINER=false` to override the detection; `true` forces the opposite.

</details>

<details>
<summary>Custom Chrome path</summary>

- If Chrome is installed in a non-standard location, use `--chrome-path /path/to/chrome`
- Can also set via environment variable: `CHROME_PATH=/path/to/chrome`
- On macOS and Linux the browser must be at least as new as the one that last opened your profile, and the server refuses the launch otherwise. (Not on Windows: a browser there cannot be asked its version without starting one, so the check is off.) An older browser can silently drop stores a newer one wrote, the saved session among them, and the failure then looks exactly like an expired login. The message names both versions. Going back to the bundled Chromium after running a newer Chrome once is the usual way to meet this; either run the newer browser again, whichever one that was, or run `--login`, which moves the stored session aside and signs in fresh with the browser you have. `--logout` also clears it but discards the old session instead of keeping it recoverable, and it asks for confirmation on the terminal, so it is not usable from a server an MCP client started.
- Only Chrome, Chromium and Chrome for Testing are compared this way. Forks number themselves differently (Vivaldi is on 7.x, Edge's build number sits far below Chrome's under the same major), so pointing `CHROME_PATH` at one turns the check off rather than producing a refusal nothing could satisfy.

</details>

</details>

<br/>
<br/>

## 📦 Claude Desktop MCP Bundle (formerly DXT)

**Prerequisites:** [Claude Desktop](https://claude.ai/download).

**One-click installation** for Claude Desktop users:

1. Download the latest `.mcpb` artifact from [releases](https://github.com/stickerdaniel/linkedin-mcp-server/releases/latest)
2. Click the downloaded `.mcpb` file to install it into Claude Desktop
3. Call any LinkedIn tool

On startup, the MCP Bundle starts preparing the shared Patchright Chromium browser cache in the background. If you call a tool too early, Claude will surface a setup-in-progress error. On the first tool call that needs authentication, the server opens a LinkedIn login browser window and asks you to retry after sign-in.

### MCP Bundle Setup Help

<details>
<summary><b>❗ Troubleshooting</b></summary>

<details>
<summary>First-time setup behavior</summary>

- Claude Desktop starts the bundle immediately; browser setup continues in the background
- If the Patchright Chromium browser is still downloading, retry the tool after a short wait
- Managed browser downloads are shared under `~/.linkedin-mcp/patchright-browsers/`
- *The browser cache keeps growing*: Patchright keeps an old Chromium revision for as long as any installed version still references it, so an upgrade can leave both on disk. The server logs a warning naming what it holds. To reclaim the space, stop every LinkedIn MCP Server instance, delete `~/.linkedin-mcp/patchright-browsers/`, and let the next launch download the current browser.
- *Windows, the bundle exits with `DLL load failed while importing _greenlet`*: install the [Microsoft Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist), or reinstall a bundle pinning greenlet 3.5.5 or newer, whose published Windows wheels carry the C++ runtime inside the extension again. A bundle pinning greenlet 3.3.1 through 3.5.4 needs `MSVCP140.dll` from that redistributable, which neither the python.org installer nor the `uv`-managed builds carry, and a greenlet built from source can need it at any version. The server names this itself on startup, and only after checking that the loader cannot produce that DLL. Reported as [greenlet#525](https://github.com/python-greenlet/greenlet/issues/525), fixed in [greenlet#526](https://github.com/python-greenlet/greenlet/pull/526).

</details>

<details>
<summary>Login issues</summary>

- Make sure you have only one active LinkedIn session at a time
- LinkedIn may require a login confirmation in the LinkedIn mobile app for `--login`
- LinkedIn may show a captcha challenge during login. Run `uvx mcp-server-linkedin@latest --login` which opens a browser where you can solve captchas manually. See the [uvx setup](#-uvx-setup-recommended---universal) for prerequisites.

</details>

<details>
<summary>Timeout issues</summary>

- *Page operations failing* (elements not found, navigation hangs): increase the browser page-op timeout: `--timeout 10000` or `TIMEOUT=10000` (milliseconds, default 5000).
- *Entire tool calls timing out* (e.g. multi-section profiles, cold-start Chromium, slow containers): increase the per-tool execution timeout: `--tool-timeout 300` or `TOOL_TIMEOUT=300` (seconds, default 180).
- *First tool call with no session*: if a locally logged-in browser has a live LinkedIn session, the server auto-imports it (see `AUTO_IMPORT_FROM_BROWSER` / `--auto-import`) instead of forcing a manual login. On macOS the keychain may prompt once for Safe Storage access. If no importable browser session exists, it falls back to opening a login window and waits up to `LOGIN_INLINE_WAIT` seconds (default 25, max 45; `--login-inline-wait`) so a quick sign-in resolves in one call. If the wait elapses, the tool returns a pending signal and the model retries in about 30 seconds. Neither the auto-import nor the inline wait applies under Docker or when the server is bound to a non-loopback HTTP host. Create the session on the host with `--login`, or use the explicit Docker `--login --login-viewer` command.
- Users on slow connections may need higher values for either.

</details>

<details>
<summary>Rate limiting (HTTP 429)</summary>

- LinkedIn answers a burst of page loads with HTTP 429. It arrives as a failed navigation rather than a readable status, so the symptom is a tool call that reports being refused, or a session that suddenly cannot open pages it opened a minute ago.
- The server spaces consecutive tool calls apart by a random 8–20 s for reads and 20–60 s for writes (`TOOL_CALL_GAP_SECONDS` sets the read minimum and scales the rest; `0` disables), refuses calls once 40 actions have happened in an hour, and pauses the whole account after LinkedIn pushes back. Raise the gap if you scrape steadily — published limits for comparable tools are on the order of one action a minute. Every other pacing limit is tunable too; see [Pacing limits](#pacing-limits).
- Images, fonts and media are not fetched (`BLOCK_SUBRESOURCES`, on by default), which cuts each page from 100+ requests to the handful that carry text. Set it falsy only if you need those resources; expect 429s sooner if you do.
- When a limit is hit the server backs off before reporting, and honours LinkedIn's `Retry-After` when one is sent. Wait it out rather than retrying immediately — a retry is one more request into a live limit.

</details>

<details>
<summary>Use your own Chrome</summary>

- Set **Chrome executable** in the extension's settings to a Chrome, Chromium or Chrome for Testing binary, such as `/usr/bin/google-chrome`. On macOS pick the binary inside the `.app`, not the `.app` itself: `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`. Leave it blank to keep the bundled Chromium. It sets `CHROME_PATH`, described under *Custom Chrome path* in the [uvx setup help](#uvx-setup-help).
- This is the fix when tool calls refuse to open the profile because a newer browser last opened it: point the setting at that newer browser instead of signing in again.

</details>

<details>
<summary>Told to run <code>--login</code> on the host when you already did</summary>

- If tool calls answer "No valid LinkedIn session is available in Docker" on a machine that is *not* a container, the runtime was misdetected. This happened on Linux hosts running a Docker daemon for unrelated services. Set `LINKEDIN_MCP_CONTAINER=false` to override the detection; `true` forces the opposite.

</details>

</details>

<br/>
<br/>

## 🧩 Codex plugin

This repository includes an opt-in Codex plugin that bundles the MCP server and
its LinkedIn workflow guidance. Add the repository marketplace, then install the
plugin:

```bash
codex plugin marketplace add stickerdaniel/linkedin-mcp-server
codex plugin add linkedin-mcp-server@linkedin-mcp-server
```

The plugin pins the MCP package to the same version as the plugin release. It
does not install by default or override the user's enabled state. The plugin can
be disabled in Codex settings, and its bundled MCP server can be disabled
independently in `~/.codex/config.toml`:

```toml
[plugins."linkedin-mcp-server".mcp_servers.linkedin]
enabled = false
```

Installing or enabling the plugin does not open a browser or sign in. A
LinkedIn data request may start the managed browser, import an existing local
session, or require a visible login window.

<br/>
<br/>

## 🐳 Docker Setup

**Prerequisites:** Make sure [Docker](https://www.docker.com/get-started/) is installed and running.

### Authentication

Log in once. The container opens a LinkedIn login browser that you drive from your own browser tab.

macOS / Linux:

```bash
# Create the directory first so the container can save your session into it
mkdir -p ~/.linkedin-mcp
docker run -it --rm \
  -v ~/.linkedin-mcp:/home/pwuser/.linkedin-mcp \
  -p 127.0.0.1:6080:6080 \
  stickerdaniel/linkedin-mcp-server:latest \
  --login --login-viewer
```

PowerShell (Windows):

```powershell
$sessionDir = Join-Path $env:USERPROFILE ".linkedin-mcp"
New-Item -ItemType Directory -Force -Path $sessionDir | Out-Null
docker run -it --rm `
  -v "${sessionDir}:/home/pwuser/.linkedin-mcp" `
  -p 127.0.0.1:6080:6080 `
  stickerdaniel/linkedin-mcp-server:latest `
  --login --login-viewer
```

Open the full URL the command prints (it carries the access token) and sign in. Ctrl+V (Cmd+V on a Mac) pastes plain ASCII text, such as a password from your password manager, into the login browser. The viewer closes itself afterwards; let the command exit on its own so the session is stored completely. It gives up after 30 minutes.

Keep the same host directory mounted at `/home/pwuser/.linkedin-mcp` on every later `docker run`, otherwise the server cannot find the session.

**Configure Claude Desktop with Docker**

**macOS / Linux (absolute path in JSON):**

```json
{
  "mcpServers": {
    "mcp-server-linkedin": {
      "command": "docker",
      "args": [
        "run", "--rm", "-i",
        "-v", "/absolute/path/to/.linkedin-mcp:/home/pwuser/.linkedin-mcp",
        "stickerdaniel/linkedin-mcp-server:latest"
      ]
    }
  }
}
```

Spell that first path out in full. A client runs `docker` directly rather than through a shell, so a leading `~` reaches Docker unexpanded and it refuses the mount.

**PowerShell (Windows):** use a forward-slash JSON path. A backslash path like
`C:\Users\Alice\.linkedin-mcp` fails JSON parsing because `\U` is an invalid
escape. Use `C:/Users/Alice/.linkedin-mcp` instead, replacing `Alice` with your
username.

```json
{
  "mcpServers": {
    "mcp-server-linkedin": {
      "command": "docker",
      "args": [
        "run", "--rm", "-i",
        "-v", "C:/Users/Alice/.linkedin-mcp:/home/pwuser/.linkedin-mcp",
        "stickerdaniel/linkedin-mcp-server:latest"
      ]
    }
  }
}
```

> [!NOTE]
> In PowerShell, `~` is not expanded inside a composite Docker `-v` argument.
> Use `C:/Users/<you>/.linkedin-mcp` or build the path with
> `$env:USERPROFILE\.linkedin-mcp` before passing it to Docker.

> [!NOTE]
> Sessions expire over time. When tool calls start asking for authentication, repeat the login command above, or run `uvx mcp-server-linkedin@latest --login` on the host.

### Docker Setup Help

<details>
<summary><b>🔧 Configuration</b></summary>

<details>
<summary>Transport modes</summary>

- **Default (stdio)**: Standard communication for local MCP servers
- **Streamable HTTP**: For a web-based MCP server
- If no transport is specified, the server defaults to `stdio`
- An interactive terminal without explicit transport shows a chooser prompt

</details>

<details>
<summary>CLI options</summary>

**Session:**

- `--auto-import` / `--no-auto-import` - Import a session from a signed-in local browser on the first tool call that needs one, before falling back to manual login (ignored in Docker). On macOS the keychain may prompt once.
- `--logout` - Clear the stored session and every profile derived from it
- `--login-viewer` - With `--login`, show the login browser at a token-protected URL on port 6080. Needs the profile mount from [Authentication](#authentication).
- `--user-data-dir PATH` - Browser profile directory (default: ~/.linkedin-mcp/profile). Rotating or clearing a session deletes this directory *and its parent*, which holds the stored cookies and derived profiles.
- `--claim-profile-root` - Take over a profile directory the server will not claim on its own, such as one whose parent already holds other files. Needed once per directory.

**Transport:**

- `--transport {stdio,streamable-http}` - Force the transport mode (default: stdio)
- `--host HOST` / `--port PORT` / `--path PATH` - HTTP server address (defaults: 127.0.0.1, 8000, /mcp)

**Timeouts:**

- `--timeout MS` - Timeout for a single page operation (default: 5000)
- `--tool-timeout SECONDS` - Timeout for a whole tool call (default: 180). Raise it for heavy scrapes, slow networks, or a cold-start browser.
- `--login-timeout SECONDS` - How long the login browser waits for you to finish signing in (default: 1800; 0 = no limit). `--login-viewer` ends the session after 30 minutes either way.
- `--login-inline-wait SECONDS` - How long a tool call waits for a login to finish before telling the model to retry (default: 25, max 45; 0 = return at once)

**Shared browser:**

- `--browser-wait SECONDS` - How long to wait for another server process on the same version to hand over the shared browser (default: 25, max 45; 0 = report busy at once). A holder on another version is refused at once, naming its pid and version. Only matters with several MCP clients running at once.
- `--browser-min-hold SECONDS` - Shortest time this process keeps the shared browser before handing it over (default: 20). Clamped to 3 seconds below `--browser-wait`, so raise that one along with it. Higher means fewer browser restarts but longer waits for other clients.
- `--browser-idle-timeout SECONDS` - Close an idle browser and release the profile after this long without a tool call (default: 600; 0 = keep it open)

**Browser:**

- `--chrome-path PATH` - Path to a Chrome/Chromium executable (rarely needed in Docker)
- `--proxy-server URL` - Route browser traffic through a proxy, as `scheme://host:port`. Set it up **before** `--login`; see [Using a proxy](#using-a-proxy).

**Other:**

- `--log-level {DEBUG,INFO,WARNING,ERROR}` - Logging level (default: WARNING)

> [!NOTE]
> Plain `--login` still has no visible window in Docker. Add `--login-viewer` and publish `127.0.0.1:6080:6080` only for the one-shot login command. Docker is already headed by default, so `--no-headless` changes nothing. The experimental `--daemon` is ignored in Docker because its owner can outlive the virtual display.

</details>

<details>
<summary>HTTP mode</summary>

**HTTP Mode Example (for web-based MCP clients):**

Bash / macOS / Linux:

```bash
docker run -it --rm \
  -v ~/.linkedin-mcp:/home/pwuser/.linkedin-mcp \
  -p 127.0.0.1:8080:8080 \
  stickerdaniel/linkedin-mcp-server:latest \
  --transport streamable-http --host 0.0.0.0 --port 8080 --path /mcp
```

PowerShell (Windows):

```powershell
$sessionDir = Join-Path $env:USERPROFILE ".linkedin-mcp"
docker run -it --rm `
  -v "${sessionDir}:/home/pwuser/.linkedin-mcp" `
  -p 127.0.0.1:8080:8080 `
  stickerdaniel/linkedin-mcp-server:latest `
  --transport streamable-http --host 0.0.0.0 --port 8080 --path /mcp
```

Both halves of that are needed, and they do different jobs. `--host 0.0.0.0`
makes the server reachable *inside* the container: a process bound to
`127.0.0.1` in there cannot be reached through a published port at all. The
`127.0.0.1:` in front of `-p` is what limits it *outside*, to this machine.
Drop that prefix and Docker publishes on every interface, which puts an
endpoint with no authentication on your network. The server cannot tell the two
apart, so it warns either way.

Loopback publishing limits this to the machine, not to the container. Other
containers on the same host can still reach it through `host.docker.internal`
wherever that name resolves, which is the default on Docker Desktop and
OrbStack but not on native Linux Docker.

Runtime server logs are emitted by FastMCP/Uvicorn.

The HTTP server answers requests addressed to `localhost` or to the address it
is bound to, and refuses others with `421`. That is what stops a website you
merely visit from pointing a domain at this server and using your LinkedIn
session through your own browser.

Reaching the server by any other name is refused, including a machine name on
your network and the public name in front of a reverse proxy. Either have the
proxy rewrite the upstream `Host` to the backend address, or name the host you
serve it under:

```bash
FASTMCP_HTTP_ALLOWED_HOSTS='["mcp.example"]'
```

That permits exactly that name and keeps refusing everything else. The endpoint
still has no authentication, so anything reachable beyond your own machine
belongs behind something that provides it.

**Test with mcp inspector:**

1. Install and run mcp inspector ```bunx @modelcontextprotocol/inspector```
2. Click pre-filled token url to open the inspector in your browser
3. Select `Streamable HTTP` as `Transport Type`
4. Set `URL` to `http://localhost:8080/mcp`
5. Connect
6. Test tools

</details>

</details>

<details>
<summary><b>❗ Troubleshooting</b></summary>

<details>
<summary>Docker issues</summary>

- Make sure [Docker](https://www.docker.com/get-started/) is installed
- Check if Docker is running: `docker ps`
- *Permission errors on `~/.linkedin-mcp`*: an older rootful Docker run may have created the directory as root. Fix it with `sudo chown -R "$(id -u):$(id -g)" ~/.linkedin-mcp`.

</details>

<details>
<summary>Login issues</summary>

- Make sure you have only one active LinkedIn session at a time
- LinkedIn may require a login confirmation in the LinkedIn mobile app for `--login`
- LinkedIn may show a captcha challenge during login. Run `uvx mcp-server-linkedin@latest --login` which opens a browser where you can solve captchas manually. See the [uvx setup](#-uvx-setup-recommended---universal) for prerequisites.
- If Docker auth becomes stale after you re-login on the host, restart Docker once so it can fresh-bridge from the new source session generation.

</details>

<details>
<summary>Timeout issues</summary>

- *Page operations failing* (elements not found, navigation hangs): increase the browser page-op timeout: `--timeout 10000` or `TIMEOUT=10000` (milliseconds, default 5000).
- *Entire tool calls timing out* (e.g. multi-section profiles, cold-start Chromium, slow containers): increase the per-tool execution timeout: `--tool-timeout 300` or `TOOL_TIMEOUT=300` (seconds, default 180).
- *First tool call with no session*: if a locally logged-in browser has a live LinkedIn session, the server auto-imports it (see `AUTO_IMPORT_FROM_BROWSER` / `--auto-import`) instead of forcing a manual login. On macOS the keychain may prompt once for Safe Storage access. If no importable browser session exists, it falls back to opening a login window and waits up to `LOGIN_INLINE_WAIT` seconds (default 25, max 45; `--login-inline-wait`) so a quick sign-in resolves in one call. If the wait elapses, the tool returns a pending signal and the model retries in about 30 seconds. Neither the auto-import nor the inline wait applies under Docker or when the server is bound to a non-loopback HTTP host. Create the session on the host with `--login`, or use the explicit Docker `--login --login-viewer` command.
- Users on slow connections may need higher values for either.

</details>

<details>
<summary>Rate limiting (HTTP 429)</summary>

- LinkedIn answers a burst of page loads with HTTP 429. It arrives as a failed navigation rather than a readable status, so the symptom is a tool call that reports being refused, or a session that suddenly cannot open pages it opened a minute ago.
- The server spaces consecutive tool calls apart by a random 8–20 s for reads and 20–60 s for writes (`TOOL_CALL_GAP_SECONDS` sets the read minimum and scales the rest; `0` disables), refuses calls once 40 actions have happened in an hour, and pauses the whole account after LinkedIn pushes back. Raise the gap if you scrape steadily — published limits for comparable tools are on the order of one action a minute. Every other pacing limit is tunable too; see [Pacing limits](#pacing-limits).
- Images, fonts and media are not fetched (`BLOCK_SUBRESOURCES`, on by default), which cuts each page from 100+ requests to the handful that carry text. Set it falsy only if you need those resources; expect 429s sooner if you do.
- When a limit is hit the server backs off before reporting, and honours LinkedIn's `Retry-After` when one is sent. Wait it out rather than retrying immediately — a retry is one more request into a live limit.

</details>

<details>
<summary>Told to run <code>--login</code> on the host when you already did</summary>

- If tool calls answer "No valid LinkedIn session is available in Docker" on a machine that is *not* a container, the runtime was misdetected. This happened on Linux hosts running a Docker daemon for unrelated services. Set `LINKEDIN_MCP_CONTAINER=false` to override the detection; `true` forces the opposite.

</details>

<details>
<summary>Custom Chrome path</summary>

- If Chrome is installed in a non-standard location, use `--chrome-path /path/to/chrome`
- Can also set via environment variable: `CHROME_PATH=/path/to/chrome`
- On macOS and Linux the browser must be at least as new as the one that last opened your profile, and the server refuses the launch otherwise. (Not on Windows: a browser there cannot be asked its version without starting one, so the check is off.) An older browser can silently drop stores a newer one wrote, the saved session among them, and the failure then looks exactly like an expired login. The message names both versions. Going back to the bundled Chromium after running a newer Chrome once is the usual way to meet this; either run the newer browser again, whichever one that was, or run `--login`, which moves the stored session aside and signs in fresh with the browser you have. `--logout` also clears it but discards the old session instead of keeping it recoverable, and it asks for confirmation on the terminal, so it is not usable from a server an MCP client started.
- Only Chrome, Chromium and Chrome for Testing are compared this way. Forks number themselves differently (Vivaldi is on 7.x, Edge's build number sits far below Chrome's under the same major), so pointing `CHROME_PATH` at one turns the check off rather than producing a refusal nothing could satisfy.
- In the documented Docker setup this check does not apply. The container never opens the profile you created with `--login`; it derives its own from your cookies, and by default rebuilds that from scratch on every start, so there is nothing for an older image to downgrade. With `EXPERIMENTAL_PERSIST_DERIVED_RUNTIME` the derived profile is kept, and an image tag that moves backwards then throws it away and re-derives it, again with nothing for you to do. The check matters on the host, where the server opens that profile directly. Not during `--login` itself, which moves the old profile aside before it starts a browser and so can never trip it.

</details>

</details>

<br/>
<br/>

## Multiple Sessions / Clients

Each stdio MCP client (Claude Code, Claude Desktop, Codex, or several
instances of one) spawns its own server process, and all of them want the
same `~/.linkedin-mcp/profile` browser. Tool calls are serialized, so this is
safe, but shows up as frequent "browser is busy" waits. Pick one option:

**Option A: `--daemon` in each client's config.** The first process to start
elects itself owner of the browser; the rest proxy to it over loopback
instead of opening their own (experimental):

```json
{
  "mcpServers": {
    "mcp-server-linkedin": {
      "command": "uvx",
      "args": ["mcp-server-linkedin@latest", "--daemon"]
    }
  }
}
```

`--daemon` (or `DAEMON_ENABLED`) is ignored when a custom browser is set with
`CHROME_PATH` or `--chrome-path`: only the bundled browser is shared, so each
such client drives its own browser.

**Restart all MCP clients after upgrading to this version.** It changes
which settings two clients must share to use one browser, so a client
started on an earlier version no longer matches the shared browser a new
one starts. A new client asks the older shared browser to stand down and
takes over. Clients that are still running the earlier version cannot
attach to the new owner and fail until they are restarted.

**Option B: one long-lived `--transport streamable-http` server**, with every
client pointed at it instead of spawning its own process:

```json
{ "mcpServers": { "mcp-server-linkedin": {
  "type": "http", "url": "http://127.0.0.1:8000/mcp"
} } }
```

Keep it running with the OS's own service manager, not a terminal window.
Service managers start with a minimal `PATH` and no working directory, so
name `uvx` by its absolute path (`which uvx`). macOS launchd
(`~/Library/LaunchAgents/com.linkedin-mcp-server.plist`, loaded with
`launchctl load`):

```xml
<key>ProgramArguments</key>
<array><string>/absolute/path/to/uvx</string>
  <string>mcp-server-linkedin@latest</string>
  <string>--transport</string><string>streamable-http</string></array>
<key>KeepAlive</key><true/>
```

Linux systemd: `ExecStart=/absolute/path/to/uvx mcp-server-linkedin@latest
--transport streamable-http` with `Restart=always`.

## Pacing limits

Every pacing limit is an environment variable, read by the process that runs
the tool. The budget they bound is not per profile, though: the ledger lives in
`~/.linkedin-mcp/jobs`, so every profile under one home directory draws on the
same daily cap, and two processes with different `DAILY_ACTIONS_MAX` share one
ledger. Unset means the default; an unusable value falls back to the default
with a warning. Each value is a default: a variable may set it higher or lower,
though raising a cap raises detection exposure in step. Published limits for
comparable tools are far lower than most people expect, on the order of one action a minute.

The budget is charged per page load, not per tool call: a `get_person_profile`
asking for every section is fourteen loads. Profile loads, search pages,
invitations and messages each have a rolling cap of their own on top of the
daily one; when a call would break one it is refused before anything loads,
with `limit_exceeded` and the time to resume in the error. A multi-section
call that reaches a cap partway returns the sections already loaded and files
the refusal once, under `section_errors`, with `limit`, `window` and
`resume_at`. The account budget keeps a working-hours schedule, business
hours by default (09:00-18:00, lunch 12:00-13:00 and weekends off; a ledger
that already exists keeps the schedule it stored). Those hours are read off
the clock of the machine running the server -- in Docker that is UTC unless
the container is given `TZ`. Outside it invitations, messages and Campaign
Manager writes are refused until it reopens, with the reopening time in the
error, and profile and search loads run on half their cap. Bulk enrichment runs wait for it unless
called with `ignore_schedule`. `WORKING_HOURS_DISABLED=1` turns all of that
off.

| Variable | Default | Meaning |
|----------|---------|---------|
| `DAILY_ACTIONS_MAX` | `150` | Ceiling on any enrichment job's `daily_cap` |
| `PROFILE_LOADS_MAX` | `150` | Profile page loads per rolling 24 h; may be raised or lowered |
| `SEARCH_PAGES_MAX` | `100` | Search result pages per rolling 24 h, Sales Navigator search pages included; may be raised or lowered |
| `INVITES_MAX` / `INVITES_WEEKLY_MAX` | `20` / `160` | Invitations per rolling 24 h / per calendar week (resets Monday 00:00 local time); both may be raised or lowered |
| `MESSAGES_MAX` | `50` | Messages per rolling 24 h; may be raised or lowered |
| `SALES_NAVIGATOR_MESSAGES_MAX` | `50` | Sales Navigator messages and replies per rolling 24 h, counted apart from `MESSAGES_MAX`; may be raised or lowered |
| `CAMPAIGN_WRITES_MAX` | `30` | Campaign Manager writes per rolling 24 h; may be raised or lowered |
| `PAGE_INVITES_MAX` | `20` | Invitations to follow a company page per rolling 24 h; may be raised or lowered |
| `SALES_LIST_WRITES_MAX` | `30` | Sales Navigator account-list requests (create, add, delete) and saved searches per rolling 24 h; may be raised or lowered |
| `WORKING_HOURS_DISABLED` | off | `1` lets invitations, messages and Campaign Manager writes go outside working hours and lifts the halved read caps |
| `DAILY_ACTIONS_DEFAULT` | `100` | `daily_cap` when a job does not set one |
| `DAILY_CAP_JITTER` | `0.15` | Fraction shaved off the daily cap at random each day |
| `WARMUP_CAPS` | `10,20,50` | Per-day caps during the warm-up ramp |
| `WARMUP_DAYS` | `7,14,21` | Day thresholds for each warm-up step |
| `STEP_DELAY_MIN_SECONDS` / `STEP_DELAY_MAX_SECONDS` | `8` / `25` | Gap between page loads inside a bunch |
| `BUNCH_PAUSE_MIN_SECONDS` / `BUNCH_PAUSE_MAX_SECONDS` | `60` / `3600` | Clamp on the pause between bunches |
| `BUNCH_PAUSE_JITTER` | `0.25` | ± fraction on the bunch pause |
| `BUNCH_SIZE_MAX` | `25` | Ceiling on `bunch_size` per enrichment call |
| `BUNCH_SEARCHES_MAX` | `20` | Ceiling on `bunch_searches` per company-enrichment call |
| `TOOL_CALL_GAP_SECONDS` | `8` | Read minimum of the gap between two tool calls; every other bound scales with it (`0` disables) |
| `HOURLY_ACTIONS_MAX` | `40` | LinkedIn-touching actions allowed in any rolling hour, across every session |
| `ACCOUNT_COOLDOWN_DISABLED` | unset | `1` stops a throttle signal from pausing the account |
| `NAV_DELAY_SECONDS` | `2` | Pause between page navigations |
| `AUTH_PROBE_CACHE_SECONDS` | `1800` | How long a passed `/feed/` session check is reused across server starts with the same cookies (`0` = check on every start) |
| `RATE_LIMIT_RETRY_DELAY_SECONDS` | `5` | Base delay before retrying a soft 429 |
| `RATE_LIMIT_RETRY_BUDGET` | `2` | Soft-429 retries per navigation |
| `RATE_LIMIT_BACKOFF_DELAY_SECONDS` | `5` | Base of the hard-429 backoff |
| `RATE_LIMIT_BACKOFF_MAX_SECONDS` | `30` | Cap on one backoff wait |
| `RATE_LIMIT_BACKOFF_MAX_DOUBLINGS` | `8` | Doublings before the backoff stops growing |
| `RETRY_AFTER_CEILING_SECONDS` | `3600` | Cap on a relayed `Retry-After` |
| `LOGIN_INLINE_WAIT_MAX` | `45` | Ceiling on `LOGIN_INLINE_WAIT` |
| `BROWSER_WAIT_MAX` | `45` | Ceiling on `BROWSER_WAIT` |

### Gaps, the hourly cap and the account cooldown

Two consecutive tool calls are spaced by a random gap drawn log-uniformly
from 8–20 s for tools that only read and 20–60 s for `connect_with_person`,
`send_message`, `reply_to_conversation`, the two Sales Navigator send tools,
`withdraw_invitations`, `invite_to_follow_page` and the Campaign Manager writes. The middleware reports progress while it waits, so a client
never sees a silent server. `TOOL_CALL_GAP_SECONDS` replaces the read minimum
and scales every other bound with it.

Beyond the daily budget, at most `HOURLY_ACTIONS_MAX` LinkedIn-touching
actions run in any rolling hour, counted across every session and process
that shares the ledger. A call over the cap is refused at once with an
`account_cooldown` error that names the `resume_at` time; nothing is charged
for it. The bulk tools (`run_enrichment_bunch`, `enrich_companies`,
`enrich_company_deep`) are not refused: they plan each bunch against the
hour's remaining headroom, so a bunch is cut short rather than run through
the cap, and one with no headroom returns its usual status
(`stopped_because: hourly_cap_reached`) with `next_run_after_seconds` set to
when the oldest action ages out. A cap below what one call costs (a profile
with extra sections, a deep company fetch with jobs) is answered as
`hourly_cap_below_cost`, naming the variable, since no wait would fix it.

When LinkedIn pushes back — an HTTP 429, a
rate-limit page, an About or search page that comes back as an empty shell,
two consecutive empty profiles in a bunch — the account is paused for every
session: 30 minutes for the first signal, then 2, 4 and 8 hours for each
further signal within 24 hours of the last, starting over after a day without
one. Signals within a minute of each other count as one. A messaging payload
that never arrives is only half a signal, because a slow proxy looks the
same; two within ten minutes make one. Until the pause ends every
LinkedIn-touching call is refused with the same `account_cooldown` error, and
its `resume_at` is the time to wait for; tools that answer from local disk
still work. The pause lives in `~/.linkedin-mcp/jobs/__account_cooldown__.json`
as `until`, `strikes` and `last_signal`; delete `until` (and `strikes`, to
reset the escalation) to release it by hand, or set
`ACCOUNT_COOLDOWN_DISABLED=1` to stop signals from pausing the account at
all. The hourly cap is not affected by that switch.

## 🐍 Local Setup (Develop & Contribute)

Contributions are welcome! See [CONTRIBUTING.md](https://github.com/stickerdaniel/linkedin-mcp-server/blob/main/CONTRIBUTING.md) for architecture guidelines and checklists. Please [open an issue](https://github.com/stickerdaniel/linkedin-mcp-server/issues) first to discuss the feature or bug fix before submitting a PR.

**Prerequisites:** [Git](https://git-scm.com/downloads) and [uv](https://docs.astral.sh/uv/) installed

### Installation

```bash
# 1. Clone repository
git clone https://github.com/stickerdaniel/linkedin-mcp-server
cd linkedin-mcp-server

# 2. Install UV package manager (if not already installed)
curl -LsSf https://astral.sh/uv/install.sh | sh

# 3. Install dependencies
uv sync
uv sync --group dev

# 4. Install pre-commit hooks
uv run pre-commit install

# 5. Start the server
uv run -m linkedin_mcp_server
```

The local server uses the same managed-runtime flow as MCPB and `uvx`: it prepares the Patchright Chromium browser cache in the background and opens LinkedIn login on the first auth-requiring tool call. You can still run `uv run -m linkedin_mcp_server --login` when you want to create the session explicitly.

### Local Setup Help

<details>
<summary><b>🔧 Configuration</b></summary>

<details>
<summary>CLI options</summary>

**Session:**

- `--login` - Open a browser to sign in and save the session
- `--import-from-browser [BROWSER]` - Reuse a session from a locally signed-in Chromium browser (`chrome`, `chromium`, `brave`, `edge`, `arc`, `vivaldi`, `helium`, `yandex`, `whale`, `auto`). Bare flag picks `auto`, the most recently used browser with a live LinkedIn session.
- `--auto-import` / `--no-auto-import` - Import a session from a signed-in local browser on the first tool call that needs one, before falling back to manual login (default: on). Skipped in Docker, behind a proxy, and on a non-loopback HTTP bind. On macOS the keychain may prompt once.
- `--status` - Check whether the stored session is valid, then exit
- `--logout` - Clear the stored session
- `--user-data-dir PATH` - Browser profile directory (default: ~/.linkedin-mcp/profile). Rotating or clearing a session deletes this directory *and its parent*, which holds the stored cookies and derived profiles.
- `--claim-profile-root` - Take over a profile directory the server will not claim on its own, such as one whose parent already holds other files. Needed once per directory.

**Transport:**

- `--transport {stdio,streamable-http}` - Force the transport mode (default: stdio)
- `--host HOST` / `--port PORT` / `--path PATH` - HTTP server address (defaults: 127.0.0.1, 8000, /mcp)

**Timeouts:**

- `--timeout MS` - Timeout for a single page operation (default: 5000)
- `--tool-timeout SECONDS` - Timeout for a whole tool call (default: 180). Raise it for heavy scrapes, slow networks, or a cold-start browser.
- `--login-timeout SECONDS` - How long the login browser waits for you to finish signing in (default: 1800; 0 = no limit). `--login-viewer` ends the session after 30 minutes either way.
- `--login-inline-wait SECONDS` - How long a tool call waits for a login to finish before telling the model to retry (default: 25, max 45; 0 = return at once)

**Shared browser:**

- `--browser-wait SECONDS` - How long to wait for another server process on the same version to hand over the shared browser (default: 25, max 45; 0 = report busy at once). A holder on another version is refused at once, naming its pid and version. Only matters with several MCP clients running at once.
- `--browser-min-hold SECONDS` - Shortest time this process keeps the shared browser before handing it over (default: 20). Clamped to 3 seconds below `--browser-wait`, so raise that one along with it. Higher means fewer browser restarts but longer waits for other clients.
- `--browser-idle-timeout SECONDS` - Close an idle browser and release the profile after this long without a tool call (default: 600; 0 = keep it open)

**Browser:**

- `--no-headless` - Show the browser window (useful for debugging)
- `--slow-mo MS` - Delay between browser actions (default: 0, useful for debugging)
- `--viewport WxH` - Viewport size (default: 1280x720). Applies to windowless mode only; a headed launch uses the real window size.
- `--chrome-path PATH` - Path to a Chrome/Chromium executable
- `--installer-temp-dir PATH` - Existing parent directory for browser installer temporary files (environment: `INSTALLER_TEMP_DIR`). Defaults to the system temporary directory; on Windows, a permission refusal retries under your home. An explicit path disables fallback. Every location must pass the same ownership and permission checks.
- `--proxy-server URL` - Route browser traffic through a proxy, as `scheme://host:port`. Set it up **before** `--login`; see [Using a proxy](#using-a-proxy).

**Other:**

- `--log-level {DEBUG,INFO,WARNING,ERROR}` - Logging level (default: WARNING)
- `--help` - Show help

> **Note:** Most CLI options have environment variable equivalents. See `.env.example` for details.

</details>

<details>
<summary>HTTP mode and Claude Desktop</summary>

**HTTP Mode Example (for web-based MCP clients):**

```bash
uv run -m linkedin_mcp_server --transport streamable-http --host 127.0.0.1 --port 8000 --path /mcp
```

**Claude Desktop:**

```json
{
  "mcpServers": {
    "mcp-server-linkedin": {
      "command": "uv",
      "args": ["--directory", "/path/to/linkedin-mcp-server", "run", "-m", "linkedin_mcp_server"]
    }
  }
}
```

`stdio` is used by default for this config.

</details>

</details>

<details>
<summary><b>❗ Troubleshooting</b></summary>

<details>
<summary>Login issues</summary>

- Make sure you have only one active LinkedIn session at a time
- LinkedIn may require a login confirmation in the LinkedIn mobile app for `--login`
- LinkedIn may show a captcha challenge during login. The `--login` command opens a browser where you can solve it manually.

</details>

<details>
<summary>Scraping issues</summary>

- Use `--no-headless` to see browser actions and debug scraping problems
- Add `--log-level DEBUG` to see more detailed logging

</details>

<details>
<summary>Session issues</summary>

- Browser profile is stored at `~/.linkedin-mcp/profile/`
- Managed browser downloads are cached at `~/.linkedin-mcp/patchright-browsers/`, shared with the `uvx` and MCP Bundle installations
- *The browser cache keeps growing*: Patchright keeps an old Chromium revision for as long as any installed version still references it, and a `uv` archive or a second worktree is such a reference. The server logs a warning naming what it holds. To reclaim the space, stop every LinkedIn MCP Server instance, delete `~/.linkedin-mcp/patchright-browsers/`, and let the next launch download the current browser.
- Use `--logout` to clear the profile and start fresh

</details>

<details>
<summary>Python/Patchright issues</summary>

- Check Python version: `python --version` (should be 3.12.4+)
- Reinstall Patchright: `uv run patchright install chromium`
- Reinstall dependencies: `uv sync --reinstall`

</details>

<details>
<summary>Timeout issues</summary>

- *Page operations failing* (elements not found, navigation hangs): increase the browser page-op timeout: `--timeout 10000` or `TIMEOUT=10000` (milliseconds, default 5000).
- *Entire tool calls timing out* (e.g. multi-section profiles, cold-start Chromium, slow containers): increase the per-tool execution timeout: `--tool-timeout 300` or `TOOL_TIMEOUT=300` (seconds, default 180).
- *First tool call with no session*: if a locally logged-in browser has a live LinkedIn session, the server auto-imports it (see `AUTO_IMPORT_FROM_BROWSER` / `--auto-import`) instead of forcing a manual login. On macOS the keychain may prompt once for Safe Storage access. If no importable browser session exists, it falls back to opening a login window and waits up to `LOGIN_INLINE_WAIT` seconds (default 25, max 45; `--login-inline-wait`) so a quick sign-in resolves in one call. If the wait elapses, the tool returns a pending signal and the model retries in about 30 seconds. Neither the auto-import nor the inline wait applies under Docker or when the server is bound to a non-loopback HTTP host. Create the session on the host with `--login`, or use the explicit Docker `--login --login-viewer` command.
- Users on slow connections may need higher values for either.

</details>

<details>
<summary>Rate limiting (HTTP 429)</summary>

- LinkedIn answers a burst of page loads with HTTP 429. It arrives as a failed navigation rather than a readable status, so the symptom is a tool call that reports being refused, or a session that suddenly cannot open pages it opened a minute ago.
- The server spaces consecutive tool calls apart by a random 8–20 s for reads and 20–60 s for writes (`TOOL_CALL_GAP_SECONDS` sets the read minimum and scales the rest; `0` disables), refuses calls once 40 actions have happened in an hour, and pauses the whole account after LinkedIn pushes back. Raise the gap if you scrape steadily — published limits for comparable tools are on the order of one action a minute. Every other pacing limit is tunable too; see [Pacing limits](#pacing-limits).
- Images, fonts and media are not fetched (`BLOCK_SUBRESOURCES`, on by default), which cuts each page from 100+ requests to the handful that carry text. Set it falsy only if you need those resources; expect 429s sooner if you do.
- When a limit is hit the server backs off before reporting, and honours LinkedIn's `Retry-After` when one is sent. Wait it out rather than retrying immediately — a retry is one more request into a live limit.

</details>

<details>
<summary>Told to run <code>--login</code> on the host when you already did</summary>

- If tool calls answer "No valid LinkedIn session is available in Docker" on a machine that is *not* a container, the runtime was misdetected. This happened on Linux hosts running a Docker daemon for unrelated services. Set `LINKEDIN_MCP_CONTAINER=false` to override the detection; `true` forces the opposite.

</details>

<details>
<summary>Custom Chrome path</summary>

- If Chrome is installed in a non-standard location, use `--chrome-path /path/to/chrome`
- Can also set via environment variable: `CHROME_PATH=/path/to/chrome`
- On macOS and Linux the browser must be at least as new as the one that last opened your profile, and the server refuses the launch otherwise. (Not on Windows: a browser there cannot be asked its version without starting one, so the check is off.) An older browser can silently drop stores a newer one wrote, the saved session among them, and the failure then looks exactly like an expired login. The message names both versions. Going back to the bundled Chromium after running a newer Chrome once is the usual way to meet this; either run the newer browser again, whichever one that was, or run `--login`, which moves the stored session aside and signs in fresh with the browser you have. `--logout` also clears it but discards the old session instead of keeping it recoverable, and it asks for confirmation on the terminal, so it is not usable from a server an MCP client started.
- Only Chrome, Chromium and Chrome for Testing are compared this way. Forks number themselves differently (Vivaldi is on 7.x, Edge's build number sits far below Chrome's under the same major), so pointing `CHROME_PATH` at one turns the check off rather than producing a refusal nothing could satisfy.

</details>

</details>

<br/>
<br/>

<a id="using-a-proxy"></a>

## 🛡️ Using a proxy

LinkedIn scores the address a session signs in from. The account's usual address is the safe one, and you need a proxy only when the server cannot use it: a cloud host, another country, or a second account that must not share the first one's address. A container on your own machine leaves through your address and needs none.

Take a dedicated static ISP address and keep it. From a residential pool, use a sticky session that holds one address, never per-request rotation. A WireGuard or Tailscale exit node on your home network works too.

**Setup:**

- Set the proxy up **before** `--login`. Moving an existing session to a new address triggers a LinkedIn checkpoint. That includes a session from `--import-from-browser`, which was created on your real address.
- `--proxy-server scheme://host:port` or `PROXY_SERVER`, with `http`, `https`, `socks4` or `socks5`. Only browser traffic is routed, not the MCP transport.
- Credentials go in `PROXY_USERNAME` and `PROXY_PASSWORD`, or in the combined `http://user:pass@host:port` form. There is no `--proxy-password` flag: command-line arguments are readable by every other user on the machine.
- `PROXY_BYPASS=localhost,127.0.0.1,::1` reaches local targets directly. With a proxy set, Chromium routes `localhost` through it too.
- These flags and variables work with every install method. The MCP Bundle exposes the same four settings in Claude Desktop.

<details>
<summary>Pitfalls</summary>

- Chromium cannot authenticate to a SOCKS proxy, so credentials require an `http(s)` endpoint. If your provider only offers authenticated SOCKS5, run a local relay that holds the credentials and point the server at that.
- A wrong proxy password shows up as a timeout or a failed sign-in, because Chromium retries the authentication challenge until the page times out. If sessions stop working right after you add a proxy, check the credentials first.
- Auto-import is skipped while a proxy is configured: the imported session would move from your real address to the proxy. Use `--login`.
- Inside a container `127.0.0.1` is the container itself, so a relay on the host is `host.docker.internal`; native Linux Docker also needs `--add-host=host.docker.internal:host-gateway`.

</details>

<br/>
<br/>

> [!IMPORTANT]
> **FAQ**
>
> **Is this safe to use? Will I get banned?**
> This tool controls a real browser session; it doesn't exploit undocumented APIs or bypass authentication. LinkedIn's User Agreement prohibits automated access, and accounts using automated tools can be restricted or banned. Use at your own risk; there is no guarantee of account safety. If you encounter any issues, let me know in the [Discussions](https://github.com/stickerdaniel/linkedin-mcp-server/discussions).
>
> **What if my agents execute too many actions?**
> Tool calls run sequentially through a queue. You are responsible for the volume of automation you run; use it sparingly and prompt your agents responsibly.

## Acknowledgements

Built with [FastMCP](https://gofastmcp.com/) and [Patchright](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright-python).

Use in accordance with [LinkedIn's User Agreement](https://www.linkedin.com/legal/user-agreement). Automated access may violate LinkedIn's terms and can lead to account restrictions. This tool is for personal use only and comes with no warranty of any kind.

## License

This project is licensed under the Apache 2.0 license.

Building on it is welcome, including under a different license. Apache-2.0 attaches conditions to that, set out in section 4 of the [license](https://github.com/stickerdaniel/linkedin-mcp-server/blob/main/LICENSE). The one most often missed is that the attribution in [`NOTICE`](https://github.com/stickerdaniel/linkedin-mcp-server/blob/main/NOTICE) has to travel with what you ship.

<br>
