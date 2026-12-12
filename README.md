# BlogCaster

An AI agent that shares our blog posts on social media automatically. It picks a blog post that hasn't been shared yet, checks the page for problems, writes a post for each network with an LLM, and publishes it to **LinkedIn, Facebook, Dev.to, Bluesky, Mastodon and X**. It has been running since March 2026 for blog.aspose.com, blog.aspose.cloud, blog.groupdocs.cloud and blog.conholdate.com.

The agent is platform-driven: each blog is an entry in a JSON registry, and adding a new blog needs no code changes.

- **Dashboard:** https://blog-dashboard-lovat.vercel.app/dashboard/blogcaster

## How It Works

```
Pick post (RSS or Search Console) ──> Health check ──> LLM formatting per network ──> Publish to each network ──> Save record ──> Report metrics
```

Nine FastMCP servers (stdio transport) do the work, coordinated by a central orchestrator:

| MCP Server | Role |
|---|---|
| **rss-fetcher** | Fetches Hugo RSS feeds and individual posts, converts articles to Markdown, runs the pre-share health check |
| **gsc-fetcher** | Reads page performance (clicks, impressions, CTR, position) from Google Search Console |
| **record-keeper** | Tracks published posts in JSON and prevents duplicates |
| **linkedin-poster** | Posts to a LinkedIn personal profile with an article card |
| **facebook-poster** | Posts to each brand's Facebook Page via the Graph API |
| **devto-poster** | Cross-posts full articles to each brand's Dev.to organization |
| **bluesky-poster** | Posts to each brand's Bluesky account with a link card |
| **mastodon-poster** | Posts to each brand's mastodon.social account with the featured image |
| **x-poster** | Posts to X (Twitter) via tweepy (currently paused, see below) |

Each network is posted to independently: one failing never blocks the others.

## Operating Modes

### Auto Mode

Give a platform ID. The agent picks a post that hasn't been shared yet and shares it.

```bash
python -m agent_engine.social_agent.main --auto --platform aspose-cloud
```

Two ways to pick the post (`--strategy`):

- **`latest`** (default): the newest unshared post from the blog's RSS feed.
- **`gsc`**: an older post that ranks in Google but gets few clicks, taken from Google Search Console. It only considers English pages at least 28 days old, in position 30 or better, with 20+ impressions; pages with a CTR of 3% or lower come first.

### Manual Mode

Give a specific blog post URL. The agent detects the brand from the URL, then shares it. Also used to retry the networks that failed for a URL shared earlier.

```bash
python -m agent_engine.social_agent.main --url "https://blog.aspose.com/some-post"
```

## Prerequisites

- Python 3.10+ (CI uses 3.12)
- An OpenAI-compatible LLM endpoint (our self-hosted GPT-OSS)
- Credentials for each network you want to post to:
  - **LinkedIn:** OAuth 2.0 access token with `w_member_social` scope
  - **Facebook:** a Page Access Token per brand with `pages_read_engagement` and `pages_manage_posts`
  - **Dev.to:** an API key, and the brand's Dev.to organization ID in the registry
  - **Bluesky:** a handle and app password per brand
  - **Mastodon:** an access token per brand (scopes `read:accounts`, `write:statuses`, `write:media`)
  - **X:** OAuth 1.0a credentials with Read and Write permissions
- For the `gsc` strategy: a Google service account key with access to the Search Console property

## Setup

### 1. Clone the project

```bash
git clone https://gitlab.recruitize.ai/sialkot/lahore-aspose/lahore-blogs-team/BlogCaster.git
cd BlogCaster
```

### 2. Install dependencies

```bash
pip install "mcp<2.0.0" feedparser httpx beautifulsoup4 aiofiles openai pydantic-settings tweepy google-auth python-dateutil
```

### 3. Configure environment variables

```bash
cp .env.example .env
```

`.env.example` lists every variable, grouped by network. The main groups:

