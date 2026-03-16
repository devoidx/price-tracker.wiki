Welcome to the price-tracker wiki! I'm just using this to store ideas for future features.

* <del>Add alerting functionality. Suggesting 2 alerts at present 1) alert if price drop and 2) alert if price drops to new all time low (or none for no alerts)</del>
* At product creation scrape image of product and display on product detail page
* Functionality to pause tracking for defined period of time (1 day, 1 week, 1month, forever)
* <del>Track prices across multiple sites<del>
* configurable default admin email address (.env)
* <del>admin user able to update user details<del>
* multi-currency / locale?
* <del>allow configurable SMTP server instead of gmail<del>

Quick?

* <del>Change password — currently there's no way for a user to update their own password from the UI<del>
* <del>User profile page — let users update their email address and password in one place<del>
* <del>Confirm before scraping — show the last scraped price before triggering a manual scrape so users know what to expect<del>
* <del>Dashboard sorting — let users sort/filter their product cards by price, name, last scraped, or biggest price drop<del>
* <del>Price change indicator on dashboard card — show a green/red arrow and percentage change since the previous scrape directly on the product card<del>


Medium?

* Price drop percentage alerts — instead of a fixed threshold, alert when price drops by X% (e.g. 10% off)
* <del>Multiple selectors per product — some sites change their HTML structure; a fallback selector list would make scraping more resilient<del>
* Scrape history/audit log — a per-product log showing every scrape attempt, timestamp, and result including errors
* Currency support — allow users to set a currency per product rather than defaulting to GBP
* Bulk import — let users paste a list of URLs to add multiple products at once
* Data export — download price history as CSV from the product detail page
* Dark mode — Chakra has built-in dark mode support, would be a nice addition
* superadmin configurable list of FIREFOX sites
* store source selectors so users don't have to enter selector when adding product from known source. viewable/edit(?) by admins?


Bigger?

* Browser extension — a Chrome/Firefox extension that adds a "Track this price" button on product pages, automatically filling in the URL and attempting to detect the selector
* Price predictions — use simple linear regression on the price history to show a trend line and estimated future price on the graph
* Shared wishlists — let users share a read-only view of their tracked products with others
* Ntfy/Telegram notifications — add a second notification provider alongside Gmail, selectable per user
* Public price history API — expose an unauthenticated read-only endpoint so users can embed price charts in other tools or dashboards like Grafana
* Mobile PWA — add a web app manifest so the app can be installed on a phone home screen and behaves like a native app


