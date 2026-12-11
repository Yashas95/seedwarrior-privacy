# Privacy Policy for SeedWarrior

**Last Updated:** December 11, 2026

SeedWarrior ("we," "our," or "us") is committed to protecting your privacy. This Privacy Policy explains how we collect, use, and share information when you use the SeedWarrior mobile application (the "App").

SeedWarrior is a local-first adult-content blocker. **Content blocking, keyword scanning and your protection settings are processed on your device. We never collect your screen content, browsing history or app usage.** The only data that leaves your device is described below: DNS lookups sent to a family-safe DNS resolver while the DNS filter is on, and, if you choose to sign in, your account identifier and a small public profile used for friends and leaderboards.

---

## 1. Information Collection and Use

An account is optional. You can use every protection feature as a guest.

### Optional account (Google or phone sign-in)
If you sign in with Google or phone authentication, Firebase Authentication processes your email address or phone number to create your account. We also save a public profile in Firebase Cloud Firestore, used for friends and leaderboards: display name, profile photo URL, streak and score numbers, level, focus minutes, weekly XP, league and title. Your friend list and friend requests are stored there too. **Your blocklists, protection settings, screen content and browsing are never uploaded.**

You can delete your account at any time in **Profile → Delete account**. This permanently deletes your Firebase account, public profile, friend list and friend requests. Data saved on your phone stays until you clear the app's data or uninstall it.

### Special Permissions and Services Used
To provide content filtering and self-control locking features, the App uses several sensitive Android permissions. These are used for the operations described below:

*   **Accessibility Service (`AccessibilityService`):**
    *   **How it is used:** SeedWarrior reads which app is on screen, the address bar of supported browsers, and text shown on screen in browsers and social apps. It matches these on your device against its blocklist and your own rules, then blocks adult content and the apps or app features you chose to block. Only if you turn on Strict Mode, it also stops you from opening SeedWarrior's Accessibility, App Info, uninstall and Device Admin settings until you turn Strict Mode off with your PIN. You must agree to an in-app disclosure before you are asked to enable this service.
    *   **Data Handling:** Matching happens only on your device. Screen content and keystrokes are never recorded, stored or sent anywhere. Only the time, app and rule type of each block are kept, on your device.
*   **VPN Service (`VpnService`):**
    *   **How it is used:** When you turn on the DNS filter, SeedWarrior creates a local VPN on your device that carries **only DNS lookups** (the domain names apps look up). Blocked adult domains are answered on the device. Other lookups are forwarded to a family-safe DNS resolver (CleanBrowsing Adult Filter, with Cloudflare for Families as a fallback). These providers handle the lookups under their own privacy policies.
    *   **Data Handling:** Only DNS lookups go through the tunnel. Web pages and app traffic do not, and nothing is decrypted or sent to our servers. DNS lookups are not logged or stored by SeedWarrior.
*   **Device Administrator (`DeviceAdmin`):**
    *   **How it is used:** Optional. You can enable it as part of Strict Mode. It adds a confirmation step before SeedWarrior can be uninstalled, and you can turn it off at any time in Android's Device Admin settings.
    *   **Data Handling:** This permission does not collect or access any personal data.

---

## 2. Data Storage
All configurations, custom blocklists, Whitelists, PIN hashes, and time-lock states are stored locally on your device using Android's secure `SharedPreferences`. Clearing the app data or uninstalling the app (when Strict Mode is not active) will permanently delete this information.

---

## 3. Third-Party Services
The App may use third-party libraries for essential functions:
*   **Firebase Authentication and Cloud Firestore (Google):** Used only if you sign in, as described above.
*   **CleanBrowsing / Cloudflare for Families:** DNS resolvers that receive forwarded DNS lookups while the DNS filter is on.

---

## 4. Children's Privacy
SeedWarrior is not intended for children under 13. An account is optional. If a user signs in, Firebase processes the email address or phone number and profile information described above. We do not knowingly collect personal information from children under 13.

---

## 5. Changes to This Privacy Policy
We may update our Privacy Policy from time to time. We will notify you of any changes by posting the new Privacy Policy on this page and updating the "Last Updated" date.

---

## 6. Contact Us
If you have any questions or suggestions about this Privacy Policy, please contact us at:
*   **Email:** seedwarrior.support@gmail.com
