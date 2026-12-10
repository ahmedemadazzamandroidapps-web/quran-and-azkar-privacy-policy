# Quran and Azkar – Privacy Policy (GitHub Pages)

This folder contains a bilingual English/Arabic, static HTML privacy-policy page for the Android app **Quran and Azkar** (`com.noorandsakinah.quranandazkar`).

## Publish with GitHub Pages

1. Sign in to GitHub and create a new repository named `quran-and-azkar-privacy-policy`.
2. If you use GitHub Free, make the repository **Public** for GitHub Pages publishing.
3. Upload `index.html` to the repository's top level (the repository root) and commit it to the `main` branch.
4. Open the repository's **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select branch `main` and folder `/(root)`, then click **Save**.
7. Wait for the Pages deployment to finish. Under Settings → Pages, click **Visit site**.
8. Confirm the page opens without signing in, in both English and Arabic, from a normal browser window. Test the page on a mobile device too.
9. Turn on **Enforce HTTPS** in Settings → Pages when that option is available.

Your project-site URL will usually be:

`https://YOUR-GITHUB-USERNAME.github.io/quran-and-azkar-privacy-policy/`

Replace `YOUR-GITHUB-USERNAME` with your actual GitHub username. Do not enter this example URL in Google Play Console; use the live URL shown by GitHub after deployment.

Official GitHub instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Before submitting to Google Play

The policy was drafted from the project source and patches available for review on 10 December 2026. Before publishing, confirm the verification items below against the exact AAB/source you submit:

- Confirm no new analytics, advertising, crash-reporting, push messaging, payment, or backend SDK/service has been added since the reviewed project.
- Confirm the `google_fonts` package is still used without bundled font files. If fonts are bundled locally before release, revise the Google Fonts paragraph.
- Confirm the notification-listener implementation still checks the notification package name before processing it, stores only this app's eligible notification IDs, and does not read/store other apps' notification text.
- Confirm Android backup behavior and backup rules. The reviewed manifest did not set `android:allowBackup="false"`; actual system backup behavior depends on Android/device/account settings.
- Confirm location and notification disclosures are presented in-app before requesting sensitive/special access, as applicable.
- Ensure your Play Console Data safety answers accurately include data access/collection/sharing by the app and all included SDKs. Do not copy privacy-policy statements into Data safety without checking Google's definitions and the final release dependencies.
- Ensure the in-app Settings screen contains a working Privacy Policy link to the live URL.

The privacy-policy website itself is hosted by GitHub Pages. GitHub may process visitor IP addresses and related connection information as described in its privacy statement: https://docs.github.com/site-policy/privacy-policies/github-privacy-statement

## Updating the policy

If the app's permissions, SDKs, server-side services, or data practices change, update `index.html`, commit the change to `main`, wait for GitHub Pages to redeploy, and keep the Play Console privacy-policy URL unchanged if the page URL has not changed.
