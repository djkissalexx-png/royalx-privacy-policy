# RoyalX Legends — Privacy Policy

**Effective date:** 2 December 2026 | **Last updated:** 12 December 2026

**Controller / Developer:** TitanX0
**App:** RoyalX Legends — package com.titanxo.arena
**Contact:** contact.titanx0@gmail.com
**Public Privacy URL:** https://github.com/djkissalexx-png/royalx-privacy-policy/blob/main/privacy.md
**Account deletion page:** https://github.com/djkissalexx-png/royalx-privacy-policy/blob/main/delete-account.md

## 1. About this policy

This Privacy Policy explains what data the RoyalX Legends game app (package com.titanxo.arena, the "App") collects, why we collect it, how long we keep it, and how you can delete it. By creating an account and using the App, you acknowledge this Privacy Policy. If you do not agree, please do not create an account or use the App. The App also provides a Privacy screen.

## 2. Data we collect

**Account data:** Name, email address, and Firebase User ID (UID) obtained via Firebase Authentication (Google Sign-In).

**Game data:** Username, avatar, coins, spins, score, level, kingdom progress (gems, iron, marches), tournament registrations and results, friends list, invite / bonus codes, in-game chat messages, and app settings (language, sound, music, notifications).

**Purchase data:** If you make in-app purchases, Google Play Billing processes the payment. We only receive transaction confirmation tokens and item identifiers needed to deliver virtual items to your account. We do NOT receive or store your payment card details.

**Device & technical data:** Approximate device information required for compatibility, app version, IP address (processed transiently for security and approximate region lookup), Google Advertising ID (for ads, only with consent where required), and crash / security logs.

**Data we do NOT collect:** We do NOT collect precise GPS location, home address, phone number, payment card details, or account passwords.

## 3. Legal basis and purposes

- **(a) Account & gameplay:** To create and run your account, save game progress, and deliver virtual items (performance of the service you requested).
- **(b) Multiplayer & Global Map:** To let you play with friends, join tournaments, and display your castle on the Global Map (performance of the service).
- **(c) Security & stability:** To keep the App secure, prevent cheating or abuse, and fix bugs (legitimate interest).
- **(d) Advertising:** To display ads as described in Section 5 (consent where required by law).

We do not sell your personal data for money. See Section 10 for California / Do Not Sell information about personalized ads.

## 4. Global Map — Approximate location only (no GPS)

The Global Map displays your castle at an approximate location, never your exact physical position. We do not request or use GPS permissions. When you open the Global Map, the App queries an IP geolocation service (ip-api.com) to derive your approximate country and city from your IP address and places your castle in that general area. Your exact street address or GPS coordinates are never collected, stored, or shared. Other players see only your castle, username, avatar, and approximate city / country. The map tiles are provided by OpenStreetMap via Leaflet / unpkg. OpenStreetMap may receive your IP address and approximate region when loading map tiles, as needed to deliver the map.

## 5. Advertising — Google AdMob and consent (UMP / CMP)

The App may display advertisements provided by Google AdMob. AdMob may collect device identifiers (such as the Google Advertising ID), approximate location, and ad interaction data to serve and measure ads in accordance with Google's Privacy Policy and Google's Advertising Policy.

Where required in the EEA, UK, and Switzerland, we request your consent before showing personalised ads, using Google's User Messaging Platform (UMP), a Google-certified Consent Management Platform (CMP) integrated with the IAB Transparency and Consent Framework (TCF). You can manage or withdraw your ad consent at any time in the App: Settings > Manage Ad Consent, or in your Android device settings (Settings > Google > Ads). If you withdraw consent, you will see non-personalised ads, or no personalised ads, depending on your choice.

Before release, AdMob Test Mode is set to OFF in the published app. Test ads are used only during development.

## 6. Data storage and security

Account and game data are stored in Google Firebase (Firebase Authentication and Firebase Realtime Database) and transmitted over encrypted HTTPS / TLS connections. Some game data is visible to other players, including usernames, avatars, castle areas and leaderboard scores. The current game database does not reliably enforce access restrictions by player. We do NOT use Google Drive API to store your game data. If a Google Drive component appears in the app package, it is not used to collect or store personal data.

## 7. Data sharing with third-party providers

We share data only with essential infrastructure and service providers required to operate the App:

