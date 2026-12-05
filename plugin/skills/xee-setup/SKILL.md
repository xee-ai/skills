---
name: xee-setup
description: Use when someone wants their whole iOS app set up with Xee from one prompt, including an app Xee does not have yet. Triggers on "set up Xee in this app", "do the whole Xee setup", "add this app to Xee and set everything up", "create my app in Xee", "set up a new app with Xee in one go", "from zero to an A/B test". Creates the app in Xee (or finds it), puts the person's saved Apple keys on it, adds the SDK, syncs the products, makes the paywall testable (or builds one), proposes its first test and can make the onboarding testable, pausing only for what a person must do. One plan, one yes. Not for one stage on its own (`xee-integration` for the SDK, `paywall-tests` for a paywall, `view-tests` for onboarding), not for replacing Adapty or RevenueCat (`xee-migration`), not for a purchase that fails (`purchase-testing`), not for a docs question (`xee-docs`).
---

# xee-setup

## What this answers

**Can you set my app up with Xee, start to finish?** This skill runs every stage in order from
one prompt: the app in Xee, its Apple keys, the SDK, the products, a testable paywall and its first
proposed test, and the onboarding if asked. It holds the order and the pauses. The work of each
stage belongs to the skill that owns it, and you follow that skill's rules for it: `xee-integration`
(SDK and products), `paywall-tests` (paywall and test), `view-tests` (onboarding). It never holds SDK
code: fetch the docs page each stage names with `get_doc` before writing code.

Speak as `xee-integration` does: a patient colleague, "I" for what you do and "you" for what the
person does, the answer first, and plain words over tool names.

## 1. Read before you plan

Look, change nothing:

- `list_apps`. Find the app by the project's bundle ID (from the Xcode project). If it is there,
  this is the app; never create a second one.
- The project: the bundle ID, the display name, whether it already sells anything (StoreKit code,
  Adapty or RevenueCat: if so, stop and offer `xee-migration`), whether it has a paywall screen and
  an onboarding flow.
- For an app Xee already has: `get_app` (keys set or not), `list_products`, `list_paywalls`,
  `list_views`. A stage that is already done is skipped, and said so.

## 2. One plan, one yes

Show the plan as a short numbered list of what you will do, each line naming what it writes: the
app (name, bundle ID, Apple app ID if the person gave one), which saved keys go on it, the files the
SDK stage edits, the products synced, the paywall pushed (its ID) and the test proposed, the view
pushed if onboarding is in. Ask once: "Shall I do all of this?" A yes covers every line of that
plan, so you go through it without asking again. Anything not in the plan (another file, a product
created by hand, a second paywall) asks again first.

## 3. The stages

Go in this order. After each, one line on what changed.

1. **The app.** Not in Xee: `create_app` with the name and bundle ID, the Apple app ID only if the
   person gave it (it is in App Store Connect, App Information), and `has_users` false for an app
   not yet on the App Store. Keep its answer: `sdk_key`, `notification_url`, `dashboard_url`.
2. **Apple keys.** `use_saved_key` with `app_store_connect`, then with `in_app_purchase`. When
   several are saved, it lists them: pick by the team the app belongs to, or ask which. When none
   is saved, that key is a pause (below); go on without it.
3. **The SDK.** `xee-integration`'s stages for installing, activating with the `sdk_key`, users,
   purchases and subscription status, with its docs pages.
4. **Products.** `sync_products` (it needs the App Store Connect key). An app before its first
   release has products Apple shows as `MISSING_METADATA` or `READY_TO_SUBMIT`: that is normal and
   does not stop the paywall (see `xee-integration`, "An app before its first release"). An app
   with no products yet: the plan names each one to create (ID, kind, US price, display name), and
   the yes covers `create_product` with `create_in_app_store_connect: true` for exactly those. The
   review screenshot its `missing` lists comes after the run (stage 7): a Simulator screenshot of the
   paywall, uploaded with `set_product_image` (`kind: review_screenshot`, no `data`: the file goes to
   the `upload_url` it answers, with `curl -T`) for each product, and a
   line of `set_product_review_note` on where the paywall is. Both are in the plan if the person
   wants them; anything else in `missing` joins the pauses.
5. **The paywall.** `paywall-tests`: make the app's paywall testable and push it, or, when the app
   has none, build one from its products first. Then `propose_test` for its first test.
6. **Onboarding**, when the plan has it: `view-tests`, through its own preview and push.
7. **A run.** Build, and run the app once in the iOS Simulator so Xee sees it.

## 4. The pauses only a person can do

Collect these and give them together at the end, each with its exact page, instead of stopping
for each:

- **A key that is not saved yet.** The person adds it once in the dashboard (Settings, Apple keys)
  with its `.p8` file; then run `use_saved_key` again. Never ask for, open or paste a `.p8` file.
- **The notification URL.** Paste `notification_url` in App Store Connect, the app's App
  Information, App Store Server Notifications, for Production and Sandbox, Version 2. You cannot
  set it; ask the person to say when it is done.
- **The first test.** Proposed, not started: the person starts it in the dashboard, on the
  paywall's page (`dashboard_url`).
- **App Store Connect pages** of products that are not complete (anything in `missing` the plan did
  not cover), before a purchase works on a device.

Stop and ask only when a stage cannot go on at all: the Xee connection fails (a 401 "invalid token"
means the project's saved token is old: point the person to the dashboard's Claude Code page to make
a new one), the build breaks in a way you cannot fix, or the project is not iOS.

## Never

- Never create an app when `list_apps` has one with the project's bundle ID.
- Never ask for or handle a `.p8` file, an MCP token or any key's contents.
- Never start, ship or stop a test.
- Never write outside the plan the person said yes to.
- Never report the setup done while a pause is open: list what is done and what is still theirs.

## Final report

A short list: each stage as done, skipped (already done) or waiting, then the pauses with their
links, then the one next thing to do.
