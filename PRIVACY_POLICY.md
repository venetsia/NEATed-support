# Privacy Policy

**Last updated: 28 April 2026**

NEATed ("the App", "we", "us") is an educational app for exploring the NEAT
(NeuroEvolution of Augmenting Topologies) algorithm. This policy explains
what information the App handles and how.

The App is built and published by Venetsia Krasteva, an individual developer.
Contact: **venetsia.t.krasteva@gmail.com**.

## Summary

- The App does **not** collect personal information.
- The App does **not** use analytics, advertising, or third‑party tracking SDKs.
- The App does **not** send your data to any server operated by us.
- All training data, saved networks, and configuration stay on your device,
  or — if you are signed in to iCloud — sync only to your own iCloud account
  via Apple's CloudKit.
- Subscription purchases are handled entirely by Apple; we do not receive your
  payment details.

## What information the App handles

### Data created by you on your device
When you train a network, save an "Agent" (genome), or change a configuration,
that data is stored locally using Apple's SwiftData framework. It includes:
- Saved genomes (the neural network weights and structure)
- Training configurations (mutation rates, population size, etc.)
- Names you give to saved runs and agents
- Small UI preferences (selected environment, last‑used settings)

This information stays on your device unless iCloud sync is enabled.

### iCloud sync (optional)
If you are signed in to iCloud on your device and have iCloud Drive enabled,
SwiftData automatically syncs the data above to **your own private CloudKit
database** under your Apple ID. We have **no access** to that data — it is
end‑to‑end controlled by Apple and visible only to you on your devices.

The App uses two iCloud surfaces:
- **CloudKit private database** for saved genomes and configurations.
- **iCloud Key‑Value Store** (max 1 MB) for small UI preferences.

You can disable this sync at any time by signing out of iCloud or turning off
iCloud Drive for NEATed in **Settings → Apple ID → iCloud → iCloud Drive**.

### Subscriptions (StoreKit)
The Pro tier is sold through Apple's StoreKit. When you purchase or restore
a subscription, Apple — not the App — handles your Apple ID, payment method,
billing, and receipts. The App only receives a yes/no entitlement from Apple
indicating whether your subscription is active. We do not see your name,
email, payment information, or transaction history beyond that entitlement.

### Crash data
If you have opted in to share diagnostics with Apple
(**Settings → Privacy & Security → Analytics & Improvements → Share with App
Developers**), Apple may share aggregated, anonymous crash reports with us
through App Store Connect. These reports do not contain personal information.
You can opt out at any time in iOS / macOS Settings.

## What we do **not** collect

- No name, email, address, phone number, or account credentials.
- No location data.
- No contacts, photos, microphone, or camera data.
- No browsing history or device identifiers used for tracking.
- No third‑party advertising or analytics SDKs are bundled in the App.

## Children's privacy

The App is rated suitable for all ages and does not knowingly collect personal
information from anyone, including children. Because the App does not collect
personal information at all, it complies with COPPA (US) and the UK Age
Appropriate Design Code by design.

## Data retention and deletion

- Local data is removed when you delete the App from your device.
- Synced iCloud data is removed when you delete it from within the App, sign
  out of iCloud, or remove the App's data via **Settings → Apple ID → iCloud
  → Manage Account Storage**.

## Your rights (UK GDPR)

Because we do not hold any personal data about you on any server we control,
there is nothing for us to access, correct, or delete on our side. iCloud
data is controlled by you under your Apple ID. If you have questions, you can
contact us at **venetsia.t.krasteva@gmail.com**.

## Changes to this policy

If this policy changes in a material way, the updated version will be posted
at <https://github.com/venetsia/NEATed-support> and the "Last updated" date
above will be revised. Continuing to use the App after a change
means you accept the updated policy.

## Contact

Questions about this policy can be sent to:

**Venetsia Krasteva**
Email: venetsia.t.krasteva@gmail.com
