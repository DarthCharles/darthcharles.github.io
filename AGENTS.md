# Repository guidance

## Analytics

- The portfolio uses Google Analytics 4 on `darthcharles.github.io`. Gatsby injects the Google tag in production builds through `gatsby-ssr.js`, and `src/analytics.js` limits it to the public hostname.
- Use the existing `trackAnalyticsEvent` helper in `src/analytics.js` when adding on-site event tracking.
- On Carlos’s Mac, if the Google Analytics connector returns `invalid_grant`, run `~/.local/bin/ga4-renew-login` to open Google’s read-only consent flow. After Carlos confirms in the browser, retry the report. If the running connector still uses the old credentials, use a fresh GA4 API client with the renewed local credentials.
