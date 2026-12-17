# Privacy Policy for OEDC Music Learning

**Last Updated:** December 18, 2026  
**Effective Date:** December 18, 2026  
**Application Name:** OEDC Music Learning  
**Package Name:** `com.oedc.musiclearning`  
**Version:** `1.0.0`  
**Publisher / Developer:** OEDC (Odisha Education and Development Centre / Shree Lakshmi Ventures)  
**Contact Email:** `madhusmita852011@gmail.com`  
**Official Privacy Policy Repository:** [https://github.com/Lokanath862001/allprivacypolicy](https://github.com/Lokanath862001/allprivacypolicy)

---

## 1. Overview & Offline-First Privacy Principles

**OEDC Music Learning** (`com.oedc.musiclearning`) is an offline-first Indian classical and global music education application developed by OEDC (Odisha Education and Development Centre). We follow strict data minimization and on-device storage principles:

* **No Mandatory Account, Login, or Cloud Profile:**  
  You do not need to create an account, sign in, or submit your name, email address, phone number, or social profile to access lessons, ragas, talas, swaras, virtual instruments, ear training, tanpura drones, or studio tools.
* **Local-Only Learning & Progress Storage:**  
  Learner profiles (stored on-device), completed lessons, practice scores, customized Tonic Sa frequencies, bookmarks, UI theme preferences, and exported audio/MIDI takes remain strictly inside your device's local sandboxed storage (`SharedPreferences` and local application documents storage). We do not operate a mandatory cloud database or upload your practice history to OEDC servers.
* **No Sale or Brokerage of Personal Data:**  
  We never sell, rent, lease, or trade user data to third parties or data brokers.

---

## 2. Audio, Microphone & File Export Handling

* **Microphone Permission (`android.permission.RECORD_AUDIO`):**  
  The microphone is **never** activated in the background or during passive browsing. Microphone access is used only when you explicitly initiate vocal pitch-reference monitoring or vocal practice tools.
* **On-Device Processing & Local Exports:**  
  Synthesized instrument playback, tanpura/tala accompaniment, and exported `.wav` or `.mid` files are processed locally on your device. Saved exports stay on your device unless you explicitly choose to share or move them using Android's system share or file controls.

---

## 3. Advertising, Consent & Children's Privacy (Google AdMob + UMP)

To keep core musical education accessible, the application integrates support for the **Google Mobile Ads SDK (AdMob)**, **Google User Messaging Platform (UMP)**, and optional **Google Play Billing** (Lifetime Ad-Free upgrade):

* **Non-Interruption Safeguard:**  
  Advertisements are prohibited during active instrument performance, live singing, tanpura drone playback, tala/metronome sessions, or active quiz assessments. Interstitial ads are strictly cooldown-gated, and rewarded ads are 100% voluntary.
* **Child-Safe Mode (COPPA & Families Governance):**  
  OEDC Music Learning includes an in-app **Child-Safe Mode (COPPA Compliant)** toggle in Settings and child-aware profile flags. When Child-Safe Mode or a child profile is active, personalized behavioral advertising is disabled and ad requests are configured with child-directed treatment tags (`TagForChildDirectedTreatment.yes`).
* **Ad-Related Data When Ads Are Enabled & Online:**  
  When online ads are active and permitted by your consent settings, Google Mobile Ads may process device Advertising ID (AAID), coarse IP-based location, diagnostic metrics, and ad interaction data in accordance with Google's privacy policies:
  * [Google Privacy Policy](https://policies.google.com/privacy)
  * [How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites)
  * [Google AdMob Data Policies](https://support.google.com/admob/answer/6128543)
* **Managing Privacy & Consent:**  
  You can manage **Child-Safe Mode** and **Advertising Personalization Consent** (and UMP Privacy Options where regionally required) inside **Settings → Privacy & Data Governance**, or reset/delete your Advertising ID in **Android Settings → Google → Ads**.

---

## 4. App Updates & Optional Publisher Directory

* **Google Play In-App Updates & Store Verification:**  
  On production Android builds, the app queries the official Google Play In-App Updates API when internet access is available solely to verify whether a newer official release exists on Google Play (`https://play.google.com/store/apps/details?id=com.oedc.musiclearning`). Offline devices retain normal local access unless a prior confirmed mandatory update is pending.
* **Optional OEDC App Catalog ("You May Also Like"):**  
  When online, the optional discovery section reads public catalog metadata from OEDC's GitHub repository and Google Play listings without transmitting personal learner data.

---

## 5. Permissions Declared

OEDC Music Learning declares only the permissions required for its core audio, update, and network features:

1. `android.permission.RECORD_AUDIO` — Used only upon explicit user action during vocal practice modules.
2. `android.permission.INTERNET` — Used for official Google Play update checks, authorized Google AdMob / UMP requests when enabled, optional public OEDC app catalog loading, and user-opened external links (such as Google Play or this Privacy Policy).
3. Additional standard SDK permissions merged at build time (such as `ACCESS_NETWORK_STATE` or Android `AD_ID`) are used strictly for connectivity checks and consented Google Play / AdMob functionality.

The app does **not** request camera, contacts, SMS, call logs, calendar, or precise GPS location permissions.

---

## 6. Children's Privacy

We do not knowingly collect personally identifiable information (such as names, emails, or addresses) from children under 13 (or the minimum legal age in your jurisdiction). All learning profiles are stored strictly locally on the device, and Child-Safe Mode enforces non-personalized, child-directed ad handling. Parents or guardians with questions may contact us using the email below.

---

## 7. Data Control, Retention & Deletion

You remain in full control of all locally stored data at all times:

* **In-App Complete Wipe:** Open **Settings → Privacy & Data Governance → Wipe All Local Data & Reset** to erase all local profiles, progress, bookmarks, and preferences immediately.
* **Device Removal:** You can also clear storage via **Android Settings → Apps → OEDC Music Learning → Storage → Clear data**, or uninstall the app to remove all local app data permanently.

---

## 8. Changes to This Privacy Policy & Contact Information

We may update this Privacy Policy periodically to reflect app improvements or legal/regulatory updates. Revisions are published directly in this repository and bundled within the application with an updated **Last Updated** date.

For any privacy questions, concerns, or requests, please contact:

* **Publisher / Developer:** OEDC (Odisha Education and Development Centre / Shree Lakshmi Ventures)
* **Application:** OEDC Music Learning (`com.oedc.musiclearning`)
* **Email:** `madhusmita852011@gmail.com`
* **Repository:** [https://github.com/Lokanath862001/allprivacypolicy](https://github.com/Lokanath862001/allprivacypolicy)
* **Direct Policy URL:** [https://github.com/Lokanath862001/allprivacypolicy/blob/main/oedc_music_learning.md](https://github.com/Lokanath862001/allprivacypolicy/blob/main/oedc_music_learning.md)
