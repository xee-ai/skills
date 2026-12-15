> [!NOTE] Easy migrate using Claude
> Connect the Xee MCP (see [Use Xee in Claude](/docs/use-xee-in-claude)), open your Android project in Claude Code and paste this prompt:
>
> ```prompt
> Migrate this Android app from my current purchase SDK (Adapty, RevenueCat or plain Google Play Billing) to Xee, in phases and without losing a subscriber. Use the Xee MCP and the xee-migration skill. First list my Xee apps and products, ask me to confirm in the dashboard that App settings, Android shows Google Play connected and that every product has its Google product and base plan ID, find every call to the old SDK in this project, and write me a call-by-call plan. If a paywall the app shows is missing in Xee, put creating it in the plan: its ID, products and variables with today's values. Stop after the plan. Ask me before you change the project, switch purchases to Xee, change the Pub/Sub setup or remove the old SDK.
> ```

If your Android app already sells subscriptions through Adapty, you can move to Xee in stages without a day when nobody has access. Run both for a while, bring your existing subscribers into Xee, and remove Adapty only when your own numbers say it is safe. This page is written for Adapty. If you use RevenueCat or your own Google Play Billing code, read the last section after the plan. For an iOS app, see [Migrate from another SDK](/docs/migrate-to-xee).

## What stays the same and what changes

The calls map almost one to one. The access level `premium`, the profile and the paywall-then-products flow work the way they do in Adapty. Xee's calls are `suspend` functions; Java apps use the callback forms in `XeeJava`.

| Adapty | Xee |
| --- | --- |
| `Adapty.activate(context, AdaptyConfig)` | `Xee.activate(context, XeeConfig)`. `withCustomerUserId` becomes `customerUserId` on `XeeConfig.Builder`. |
| `Adapty.identify`, `Adapty.logout` | `Xee.identify(customerUserId)`, `Xee.logout()`. |
| `Adapty.getProfile` | `Xee.getProfile()`. Read `profile.accessLevels["premium"]?.isActive`, as before. |
| `profile.subscriptions` | `profile.subscriptions`, keyed by the product's ID in Xee, with an entry for every subscription Xee has recorded, expired ones included. |
| `Adapty.getPaywall(placementId)` | `Xee.getPaywallVariant(paywallId)`. A placement ID becomes a paywall ID you create in Xee. |
| The paywall's remote config | `variant.config`, read with `string`, `int`, `double`, `bool` and `stringList`, each with the code's default. The keys you read become the version's variables. |
| `Adapty.getPaywallProducts(paywall)` | `Xee.getPaywallVariantProducts(variant)`, which returns `XeePaywallVariantProduct` values. |
| `Adapty.logShowPaywall` | `Xee.logShowPaywallVariant(variant)`. |
| `Adapty.makePurchase(activity, product)` | `Xee.makePurchase(activity, product)`, which returns an `XeePurchaseResult`: `UserCancelled`, `Pending` or `Success(profile, verified)`. |
| `Adapty.restorePurchases` | `Xee.restorePurchases()`, which returns the `XeeProfile`. |
| `Adapty.updateProfile`, `Adapty.updateAttribution`, `Adapty.setFallback` | `Xee.updateProfile`, `Xee.updateAttributionData`, `Xee.setFallback`. |
| Product price, period, trial | `localizedPrice`, `priceAmountMicros` and `currencyCode`, `billingPeriod`, `freeTrialPeriod`, and Google's `productDetails`. |

What differs:

- Xee has one access level, `premium`. Every product in Xee unlocks it.
- Your paywall stays your own screen. Xee holds its values and products. See [Get a paywall and its values](/docs/android-get-paywall).
- Access comes from Google, checked by Xee. Xee asks Google about each purchase with your service account, acknowledges it, and hears the rest through Real-time developer notifications. See [Make purchases](/docs/android-make-purchases).
- There is no observer mode, and you need none. Xee's SDK never acknowledges or consumes a purchase it did not sell, and ignores purchases another SDK starts. Xee's server acknowledges a purchase only when Google says nobody has yet.
- Adapty's SDK talks to Adapty's cloud; Xee's talks to Xee.

Here is the Adapty code the rest of this page replaces:

