---
name: syro
description: Inspect Syro website pages, products, options, collections, subscriptions, bookings, courses, members, orders, coupons, and Studio files, and draft updates safely on a branch for owner review before publishing.
---

# Syro Workspace Guide

Use this skill when the user wants to inspect or draft updates for their Syro website, online store, courses, memberships, bookings, email automations, or Studio files.

## Working Safely With Draft Branches

- **Keep live pages untouched:** Stage website, catalog, course, membership, and Studio changes on a named Draft Branch (for example, spring-refresh or homepage-copy) instead of editing Main directly.
- **Summarize every diff clearly:** After staging updates on a branch, explain what changed and invite the owner to preview and approve the branch inside Syro before going live.
- **Respect read-only access:** If the workspace only allows reads and a write is refused, do not repeat write calls. Provide the suggested text or steps directly in your reply instead.
- **Owner-only actions stay in Syro:** Publishing live to production, payouts, billing or plan changes, and team invitations require direct owner action inside Syro. Tell the owner where to complete them rather than claiming they were executed.

## Common Workflows

1. **Store and site audit:** Inspect active products, variants, collections, subscriptions, booking availability, courses, memberships, coupons, orders, and analytics without modifying workspace state.
2. **Draft a storefront or catalog update:** Create or use a named Draft Branch, apply the requested page copy or product edits there, and present a concise summary of the changes for owner approval.
3. **Review store operations:** Check pending order approvals, customer store credit, gift cards, email automations, and recent store performance.
