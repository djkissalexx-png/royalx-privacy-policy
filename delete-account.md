# RoyalX Legends — Request account and data deletion

You can delete your RoyalX Legends account and associated data in two ways:

1. **In the App** — Profile > Privacy > Delete my account and data. After you confirm, the system verifies the logged-in Firebase UID before deleting anything, deletes your account data first, and deletes your Firebase Authentication account last. This automatic backend is not yet active: as of 8 December 2026 the app/backend migration that makes automatic deletion live is not active. Until it is active, the in-app button starts an email request instead (see step 2), and we process it as a web request.
2. **Without the App** — Email [contact.titanx0@gmail.com](mailto:contact.titanx0@gmail.com?subject=Delete%20RoyalX%20Account) from the address linked to your game account, with the subject **Delete RoyalX Account**. Include your in-game username and say that you want your RoyalX Legends account and associated data deleted. Do not send passwords or verification codes. We verify ownership before processing and complete deletion within 30 days after verification.

Submitting a request does not instantly delete your account. We confirm completion only after the verified deletion actually finishes.

## What gets deleted

Your account and associated data are deleted, with the Firebase Authentication account deleted last. Shared or common data belonging to other players is not deleted: shared records (for example battle history and shared lists) are handled so other players’ data is preserved, and your battle-history name may be replaced with “Deleted player” with your UID removed.

## What we keep, and why

We keep particular data only for a legitimate reason — for example safe migration that avoids deleting other players’ data — and we explain what we keep and why. To process and prove your deletion request we also keep a minimal deletion-request record only: an irreversible hash of your UID (not the raw UID, username, or email), the request date, and its status (pending / completed). This record is kept for a maximum of 90 days after the request is marked completed and is then deleted. It is never used for advertising and is never shown to other players.

## Legacy shared chat history

Legacy shared chat history in the existing chat collection has no stable user ID (UID) or reliable per-message creation time. We cannot safely attribute an individual legacy message by username, and we do not describe this history as anonymized. The existing legacy collection will be retained during migration and removed as a collection no later than 8 June 2027, six months after this transition period began on 8 December 2026. We will not erase it in advance. New chat records must be stored separately from this legacy collection so they are not removed by this one-time purge. As of 8 December 2026, the app/backend migration and scheduled purge are not active; this is the stated retention rule, not proof that automatic deletion is already running. The six-month rule applies only to the unassignable legacy shared-chat collection.