| Variables | Purpose |
|---|---|
| `PROFESSIONALIZE_BASE_URL`, `PROFESSIONALIZE_API_KEY_2`, `PROFESSIONALIZE_LLM_MODEL` | LLM endpoint, key and model |
| `LINKEDIN_ACCESS_TOKEN`, `LINKEDIN_TOKEN_EXPIRES_AT` | LinkedIn token and its expiry date (shared by all brands) |
| `FACEBOOK_PAGE_ID`, `FACEBOOK_PAGE_ACCESS_TOKEN` | Default Facebook Page (used by `aspose-cloud`) |
| `FACEBOOK_{BRAND}_PAGE_ID`, `FACEBOOK_{BRAND}_PAGE_ACCESS_TOKEN` | Per-brand Facebook Pages, e.g. `FACEBOOK_GROUPDOCS_PAGE_ID` |
| `DEVTO_API_KEY`, `DEVTO_PUBLISH` | Dev.to key; set `DEVTO_PUBLISH=false` to save drafts instead of publishing |
| `BLUESKY_{PLATFORM_ID}_HANDLE`, `BLUESKY_{PLATFORM_ID}_APP_PASSWORD` (or `_PASSWORD`) | Per-brand Bluesky account, e.g. `BLUESKY_ASPOSE_CLOUD_HANDLE` |
| `MASTODON_{PLATFORM_ID}_ACCESS_TOKEN` | Per-brand Mastodon account, e.g. `MASTODON_GROUPDOCS_CLOUD_ACCESS_TOKEN` |
| `X_API_KEY`, `X_API_SECRET`, `X_ACCESS_TOKEN`, `X_ACCESS_TOKEN_SECRET` | X credentials (shared by all brands) |
| `GSC_SERVICE_ACCOUNT_KEY_PATH` | Path to the Google service account JSON key |
| `METRICS_GOOGLE_SCRIPT_URL_TEAM`, `METRICS_TOKEN_TEAM`, `METRICS_API_URL`, `METRICS_API_KEY` | Where run metrics are reported |

