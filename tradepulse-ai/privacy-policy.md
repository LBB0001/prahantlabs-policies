---
layout: tradepulse-privacy-policy
title: Privacy Policy — TradePulse AI
permalink: /tradepulse-ai/privacy-policy/
---

# Privacy Policy — TradePulse AI

**Last updated 16 September 2026**

TradePulse AI is developed by PrahantLabs. This policy explains how information is handled when you use the app. The short version: TradePulse AI requires no user account or registration, your scanned chart images are processed for real-time technical analysis without profiling, and the app uses standard Google diagnostic tools to detect crashes and measure feature usage.

## What Information The App Accesses

TradePulse AI is an AI-powered technical chart pattern analyzer and digital trading journal. To provide chart scanning and visual pattern recognition, the app accesses:

- **Camera** — if you choose to scan a physical monitor, laptop screen, or printed chart, the camera is used only to capture the image you point it at. The camera stream is never recorded or broadcast.
- **Photo Library / Storage** — if you pick a chart screenshot from your gallery, the app reads only the single image file you select. It does not inspect other photos or your broader file storage.
- **Local Trade Journal Data** — your saved trades, risk management parameters, journal notes, and win rate history are stored exclusively on your device using local private Android storage (`SharedPreferences` and local JSON). This data is not uploaded to any private database.

## How AI Chart Analysis Works

When you request an AI analysis of a chart image:
- The image is processed using multimodal AI vision technology (Google Gemini API) over secure encrypted connections (TLS/HTTPS).
- The image is analyzed solely to identify technical candlestick structures, chart patterns (such as double bottoms, flags, or head & shoulders), support/resistance levels, and risk-to-reward ratios.
- The image is not used to identify individuals, nor is it linked to your personal identity.

## Diagnostics and Measurement

TradePulse AI uses standard Google developer services to maintain stability and improve functionality:

- **Google Analytics for Firebase** — records aggregated, anonymous usage events (for example: opening the TradingView live chart, scanning a chart image, opening the handbook, or logging a journal trade). This helps us understand which tools are useful and need improvement. No personally identifiable information is collected.
- **Firebase Crashlytics** — if the app crashes or encounters an unhandled error, Crashlytics automatically collects diagnostic device state (such as Android OS version, device model, and error stack trace) so our engineering team can fix bugs promptly.

## Advertisements

TradePulse AI may display non-intrusive advertisements served through **Google AdMob**. AdMob may use standard advertising identifiers (such as Android Advertising ID) in accordance with Google's privacy standards to serve contextual or interest-based ads where permitted by your device settings.

## Children's Privacy

TradePulse AI is an educational financial tool intended for adult traders and students of technical analysis. It does not knowingly collect any data from children under 13 years of age.

## Contact Us

If you have questions about this privacy policy or your data, contact us at:

**Email:** prahantlabs@gmail.com  
**Developer:** PrahantLabs
