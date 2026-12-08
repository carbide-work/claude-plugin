---
name: carbide-custom-booking-page
description: Design, build and publish an organization's own Carbide booking page (HTML, CSS and JavaScript) that books estimates through Carbide's booking API. Use when an owner or admin wants the public booking page to look like their brand or website.
---

# Carbide custom booking page

1. Call `get_custom_booking_page_guide` first, every time, before writing or changing any file. It holds this organization's questions, consent text and booking settings, the page SDK and the booking checklist. Never build a page from memory: the form and the SDK change.
2. Agree the look with the user (colors, fonts, imagery, tone, their website). Change how the page looks, never what it asks or which booking steps it has: every question, the consent text, the times with their timezone, the booked confirmation, reschedule and cancel must stay. Reuse the organization's own logo from `configuration.assets.logoUrl` (the guide says whether one is uploaded); use its banner (`headerUrl`) or team photo only when the user asks.
3. Start from Carbide's starter page with `update_custom_booking_page` and `start_from_starter`, then restyle it with `edits` or whole `files`. Render questions, options and texts from `Carbide.ready`'s configuration at runtime; never hard-code them. Copy the consent text only as the guide says, word for word, and tag every element with the guide's markers. The page runs as the booking host's own page, so fonts, scripts, APIs and widgets from other websites work; never put a secret key in a file (saving refuses it), and leave Google Analytics, Tag Manager and Meta Pixel to Carbide's settings.
4. After each save, fix every warning `update_custom_booking_page` returns, then send the user the preview link from the guide and ask them to open it, or return to it. The booking checklist runs in their browser while the preview shows, on the current draft.
5. Read the results with `get_custom_booking_page_checklist`. When there is no `checklist` or its `current` is false, the preview hasn't run on this draft yet: ask the user to open it and read again. Otherwise fix every failed check by its message, save, and repeat from step 4 until `passed` is true on the current draft.
6. Call `publish_custom_booking_page` only after the user confirms the preview and the checklist has passed on the current draft; publishing is refused otherwise. The page goes live on the organization's booking host at once.
7. To go back, `disable_custom_booking_page` restores the standard booking page, `restore_custom_booking_page_version` brings an earlier version back into the draft, and `discard_custom_booking_page_draft` drops unpublished changes. `enable_custom_booking_page` turns the published page back on.

These tools require `mcp.write` and an owner or admin role, and appear only for organizations with custom booking pages turned on.