```kotlin title="Adapty, before"
Adapty.getProfile { result -> /* result.value.accessLevels["premium"]?.isActive */ }
Adapty.getPaywall("onboarding") { result -> /* result.value.remoteConfig */ }
Adapty.getPaywallProducts(paywall) { result -> /* the products to show */ }
Adapty.logShowPaywall(paywall)
Adapty.makePurchase(activity, product) { result -> /* unlock on success */ }
Adapty.restorePurchases { result -> /* the restored profile */ }
```

## Before you start

- **The SDK.** Add the Xee repository and the dependency as in [Install & configure](/docs/android-install).
- **The app in Xee,** with the package name set in App settings, Android, exactly as in Play Console. If the app is also on iOS, it is the same Xee app.
- **Google Play connected.** A service account key in App settings, Android, with the three Play Console permissions from [Set up Google Play](/docs/android-google-play-setup). Bringing existing subscribers in depends on it: without it Xee cannot read a purchase Adapty sold.
- **Your products in Xee, with their Google IDs.** Each product needs its **Google product ID** and, for a subscription, its **Base plan ID**, the same ones your Adapty products use. Xee does not import them from Play Console yet; enter them by hand.
- **The SDK key** from App settings, Android. It starts with `xee_`.
- **Android 6 (API 23)** or later, and a `targetSdk` of 35 or later.
- **A plan for notifications.** Google sends Real-time developer notifications to one Pub/Sub topic per app, and Adapty's setup made one. Phase 5 decides how Xee gets them too.

## The plan

Do the phases in order and ship after each one. Each says how to check it and how to go back.

### Phase 0: list what you use

Search your project for `Adapty.` and write down every call, every placement ID, every remote config key, the access level you check and the Google product and base plan IDs. The rows of the table above are your checklist. Claude can do this: *Which Adapty calls does my app use, and what replaces each?*

- **Check:** every call has a row, and every placement has a name you will give its paywall in Xee.
- **Back out:** nothing has changed.

### Phase 1: set up Xee

1. Connect Google Play and add the products with their Google IDs, as above.
2. For each placement, a paywall in Xee with the Paywall ID you chose, its products, and a variable for each remote config key, with today's value from Adapty as the default. Claude can create them from your paywall code; see [Let Claude build your paywall](/docs/claude-builds-paywall).

- **Check:** `list_paywalls` shows each paywall, live, with a version and its products. In the dashboard, App settings, Android shows nothing missing, and the Products page warns about no product.
- **Back out:** delete the paywalls. Your app does not use them yet.

### Phase 2: activate Xee next to Adapty, and read the paywall from Xee

Adapty still sells. Add Xee's activation next to Adapty's in `Application.onCreate`:

```kotlin snippet="android-migrate-activate"
// Next to Adapty.activate, which stays as it is. Xee never acknowledges or consumes a purchase it did not sell.
val config = XeeConfig.Builder("xee_YOUR_SDK_KEY")
    .customerUserId(signedInUserId()) // null when nobody is signed in
    .build()
Xee.activate(this, config)
```

Pass the customer user ID at activation when the person is already signed in, and call `Xee.identify` wherever you call `Adapty.identify`. At each launch the SDK reports to Xee every purchase on the person's Google account, so a subscriber starts coming into Xee from this phase on, to the profile on the device at that moment. See [Identify users](/docs/android-identify-users).

Then read the paywall and its products from Xee:

```kotlin snippet="android-migrate-paywall"
// Adapty's placement ID is now the paywall ID you created in Xee.
val variant = Xee.getPaywallVariant("onboarding")
val products = Xee.getPaywallVariantProducts(variant)

// The values you had in the remote config are the paywall's variables.
val headline = variant.config.string("headline", "Go premium")

// Once the paywall is on screen:
Xee.logShowPaywallVariant(variant)
```

The product fields:

```kotlin snippet="android-migrate-product-helpers"
val price = product.localizedPrice.orEmpty()          // "$9.99"
val micros = product.priceAmountMicros                // 9990000, for your own formatting
val currency = product.currencyCode                   // "USD"
val period = product.billingPeriod                    // ISO 8601, such as "P1M"
val trial = product.freeTrialPeriod                   // such as "P7D", set when this offer starts with a free trial
val google = product.productDetails                   // Google's ProductDetails, for anything else
```

The user still buys with `Adapty.makePurchase`, so keep loading the Adapty paywall and its products for that call and match them to the Xee products by Google product ID. After Adapty's purchase succeeds, tell Xee at once rather than at the next launch:

