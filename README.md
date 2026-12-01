# Transfermarkt Scraper — Market Values, Squads and Transfers in Python

[![release](https://img.shields.io/github/v/release/2scraper/transfermarkt-scraper?sort=semver)](https://github.com/2scraper/transfermarkt-scraper/releases)
[![tests](https://github.com/2scraper/transfermarkt-scraper/actions/workflows/tests.yml/badge.svg)](https://github.com/2scraper/transfermarkt-scraper/actions/workflows/tests.yml)
[![canary](https://github.com/2scraper/transfermarkt-scraper/actions/workflows/canary.yml/badge.svg)](https://github.com/2scraper/transfermarkt-scraper/actions/workflows/canary.yml)
[![Python](https://img.shields.io/badge/python-3.9%2B-blue)](https://www.python.org/)
[![licence](https://img.shields.io/badge/licence-MIT-lightgrey)](LICENSE)
[![engines](https://img.shields.io/badge/engines-Playwright%20%7C%20Selenium%20%7C%20pyppeteer%20%7C%20CDP%20%7C%20Scraper%20API-informational)](#engines)
[![runs without an account if AWS WAF passes your IP](https://img.shields.io/badge/runs%20without%20an%20account-if%20AWS%20WAF%20passes%20your%20IP-yellow)](#what-the-2captcha-products-are-for-here)

**Transfermarkt scraper** — an open-source (MIT) Python tool that reads transfermarkt.com market-value rankings, club squads, the latest-transfers ledger and player profiles, and writes them to JSON or CSV. The site is fronted by AWS WAF on CloudFront, and whether it challenges you depends on your address on the day: on 2026-09-16 a bare datacentre address drew a captcha on 8 of 10 requests, while later that day six other network positions drew none — so the repo ships a probe to test your own address first. Use it to build football market-value datasets, or to compare two runs of the same page.

Scrapes **transfermarkt.com**: player market-value rankings, a club's full
squad, the latest-transfers ledger, and individual player profiles. JSON or
CSV, two row schemas (players and transfers — see below for why not one),
and a run-metadata sidecar that says whether the result is complete.

**The documented default path is 2Captcha's Scraping Browser API**, over
`--cdp-endpoint`: a browser you neither run nor patch, carrying its own exit
and a persistent profile, so it answers "where do I run this from" and "what
launches Chromium" at once. The **captcha solver** (`--twocaptcha-key`) sits
behind it as the fallback, for a challenge that reaches the page anyway.

That is the default because *getting* the page is the part that depends on
where you run from. This site is fronted by **AWS WAF on CloudFront**, and
whether it challenges you is a property of your address on the day, not of
the site — so this repo ships the probe that answers it for your address
instead of a number to trust:

```bash
bash tools/waf_probe.sh 10 market-values
```

If that comes back clean, a local engine needs neither product. See
"What the 2Captcha products are for here" for what each one buys.

Engines: **Playwright** (the primary local engine, and the only one with
`--concurrency`), **Selenium**, **pyppeteer**, and **`scraper_api_client.py`**,
a plain-HTTP fourth engine that talks to 2Captcha's **Scraper API** directly.
The pages themselves need no JavaScript, so the browserless engine parses
them completely.

---

## Example output

One record from [`sample_output.json`](sample_output.json), a market-values
listing row parsed from a real capture on 2026-09-10 — every column, in the
output's order (the detail-only fields are null on a listing row and filled
by `--mode player`):

```json
{
  "source": "transfermarkt.com",
  "scraped_at": "2026-09-10T08:21:28.159063+00:00",
  "url": "https://www.transfermarkt.com/x/profil/spieler/937958",
  "sku": "937958",
  "title": "Lamine Yamal",
  "image_url": "https://img.a.transfermarkt.technology/portrait/small/937958-1773173768.jpg?lm=4711",
  "price": 220000000.0,
  "currency": "EUR",
  "price_source": "listing",
  "category": "market-values",
  "rank": 1,
  "page": 1,
  "row_index": 0,
  "position": "Right Winger",
  "shirt_number": null,
  "age": 19,
  "nationality": "Spain",
  "nationalities": [
    "Spain"
  ],
  "club": "FC Barcelona",
  "club_id": "131",
  "full_name": null,
  "birth_date": null,
  "birth_place": null,
  "height_m": null,
  "agent": null,
  "league": null,
  "league_id": null,
  "joined_date": null,
  "contract_until": null,
  "market_value_last_update": null,
  "caps": null,
  "international_goals": null
}
```

Full sample: [`sample_output.json`](sample_output.json) · 26 rows, collected
2026-09-10 (25 market-values rows and 1 player profile). `--mode transfers`
writes a different row, described under
[Two kinds of row, not one](#two-kinds-of-row-not-one).

## Requirements and access

| | |
|---|---|
| Runtime | Python 3.9 or newer (the offline suite runs on 3.9 and 3.12 in CI); Playwright with its Chromium (the primary local engine); Selenium or pyppeteer as alternatives, one per virtualenv; `scraper_api_client.py` with no browser at all |
| Coverage | transfermarkt.com and four more Transfermarkt sites (`.de`, `.world`, `.co.kr`, `.jp`): the market-value ranking, a club's squad, the latest-transfers ledger and player profiles. Every value is in EUR. See [Coverage and limitations](#coverage-and-limitations) |
| Required for the documented scenario | **It depends on your address.** The site is fronted by AWS WAF on CloudFront. Where it lets your address through — a Hetzner datacentre address on 2026-11-18, GitHub runners every week — a local engine needs no key, proxy or account. Where it serves a captcha, the README's documented default is the **2Captcha Scraping Browser API** (`--cdp-endpoint`), with **captcha solving** (`TWOCAPTCHA_KEY`) as the fallback |
| Optional: 2Captcha Scraping Browser API | Its own exit and a persistent profile, no local Chromium; its auto-solve cleared 5 of 5 captchas on 2026-09-17, and did not on Singapore exits on 2026-10-21 |
| Optional: captcha solving | AWS WAF's captcha through `AmazonTask` with the page's own exit; at most one solve per page |
| Optional: proxies, fingerprint, Scraper API | `--proxy-file` for another exit; `--fingerprint` for a consistent device identity; `scraper_api_client.py` fetches pages over plain HTTPS through 2Captcha's Scraper API |
| Measured | 2026-11-18 at `2716be5`: probe and Quick start from a Hetzner datacentre address; weekly canary from a bare GitHub runner; captcha paths on 2026-09-17 and 2026-10-21. See [Verification](#verification) |

## Quick start

```bash
git clone https://github.com/2scraper/transfermarkt-scraper
cd transfermarkt-scraper
python3 -m venv .venv && . .venv/bin/activate
pip install -r requirements.txt -r requirements-playwright.txt
playwright install chromium

bash tools/waf_probe.sh 10 market-values      # how AWS WAF answers your address
python3 playwright_scraper.py --mode market-values
```

No key, proxy or `.env` for a first run. The probe counts every response that
carries an AWS WAF action. A **challenge** action is the silent JS check,
which the browser engines wait out by themselves: on 2026-11-18 the probe
reported 10 of 10 challenged from a datacentre address, and the Playwright
run from that address was complete without paying for anything. A
**captcha** action is the one that needs the Scraping Browser API or a key.

It writes three files to the current directory (`--out` sets the prefix):

* `transfermarkt_products.json` and `transfermarkt_products.csv` — one row
  per player (25 per ranking page);
* `transfermarkt_products.meta.json` — `status`, `stop_reason`, `mode`,
  `source` and which pages failed.

If the run does not end with exit 0:

* **exit 3, blocked** — a challenge or captcha stayed on the page: run the
  probe from the same machine, then use `--cdp-endpoint` or `--proxy-file`.
  See [What the 2Captcha products are for here](#what-the-2captcha-products-are-for-here).
* **exit 4, zero rows** — the site's answer really was nothing: an empty
  squad, or a club, player or URL that does not exist (`stop_reason:
  not_found`).
* **exit 5 or 6, not obtained or partial** — 5: nothing could be fetched or
  read (a dead exit, a server error after retries, a markup change, a failed
  2Captcha product call); 6: some pages fetched, then stopped. See
  [Exit codes](#exit-codes).

Setup, `.env` and exit codes for the whole family:
[How to run the 2scraper scrapers](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers).

## Coverage and limitations

The short version: four page kinds on five Transfermarkt hosts; two row
schemas (players and transfers); club names are not translated; on an
address that meets AWS WAF's captcha, no path got through on 2026-10-21.

### Known limitations

Stated plainly rather than discovered the hard way:

- **The ORIGINAL build/test environment for this repo could not complete a
  live browser connection to www.transfermarkt.com at all** — both a direct
  `requests` call and a local Playwright browser failed at the TCP/TLS
  layer there, traced to that *sandbox's own outbound allowlist* rejecting
  the destination, not to anything Transfermarkt did. **A second, separate
  environment (2026-09-10, during this v0.1 review) reached the site with a
  plain, unauthenticated `requests`-style fetch — no browser, no proxy, no
  `--cdp-url` — for all four page kinds**, each a complete, current page
  (120-360KB) with no challenge markup, and `product_parser`'s parsing
  functions run directly against that HTML produced the same shapes of row
  this README and `sample_output.json` report. That is real evidence a
  plain HTTP path works from AT LEAST ONE non-datacentre-flagged network,
  which is why `scraper_api_client.py` (the browserless fourth engine,
  below) exists and needs no `--cdp-url` by default. **That gap is now closed for
  all three browser engines and for the Docker image**: live runs from a
  home connection on 2026-09-16 each returned 25 rows at 100% price coverage
  from `--mode market-values --pages 1`, plus 50 rows from
  `--mode transfers --pages 2` and one full profile from
  `--mode player --player-id 418560`, every run `status=complete` and every
  pairing identical under `diff_runs.py`. Whether a known-datacentre IP is
  treated differently is a question about an address, and
  `tools/waf_probe.sh` is how you answer it for yours.
- **An AWS WAF captcha met on 2026-10-21 was not cleared — by any path.**
  Singapore exits drew the captcha on every request (curl 3 of 3 per
  session; the Scraping Browser on an SG profile every time). Measured on
  those exits:
  - the Scraping Browser's own auto-solve reported `solveFinished` (6-30 s),
    and the reload served the captcha again — the engine now passes it to
    the solver API instead of stopping there;
  - `AmazonTask` through the page's own exit returned a real
    `captcha_voucher` in ~10 s in 4 of 6 tries (the other 2:
    `existing_token` only), $0.00145 each;
  - the voucher is not the cookie: set raw it was refused; exchanged at
    `/voucher` beside the page's `challenge.js` it gives a token (HTTP 200),
    which the engine now does — and the page's OWN integration,
    `ChallengeScript.submitCaptcha(voucher)`, accepted it too;
  - after each of those, the page served the captcha again.
  So on those exits nothing this repo or the site's own widget does gets
  through, and why is not isolated. Other exits drew no captcha at all
  that day; use another profile or exit when one does.
- **Selenium cannot use the Scraping Browser API** (see the engine limits
  above), so on an address that meets the WAF, Playwright or pyppeteer is
  the engine to reach for. The solve path itself is now identical in all
  three.
- **Five hosts are supported** (`.com`, `.de`, `.world`, `.co.kr`, `.jp` —
  see "Locales" above). Other locale sites (`.es`, `.co.uk`, ...) were not
  checked and are refused with a reason.
- **Locale coverage is uneven and the transfers-listing fee-type text is
  English-only** — see "Locales" above for exactly what is and is not
  translated per locale.
- **`scraper_api_client.py` paginates market-values by `?page=N` only.**
  Since 2026-10-21 that is every engine's path for this mode (see "the
  gallery pagination trap"), so `--mode market-values --pages 2` reads 50
  rows there too. Should page 1 ever carry a next-link that is neither the
  plain nor the gallery shape, this client stops at page 1 with exit 6
  (`stateless_pagination_unavailable`) rather than guess.
- **Three modes, not the old scraper's ~24 categories.** This is a
  deliberate v0.1 scope decision (market-values, club-squad, transfers,
  plus player detail as the natural fourth mode the other three need to
  enrich a row) rather than porting every category the previous version of
  this project covered.

## Examples

- [How to scrape Transfermarkt: step-by-step guide](https://2captcha.com/h/how-to-scrape-transfermarkt)
- [Transfermarkt scraper on 2scraper.com](https://2scraper.com/scrapers/transfermarkt-scraper/) — what it collects, requirements and related scrapers on one page.
- [How to run the 2scraper scrapers: setup, proxies, exit codes and access modes](https://2captcha.com/h/how-to-run-2scraper-open-source-scrapers) — installation, `.env`, `.meta.json` for the whole family.


Commands for every mode are under
[What this repo does, in four modes](#what-this-repo-does-in-four-modes) and
[Usage](#usage); the other language sites under [Locales](#locales).

## Verification

| Date, commit | Check | Conditions | Result |
|---|---|---|---|
| 2026-11-18, `2716be5` | Quick start install | a fresh virtualenv, Python 3.13, `requirements.txt` + `requirements-playwright.txt` (Playwright 1.65.2) | installs; every flag used in the Quick start and the mode examples is in `--help` |
| 2026-11-18, `2716be5` | `tools/waf_probe.sh 10 market-values` | curl, no proxy, one Hetzner datacentre address | 10 of 10 answered HTTP 202 by CloudFront with the AWS WAF **challenge** action |
| 2026-11-18, `2716be5` | Quick start, as written above | headless Playwright, no proxy, no key, no `.env`, the same address | the challenge action cleared by itself in under a second, nothing paid; **25 rows**, 25 unique `sku`, `price` (EUR) on 25 of 25, `status: complete`, exit 0; the same 32 columns in the same order as `sample_output.json` |
| 2026-11-18, `2716be5` | Offline suite | `python3 smoke_test.py`, core requirements only | passed |
| 2026-10-16 to 2026-11-16 | [Canary](https://github.com/2scraper/transfermarkt-scraper/actions/workflows/canary.yml), weekly | a bare GitHub runner, local Playwright, no secret | green on every run; on 2026-11-16 75 market-values rows over 3 pages and 75 transfers rows, both `complete` |
| 2026-10-21 | Singapore exits that drew the captcha | curl; the Scraping Browser's auto-solve; `AmazonTask` through the page's exit | not cleared by any path (see [Known limitations](#known-limitations)) |
| 2026-09-17 | Scraping Browser auto-solve, with a control | an endpoint that met the captcha | 5 of 5 captchas cleared, 25 rows, `complete`; with `--no-autosolve` blocked through 8 of 8 reloads |
| 2026-09-16 | All three engines and the Docker image | a home connection | the same rows from every engine (`diff_runs.py`: 0 added, 0 removed, 0 changed) |

## What this repo does, in four modes

```bash
# The market-value ranking, page 1
python3 playwright_scraper.py --mode market-values

# A club's full squad — id is transfermarkt's own numeric club id
python3 playwright_scraper.py --mode club-squad --club-id 281 --season 2025

# The latest-transfers ledger, up to 3 pages, 3 workers (a local browser:
# over --cdp-endpoint --concurrency is refused — one profile, one connection).
# The default view is filtered to players valued EUR 500k+ and can fit on one
# page; see "How deep that listing goes" below.
python3 playwright_scraper.py --mode transfers --pages 3 --concurrency 3

# The same listing with no market-value floor (0 = unfiltered)
python3 playwright_scraper.py --mode transfers --min-value 0 --pages 6

# One player's full profile
python3 playwright_scraper.py --mode player --player-id 418560
```

`--mode` decides everything else about the URL: pass `--club-id`/`--season`
or `--player-id` and the scraper builds the right page, or pass `--url`
directly if you already have one.

---

## Two kinds of row, not one

Every row here is either a **Player** (market-values, club-squad, player) or
a **Transfer** (transfers) — not one dataclass trying to be both. A market
value and a football position have no equivalent on a transfer record, and a
transfer fee and two club names have none on a player row; folding both into
one schema would mean a permanently-null column on every run of one mode,
which is exactly the anti-pattern this repo's sibling e-commerce scrapers
learned to avoid. See `output_writer.py`'s docstring for the full reasoning.

Both schemas open on the same short family prefix (`source`, `scraped_at`,
`url`, `sku`, `title`, `image_url`, `price`, `currency`, `category`), so
something written against another repo in this family reads the first nine
columns unchanged.

```json
{
  "source": "transfermarkt.com",
  "scraped_at": "2026-09-10T08:21:28.159063+00:00",
  "url": "https://www.transfermarkt.com/x/profil/spieler/937958",
  "sku": "937958",
  "title": "Lamine Yamal",
  "image_url": "https://img.a.transfermarkt.technology/portrait/small/937958-1773173768.jpg?lm=4711",
  "price": 220000000.0,
  "currency": "EUR",
  "price_source": "listing",
  "category": "market-values",
  "rank": 1,
  "page": 1,
  "row_index": 0,
  "position": "Right Winger",
  "shirt_number": null,
  "age": 19,
  "nationality": "Spain",
  "nationalities": ["Spain"],
  "club": "FC Barcelona",
  "club_id": "131",
  "full_name": null,
  "birth_date": null,
  "...": "(the rest of the detail-only fields, null on a listing row)"
}
```

Full sample: [`sample_output.json`](sample_output.json) /
[`sample_output.csv`](sample_output.csv) — cut from a real capture's parse,
not written by hand.

---

## No JSON-LD anywhere on this site

Checked on every page kind this repo covers — a ranking page, a squad page,
a transfer list, and a player profile — **zero**
`<script type="application/ld+json">` blocks on any of them. That is a real
difference from this family's e-commerce members, which read structured
data first and fall back to the DOM. Here there is no first path to fall
back FROM; every field comes from one of three anchors, all measured rather
than assumed:

1. **URL patterns** — `/profil/spieler/{id}`, `/verein/{id}`,
   `/jumplist/transfers/spieler/{id}/transfer_id/{id}` — a contract with
   search engines, and the most durable hook this repo has.
2. **`schema.org/Person` microdata** on a player's profile header
   (`itemprop="birthDate"`, `"nationality"`, `"height"`, `"affiliation"`) —
   real structured data, just not JSON-LD.
3. **The site's own class names** (`table.items`, `posrela`, `hauptlink`,
   `data-header__label`) or column position, everywhere else.

Money is simpler here than for a shopping site: every value is in EUR
(checked on this English-language `.com` site, which still prints `€`
rather than converting), with a lowercase `k`/`m`/`bn` suffix convention and
a period decimal separator. `"-"` means no value published and parses to
`None`, never `0`.

---

## Install

```bash
git clone https://github.com/2scraper/transfermarkt-scraper
cd transfermarkt-scraper
pip install -r requirements.txt -r requirements-playwright.txt
playwright install chromium
```

**Install exactly one engine.** The three declare mutually unsatisfiable
pins (playwright and pyppeteer disagree on `pyee`, pyppeteer and selenium on
`urllib3`). They do run side by side in practice, because neither library
touches the incompatible part — but `pip check` reports the conflict and pip
may resolve it by downgrading something you wanted. Use a virtualenv per
engine if you need more than one (this is exactly what CI's engine-smoke job
does).

Run the offline suite first. It needs no network, no browser and no
credentials:

```bash
python3 smoke_test.py
```

---

## Usage

The default path — the Scraping Browser API, no local Chromium, its own
exit:

```bash
python3 playwright_scraper.py --mode market-values --pages 2 \
  --cdp-endpoint "ws://{login}-zone-scraping_browser-country-gb-pid-{profileId}:{password}@cb.2captcha.com:9222"
```

That is the endpoint's SHAPE, not a working one, and nothing in this repo
ever ships a live one — not the README, not `.env.example`, not a workflow.

**Do not assemble that string by hand.** The API hands you a finished one:
`GET /browser/accounts` returns a ready `connectionUri` for every account and
every profile, and this repo ships the client that fetches it:

```bash
python3 tools/browser_profile_client.py accounts                  # one row per account: id, proxyMode, profiles
python3 tools/browser_profile_client.py use --account-id N --write-env
```

`--write-env` puts the URI straight into `.env` as
`TRANSFERMARKT_CDP_ENDPOINT` without it passing through your terminal or
your shell history. Every engine reads it from there, so the `--cdp-endpoint`
flag above is then unnecessary. In the shape, `country-` picks the exit
country and `pid-` is a profile with persistent cookies — one live connection
each, so reuse a pid rather than minting one per run.

### If the Browser API connects and then every navigation fails

`ERR_TUNNEL_CONNECTION_FAILED` after a clean CDP connect is almost always
**the remote browser having no exit to tunnel through**, not your network and
not the site. A profile's exit comes from its account's `proxyMode`:

| `proxyMode` | What the profile gets |
|---|---|
| `none` | **No exit at all.** Nothing to tunnel through — this is the failure above. |
| `inherit` | Whatever the account has, including `none`. |
| `our_proxy` | A 2Captcha proxy account, named by `proxyAccountId`. |
| `custom_proxy` | A proxy you supply. |

So the first thing to check is the account's own mode:

```bash
python3 tools/browser_profile_client.py accounts
```

`use` refuses to write an endpoint for an account whose `proxyMode` is
`none`, and says why. Pick an account with `our_proxy`, or attach a proxy to
the one you have.

The same four modes, run locally — which is all you need from an address the
site does not challenge (`tools/waf_probe.sh` tells you whether yours is
one):

```bash
# Market values, first 2 pages — see "the gallery pagination trap" below
# for why this mode chains pages one at a time inside a single session
python3 playwright_scraper.py --mode market-values --pages 2

# A club's squad for a specific season
python3 playwright_scraper.py --mode club-squad --club-id 281 --season 2025

# Latest transfers, safe to fetch concurrently (independently addressable)
python3 playwright_scraper.py --mode transfers --pages 5 --concurrency 4

# One player's full profile — birth date, agent, contract, caps, all of it
python3 playwright_scraper.py --mode player --player-id 418560

# Through a pool of exits, if you have proxies from anywhere
python3 playwright_scraper.py --mode transfers --pages 10 --proxy-file proxylist.txt

# The fallback: solve a challenge that reached the page anyway. The key
# comes from TWOCAPTCHA_KEY in .env — never from argv, which `ps` can read
python3 playwright_scraper.py --mode market-values
```

Credentials belong in `.env`, never on a command line — a secret in `argv`
is readable by anything that can run `ps` and lands in your shell history.
Copy `.env.example` to `.env` and run `python3 env_config.py` to see what
was picked up (it prints no secrets).

`TRANSFERMARKT_URL` is optional and ships commented out. When set, it
stands in for `--url` only if you typed no `--url`, no `--club-id` /
`--player-id` / `--season`, and it addresses the same kind of page as
`--mode`; otherwise the run builds the `--mode` URL and logs that it
ignored the variable.

---

## The gallery pagination trap (market-values) — and how it is handled

First measured **2026-09-10** against
`/spieler-statistik/wertvollstespieler/marktwertetop`, and originally
written up as the deterministic shape of this mode's pagination:

- The page's own `<link rel="next">` and its "2" pagination link both carry
  a **doubled path segment** — `.../galerie/{uuid}/page/2//page/2` — which
  404s verbatim.
- Fixing the doubled segment by hand does **not** fix it either: fetched as
  a fresh, cookie-less request, the corrected URL returns page 1's content
  again, not page 2.

That capture was real. **What was wrong was treating it as the norm: a
wider re-measurement (2026-09-10) found 28 of 29 consecutive fresh fetches
of the same URL returned the PLAIN `?page=2` shape — identical in form to
`/statistik/neuestetransfers` below — and only one showed the
`galerie/{uuid}` shape.** So this is a real but INTERMITTENT anomaly
(roughly 1 in ~29 in that sample; treat the ratio as indicative, not
precise — nothing here explains why the site serves one shape or the
other), not this mode's normal behavior. And in the plain-shape case, a
stateless fetch of the constructed `?page=2` genuinely works: 0 shared
player ids against page 1, 25 rows each.

So `page_flow.pagination_is_addressable()` now runs the SAME check for
market-values that it always ran for transfers — comparing page 1's own
next-link against what `page_url()` would construct — instead of a
hardcoded `False` for this mode alone. **In the common case this mode is
independently addressable, same as transfers.** Only when page 1's own
next-link disagrees (the rare gallery shape) does this scraper fall back to
chaining the site's own pagination link one page at a time **inside a
single browser session**, exactly as before — the fallback did not change,
only when it engages did.

> **Corrected 2026-10-21.** The gallery shape is not rare, and chaining it
> does not work. It appeared on **3 of 8** market-values runs that day (a
> local browser and the Scraping Browser alike), and its link —
> `…/page/10//page/2` — answered 404 each time, so every one of those runs
> stopped at page 1 with exit 6. In the same sessions the plain `?page=2`
> and `?page=3` served the real pages (25 rows each, 0 players shared with
> page 1 or each other; 3 of 3 gallery sessions). Since then market-values
> **ignores a gallery next-link and fetches `?page=N`** — the log says so
> ("page 1's next-link is the gallery shape …") — and the repeated-page
> check below still reports a page the site did not serve.

`--mode market-values --pages N` with `N > 1` therefore always uses
`?page=N`; `--concurrency` remains
`transfers`-only regardless (see Engines below) — not because this mode is
usually unaddressable, but because running several workers concurrently
against a mode that can rarely switch shape mid-run is untested here.

**`/statistik/neuestetransfers` is simpler.** Its `<link rel="next">` is a
bare `?page=2`, and page 2 fetched statelessly shared **0** transfer ids with
page 1 (25 rows each, measured 2026-09-10). That is the one mode
`--concurrency` is enabled for.

**How deep that listing goes depends on the day, and on a filter you do not
see.** Measured 2026-10-15:

- The default view applies the site's own market-value floor: its filter
  form and tab links carry `minMarktwert=500000` (players valued at
  EUR 500,000 or more). That day it held **20** transfers, under one 25-row
  page, so it had no pager and no next link. That is the whole listing, not
  a cap on what this scraper reads.
- Without the floor, the same listing had **4 pages, 77 transfers** (25, 25,
  25, 2), each page's next link a plain `&page=N` with the filters kept.
  `--min-value 0` reads it (`--mode transfers --min-value 0 --pages 6`);
  `--min-value 250000` sets another floor. The flag builds
  `/transfers/neuestetransfers/statistik?...&minMarktwert=EUR`, keeps any
  filters a typed `--url` carries, and the sidecar records
  `min_market_value_eur` (`null` with `market_value_filter: site_default`
  when the run read the site's default view, whose floor is not in its URL).
- A page number past the end is answered **HTTP 200 with the last page
  again**: `?page=2` of the 20-row view served page 1, and `?page=5`,
  `?page=401` and `?page=9999` of the unfiltered view all served page 4.

So a page whose rows were all seen on earlier pages is never counted as a
fresh page. When the page before it had no next link, the listing ended
there: `stop_reason: listing_ended`, exit 0, and the sidecar names the
`repeated_page`, the page it repeated (`repeat_of_page`) and how many pages
the listing had (`listing_pages`). When the page before it DID link onward,
the site promised a page and served an old one: `stop_reason:
page_repeated`, exit 6. Either way `pages_completed` counts only the pages
the site actually served.

---

## Traps that look like bugs

**A club-squad run has fewer priced rows than roster size.** Measured on
Manchester City's 2025/26 squad: 43 players, **36 priced**. The other 7 are
real — youth-squad or fringe players with no published market value — and
they report `price: null`, not `0`. A squad-value total built from this data
should skip nulls, not treat them as zero.

**Dual nationality shows two flags, and `nationality` is only the first
one.** Kylian Mbappé's row carries `nationalities: ["France", "Cameroon"]`;
`nationality` (singular) is the first, for a consumer that wants one value
rather than a list. Neither is more "correct" — the site shows both flags on
the row and this repo keeps both.

**A transfer's `from_club` said "Without ClubWithout Club" during
development.** That was a real bug, now fixed, and worth knowing if you
extend the parser: the site's own markup carries a doubled `title` attribute
on the "Without Club" free-agent placeholder (`title="Without
ClubWithout Club"`), AND a cell can hold two `<a>` tags for the same
club — an image-only wrapper (empty text) and the real text-bearing anchor.
Reading the first matching link picked the image wrapper's empty text, so
`_detitle()`'s doubled-title guard never had real text to fall back to. Fixed
by reading `td.hauptlink a` specifically. See `product_parser.py`'s
`_club_cell_with_league` and `_detitle` docstrings.

**`joined_date` and `contract_until` came back null on every player, even
though the page shows them.** Also fixed, also worth knowing: the profile
header uses `data-header__label` on BOTH `<li>` tags (birth date, position,
agent) AND `<span>` tags (Joined, Contract expires) — the same class on two
different elements is a genuine markup inconsistency on the site's part, and
selecting only `li` silently dropped the latter. See `_label_map`'s
docstring.

**Only five hosts are supported** (`www.transfermarkt.com`, `.de`, `.world`,
`.co.kr`, `.jp`) **— not every locale Transfermarkt's own hreflang set
lists.** A same-brand host is not proof of the same platform (this family's
own `mediamarkt.lu` lesson), so each of the five above was fetched live and
its markup checked against the English site before being added; the other
~20 (`.es`, `.co.uk`, `.fr`, ...) were not, and a URL on one of them is
refused with a reason naming exactly this, not silently attempted. See
"Locales" below for what's supported and how to use it.

---

## Locales

v0.1 of this repo verified only `www.transfermarkt.com`. Five hosts are
verified as of v0.3 — the same DOM structure and URL/id scheme, just
different text, normalised into a single English vocabulary:

| Host | Locale | Money format | Position/nationality text |
|---|---|---|---|
| `www.transfermarkt.com` | English | `€220.00m` | English (nothing to translate) |
| `www.transfermarkt.de` | German | `220,00 Mio. €` | Translated (all 16 positions, all 254 countries the site lists) |
| `www.transfermarkt.world` | Russian | `220,00 млн €` | Translated (all 16 positions, all 254 countries) |
| `www.transfermarkt.co.kr` | Korean | `220.00 mil. €` | Translated (all 16 positions, all 254 countries) |
| `www.transfermarkt.jp` | Japanese | `220.00 m €` | Positions translated (all 16); nationality text is already English on this locale, except 6 names it prints differently ("Turkey", "Grenadaj", …), which are mapped |

There is no `--country` flag, and the site's language is not chosen by a
flag either — same convention as this family's `mediamarkt-scraper`. The
locale is read from whichever host you pass in `--url`. (Playwright's
`--locale` sets only the browser's own locale, default `en-US`; it does not
change which site or language you get.)

```bash
# German market-values ranking -- same rows as the English one, translated
python3 playwright_scraper.py --mode market-values \
    --url "https://www.transfermarkt.de/spieler-statistik/wertvollstespieler/marktwertetop"

# A player profile fetched from the Russian-language site
python3 playwright_scraper.py --mode player \
    --url "https://www.transfermarkt.world/x/profil/spieler/418560"
```

`--mode club-squad --club-id ...` and `--mode player --player-id ...` (no
explicit `--url`) always build against the English site — pass a full
`--url` to reach a locale directly, the same way `--mode market-values`
without `--url` only ever reaches the English ranking page.

What gets normalised, and how:

- **Money** — `parse_market_value` picks the decimal separator, symbol
  position and suffix vocabulary per locale. Every value is EUR in every
  locale (Transfermarkt does not convert); only the formatting differs.
- **Position / nationality** — translated to English via per-locale
  tables taken from the site itself: the ranking page's own filter lists
  (`land_id`, 254 countries; `spielerposition_id`, 16 positions) carry the
  same option values on every host, so pairing by value gives the complete
  vocabulary (`locale_names.py`, regenerated by
  `tools/build_locale_names.py`). Checked against every pair measured from
  players' rows — 0 disagreements on 2026-10-21. A name the site adds later
  passes through unchanged with a logged warning — never guessed. Some of
  the site's own translations are odd (Korean "이동" for Togo) and are kept
  as the site prints them, because that is what a player's flag says.
- **Player-detail labels** (joined/contract-expires/full-name/place-of-birth/
  the market-value "last update" prefix) — read via the locale's own label
  text, measured from a live capture of the same player (Erling Haaland,
  id 418560) in each locale.
- **Dates** — normalised to ISO 8601 (`YYYY-MM-DD`). The five locales don't
  just use different separators, the field ORDER differs (en/de/ru are
  day-first, ko/ja are year-first), and Russian spells the month out in
  genitive case (`"21 июля 2000 г."`) rather than using digits.
- **`source`** — every row is tagged with the actual host fetched
  (`site_host(base_url)`), not hardcoded to the English one.

**Known gaps, stated rather than silently assumed:**

- **Country and position names are a snapshot of the site's lists**
  (2026-10-21). 8 ranking pages and 3 club squads per host logged no
  untranslated name with them; a country the site adds later would pass
  through untranslated, with a warning, until `tools/build_locale_names.py`
  is re-run.
- **The transfers listing's "Loan transfer"/"Free transfer" text is matched
  in English only** — no non-English transfers-listing capture exists yet
  to measure the de/ru/ko/ja equivalents from. A locale transfers page
  would report those rows' `fee_type` as `"unknown"` rather than
  mis-classify them.
- **Club names are not translated.** Unlike positions/nationalities (a
  small, closed vocabulary), club names are effectively open-ended —
  translating them would mean fabricating a dictionary for clubs never
  seen, which this repo will not do.
- **Billion-scale money suffixes** (`bn`/`Mrd.`/`млрд`/`bil.`) are
  documented-but-unmeasured in every locale, English included — they only
  appear in an aggregate table this repo does not parse. Kept because the
  format costs nothing to accept.

---

## What the 2Captcha products are for here

> **Corrected on 2026-09-16.** Before that, this section said a single clean
> fetch of each page kind meant none of these products was needed here.
> That was one measurement from one network position, written up as a fact
> about the site. Transfermarkt sits behind **AWS WAF on CloudFront**, and
> from a bare datacentre address 8 of 10 consecutive requests were answered
> with a captcha rather than the page. If you read the old version and
> concluded a key would not help you, it was wrong.
>
> **And that figure has its own date.** It was measured early on
> 2026-09-16. Later the same day the rule appears to have been off: six
> distinct network positions — a home connection and four proxied exits in
> `us`/`de`/`in`/`br`, one of them with TLS impersonation disabled — drew
> **0 challenges in 15 requests**, and a re-run of `tools/waf_probe.sh 10
> market-values` from a home connection at 17:17Z that day was **0 of 10**,
> every response `http=200 server=nginx`. Neither number is a fact about the
> site. **Run the probe from your own address**; that is why it ships.

The order below is the order to reach for them in.

| Product | What it is for |
|---|---|
| **Scraping Browser API** (`--cdp-endpoint`) — *the default path* | A browser you neither run nor patch, carrying its own exit and a persistent profile, so it answers the address question and the browser question at once. Its auto-solve extension is offered this site's AWS WAF captcha before the local solver is (`Captcha.setAutoSolve`). Measured 2026-09-17 with a control: 5 of 5 captchas met were cleared by the auto-solve (30–63 s each, 25 rows, `status=complete`), while the same endpoint with `--no-autosolve` stayed blocked through 8 of 8 reloads. On 2026-10-21, on Singapore exits, it reported `solveFinished` and the page served the captcha again (see [Known limitations](#known-limitations)). |
| **Captcha solving** (`--twocaptcha-key`) — *the fallback* | 2Captcha's API takes the AWS WAF captcha this site serves; all four parameters it needs are published in the challenge page's own `window.gokuProps` (`captcha_solver.detect_aws_waf`). With a run exit it is sent as `AmazonTask` carrying that exit, otherwise as `AmazonTaskProxyless`. Run against a live captcha on 2026-09-17: the proxyless type returned a token that did not clear the page, and `AmazonTask` with the page's own exit returned a voucher in about 20–25 s. That the site then served the page on a solver-API token has not been recorded. At most one solve is bought per page, however many exits a blocked page is retried from. `BOT_CHALLENGE_MARKERS` also covers Cloudflare, DataDome, PerimeterX/HUMAN, reCAPTCHA and another captcha vendor's widget. |
| **Proxies** (`--proxy-file`) | An exit that is not your own, without a remote browser — worth reaching for when you already run Chromium somewhere and only the address is the problem, or when you want volume spread over many exits. Measured 2026-09-16: the real page returned from a 2Captcha proxy exit with no solve needed. |
| **Fingerprints** (`--fingerprint`) | A consistent device identity across runs. |

If you already have proxies from somewhere else, `--proxy-file` takes any
list.

**None of these was needed from a GitHub runner on the days measured.** The
weekly canary runs the Playwright engine from a bare runner with no key, no
proxy and no endpoint; from 2026-10-06 to 2026-10-15 every run read 75 rows
over 3 market-values pages, the AWS WAF *challenge* action clearing by
itself in about a second. That is a fact about those runners' addresses on
those days, not a promise about yours: run the probe.

---

## Engines

The three browser engines produce the same rows, the same exit codes and the
same run status; the decisions that determine them live in `page_flow.py`
and `output_writer.finish_run()` so they cannot drift apart. Playwright is
the primary engine and the only one with `--concurrency`.

Known limits, stated here rather than left to be discovered:

- **Selenium cannot use an authenticated remote CDP endpoint.** Playwright's
  `connect_over_cdp` and pyppeteer's `browserWSEndpoint` take a full
  `ws://user:pass@host:port` and authenticate on the WebSocket upgrade;
  chromedriver's `debuggerAddress` takes a bare `host:port` with nowhere to
  put a password.
- **Selenium cannot authenticate a proxy at all.** This repo strips
  credentials and warns rather than letting you believe a `user:pass` URL
  is doing something.
- **pyppeteer is effectively unmaintained** and its own README points at
  Playwright. It is here for parity with this family's usual three-engine
  lineup.
- **On Apple silicon, pyppeteer needs `--chromium-path`.** The Chromium it
  downloads for itself (revision 1181205) is an **x86_64** build. Under
  Rosetta it prints its DevTools URL and then dies —
  `mach_port_rendezvous ... Unknown service name` — which pyppeteer reports
  as the unhelpful `Browser closed unexpectedly`. pyppeteer reads no
  environment variable for an alternative binary, so pass one:

  ```bash
  python3 puppeteer_scraper.py --mode market-values \
    --chromium-path "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome"
  ```

**All three engines, and the Docker image, were run against the live site on
2026-09-16 and their rows compared with `diff_runs.py`: 0 added, 0 removed,
0 changed in every pairing.** That is what the sentence above about them not
drifting apart is worth — before this release two of the three had never
completed a live fetch of this site at all.

### The fourth engine: `scraper_api_client.py` (no browser)

```bash
python3 scraper_api_client.py --mode market-values
python3 scraper_api_client.py --mode transfers --pages 3
```

Talks to 2Captcha's separate **Scraper API** (`scraper.2captcha.com`) over
plain HTTPS instead of driving a browser — no Chromium to install, no CDP
plumbing. It exists here because it is an unusually good fit for this site
specifically, not just for family parity: a plain, unauthenticated fetch of
all four page kinds returned complete, current HTML with no challenge markup
(measured 2026-09-10, and cross-checked again while porting this file — see
`product_parser`'s own docstring). `--cdp-url` is wired in for the day that
stops being true, but this repo has not needed it.

One thing it cannot do that the browser engines can:

- **No `--fingerprint`.** Fingerprint spoofing patches a live browser
  context; there is no browser context here to patch (route through
  `--cdp-url` if a browser identity matters — the remote session already
  carries its own, the same reasoning `fingerprint_client.py`'s docstring
  gives for not layering one on top of the Scraping Browser API).

Everything else — `--mode transfers --pages N` (stateless, independently
addressable), the same four `--mode` values, the same output contract and
`.meta.json` sidecar, the same `.env` variables — works the same as the
browser engines.

### Concurrency

`--concurrency N` fetches pages through N parallel workers, and it is only
reachable for `--mode transfers` — the one mode this repo measured to have
independently addressable pagination (see the gallery pagination trap
above). A worker owns one browser and one exit for its lifetime, and each
starts on a *different* exit, so no thread needs a lock. Page 1 is always
fetched alone, before the rest are dispatched.

`--concurrency` is refused outright (exit 2) with `--cdp-endpoint` — also
when the endpoint comes from `TRANSFERMARKT_CDP_ENDPOINT` in `.env` (a Scraping
Browser profile allows one live connection at a time — several `pid`s, one
run each, is the way) and warns rather than refuses with no proxy pool (N
workers then send N× the traffic from one address).

---

## Docker

```bash
docker build -t transfermarkt-scraper .
docker run --rm -v "$PWD/out:/out" transfermarkt-scraper \
  --mode market-values --pages 2 --out /out/market_values
```

The image carries the Playwright engine and its own Chromium. Nothing is
baked into it: pass `--proxy`/`--cdp-endpoint` the same way as locally, or
mount a `.env` at `/app/.env`.

Built and run for the first time on 2026-09-16, and all four things worth
checking were checked rather than assumed — the image builds; the entrypoint
answers `--help`; Chromium really launches inside it (153.0.8010.12, not an
`apt-get` layer that merely exited 0); and the image contains no `.env`, no
test suite and no fixtures. A container then scraped the live site and
returned rows identical to all three local engines. CI rebuilds it on every
push for the same four reasons.

---

## Exit codes

| Code | Meaning |
|---|---|
| `0` | Complete (including a listing that ended before `--pages`: `stop_reason: listing_ended`) |
| `1` | Crash |
| `2` | Bad usage (including a URL that is not a supported Transfermarkt host) |
| `3` | Blocked — a bot-check/challenge page or a refusal. Never a server error: an HTTP 5xx is retried and then reported as `target_http_5xx` (exit 5 or 6) |
| `4` | Zero rows, and the site's answer really was nothing: an empty squad, or the club, player or URL asked for does not exist (the site's own 404 page, or a profile id answered with a redirect elsewhere; `stop_reason: not_found`) |
| `5` | Nothing obtained. Either the content was never fetched or read — a load timeout, a dead exit, a proxy that refused its login (`stop_reason: proxy_auth_refused`, said before any page is requested), a server error from Transfermarkt that outlasted 2 retries (`stop_reason: target_http_5xx`), or a served page that shows rows the parser could not read (`stop_reason: parser_found_nothing`, a markup change) — or a 2Captcha product call failed on its own terms (the Fingerprint API, or a `--cdp-endpoint` connection: bad key, rate limit, a Scraping Browser profile already in use). Distinct from `3` and `4`: nothing can be concluded about the site from it. A captcha-SOLVE failure is deliberately NOT this — it's a warning and the run continues, reporting `3` only if the page really was blocked. |
| `6` | Partial — some pages fetched, then stopped early (including a later page that was refused, answered 404, parsed to nothing while showing rows, answered 5xx after 2 retries, or served an earlier page again although the page before it linked onward: `stop_reason: page_repeated`). Not necessarily a fault: for `--mode market-values`, this is the expected result on the rare run whose pagination link needs the fallback chain (see "the gallery pagination trap") and runs out of it; on the common run it does not happen at all. |

**A run that finds nothing writes nothing.** Last known good output is not
replaced with `[]`; `--allow-empty` is the opt-out. `<out>.meta.json`
records `status`, `stop_reason`, `mode`, `source` and **which** pages
failed by number.

**Files are replaced, never truncated.** Each output is written to a
temporary file beside it and renamed over the old one, so a crash or a full
disk mid-write leaves the previous file intact. A new file gets the mode a
plain `open()` would give it (`0666` minus your umask); an existing file
keeps its own mode.

**CSV cells that would run as a formula are neutralised.** A text cell
beginning with `=`, `+`, `-`, `@`, a tab or a line break gets a leading `'`
in the CSV, so a spreadsheet shows it as text. Numbers are untouched, the
JSON keeps the site's text exactly, and `csv_cells_escaped` in the sidecar
says how many cells differ between the two.

**Numeric flags are checked.** `--pages`, `--concurrency` and
`--proxy-sessions` must be at least 1; `--delay`, `--retry-delay` and
`--proxy-block-retries` at least 0 (`scraper_api_client.py`: `--retries`
and `--retry-delay` at least 0, `--timeout` at least 1). A value below the
floor is a usage error (exit 2) naming the flag.

---

## Comparing two runs

```bash
python3 diff_runs.py --old monday.json --new tuesday.json --fail-on-change
```

Reports added, removed and changed rows by `sku` — which means a
*player* id for market-values/club-squad/player runs, and a *transfer's own*
id for transfers runs (a player can transfer more than once, so the player
id is not unique there — see `output_writer.py`). Refuses to compare two
runs that are not both `complete`, or that are different modes.

---

## Troubleshooting

**`--mode market-values --pages N` reports `partial` past page 1.** Check
`stop_reason` in the `.meta.json` sidecar. `page_not_found` on page 2 was
the gallery pagination trap until 2026-10-21 and should no longer happen —
if it does, the site has a third pagination shape; please open an issue
with the run's log.

**Every page comes back exit 3.** Run `bash tools/waf_probe.sh 10` from the
same machine. If it reports challenges, the address is the problem, not the
site, and `--cdp-endpoint` or `--proxy-file` is the answer; if it reports
none, the site's markup or this repo's detection has changed and the HTML
dump from `--dump-html` is what tells you which.

**`--cdp-endpoint` connects, `Captcha.setAutoSolve` reports enabled, and
then every navigation fails `ERR_TUNNEL_CONNECTION_FAILED`.** This is the
REMOTE browser's exit failing, not your own network — the engines say so in
the error rather than leaving you to guess. **Check the account's
`proxyMode` first**; see "If the Browser API connects and then every
navigation fails" above for what each mode means and the one command that
shows it.

What was observed here on 2026-09-16, kept because it is what the symptom
looked like rather than because it explains it: the failures were
independent of the `country-` segment and selective by host —
`example.com` returned 200 from the same session in which
`www.transfermarkt.com` and `api.ipify.org` both failed. Whether that was an
account with no exit attached, or an upstream refusing CONNECT per host, was
never established: the endpoint in use then predates the accounts that were
later inspected, so which one it addressed cannot be recovered. Check
`proxyMode` before assuming either.

**`--mode club-squad` returns very few rows.** Check the club id and
`--season` are what you intended — an off-season or lower-tier squad
legitimately has fewer priced players.

More in [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

---

## Measurements in this README

Everything above with a number attached was measured against real captured
pages on **2026-09-10** (a market-values ranking page, Manchester City's
squad, two pages of the latest-transfers listing, and a player profile),
via a single proxied fetch per page kind. The offline suite pins the field
values from those same captures — including the dual-nationality case, the
null-market-value case, every `fee_type` this repo classifies, and the two
parsing bugs this project found and fixed during development — so a change
in the site's markup fails a test rather than quietly emptying a column.
The Locales section above was measured the same way on **2026-09-16**,
against the four additional hosts (a market-values ranking page in each,
a full club-squad page in German, and Erling Haaland's own profile in all
four).

`smoke_test.py` needs no network, no browser and no credentials. Its total
depends on how many engine libraries are installed, because an engine whose
library is absent is reported as a skip rather than silently passing — so
read the number off your own run rather than off this paragraph:

```bash
python3 smoke_test.py | grep -c '^  PASS'
```

Measured 2026-09-16 on Python 3.14, one virtualenv per engine (the same
shape CI's `engine-smoke` matrix uses, and the only shape that works — the
three engines' pins are mutually unsatisfiable in one environment):

| Installed | Checks |
|---|---|
| nothing beyond `requirements.txt` | **459** |
| Playwright | **494** |
| Selenium | **481** |
| pyppeteer | **483** |

A configuration with fewer checks is not a weaker run; an engine whose
library is absent is reported as a skip, and CI fails if that list is not
empty.

---

## Legal

For research and analysis. You are responsible for complying with
Transfermarkt's terms, with `robots.txt`, and with the data protection law
that applies to you. This repo reads publicly rendered pages; it does not
attempt to reach anything behind an account.

MIT licensed — see [LICENSE](LICENSE).

Built by [2Captcha](https://2captcha.com).

## FAQ

### Does Transfermarkt have a public API?

This repository does not use one. The site publishes no JSON-LD on any page
kind it covers, so every field comes from the HTML itself: Transfermarkt's
URL patterns, the `schema.org/Person` microdata on a player's profile, and
the site's own table class names. See
[No JSON-LD anywhere on this site](#no-json-ld-anywhere-on-this-site).

### Is there a Transfermarkt scraper API?

No hosted API: this is a command-line tool you run yourself, and one command
writes the rows to JSON or CSV with a `.meta.json` file beside them that
records whether the run completed. To run it on a schedule, put the
[Quick start](#quick-start) command in cron or a CI job.

### Is it legal to scrape transfermarkt.com?

This is not legal advice. Scraping public pages is permitted in many
jurisdictions, but Transfermarkt's terms of use, `robots.txt`, copyright and
data-protection law differ between countries. Player profiles carry personal
data — birth date, birthplace, agent — so check the law that applies to you
before storing them, keep the request rate low, and do not collect what you
have no lawful basis for. The scraper reads publicly rendered pages and
nothing behind an account.

### Why does Transfermarkt block headless browsers or datacentre IPs?

Its AWS WAF decides per address and per day, and its rules are not
published. Measured: on 2026-09-16 a bare datacentre address drew a captcha
on 8 of 10 requests, while six other network positions drew none later that
day; on 2026-11-18 a Hetzner datacentre address got only the silent
challenge, which headless Playwright cleared by itself; on 2026-10-21
Singapore exits drew a captcha that nothing cleared. Run
`tools/waf_probe.sh` from your own address.

### How do I run the Transfermarkt scraper on a server?

If AWS WAF lets the server's address through, exactly as in the
[Quick start](#quick-start): headless is the default, and the weekly canary
runs that way on a bare GitHub runner. If it serves a captcha, put a
Scraping Browser API endpoint into `.env` with
`tools/browser_profile_client.py use --account-id N --write-env`. A Docker
image with Playwright and Chromium is described under [Docker](#docker).

### What fields does the scraper return?

Two row schemas, both opening with the family prefix (`source`,
`scraped_at`, `url`, `sku`, `title`, `image_url`, `price`, `currency`,
`category`). A **player** row (market-values, club-squad, player) has 32
columns: `price_source`, `rank`, `page`, `row_index`, `position`,
`shirt_number`, `age`, `nationality`, `nationalities`, `club`, `club_id`,
`full_name`, `birth_date`, `birth_place`, `height_m`, `agent`, `league`,
`league_id`, `joined_date`, `contract_until`, `market_value_last_update`,
`caps`, `international_goals` after the prefix. A **transfer** row has 23:
`page`, `row_index`, `player_id`, `position`, `age`, `nationality`,
`nationalities`, `from_club`, `from_club_id`, `from_league`, `to_club`,
`to_club_id`, `to_league`, `fee_type` after the prefix.

### Does it work on the German and other Transfermarkt sites?

Yes, on five hosts: `www.transfermarkt.com`, `.de`, `.world` (Russian),
`.co.kr` and `.jp`. Pass a full `--url` on that host; positions,
nationalities, money and dates are normalised to one English vocabulary,
club names stay as printed. Other locale sites (`.es`, `.co.uk`, …) were not
checked and are refused with a reason. See [Locales](#locales).

### How often does it break when transfermarkt.com changes?

A weekly canary scrapes three market-values pages and three transfers pages
from a bare GitHub runner with no secret, and goes red on a block, an empty
result or a partial run; it has been green on every run since 2026-10-16.
The market-values pagination trap was handled for every engine on
2026-10-21 (see [the gallery pagination trap](#the-gallery-pagination-trap-market-values--and-how-it-is-handled)).
Fixes are recorded in [CHANGELOG.md](CHANGELOG.md).

## Related scrapers

Same CLI conventions, same output contract (one row per item, JSON or CSV, a `.meta.json` sidecar and shared exit codes):

- [Weibo scraper](https://github.com/2scraper/weibo-scraper) — Hot feed, account timelines and post comments…
- [YouTube scraper](https://github.com/2scraper/youtube-scraper) — Comment threads, replies, video metadata and search
- [Facebook Ads scraper](https://github.com/2scraper/facebook-ads-scraper) — Ads from Meta Ad Library keyword and advertiser searches
- [Facebook scraper](https://github.com/2scraper/facebook-pages-scraper) — Public Facebook Pages — contacts, followers, owner…
- [Instagram scraper](https://github.com/2scraper/instagram-scraper) — Public profiles, posts and Reels, read logged out
- [Snapchat scraper](https://github.com/2scraper/snapchat-scraper) — Public Snapchat profiles, Spotlight engagement and story…

All scrapers: [github.com/2scraper](https://github.com/2scraper) · Need another site? [Open a request](https://github.com/2scraper/.github/issues/new?title=%5BScraper%20request%5D%20)
