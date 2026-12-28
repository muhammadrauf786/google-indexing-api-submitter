# google-indexing-api-submitter: Queued Indexing API Notifications, Honest Limits

A WordPress plugin that queues URL_UPDATED notices when posts and pages publish, URL_DELETED notices when they are trashed or deleted, and sends one queued URL per minute to the Google Indexing API using a service account. The settings screen shows a daily quota bar, queue count, bulk queue and clear queue buttons, and the last fifty submission results.

Write-up with honest limits: https://muhammadrauf.com/google-indexing-api-submitter-wordpress-plugin/

## Eligibility first

Google documents the Indexing API for pages with JobPosting structured data and livestream pages with BroadcastEvent inside VideoObject. It is not a general submission route for ordinary posts and pages, and a successful response means Google received the notification and may recrawl, not that the page is indexed. This plugin performs no structured data or eligibility check and watches only the post and page types, so use it only for genuinely eligible pages and watch the log.

## Honest scope

- Credit: deduplicated background queue with a unique URL column, one item per cron run, hard coded daily cap of 200 with a visible usage bar, nonce protected bulk and clear actions, manage options capability check, escaped output, fifty entry log, and a hand signed RS256 JWT exchange for the indexing scope.
- Custom post types are ignored, although job listings usually live there. There is no setting or filter to add them.
- The queue row is deleted before Google is notified. Token failure, transport error, 403 and 429 all lose the URL with no retry, backoff or failed state, verified logic.
- Requeueing the same URL overwrites the action type and resets its queue position, verified simulation. The URL column holds 191 characters, so longer addresses risk truncation or collision.
- One per minute could send 1,440 a day, but the local cap stops at 200, verified arithmetic. A 1,000 URL bulk queue needs five days. WP Cron is traffic driven unless a real system scheduler is configured.
- The quota counter increments on HTTP responses including 403 and 429, verified logic, but not on token or transport failures. It resets on the WordPress site date, not midnight Pacific Time, and the check and increment are not atomic.
- A fresh JWT and token request are made for every URL. The token is never cached.
- The service account JSON key is stored as plain text in the options table and shown back in full in the settings textarea, despite the readme calling storage secure. Validation only checks that private key and client email fields exist.
- Moving published content to draft or private queues no delete notice. Permanently deleting a never published draft queues one anyway.
- Uninstall deletes only the JSON key option, verified inventory, leaving logs, counter, date and the queue table behind.
- Version and licence text disagree: plugin header 1.3.0, readme stable tag 1.0.0, readme GPLv2 or later, licence file MIT, author placeholder Expert Developer.

## Installation

```bash
git clone https://github.com/muhammadrauf786/google-indexing-api-submitter.git
cd google-indexing-api-submitter
```

Place the folder in the WordPress plugins directory, activate it, then paste a Google Cloud service account JSON key under Settings. The service account must be an owner of the Search Console property. Configure a real system cron for reliable one minute processing.

## Testing

Checked 28 December 2026. There is no test suite, no Composer file and no PHPUnit setup. PHP was not available, so the plugin was not executed and no WordPress site, Search Console property, service account or Google endpoint was touched. Verified claims come from simulating queue replacement, quota counting, throughput arithmetic and uninstall inventory on invented values. The rest is a static trace.

## Build order

1. Eligibility warning and structured data or post type check before queueing.
2. Custom post type support through a setting or filter.
3. Delete the queue row only after confirmed success, with retry, backoff and a failed state.
4. Cache the access token, align quota reset with Pacific Time, atomic counter, pause on 429.
5. Encrypt the key or load it from outside the web root, mask it in the interface, add a connection test.
6. Delete notices for draft and private transitions, none for never published content.
7. Wider URL storage, complete uninstall, corrected version and licence text.
8. Tests for queue, quota, failure retention and hook transitions.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Keep honest limits explicit, use invented URLs in tests, and never commit a service account key.

## License

MIT, see [LICENSE](LICENSE). The existing licence holder line is unchanged. Note the readme licence text currently disagrees and should be corrected.