For Bluesky and Mastodon, `{PLATFORM_ID}` is the full platform ID uppercased with `-` turned into `_` (`aspose-cloud` → `ASPOSE_CLOUD`). For Facebook, `{BRAND}` is the part before the first `-` (see [Adding a New Blog Platform](#adding-a-new-blog-platform)). Dev.to, Bluesky and Mastodon are skipped for a brand that has no Dev.to org ID or credentials for them; Facebook falls back to the default Page.

> **Note:** `FACEBOOK_ASPOSE_*` is for the plain **`aspose`** platform (blog.aspose.com), a separate blog and Facebook Page from `aspose-cloud` (blog.aspose.cloud), which keeps using the default `FACEBOOK_PAGE_ID`/`FACEBOOK_PAGE_ACCESS_TOKEN`.

## LinkedIn Token Renewal

LinkedIn OAuth tokens expire every **60 days**. When the agent logs `LinkedIn token is invalid or expired`, follow these steps to renew:

### Step 1: Generate a new token

1. Go to [LinkedIn Developer Apps](https://www.linkedin.com/developers/apps)
2. Select your app
3. Go to the **Auth** tab
4. Under **OAuth 2.0 tools**, click **Generate token**
5. Select scopes: `w_member_social`, `openid`, `profile`
6. Authorize and copy the new token

> **Note:** Token generation works on **Safari** but may fail on Google Chrome. If you get errors in Chrome, switch to Safari.

### Step 2: Update credentials

1. Update `LINKEDIN_ACCESS_TOKEN` in your `.env` file (local)
2. Update `LINKEDIN_ACCESS_TOKEN` in GitHub repo **Settings > Secrets and variables > Actions** (for GitHub Actions)
3. Update `LINKEDIN_TOKEN_EXPIRES_AT` to the new expiry date (today + 60 days):

```
LINKEDIN_TOKEN_EXPIRES_AT=2026-07-19
```

The agent prints a console warning when the token is within 7 days of expiring, so you can renew proactively.

### Expiry Alert (GitHub Issue)

Since LinkedIn doesn't support automated token renewal (unlike Facebook — see below), a scheduled workflow (`.github/workflows/linkedin-token-alert.yml`) runs every 2 weeks (1st and 15th) and checks the `LINKEDIN_TOKEN_EXPIRES_AT` repo **variable** (Settings → Secrets and variables → Actions → **Variables** tab, not Secrets — it's just a date). It automatically opens a GitHub issue titled "LinkedIn token expiring soon" once 14 days or fewer remain — the wider 14-day threshold (vs. the biweekly check interval) guarantees the alert can't be missed between runs. The issue includes the renewal steps above and auto-closes itself once you update the variable to a date more than 14 days out.

Remember: after renewing the token, update **both** `LINKEDIN_ACCESS_TOKEN` (secret) and `LINKEDIN_TOKEN_EXPIRES_AT` (variable) — the alert only clears once the variable reflects the new expiry.

## Facebook Token Auto-Renewal

Unlike LinkedIn, Facebook Page tokens *can* be renewed automatically without a browser login, because Meta allows re-exchanging a still-valid long-lived user token for a fresh one via API. A scheduled workflow (`.github/workflows/facebook-token-renewal.yml`) does this on the **1st of every month**, well inside the ~60-day expiry window, for the Aspose.Cloud, GroupDocs.Cloud, Conholdate, and Aspose pages.

### How it works

1. `scripts/renew_facebook_tokens.py` exchanges the stored long-lived user token for a fresh one (`fb_exchange_token` grant) for each brand.
2. It re-derives that brand's Page Access Token from the refreshed user token.
3. The workflow pushes both refreshed values back into the repo's GitHub Actions secrets via `gh secret set`, using a dedicated PAT.

### One-time setup

Each brand (Aspose.Cloud, GroupDocs.Cloud, Conholdate, Aspose) has its **own** Facebook App, so credentials are not shared between them.

| Variable | Where to get it |
|---|---|
| `FACEBOOK_APP_ID` / `FACEBOOK_APP_SECRET` | [Facebook Developer Apps](https://developers.facebook.com/apps) → select the app tied to the Aspose.Cloud page → Settings → Basic |
| `FACEBOOK_USER_ACCESS_TOKEN` | [Graph API Explorer](https://developers.facebook.com/tools/explorer/) → select that same app → Generate Access Token → grant `pages_read_engagement`, `pages_manage_posts` (this seeds the automation; only needs to be pasted in once) |
| `FACEBOOK_GROUPDOCS_APP_ID` / `FACEBOOK_GROUPDOCS_APP_SECRET` | Same steps, but select the app tied to the GroupDocs.Cloud page |
| `FACEBOOK_GROUPDOCS_USER_ACCESS_TOKEN` | Same steps, with the GroupDocs app selected in Graph API Explorer |
| `FACEBOOK_CONHOLDATE_APP_ID` / `FACEBOOK_CONHOLDATE_APP_SECRET` | Same steps, but select the app tied to the Conholdate page |
| `FACEBOOK_CONHOLDATE_USER_ACCESS_TOKEN` | Same steps, with the Conholdate app selected in Graph API Explorer |
| `FACEBOOK_ASPOSE_APP_ID` / `FACEBOOK_ASPOSE_APP_SECRET` | Same steps, but select the app tied to the plain Aspose (blog.aspose.com) page |
| `FACEBOOK_ASPOSE_USER_ACCESS_TOKEN` | Same steps, with the Aspose app selected in Graph API Explorer — **must** grant `pages_manage_posts`, not just `pages_read_engagement`, or posting will fail with `(#200) Insufficient permissions to post` |
| `FACEBOOK_TOKEN_RENEWAL_PAT` | A **fine-grained GitHub PAT**, scoped to this repo only, with the "Secrets" repository permission set to Read and write. Lets the workflow call `gh secret set`. |

Add all of the above to GitHub repo **Settings → Secrets and variables → Actions** (the app/user-token ones also belong in your local `.env` if you want to test the script locally).

After that, renewal is fully automatic — the workflow keeps overwriting `FACEBOOK_USER_ACCESS_TOKEN`, `FACEBOOK_PAGE_ACCESS_TOKEN`, `FACEBOOK_GROUPDOCS_USER_ACCESS_TOKEN`, `FACEBOOK_GROUPDOCS_PAGE_ACCESS_TOKEN`, `FACEBOOK_CONHOLDATE_USER_ACCESS_TOKEN`, `FACEBOOK_CONHOLDATE_PAGE_ACCESS_TOKEN`, `FACEBOOK_ASPOSE_USER_ACCESS_TOKEN`, and `FACEBOOK_ASPOSE_PAGE_ACCESS_TOKEN` with fresh values each month, so you should never need to manually regenerate a Facebook token again unless the automation itself fails (e.g. an app credential is revoked).

To test manually: **Actions → Facebook Token Renewal → Run workflow**.

## Facebook Page Setup

Facebook requires a **Page Access Token** (not a User Access Token) to post to a Page. Follow these steps:

### Step 1: Create a Facebook App

1. Go to [Facebook Developers](https://developers.facebook.com/) and create an app (type: Business)
2. Add the "Facebook Login for Business" product to your app

### Step 2: Get a User Access Token

1. Go to the [Graph API Explorer](https://developers.facebook.com/tools/explorer/)
2. Select your app from the dropdown
3. Click "Generate Access Token"
4. Grant these permissions: `pages_read_engagement`, `pages_manage_posts`

### Step 3: Exchange for a Page Access Token

The User token gives you access to your Pages, but you need the **Page's own token** to post. Run:

```bash
curl "https://graph.facebook.com/v21.0/me/accounts?access_token=YOUR_USER_TOKEN"
```

This returns a list of Pages you manage:

```json
{
  "data": [
    {
      "access_token": "EAAxxxxx_PAGE_TOKEN_xxxxx",
      "name": "Your Page Name",
      "id": "123456789012345"
    }
  ]
}
```

Copy the `access_token` and `id` from the Page entry.

### Step 4: Verify the Page Token

```bash
curl "https://graph.facebook.com/v21.0/me?access_token=YOUR_PAGE_TOKEN"
```

This should return the **Page's** name and ID (not your personal name). If it shows the Page name, the token is correct.

### Step 5: Update `.env`

```
FACEBOOK_PAGE_ID=123456789012345
FACEBOOK_PAGE_ACCESS_TOKEN=EAAxxxxx_PAGE_TOKEN_xxxxx
```

### Step 6: Test

```bash
python -m agent_engine.social_agent.main --url "https://blog.aspose.com/some-post" --target facebook
```

### Common Mistake: Using a User Token Instead of a Page Token

If you see this error:

```
Insufficient permissions to post: (#200) If posting to a group, requires app being
installed in the group...
```

You are using a **User Access Token** instead of a **Page Access Token**. Go back to Step 3 and use the `me/accounts` endpoint to get the Page's own token.

### Token Expiration & Long-Lived Tokens

Tokens from the Graph API Explorer expire in ~1 hour. For production use, exchange for a **long-lived token** (~60 days):

**1. Exchange short-lived User Token for a long-lived User Token:**

```bash
curl -G "https://graph.facebook.com/v19.0/oauth/access_token" \
  --data-urlencode "grant_type=fb_exchange_token" \
  --data-urlencode "client_id=YOUR_APP_ID" \
  --data-urlencode "client_secret=YOUR_APP_SECRET" \
  --data-urlencode "fb_exchange_token=YOUR_SHORT_LIVED_USER_TOKEN"
```

Response:

```json
{
  "access_token": "LONG_LIVED_USER_TOKEN",
  "token_type": "bearer",
  "expires_in": 5183423
}
```

`expires_in` is in seconds (~60 days).

**2. Exchange long-lived User Token for a Page Token:**

```bash
curl "https://graph.facebook.com/v19.0/me/accounts?access_token=LONG_LIVED_USER_TOKEN"
```

The Page Access Token returned from a long-lived User Token **does not expire**. Copy the `access_token` and `id` from your Page entry and update `.env` / GitHub Actions secrets.

**3. Verify your token:**

```bash
curl "https://graph.facebook.com/v19.0/debug_token?input_token=YOUR_PAGE_TOKEN&access_token=YOUR_APP_ID|YOUR_APP_SECRET"
```

Check `expires_at` — a value of `0` means the token never expires.

**Security notes:**
- Never expose `client_secret` in frontend code
- Store tokens in environment variables or GitHub Actions secrets
- Rotate credentials immediately if exposed

## Usage

All commands run from the project root.

```bash
# Share the newest unshared post for a brand
python -m agent_engine.social_agent.main --auto --platform aspose

# Share an underperforming post picked from Google Search Console
python -m agent_engine.social_agent.main --auto --platform aspose --strategy gsc

# Share a specific URL (or retry the networks that failed for it)
python -m agent_engine.social_agent.main --url "https://blog.aspose.com/some-post"

# Post to one network only: linkedin, facebook, devto, bluesky, mastodon or x (default: all)
python -m agent_engine.social_agent.main --url "https://blog.aspose.com/some-post" --target bluesky

# Dry run: pick the post and write every network's text, but publish and record nothing
python -m agent_engine.social_agent.main --auto --platform aspose --dry-run

# Skip reporting metrics to the dashboard (handy while testing)
python -m agent_engine.social_agent.main --auto --platform aspose --no-metrics

# List available platforms
python -m agent_engine.social_agent.main --auto
```

Run with no arguments to see the full usage help.

## Post Formats

| Network | What gets posted |
|---|---|
| **LinkedIn** | 60–100 words with the hook up front and 3–5 hashtags, plus a clickable article card (title, description, uploaded thumbnail). |
| **Facebook** | 30–60 words with a call to action and 3–5 hashtags, posted as a photo post with the featured image; falls back to a link post when there's no image. |
| **Dev.to** | The full article converted from the blog's HTML to Markdown, with cover image, LLM-picked tags and `canonical_url` pointing at the blog. |
| **Bluesky** | Up to 300 characters with 2–3 hashtags and a link card (title, description, thumbnail). |
| **Mastodon** | Text with 3–4 CamelCase hashtags, the blog URL, and the featured image attached with the post title as alt text. |
| **X** | One punchy sentence with 2–3 hashtags and the URL, within 280 characters. |

Every shared link carries UTM tags (`utm_source=<network>&utm_medium=social&utm_campaign=<campaign>`) when the platform has `utm_campaign` set in the registry. Dev.to's `canonical_url` always uses the clean URL.

The featured image is checked before use: when a page's `og:image` is broken, the first working image in the article is used instead.

### Dev.to rules

Dev.to flagged the account in November 2026 for teaser posts that only linked to the blog, so cross-posts are now full articles with guardrails:

- Only developer tutorials: the post needs code, at least 300 prose words, and a title that doesn't look like an announcement or promotion.
- At most one Dev.to post per brand every 20 hours.
- Set `DEVTO_PUBLISH=false` to create drafts instead of publishing.

## Pre-Share Health Check

Before a post is shared, its page is checked for problems the blog team should fix:

- Featured image (`og:image` / `twitter:image`) loads and is an image
- Link-preview tags (`og:title`, `og:description`, `og:image`) are present
- Meta description is present and 50–160 characters
- Images and outbound links in the article load (up to 30 of each)
- The canonical tag points at the page itself

The check never blocks sharing. Each issue is logged on its own line for the dashboard:

```
HEALTH_CHECK | <brand> | <post url> | <issue type> | <detail>
HEALTH_CHECK | <brand> | <post url> | OK | no issues found
```

## Duplicate Prevention & Per-Platform Retry

Results are tracked per network in `content/records/published_record.json`. In **Auto Mode**, a URL that already has a record is skipped. In **Manual Mode**, a URL that succeeded on some networks but not others is retried only on the ones that failed.

URLs are normalized (lowercased, trailing slashes and query parameters removed), so `https://blog.aspose.com/post/` and `https://blog.aspose.com/post?utm=123` count as the same post.

A record is saved only when at least one network succeeds, so a run where everything failed can be retried.

## Metrics & Dashboard

Each run reports its metrics (brand, posts found, results per network, LLM token usage, run duration, status) to the team Google Sheet and the production metrics API, which feed the [BlogCaster dashboard](https://blog-dashboard-lovat.vercel.app/dashboard/blogcaster). The dashboard also reads the `HEALTH_CHECK` log lines. Use `--no-metrics` to skip reporting.

## Automation (GitHub Actions)

Each brand has its own workflow that runs twice a week at 05:00 UTC: one run shares the newest post, the other uses the Search Console strategy. After the run, the updated `published_record.json` is committed back to `main`.

| Workflow | Platform | Latest | GSC |
|---|---|---|---|
| `blogcaster.yml` (Aspose Cloud) | `aspose-cloud` | Monday | Friday |
| `blogcaster-groupdocs-cloud.yml` | `groupdocs-cloud` | Tuesday | Thursday |
| `blogcaster-conholdate.yml` | `conholdate` | Wednesday | Saturday |
| `blogcaster-aspose.yml` | `aspose` | Sunday | Monday |

Every workflow can also be run by hand (**Actions → Run workflow**) with a mode, platform, target network, URL and strategy.

Maintenance workflows:

| Workflow | Schedule | What it does |
|---|---|---|
| `facebook-token-renewal.yml` | 1st of each month | Renews every brand's Facebook tokens (see Facebook Token Auto-Renewal) |
| `linkedin-token-alert.yml` | 1st and 15th | Opens a GitHub issue when the LinkedIn token is 14 days from expiring |
| `mirror-conholdate.yml` | Every push to `main` | Mirrors `main` to `github.com/conholdate/blog-caster` |

The BlogCaster workflows also push their records commit to the conholdate mirror, since commits pushed by a workflow don't trigger `mirror-conholdate.yml`. Mirroring uses the `CONHOLDATE_PUSH_TOKEN` secret, a classic PAT with the `repo` and `workflow` scopes.

## Adding a New Blog Platform

Adding a new brand needs **no code changes**, only configuration.

### 1. Add to the platform registry

Add an entry to `registry/platforms_registry.json`:

```json
{
  "id": "conholdate",
  "name": "Conholdate Blog",
  "url": "https://blog.conholdate.com",
  "rss_feed": "https://blog.conholdate.com/index.xml",
  "active": true,
  "devto_org_id": 15879,
  "utm_campaign": "blogcaster"
}
```

| Field | Meaning |
|---|---|
| `id` | Platform ID used with `--platform` and in credential names |
| `url`, `rss_feed` | Blog home page and its Hugo RSS feed (the `url` is also the Search Console property) |
| `active` | Set `false` to disable the platform |
| `devto_org_id` | Dev.to organization to cross-post to; `null` skips Dev.to |
| `utm_campaign` | Adds UTM tags to shared links; leave out for none |

Current platforms: `aspose` (blog.aspose.com), `aspose-cloud` (blog.aspose.cloud), `groupdocs` (blog.groupdocs.com, not scheduled), `groupdocs-cloud` (blog.groupdocs.cloud), `conholdate` (blog.conholdate.com).

### 2. Add the brand's credentials

Add them to your `.env` locally and as GitHub Actions secrets:

- **Bluesky / Mastodon:** `BLUESKY_{PLATFORM_ID}_HANDLE`, `BLUESKY_{PLATFORM_ID}_APP_PASSWORD`, `MASTODON_{PLATFORM_ID}_ACCESS_TOKEN`, using the full platform ID (`groupdocs-cloud` → `GROUPDOCS_CLOUD`).
- **Facebook:** `FACEBOOK_{BRAND}_PAGE_ID` and `FACEBOOK_{BRAND}_PAGE_ACCESS_TOKEN`, where `{BRAND}` is the part of the platform ID before the first `-`, uppercased. Without them, the default `FACEBOOK_PAGE_ID` / `FACEBOOK_PAGE_ACCESS_TOKEN` are used.
- **LinkedIn, Dev.to and X** credentials are shared by all brands.

**Facebook exception:** `aspose-cloud` is hardcoded to the default `FACEBOOK_PAGE_ID`/`FACEBOOK_PAGE_ACCESS_TOKEN`, because its brand prefix (`aspose`) would otherwise collide with the separate `aspose` platform. If you add a hyphenated platform whose prefix collides with an existing platform ID, apply the same exclusion in `mcp_tools.py` and `orchestrator.py`.

| Platform ID | Facebook env vars |
|---|---|
| `aspose-cloud` | `FACEBOOK_PAGE_ID` + `FACEBOOK_PAGE_ACCESS_TOKEN` (default, hardcoded) |
| `groupdocs-cloud` | `FACEBOOK_GROUPDOCS_PAGE_ID` + `FACEBOOK_GROUPDOCS_PAGE_ACCESS_TOKEN` |
| `conholdate` | `FACEBOOK_CONHOLDATE_PAGE_ID` + `FACEBOOK_CONHOLDATE_PAGE_ACCESS_TOKEN` |
| `aspose` | `FACEBOOK_ASPOSE_PAGE_ID` + `FACEBOOK_ASPOSE_PAGE_ACCESS_TOKEN` |

### 3. Create a GitHub Actions workflow

Copy an existing workflow (e.g. `.github/workflows/blogcaster-groupdocs-cloud.yml`) and change:

- `name`: `BlogCaster — Your Brand`
- `schedule`: two days that don't overlap with existing workflows, and the GSC day in the "Resolve strategy" step
- the default platform ID
- the brand-specific secret names (Facebook, Bluesky, Mastodon)

### 4. Test

```bash
python -m agent_engine.social_agent.main --auto --platform your-platform --dry-run
python -m agent_engine.social_agent.main --auto --platform your-platform --target facebook
```

Then trigger the workflow by hand (**Actions → Run workflow**) and confirm the scheduled runs fire on the expected days.

## Project Structure

```
BlogCaster/
├── agent_engine/social_agent/
│   ├── main.py                     # CLI entry point
│   ├── config.py                   # Pydantic BaseSettings config
│   ├── agent_logic/orchestrator.py # Core workflow (auto + manual modes, strategies, Dev.to rules)
│   ├── tools/mcp_tools.py          # MCP server wrappers
│   └── utils/
│       ├── helpers.py              # Logger, registry, credentials, UTM helpers
│       ├── llm_service.py          # LLM formatting via the OpenAI SDK
│       ├── metrics.py              # Run metrics for the dashboard
│       └── prompts.py              # Per-network prompt templates
├── mcp-servers/
│   ├── rss-fetcher/                # RSS parsing, HTML→Markdown, health check
│   ├── gsc-fetcher/                # Google Search Console page stats
│   ├── record-keeper/              # JSON record storage
│   ├── linkedin-poster/
│   ├── facebook-poster/
│   ├── devto-poster/
│   ├── bluesky-poster/
│   ├── mastodon-poster/
│   └── x-poster/
├── registry/platforms_registry.json  # Blog platform registry
├── content/records/published_record.json  # What was shared where
├── scripts/renew_facebook_tokens.py  # Facebook token renewal
├── .github/workflows/              # Scheduled runs, token upkeep, mirroring
├── logs/logs.txt                   # Application logs
└── .env.example                    # Credential template
```

## Logs

All operations are logged to `logs/logs.txt` with timestamps. The console shows INFO messages; the log file keeps DEBUG detail.

```
2026-03-17 03:28:49 | INFO     | social_agent | Starting Auto Mode for platform: aspose
2026-03-17 03:28:50 | INFO     | social_agent | Fetched 10 posts from RSS feed
2026-03-17 03:28:51 | INFO     | social_agent | Selected unpublished post: "Convert OneNote..." — https://...
2026-03-17 03:28:58 | INFO     | social_agent | LLM formatted post (102 words)
2026-03-17 03:29:01 | INFO     | social_agent | LinkedIn post successful: post_id=urn:li:share:...
2026-03-17 03:29:01 | INFO     | social_agent | Record saved for https://...
```

## Troubleshooting

| Issue | Solution |
|---|---|
| `PROFESSIONALIZE_BASE_URL is not set` | Create `.env` from `.env.example` and fill in the LLM credentials |
| `LinkedIn token is expired or invalid (401)` | Generate a new LinkedIn token (see LinkedIn Token Renewal above) |
| `Insufficient permissions (403)` on LinkedIn | Make sure the token has the `w_member_social` scope |
| `Facebook token is expired or invalid` | Run the Facebook Token Renewal workflow, or get a new Page Access Token |
| `Insufficient permissions to post: (#200)` | You are using a User token instead of a Page token; use `me/accounts` to get the Page token |
| Dev.to skipped: "too short", "promo" or "already posted" | Expected: the Dev.to rules only cross-post tutorials, at most once per brand per 20 hours |
| Bluesky or Mastodon skipped for a brand | Its `BLUESKY_{PLATFORM_ID}_*` or `MASTODON_{PLATFORM_ID}_ACCESS_TOKEN` credentials are missing |
| `--strategy gsc` finds no candidate | No page passes the filters (English, 28+ days old, position ≤ 30, 20+ impressions, not already shared) |
| `No valid unpublished posts found` | Every post in the RSS feed is already shared or unreachable; wait for new posts or use `--strategy gsc` |
| X posting fails | The X API now needs paid credits for posting; X is paused |
| API rate limit (429) | Wait a few minutes and try again |
| `Platform 'xxx' not found` | Check `registry/platforms_registry.json` for the available IDs |

## Current Status

- Live for blog.aspose.com, blog.aspose.cloud, blog.groupdocs.cloud and blog.conholdate.com, with eight scheduled runs a week.
- LinkedIn, Facebook, Dev.to, Bluesky and Mastodon are active for all four brands.
- X posting is paused because the X API now charges for posting.
- blog.groupdocs.com is in the registry but not on a schedule.

## Future Developments

- **More brands:** put blog.groupdocs.com on a schedule and onboard other team blogs.
- **More places to publish:** cross-post full articles to Medium, Blogger or WordPress.
- **Prompts in config:** move tone and length settings to YAML so non-developers can tweak them.
- **Parallel LLM calls:** format all networks at once with `asyncio.gather()` instead of one after another.
- **REST API / web UI:** expose the orchestrator over FastAPI to trigger runs and review posts.
- **Lightweight connectors:** as networks grow, consider plugins instead of one MCP subprocess per network.
- **Resume X posting** if the API becomes affordable again.
