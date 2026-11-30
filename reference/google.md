# Google: Analytics, Search Console and Business Profile

Everything here is for a site that has **its own verified domain** (`get_site` answers it as `domain`; it is `null` while the site
only has a subdomain of the installation). Until then every Google tool is refused and says why. All of them need a key with the
**Google** scope - the owner grants it on purpose, so if a call is refused with `403`, tell the owner instead of retrying.

## Look before you act

1. `get_google_status` - `domain`, `available` (and `reason` when it is not), whether the **Analytics** tag and the **Search Console**
   verification tag are in the head, and whether a **Business Profile** location is chosen. No secret is ever in it.
2. If `available` is false, stop: the owner has to add the domain in *Settings, Addresses* and verify it first.
3. The owner must also have **connected Google** in *Settings, Google* **after** the domain was verified, so the Search Console and
   Analytics permissions were granted. A refusal that says "Connect again" means exactly that - say so; do not retry.

## Analytics

- `setup_analytics` - finds the GA4 property that already measures this domain (www counts as the same site) or creates a property
  and a web stream, and stores the measurement id as the page's tag. Pressing it again reuses what exists.
- `analytics_report` - users, sessions and views over the last days, grouped by `pages` (default), `sources`, `countries`,
  `devices` or `days`.
- `set_google_tags` writes the `G-…` id by hand when the owner already has one; send only what changes, `""` removes it.

## Search Console

- `setup_search_console` - one call: Google gives a verification tag, the page serves it, Google checks it, the property
  (`https://<domain>/`) is added and the sitemap is submitted. The answer lists each step; a step that failed stops the rest.
- The sitemap submitted is the site's own `https://<domain>/sitemap.xml`; `robots.txt` and `llms.txt` sit beside it on the same domain and are made by the platform (see SKILL.md, Quality bar -> SEO and GEO files).
- `search_console_queries` - clicks, impressions, click rate and average position by `query` (default), `page`, `country`,
  `device` or `date`. The data lags about two days, and the site has to be in Search Console first.

### Why pages are not indexed, and the fix

After `publish_page` or `publish_post`, call `page_speed` with the row's `kind` and `id`: the platform measures a page by itself a few
seconds after it is published, so the stored result is usually there (not yet measured means wait a moment and read again). Fix what
scores below 90 - heavy images (resize, serve smaller), missing alt text or title, layout shift - then measure again once with
`run: true`. It takes up to a minute and spends the platform's quota, so once per round of fixes, never in a loop.

`index_report` inspects the site's own public addresses (the first 20 by default, 50 at most - Google limits inspections) and groups
them by the status Google gave; `inspect_url` does the same for one address. Each group says what to do. Work through them in this order
and **tell the owner what you found before changing anything that is live**:

| Status (Search Console's words) | What it means | What you do |
|---|---|---|
| Submitted and indexed | fine | nothing |
| Not found (404) | the address answers 404 | the page moved or was removed: `create_redirect` (301) to the page that replaced it, or remove the link / sitemap entry |
| Page with redirect | the address redirects | fine if intended; the sitemap should list the final address; check `list_redirects` for chains and loops |
| Duplicate / alternate page with proper canonical / Google chose a different canonical | two addresses show one page | `create_redirect` from the duplicate to the main address, or make the pages different |
| Excluded by 'noindex' tag | the page asks not to be indexed | if it should be found: `update_page` with `seo.indexable: true`, publish; if not, leave it |
| Blocked by robots.txt | robots.txt disallows it | the platform writes robots.txt: check the page is public and indexable; ask the owner |
| Soft 404 | the page looks empty or like an error | real content, or a 301, or a real 404 |
| Crawled - currently not indexed | Google read it and chose not to index yet | improve it (unique title and description, real content, links to it from other pages), then wait |
| Discovered - currently not indexed | Google knows it, has not read it | link to it from the home page or a related page, then wait |
| URL is unknown to Google | never seen | in the sitemap (`setup_search_console` submits it again) and linked from another page |

**You cannot ask Google to index a page.** Google offers no call for it on ordinary pages (the Indexing API is for job postings and
live-stream pages only), so after the cause is fixed tell the owner to open the address in Search Console and press **Request
indexing** (and, for several pages, that `setup_search_console` submits the sitemap again). Do not claim a page "was submitted".

Redirects (`list_redirects`, `create_redirect`, `update_redirect`, `delete_redirect`): an address is the path inside the language
(`old-blog/post`), the answer to a crawler is a real 301 (or 302 when you say so), and **a key redirects to a page of this site only**.
One old address has one row. The destination must answer 200: never another redirect, a 404 or the address itself. `old-blog/*` ->
`blog/*` moves a whole folder and carries the rest of the address over; it is the only pattern (a `*` at the very end, no regular
expressions), an exact address wins over it and the longest folder wins over a shorter one. After adding redirects for the 404s, tell
the owner they can use "Validate fix" in Search Console.

## Business Profile

- `business_info` - the phone, opening hours, address, website and category. The site keeps its own copy, imported from the profile by the
  owner (Settings, Google) or by `business_info {import: true}`; the home page states it as `LocalBusiness` structured data and the
  shortcodes `[gl-business-phone]`, `[gl-business-address]`, `[gl-business-hours]` and `[gl-business-info]` (all three) draw it where a
  design places them (footer, contact page). Before editing a contact page, call it: use these shortcodes instead of typing a number or hours
  by hand, so Google stays the one source. After the owner changes hours in Google, `{source: "google"}` shows what differs and
  `{import: true}` refreshes the copy. A site that imported nothing renders the shortcodes empty.
- `business_reviews` - the newest reviews of the location the owner chose, with the average and the total.
- `reply_to_review` and `create_business_post` are **public**: customers read them under the business's name. Write the text, **show
  it to the owner and wait for their agreement**, then call. A reply is at most 4096 characters, a post 1500, in the language of the
  review or of the audience.
- **Announce a blog post on the profile.** After `publish_post`, offer the owner a Business Profile post for it, and only after they
  agree call `create_business_post` with: `summary` = the post's title and one or two sentences from its excerpt (no more than 1500
  characters, in the post's language), `learnMoreUrl` = the post's public address `https://<domain>/<path>` (check it opens first),
  `photoUrl` = its featured image's public `https://` address. Show all three to the owner first. Offer it once per post; never
  publish drafts, and never call it from a loop over old posts. A `learnMoreUrl` or `photoUrl` that is not `https` is refused.
- There is no tool to change opening hours or the description: a wrong value there is seen by every customer.

## What to tell the owner

Say which of the three are connected, what each shows now, and - when something is missing - the one step they must take (verify the
domain, connect Google again, or choose a Business Profile location). Do not paste numbers you did not read.
