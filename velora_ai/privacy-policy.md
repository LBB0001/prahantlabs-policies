---
layout: policy
title: Privacy Policy — Velora AI
permalink: /velora_ai/privacy-policy/
---

# Privacy Policy — Velora AI

**Last updated 27 November 2026**

Velora AI (`com.lbstudio.companionai`) is developed by LB Studio / PrahantLabs. This Privacy Policy explains how information is handled when you use Velora AI, an 18+ interactive AI companion and voice chat application.

## 1. Eligibility (18+ Only)

Velora AI is intended strictly for adults **18 years of age and older**. We do not knowingly collect personal data from anyone under 18.

## 2. Information We Process

- **Anonymous Session & Account Data (Firebase Authentication):** Velora AI uses Firebase Authentication to create an anonymous user ID so your coin balance, VIP status, and safety reports stay synced.
- **Chat Messages & Voice Input:** Your chat history and custom AI companion profiles are stored locally on your device. When you send a message or use voice chat, your prompt and recent conversation context are transmitted securely over HTTPS (TLS) to our Firebase Cloud Functions and processed via the **Google Gemini API** solely to generate AI responses.
- **Wallet & Purchases (Google Play Billing & Firestore):** Coin balances, VIP subscription status, and purchase verification states are stored using encrypted local storage (`EncryptedSharedPreferences`) and synced to Cloud Firestore. Payment card details are handled exclusively by Google Play Billing and never stored by us.
- **AI Safety Reports:** When you tap **Report** on an AI-generated message, the flagged message excerpt, character ID, and selected reason are logged in Cloud Firestore (`ai_reports`) for safety moderation.

## 3. Diagnostics & Advertising

- **Firebase Analytics & Crashlytics:** Collects aggregated usage events and crash diagnostics (OS version, device model, stack traces) to keep the app stable.
- **Firebase App Check (Play Integrity):** Verifies that requests originate from genuine installations of the app to prevent abuse.
- **Google AdMob & UMP Consent:** Displays optional rewarded ads (when you choose to watch an ad for free coins). Where required (such as EEA/UK), consent is requested via Google's User Messaging Platform (UMP).

## 4. Data Deletion

You can permanently erase your local chat history, custom companions, wallet state, and Firebase session anytime inside the app under **Profile & Settings > Delete Account & All Data**, or follow our [Account & Data Deletion Guide](/velora_ai/account-deletion/).

## 5. Contact Us

If you have questions about this Privacy Policy or your data, contact us at:

**Email:** prahantlabs@gmail.com  
**Developer:** LB Studio / PrahantLabs
