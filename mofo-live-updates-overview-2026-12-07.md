# MOFO Live updates since the last GitHub export

Reviewed on December 7, 2026.

## Checkpoint and evidence

The GitHub repository already contains the previous 10-row export, ending November 13, 2026 at 09:24 ET. This report excludes those entries. The repository was read at commit 6f0b9c04894da30e96c0cb3d074e582890148353.

There are 23 newer saved Live versions. Each overview was inferred by comparing a saved version with its immediate predecessor, beginning with the last exported version. No separate deployment messages were available from this history. These are observed Live app changes, not a verified count of deployment events.

All times below are Live snapshot sync times in US Eastern Standard Time (EST), not independently verified deployment times. Changes may have gone live before they were captured. This export covers saved history available through December 7, 2026 at 09:43:23 EST; it cannot establish completeness of unsaved deployment history.

## Updates

### 2026-11-15 12:42:48 EST

Added a full checkout order confirmation with amount, email, shipping details and a continue-shopping link; introduced customer-facing order status labels on orders and PDFs; updated product search metadata.

### 2026-11-15 16:32:55 EST

Added Gaming Tables to the product subcategories.

### 2026-11-16 15:10:29 EST

Added the MOFO Studio page describing design services, space planning, furniture and finish selection, ordering and installation, with a trade partnership contact link.

### 2026-11-17 11:51:04 EST

Added an admin action to mark listed products active in the system and replaced the MOFO Studio contact footer with the shared footer.

### 2026-11-18 13:14:29 EST

Added a workflow to repair missing product hero images, revised hero-image and CSV image-import handling, and trimmed product-title overrides on category cards.

### 2026-11-19 14:07:21 EST

Added a Connect MOFO to Claude guide covering setup, product discovery, trade-account pricing authorization, example prompts and troubleshooting.

### 2026-11-20 15:03:04 EST

Added a footer link to the Claude connection guide; prevented zero seating-capacity imports, removed the default zero capacity, and disabled a seating-capacity maintenance workflow.

### 2026-11-20 17:16:39 EST

Added the quote version number to the reference shown on order PDFs.

### 2026-11-21 11:39:17 EST

Added stock availability and low-inventory messaging to order PDF line items.

### 2026-12-01 11:45:38 EST

Added Meta conversion tracking for signups, quotes and first order placement, capturing attribution context on users and quotes; adjusted manufacturer-purchaser discount setup.

### 2026-12-01 13:48:11 EST

Added PostHog server-side conversion reporting and environment context; updated browser tracking payload formatting and analytics identity handling on logout.

### 2026-12-01 15:53:09 EST

Added browser and backend tracking for verified email addresses, with fields recording verification time and whether conversion events have fired.

### 2026-12-01 16:14:27 EST

Added an email-confirmation pending state, guidance and a Refresh Status button so users can recheck confirmation.

### 2026-12-03 14:33:06 EST

Added Google Ads email-verification conversion reporting and click attribution; moved browser verification tracking to the shared header; added Add to Claude and Copy URL controls; revised terms and notes on the website and quote, invoice and order PDFs.

### 2026-12-03 19:16:23 EST

Adjusted related-product title boxes on the product page to remove their fixed height and reduce their minimum height.

### 2026-12-03 19:17:21 EST

Refined the preceding product-title layout change by restoring fit-to-content height with a 30-pixel minimum.

### 2026-12-04 12:47:17 EST

Increased product-card title minimum heights on category listings from 42 to 50 pixels.

### 2026-12-04 12:52:48 EST

Trimmed whitespace before deciding whether to use product-title overrides in additional category listing cards.

### 2026-12-04 12:58:37 EST

Added conditional card titles on manufacturer listings, using nonblank imported title overrides and product-family names where available.

### 2026-12-04 13:11:43 EST

Updated the admin manufacturer-purchaser discount workflow so editing a nonstandard discount also recalculates its active charge multiplier.

### 2026-12-04 20:40:18 EST

Removed the zero-inventory condition that disabled and dimmed Add to Cart; adjusted another product-page control background to gray.

### 2026-12-05 11:08:54 EST

Added a backend Meta PageView workflow and early browser pixel initialization with a shared event identifier for browser/server deduplication.

### 2026-12-07 09:43:23 EST

Added bot and selected IP-range filtering to Meta page-view reporting; delayed server page views until interaction or visible dwell time; added hashed user identity to browser pixel initialization and cleared it on logout.
