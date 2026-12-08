# Shift8 A/B Testing

Split tests for WordPress that run entirely on your own server. Send visitors to one of two pages (or one of two versions of a section on a page), count what they do, and see whether the difference is real.

There is no account, no licence, no external script and no hosted service. Visitor assignments and conversions stay in your database. The plugin only contacts another service when you turn on a feature that needs one, such as AI analysis with your own OpenAI key.

> **Status: pre-release.** Version 0.1.0 is the first build. The feature set below is in the unreleased section of [CHANGELOG.md](CHANGELOG.md).

## Contents

- [What you can test](#what-you-can-test)
- [Requirements](#requirements)
- [Installation](#installation)
- [Your first test](#your-first-test)
- [Goals](#goals)
- [Reading the results](#reading-the-results)
- [Audiences](#audiences)
- [Section tests and shortcodes](#section-tests-and-shortcodes)
- [Page interactions: heatmaps, timelines and journeys](#page-interactions-heatmaps-timelines-and-journeys)
- [Sharing and exporting results](#sharing-and-exporting-results)
- [AI analysis](#ai-analysis)
- [Webhooks and the weekly summary](#webhooks-and-the-weekly-summary)
- [Settings reference](#settings-reference)
- [Configuration in wp-config.php](#configuration-in-wp-configphp)
- [Caching](#caching)
- [Privacy and data](#privacy-and-data)
- [Developer reference](#developer-reference)
- [Troubleshooting](#troubleshooting)
- [Limitations](#limitations)
- [Uninstalling](#uninstalling)
- [Development](#development)
- [License](#license)

## What you can test

- **Page tests.** Two published pages or posts. Visitors are sent to one or the other, and the arm they see is kept for the cookie lifetime.
- **Section tests.** Two versions of one part of a single page, shown with a shortcode.
- **Goals.** Reaching a page, clicking an element, submitting a form, scrolling a set depth, staying on a page for a set time, or completing an order in WooCommerce or Easy Digital Downloads.
- **Results.** Visitors and conversion rates per arm, the difference with a confidence interval, relative lift, a verdict at your chosen confidence level, a Bayesian "chance B is better" figure, revenue per visitor for order goals, a daily trend, and a sample-size calculator.
- **Analysis.** Heatmaps, per-visitor timelines and common journeys, if you turn on page interactions.
- **Sharing.** A CSV export for each test, and a read-only public link you can revoke.
- **AI analysis (optional).** Test ideas, a summary, early signals, learnings and free questions, using your own OpenAI key.
- **Automation (optional).** Signed webhooks on status changes and a weekly summary e-mail.

## Requirements

- WordPress 6.0 or newer. Tested with WordPress 7.1.
- PHP 8.3 or newer, with MySQL 5.7 or MariaDB 10.3 or newer.
- Visitors must accept cookies. Click, form, scroll and time goals need JavaScript in the browser.
- Test pages must not be served from a full-page cache that ignores the plugin's no-cache headers. See [Caching](#caching).
- Optional: WooCommerce or Easy Digital Downloads for order goals. An OpenAI API key for AI analysis.

## Installation

1. Copy the `shift8-abtest` folder to `wp-content/plugins/`, or install it from the Plugins screen.
2. Activate **Shift8 A/B Testing**. Activation creates the database tables and a random per-site secret.
3. Open **Shift8 → A/B Testing**.

The plugin needs no build step and has no runtime dependencies.

## Your first test

1. Go to **Shift8 → A/B Testing → Tests** and fill in **Create a test**:
   - a name, for your team only;
   - the control page (A) and the variant page (B), both published;
   - the share of visitors who see B, from 1% to 99%;
   - the first goal.
2. Open the test. While it is a draft you can add more goals.
3. Click **Start**. From that moment, visitors on either page are split.
4. Before you start, use the sample-size calculator on the Tests tab to estimate how many visitors each arm needs. Decide on that number now, so you know when the test is finished.
5. Use **Pause** to stop splitting, **Resume** to carry on, **Complete** to stop splitting and keep the results, or **Delete** to remove the test and all of its visitor data.

The plugin never edits your pages. When a variant wins, you update the control page yourself.

Only one active test can use a given page. A running or paused test blocks any other test that uses one of its pages until it is completed or deleted.

## Goals

Each test has one primary goal, which is the first goal you add, and can have more. Each visitor counts once per goal.

| Goal | What counts | Fields |
| --- | --- | --- |
| Page reached | The visitor loads a page, such as a thank-you page. | The page |
| Element clicked | The visitor clicks an element matching a CSS selector on either test page. | Selector, for example `.buy-now` or `#signup a` |
| Form submitted | The visitor submits a form on either test page. | Selector, default `form` |
| Scroll depth | The visitor scrolls to 10–100% of the page. | Percentage |
| Time on page | The visitor stays on a test page for a number of visible seconds. | 5 to 3600 seconds |
| Order value | WooCommerce or Easy Digital Downloads records an order for a visitor in the test. | The store |

Page and order goals are recorded by the server, and order goals include the order total. Page, click, form, scroll and time goals are reported by the visitor's browser, so treat them as engagement signals rather than proof of a purchase.

Goals can be added or removed only while the test is a draft, so the numbers stay comparable.

### Marking any element as a goal

Wrap any content with the conversion shortcode to count a click on it:

```
[shift8_abtest_conversion experiment="4" goal="9"]Start my trial[/shift8_abtest_conversion]
```

The test number is the `test=` value in the test screen's address. Each goal has a **goal ID** shown next to its label in the goal table. Use those two numbers in the shortcode:

## Reading the results

For each goal the table shows:

- **Visitors** in each arm, counted once per visitor.
- **Conversion rate** in each arm and the **difference** in percentage points, with a confidence interval.
- **Relative lift**: how much better B is, as a fraction of A.
- **Confidence**: how sure the result is that the two rates differ.
- **Chance B is better**: a Bayesian estimate of the probability that B's rate is higher. It is a second opinion. The verdict still comes from the confidence test.
- **Verdict**, which is one of:
  - *Needs at least N visitors per arm*: at least one arm is below the minimum (100 by default). The shared public report says *Not enough visitors yet* for the same state.
  - *No significant difference yet*: the result does not reach your confidence level.
  - *Variant wins* or *Control wins*: the result reaches your confidence level and one arm is ahead.

For order goals the table shows total revenue for each arm and the revenue per visitor. Visitors who did not buy count as zero, so the comparison is fair.

Read [docs/statistics.md](docs/statistics.md) for the method. Two rules matter most:

- Decide the sample size before you start, and do not stop the test the first time it looks significant.
- With several goals, some will look significant by chance. Make one goal the decision and treat the others as support.

## Audiences

An audience limits a test to some visitors. Visitors outside the audience see the control and are not counted.

- **Device:** everyone, mobile only, or desktop only.
- **Visitor:** everyone, new visitors only, or returning visitors only. A visitor is returning when they already had the test cookie.
- **Came from a domain:** only visitors whose referrer is that domain or one of its subdomains.

Audience rules are checked each time a visitor requests the control page of a running page test. A visitor outside the audience is not split or counted and sees the control. Visitors who match are assigned once, and that arm is kept.

## Section tests and shortcodes

A section test runs on one page. Both arms share the page, and a shortcode decides which part each visitor sees.

1. Create a test and choose **Section test**. Pick one page for both control and variant.
2. On that page, wrap the original content in the control arm and the new content in the variant arm:

```
[shift8_abtest_section test="4" arm="control"]Original hero text[/shift8_abtest_section]
[shift8_abtest_section test="4" arm="variant"]New hero text[/shift8_abtest_section]
```

Visitors see only the content for their arm. Other visitors on the same page see the control. The page is not cached for visitors in a running section test.

Shortcodes work in any editor that renders them, including the classic editor, the Shortcode block and most page builders that accept shortcodes. A dedicated block or page-builder element is not part of this release.

## Page interactions: heatmaps, timelines and journeys

Page interactions are off by default. Turn them on in **Settings → Page interactions**.

When they are on, the plugin records, for visitors who are in a running test:

- page views on the control and variant pages;
- clicks, as an element selector plus the position on the page;
- scroll milestones at 25%, 50%, 75% and 100%.

From this the test screen shows:

- a **heatmap** of clicks for each arm;
- a **scroll table** showing how many visitors reached each depth;
- **timelines** for a sample of visitors, identified by a short anonymous id;
- **journeys**, the most common page sequences.

Typed text, form values, search queries and IP addresses are never recorded. Events are removed after the retention period, 30 days by default.

## Sharing and exporting results

- **CSV export.** The test screen has a **Download CSV** button. The file has one row per goal and a daily trend. Text cells that begin with `=`, `+`, `-`, `@` or a tab are prefixed with an apostrophe, so spreadsheets do not run them as formulas.
- **Public report link.** Create a link to share a read-only page with the test's name, status, visitor counts, rates and verdicts. The page is marked `noindex`, shows no visitor data, and stops working when you revoke it or delete the test. Creating a new link replaces the old one.

## AI analysis

AI analysis is optional. It uses your own OpenAI account and key. The key is never stored in the database and never shown in the admin.

1. Add the key to `wp-config.php` (see [Configuration in wp-config.php](#configuration-in-wp-configphp)).
2. Open a test and use the AI panel:
   - **Suggest test ideas** shows the exact request first, including the control page's visible text. Nothing is sent until you confirm.
   - **Summarise results** writes a plain-English summary of the numbers.
   - **Early signals** comments on a running or paused test.
   - **Write learnings** summarises a completed test.
   - **Ask a question** answers a free question about all of your tests. The answer is shown once and is not kept with the test. It is held for five minutes so it can appear after the page reloads, then removed.

What is sent to OpenAI:

- Test ideas: the test's name, the control page's title and visible text (after you confirm), and the test's aggregate numbers.
- Summary, early signals and learnings: the test's aggregate numbers and goal labels. No page text, no visitor keys and no IP data.
- A question: your question, plus the aggregate numbers and goal labels of your most recent tests (up to 20).

AI output is saved with the test as text. It is never applied to your site. The plugin allows 20 AI requests per user per hour.

OpenAI's [Terms of Use](https://openai.com/policies/terms-of-use/) and [Privacy Policy](https://openai.com/policies/privacy-policy/) apply to these requests. Requests go to `https://api.openai.com/v1/chat/completions`.

## Webhooks and the weekly summary

### Webhooks

Enter up to three `https://` endpoints in **Settings → Webhook endpoints**, one per line, and set `SHIFT8_ABTEST_WEBHOOK_SECRET` in `wp-config.php`. The plugin sends a JSON request when a test starts, pauses, resumes or completes:

```
POST /your-endpoint
Content-Type: application/json
X-Shift8-Event: test.running
X-Shift8-Signature: sha256=<hex HMAC-SHA256 of the body>

{"event":"test.running","experiment":4,"status":"running","previous":"draft","sent_at":"2026-12-07T16:00:00+00:00"}
```

Verify the signature before you trust a request:

```php
$body     = file_get_contents( 'php://input' );
$expected = 'sha256=' . hash_hmac( 'sha256', $body, MY_WEBHOOK_SECRET );
$valid    = hash_equals( $expected, $_SERVER['HTTP_X_SHIFT8_SIGNATURE'] ?? '' );
```

Delivery happens in the background, and redirects are not followed. The plugin keeps the results of the last 20 deliveries in the `shift8_abtest_webhook_log` option, with the host and status code only, never the full URL. Deleting a test does not send a webhook.

### Weekly summary

Turn on **Weekly summary e-mail** and enter up to five addresses. Once a week the plugin sends a plain-text summary of running, paused and completed tests with the same numbers as the admin screens.

## Settings reference

Settings are at **Shift8 → A/B Testing → Settings**. Administrators only.

| Setting | Default | Range or choices |
| --- | --- | --- |
| Required confidence | 95% | 90%, 95% or 99% |
| Minimum visitors per arm | 100 | 1 to 1,000,000 |
| Visitor cookie lifetime | 365 days | 1 to 730 days |
| Page interactions | Off | On or off |
| Keep interaction data | 30 days | 1 to 365 days |
| Webhook endpoints | None | Up to 3 `https://` addresses |
| Weekly summary e-mail | Off | On or off |
| Recipients | None | Up to 5 e-mail addresses |

Invalid values are rejected with a message, and the previous value is kept.

## Configuration in wp-config.php

Secrets are read from constants only. They are never stored in the database, and their values are never shown in the admin. The settings screen shows whether each one is set.

```php
define( 'SHIFT8_ABTEST_OPENAI_KEY', 'sk-your-key-here' );        // AI analysis.
define( 'SHIFT8_ABTEST_OPENAI_MODEL', 'gpt-4.1-mini' );           // Optional. Use any chat model your account can access.
define( 'SHIFT8_ABTEST_WEBHOOK_SECRET', 'a-long-random-string' ); // Signs webhook requests.
```

Without `SHIFT8_ABTEST_OPENAI_KEY`, the AI panel explains what is missing and sends nothing. Without `SHIFT8_ABTEST_WEBHOOK_SECRET`, no webhook is sent.

## Caching

Each split response is marked uncacheable with `DONOTCACHEPAGE` and no-cache headers. Caches that honour those signals will not store a visitor's assigned page. Two things to check:

- **Pages cached before a test started** can still be served to visitors from the cache. Those visits are not split or counted. Exclude the control and variant URLs from full-page caching, or purge the cache when you start a test.
- **Cache plugins that ignore `DONOTCACHEPAGE`** need a rule that excludes the two pages of a running test.

To check, load the control page in two new private windows. Each window is a new visitor, so one should redirect to the variant and the other may stay on the control. Repeat with more windows if you need more samples.

## Privacy and data

- **Cookie.** `shift8_abtest_vid` holds a random 128-bit token. It is first-party, `HttpOnly` and `SameSite=Lax`, and is set only for visitors on a page of a running test.
- **Stored identifier.** The database holds a keyed hash (HMAC-SHA256) of the token, using a per-site secret, never the token itself. Rotating the WordPress salts does not change it.
- **What is stored.** The arm a visitor saw, each goal conversion with its order value, the page events described above (only when page interactions are on), AI output you saved, and an activity log of admin actions.
- **What is not stored.** IP addresses, user agents, referrers, typed text and form values.
- **Logged-in users.** People who can edit content are never split or counted, so testing does not skew results. Customers and other logged-in visitors are counted.
- **Crawlers.** Common crawlers are detected from the User-Agent and are not split or counted.
- **Consent.** The plugin shows no banner. If your consent rules apply, return `false` from the `shift8_abtest_should_track` filter until the visitor agrees. While it returns `false`, nothing is set, split, counted or recorded.
- **Retention.** Page events older than the retention period are deleted every day. Deleting a test removes its assignments, conversions, events and AI output.
- **WordPress privacy tools.** Tools → Export Personal Data and Tools → Erase Personal Data cover the administrator accounts in the activity log, the user who created a test, and the addresses in the weekly summary. Erasing a user removes their login name and user ID from the activity log and clears them from the test, but keeps the event trail. Visitors cannot be found by e-mail address.
- **Outside services.** OpenAI (only when a key is set and you ask for an AI result), the webhook endpoints you enter, and the weekly summary through `wp_mail()`. See the AI and webhook sections above.

## Developer reference

### Filters and actions

| Name | Type | Purpose |
| --- | --- | --- |
| `shift8_abtest_capability` | Filter | Capability needed to manage tests. Default `manage_options`. |
| `shift8_abtest_should_track` | Filter | Return `false` to skip splitting, counting and recording for a request. Default `true`. |
| `shift8_abtest_status_changed` | Action | Runs after a status change with the test id, the new status and the previous status. |

### Shortcodes

| Shortcode | Attributes | Content |
| --- | --- | --- |
| `[shift8_abtest_conversion]` | `experiment`, `goal` | The element that counts as the goal when clicked. |
| `[shift8_abtest_section]` | `test`, `arm` (`control` or `variant`) | The content shown to visitors in that arm. |

### Public endpoints

These are called by the plugin's own front-end code. Do not call them from other sites.

- `admin-ajax.php?action=shift8_abtest_convert`: records a goal for the current visitor.
- `admin-ajax.php?action=shift8_abtest_events`: records page events when page interactions are on.
- `?shift8_abtest_report=<token>`: the public report page.

### Database tables

The plugin uses the `{prefix}shift8_abtest_` tables `experiments`, `goals`, `assignments`, `conversions`, `events`, `insights` and `log`. See [docs/architecture.md](docs/architecture.md#data-model) for the columns.

## Troubleshooting

**Every visitor sees the control page.** Check that the test is running, not a draft or paused. Check that the page is not served from a full-page cache, and that the visitor is not logged in with an editing role.

**The results say "Needs at least N visitors per arm".** Each arm needs the minimum number of unique visitors before a verdict. Lower the minimum only if you accept noisier results, and do not lower it to get an early verdict.

**A goal shows zero conversions.** Confirm the goal is on the page you expect, that browser-reported goals are not blocked by a script blocker, and that the visitor is in the test (for example, the test cookie is present).

**Click or form goals do not count.** The selector must match an element on the control or variant page. Test it in the browser's developer tools with `document.querySelector()`.

**The AI panel says the key is missing.** Add `SHIFT8_ABTEST_OPENAI_KEY` to `wp-config.php` and reload. The key is read from the constant only.

**Webhooks are not delivered.** Confirm the endpoint starts with `https://`, that `SHIFT8_ABTEST_WEBHOOK_SECRET` is set, and that WP-Cron runs on your site. The delivery log shows the last status codes.

**The weekly e-mail does not arrive.** Confirm the summary is on, at least one recipient is valid, and that your site can send mail with `wp_mail()`.

**The public report says "not valid or revoked".** The link was replaced, revoked or the test was deleted. Create a new link from the test screen.

## Limitations

- **Page-level tests.** Page tests compare two whole pages or posts. Use section tests for one part of a page.
- **No visual editor.** Changes are made in your own editor or page builder.
- **Browser-reported goals are not verified.** Click, form, scroll and time goals depend on JavaScript and can be blocked or inflated. Use them for engagement, not billing.
- **Cookies identify visitors.** Clearing cookies or switching devices counts a new visitor.
- **Lists are bounded.** The test list shows the 100 most recent tests. The page picker shows up to 300 published pages and posts.
- **Not in this release.** A visual editor for changing pages without WordPress, a Gutenberg block for section tests, Bricks or other builder elements, and video or DOM session replays.

## Uninstalling

- **Deactivate.** Nothing is deleted. Splitting stops, and the plugin's scheduled events are removed.
- **Delete.** Removes the tables, the settings, the per-site secret, the webhook log and the scheduled events.

## Development

```bash
composer install
wp core download --path=.wp-test/wordpress --version=7.1.5 --skip-content   # WordPress core for the test suite
SHIFT8_ABTEST_TEST_DB_USER=<user> SHIFT8_ABTEST_TEST_DB_NAME=shift8_abtest_tests composer test
composer check    # PHPCS, PHPStan and the test suites
```

The test suites need a MySQL or MariaDB database whose name contains `test`. See [docs/testing.md](docs/testing.md) for setup, the two suites and coverage. Architecture, design decisions, security notes and the maintenance log are in [docs/](docs/).

## License

GPL-3.0-or-later. The full text is in the [LICENSE](LICENSE) file. See the plugin header for details.
