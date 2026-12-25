# Rizi UMT Mark

UMT Lahore Student Marketplace with separate Boys & Girls sections, Item Requests, real photo uploads, and transparent 3% SadaPay (03323859066) escrow verification.

Live site: https://marrinoorzaman-create.github.io/rizi-umt-mark/

## Owner security setup

The Owner panel requires Google sign-in. Enable Firebase Authentication:

1. Enable **Anonymous** and **Google** providers in Firebase Authentication.
2. Add `marrinoorzaman-create.github.io` to Firebase authorized domains.
3. Publish `firestore.rules` as the Firestore Security Rules for the `rizi-umt-mart` project.
4. Use `marririzwan490@gmail.com` as the owner Google account.