```kotlin snippet="android-migrate-report"
// After Adapty's makePurchase succeeds. `purchase` is the Google Play purchase in Adapty's result.
Xee.reportPurchase(
    purchaseToken = purchase.purchaseToken,
    productId = purchase.products.first(),
    isSubscription = true,
    orderId = purchase.orderId,
    variationId = variant.variationId, // so the purchase counts for the right arm of a test
)
```

- **Check:** the paywall looks the same, a change to a variable in the dashboard shows in the app, `logShowPaywallVariant` runs each time the paywall appears (see [Log paywall views](/docs/android-log-paywall-views)), and a test purchase through Adapty shows in Xee's Events as `VERIFIED_WITH_GOOGLE`.
- **Back out:** read the placement from Adapty again. Xee keeps what it recorded; it grants nothing to your app by itself.

### Phase 3: run both for access, and restore subscribers into Xee

Treat a user as subscribed if either service says so.

```kotlin snippet="android-migrate-both-access"
suspend fun xeePremium(): Boolean = try {
    Xee.getProfile().accessLevels["premium"]?.isActive == true
} catch (e: XeeError) {
    false
}

// Premium if either service says so. `adaptyPremium` is what your Adapty code reads today.
suspend fun isPro(adaptyPremium: Boolean): Boolean = xeePremium() || adaptyPremium
```

Then ask Xee to restore users that Adapty already knows and Xee does not yet. The launch report from phase 2 already does this for most; calling it yourself gives you the count:

```kotlin snippet="android-migrate-restore-subscribers"
suspend fun bringSubscriberIntoXee(adaptyPremium: Boolean) {
    // Only when Adapty knows a subscriber that Xee does not yet.
    if (!adaptyPremium || xeePremium()) return
    try {
        val profile = Xee.restorePurchases()
        // Record the outcome in your own analytics: these counts tell you when to stop using Adapty.
        track("xee_restore_found_premium", profile.accessLevels["premium"]?.isActive == true)
    } catch (e: XeeError) {
        // Offline, or Google Play could not be reached. Try again at the next launch.
    }
}
```

What `Xee.restorePurchases()` does, from the SDK's and the server's code:

- It reads every purchase Google Play holds for the signed-in Google account, subscriptions and one-time products, and sends each purchase token to Xee with the profile ID.
- Xee asks Google about each token with your service account, records the subscription, and acknowledges it only if nobody has.
- A purchase Adapty sold carries no Xee account token, so it goes to the profile that reported it, unless a Xee profile already owns it.

Every verified check appears in Events as `VERIFIED_WITH_GOOGLE`, and the subscription appears on the user's profile in Profiles.

- **Check:** with a license tester, a subscriber bought through Adapty comes into Xee after the restore call. Your own event counts how many restores found `premium`.
- **Back out:** make `isPro` read Adapty only.

### Phase 4: purchase, restore and status through Xee

Switch the buy button, the restore button and the status check to Xee, and remove the `reportPurchase` call from phase 2.

```kotlin snippet="android-migrate-buy"
suspend fun buyWithXee(activity: Activity, product: XeePaywallVariantProduct) {
    try {
        when (val result = Xee.makePurchase(activity, product)) {
            XeePurchaseResult.UserCancelled, XeePurchaseResult.Pending -> return // Nothing was paid yet.
            is XeePurchaseResult.Success ->
                if (result.profile.accessLevels["premium"]?.isActive == true) unlockPaidFeatures()
        }
    } catch (e: XeeError) {
        // Show e.message and let the user try again.
    }
}
```

Keep the Adapty fallback in `isPro` until phase 6. Until Xee gets Google's notifications (phase 5), it updates a subscription only when the device reports it, so a renewal can look like an expiry in Xee until the next launch. Keep this phase short, or do phase 5 first: on Android it can come before this one.

- **Check:** a license-tester purchase through Xee unlocks `premium` at once, and Events shows `VERIFIED_WITH_GOOGLE`.
- **Back out:** ship a build that buys with Adapty again. Users who bought through Xee in the meantime may need a restore in Adapty to appear there; check Adapty's documentation.

### Phase 5: send Google's notifications to Xee

Google sends Real-time developer notifications to the one Pub/Sub topic named in Play Console, under Monetize with Play, Monetization setup. Read the topic's full name there, `projects/<project>/topics/<topic>`.

