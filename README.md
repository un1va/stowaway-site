# Stowaway website

[![Stowaway Tab Manager on SaaSHub](badges/saashub-approved.png)](https://www.saashub.com/stowaway-tab-manager)

The public website for [Stowaway](https://chromewebstore.google.com/detail/hampcbnkhdaekmmhjjjlmfailofjhjbf), a free Chrome extension that saves the tabs in a window into a searchable list on your own computer, closes them, and opens them again when you ask.

Live at **https://un1va.github.io/stowaway-site/**

## Why it exists

Stowaway itself has no server, no accounts and makes no network requests. Your list never leaves your browser. But a published extension still needs a few public pages, and this site holds them:

- **A home page** that explains what Stowaway does, for people who find it outside the Chrome Web Store.
- **A support page** with the common questions and a contact address. The store listing links to it as the Support URL.
- **The privacy policy** that the Chrome Web Store requires, written in plain words.
- **The uninstall page.** When someone removes Stowaway, Chrome opens this page and asks one optional question: what made them uninstall it. This is the only feedback a local-only extension can get.

The site lives in its own public repository so it can use GitHub Pages for free, while the extension's code stays in a separate private repository.

## Pages

| File | What it is |
| --- | --- |
| `index.html` | Home page: what Stowaway does, its features and its privacy promises |
| `support.html` | Common questions and the support email |
| `privacy.html` | Privacy policy |
| `uninstall.html` | The one-question page Chrome opens after Stowaway is removed |
| `style.css` | Shared styles for every page, light and dark |

## How it works

- Plain HTML and CSS, with no build step, framework or tracking. The only script is the few lines in `uninstall.html` that read the version number from the address.
- **Uninstall feedback:** the extension opens `uninstall.html?v=<version>`, and only the version number goes in the address. The form posts straight to a Google Form, with the answer in `entry.1519017798` and the version in `entry.151385641`. No name or email is asked for, and nobody has to sign in.
- **Privacy policy:** `privacy.html` is generated from `docs/store/privacy-policy.md` in the extension repository. Change the Markdown there first, then regenerate this page, so the two never disagree.
- **Font:** Plus Jakarta Sans is served from `fonts/`, so visitors' browsers never contact Google Fonts. It is licensed under the SIL Open Font License (`fonts/OFL.txt`).
- **Directory badges:** the footer badges (SaaSHub, and later others) are saved in `badges/` rather than loaded from the directories' servers, for the same reason as the font.
- **Flags:** the small flags in `flags/` are simple hand-drawn SVGs, shared with the extension's language setting.

## Making changes

1. Edit the HTML or CSS.
2. Preview locally: `python -m http.server 8765` in this folder, then open http://localhost:8765.
3. Commit and push to `main`. GitHub Pages republishes in about a minute.

If you change `style.css`, bump the `?v=` number on the stylesheet link in every page, so browsers don't keep showing the old styles.

## Credits

Made by Univa Apps. Contact: univa.apps@gmail.com

The design was made with [unslop](https://x.com/heydamir) by Damir Sokolovsky (CC BY 4.0).