- **Google Firebase:** For user authentication and cloud game database storage.
- **Google Sign-In:** For account login (name, email, UID).
- **Cloudflare Worker:** For secure API routing, server protection, purchase verification, and account deletion.
- **Google Play Billing:** For processing optional in-app purchases.
- **Google AdMob:** For displaying and measuring advertisements, with consent where required.
- **OpenStreetMap / Leaflet / unpkg:** For Global Map tiles. Map tile requests may include IP address and approximate region.
- **IP geolocation service (ip-api):** For approximate country / city lookup from IP address. IP is used only to derive approximate region, and is not stored as precise location.

We use your email address for account access and support; it is not intended to be shown to other players. We may disclose information only if strictly required by law or valid legal process.

## 8. Data retention

If you stop using the App without requesting deletion, account and game data may remain stored so you can resume your progress. When you delete your account, your account data is deleted as described in Section 9. We do not keep a separate backup copy of your deleted game data.

Some data remains after deletion, only in the following forms:

- **Chat messages (anonymised).** Messages you posted in the shared chat remain, but your name is replaced with "Deleted Account", so they no longer show your name, username, email or UID. Messages are matched using your current in-game name and your email name. A message posted under a previous name may not be matched; email us if you want such a message removed.
- **Battle history (anonymised).** Your opponents keep their battle history. You appear in it as "Deleted player", and your UID and name are removed.
- **Purchase records.** To prevent the same Google Play purchase from being redeemed twice, we keep a record for each processed purchase: a random purchase token, the item identifier, a timestamp and the account identifier (UID). This is used only for fraud prevention.
- **Deletion request record.** To process and prove a deletion request, we keep a minimal record: an irreversible hash of the account UID (not the raw UID, username or email), the request date and its status. It is never used for advertising and never shown to other players.

## 9. Request deletion of your account and data

You can delete your account in two ways:

**(a) In the App:** Profile > Privacy > Delete my account and data. After you confirm, our secure server verifies your logged-in Firebase account, deletes your account data, and deletes your Firebase Authentication account last. The deletion normally completes within seconds. If a step cannot finish immediately, our server retries it automatically until it is completed.

**(b) Without the App (web / email):** Go to the [RoyalX Legends account deletion page](https://github.com/djkissalexx-png/royalx-privacy-policy/blob/main/delete-account.md), or email contact.titanx0@gmail.com with the subject "Delete RoyalX Account" from the email address linked to your game account. Include your in-game username so we can locate the right account. Do not send passwords or verification codes. We verify ownership before processing, and complete deletion within 30 days after verification.

Deleting your account deletes your account and associated data. We do not delete shared data belonging to other players: shared records (for example battle history) are handled so other players' data is preserved, as described in Section 8. Submitting an email request does not instantly delete your account; we confirm completion only after the verified deletion has finished.

## 10. Your privacy rights (GDPR, CCPA & international rights)

Depending on your location (including the EEA / UK), you have the right to access, correct, export, or delete your personal data, object to or restrict certain processing, and withdraw consent for personalised ads at any time. To exercise any of these rights, use the in-app controls or email contact.titanx0@gmail.com. We respond to all valid requests within 30 days. You also have the right to lodge a complaint with your local data protection authority.

**California residents (CCPA / CPRA):** We do not sell your personal information for money. Personalised ads via AdMob may be considered "sharing" for cross-context behavioural advertising under California law. To opt out of personalised ads, use Settings > Manage Ad Consent in the App, or Android Settings > Google > Ads > Delete advertising ID / Opt out of Ads Personalisation.

## 11. Chat — Report and Block

The App includes 1-to-1 chat and Alliance chat. If another player harasses you, sends spam, or breaks the rules, you can in the chat window use Report to report the message, and Block to block that player. Blocked players cannot send you new messages. Reports may be reviewed for safety and abuse prevention. See Section 9 for how we handle account deletion requests. Do NOT share your password, payment details, home address, or phone number in chat. Never share personal data of children in chat.

## 12. Children's privacy

The App is not directed at children under 13 (or under 16 in EEA countries where required by local law without parental consent). We do not knowingly collect personal data from children below the applicable minimum age. If you believe a child has created an account, please contact us at contact.titanx0@gmail.com and we will promptly delete the account and data.

## 13. International data transfers

Our service providers (such as Google and Cloudflare) may process data on servers located outside your country of residence. Such transfers are protected by appropriate legal safeguards, including Standard Contractual Clauses (SCCs) and Google's Data Processing Terms.

## 14. Changes to this policy

If we change this Privacy Policy, we will update the "Last updated" date above, update the version inside the App and at the public URL, and, for material changes, show a notice in the App. Continued use of the App after a change means you accept the updated policy.

## 15. Contact

For any privacy question, deletion request, or rights request, contact: contact.titanx0@gmail.com — TitanX0, RoyalX Legends.