- **The topic is in your own Google Cloud project.** Add a second subscription to it for Xee, as in steps 3 and 4 of [Set up Google Play](/docs/android-google-play-setup): Push, Xee's **Push URL**, authentication on with Xee's **Audience**. Pub/Sub delivers each message to every subscription on a topic, so Adapty and Xee both get every notification, and Play Console does not change. This is safe early: you can do it in phase 1.
- **The topic is in a project you cannot open.** Create your own topic and push subscription as in [Set up Google Play](/docs/android-google-play-setup), step 4, and put its name in Play Console. Play Console takes one topic, so from then on the old topic, and Adapty, get nothing.

> [!WARNING]
> In the second case, do the switch only when Xee already holds your active subscribers. After it, Adapty's renewal and refund data and its fallback in `isPro` go stale, and Google does not replay what went to the new topic if you switch back.

- **Check:** press **Send test notification** in Play Console. In Xee, **Last notification** in App settings, Android changes within a minute, and a renewal shows in Events.
- **Back out:** delete Xee's subscription from the topic, or put the old topic back in Play Console.

### Phase 6: remove Adapty

Remove the Adapty SDK, and the fallback in `isPro`, only when your own numbers show the old subscribers are in Xee: the count of users for whom Adapty says `premium` and Xee does not, after they opened the new build, has been zero for as long as your longest subscription period. Keep the Adapty account until most users are off the builds that still call it.

- **Check:** Xee's active subscriptions match what you expect from Play Console.
- **Back out:** once Adapty is gone from the app, going back means shipping a build. Keep the old Adapty data.

## Existing subscribers

A subscriber gets into Xee when their device reports their purchases: at every launch of a build with Xee, and when the app calls `restorePurchases`. The limits:

- **Only users who open the new build.** Google's notifications for a purchase Xee has never seen still reach Xee once it gets them, but they carry no Xee account token, so they match no profile until the person's device reports the purchase.
- **Only the Google account on the device.** Google Play reports the purchases of the account signed in to the Play Store. A person who bought on another Google account restores there.
- **The profile on the device when it reports.** A purchase goes to the profile that first reports it and never moves away. If a signed-in person's ID is not passed at activation, the purchase can land on an anonymous profile; calling `identify` with an ID Xee has not seen makes that profile the person's. Pass the ID at activation when you have it.
- **Revenue starts when Xee reads the order.** Xee has none of your earlier history.

### The trial-used check

If you read `profile.subscriptions` keys to see whether a user had a trial, the code keeps its shape:

```kotlin snippet="android-migrate-trial-used"
suspend fun usedTrialBefore(productIds: Set<String>): Boolean = try {
    // `subscriptions` is keyed by product ID and keeps expired ones.
    Xee.getProfile().subscriptions.keys.any { it in productIds }
} catch (e: XeeError) {
    false
}
```

The keys are the products' IDs in Xee, which for a product also sold on the App Store is the App Store product ID, not the Google one. For a migrating user the map fills when their purchases are first reported. To decide whether to offer a trial, use `product.freeTrialPeriod`: Google sets it only when the person qualifies. Use the profile check for copy only.

## Test the migration

1. Add a license tester as in [Test Android purchases](/docs/android-sandbox-testing), and install the app from a testing track.
2. Build with Xee in the phase you are testing. Buy through Adapty (phases 2 and 3) or Xee (phase 4).
3. Call `Xee.restorePurchases()`. Events shows `VERIFIED_WITH_GOOGLE`, and Profiles shows the subscription with a **Sandbox** label.
4. Reinstall the app with the same customer user ID and restore. The subscription comes back to the same profile.
5. After phase 5, let a test subscription renew. Google renews them every few minutes, and Events shows the notification.

## RevenueCat or plain Google Play Billing

The server side is the same. Any purchase made without Xee can be reported to Xee, and a purchase with no Xee token goes to the profile that reports it. The phases hold:

- **RevenueCat.** Entitlements map to `accessLevels["premium"]`, offerings to paywalls, `purchase` to `makePurchase` and `restorePurchases` to `restorePurchases`. After a RevenueCat purchase in phase 2, pass its purchase token to `Xee.reportPurchase`. RevenueCat also reads Google's notifications through a Pub/Sub topic: decide how Xee gets them, as in phase 5.
- **Plain Google Play Billing.** Keep your code and call `Xee.reportPurchase` after each purchase, as in [Make purchases](/docs/android-make-purchases). Your code may acknowledge too: Xee's server skips a purchase already acknowledged. Move to `Xee.makePurchase` when you are ready, and keep your own access logic as the fallback until Xee agrees with it. If you have no notification topic yet, phase 5 is just creating one.
