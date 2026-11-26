# TheTechFreaks — public app documentation

Customer-facing documentation, privacy policies and terms of use for our Atlassian Marketplace
apps. Published with **GitHub Pages** from the `main` branch, root folder.

This repository is **public on purpose**: the Atlassian Marketplace requires a publicly reachable
privacy policy and terms-of-use URL for every listing. No application source code lives here.

## Layout

One folder per app, so apps never collide on `index.html` / `privacy-policy.html`:

```
/                      vendor landing page, links to each app
/worklog-timer/        Worklog Timer for Jira
    index.html             user documentation
    privacy-policy.html
    terms-of-use.html
```

Adding another app means adding another folder and a card on the landing page — existing URLs do
not move, which matters because they are referenced from live Marketplace listings.

## URLs for a Marketplace listing

| Listing field | URL |
| --- | --- |
| Documentation | `https://ravee-acharya.github.io/thetechfreaks/worklog-timer/` |
| Privacy Policy | `https://ravee-acharya.github.io/thetechfreaks/worklog-timer/privacy-policy.html` |
| Terms of Use | `https://ravee-acharya.github.io/thetechfreaks/worklog-timer/terms-of-use.html` |

If a custom domain is added later, keep the same paths so the listing links keep working.

## Editing

Plain HTML, no build step and no dependencies — each page carries its own CSS so it can be opened
straight from disk. Preview a change by opening the file in a browser.

> **These pages describe how the apps actually behave**, including what they write to Jira, what
> they store, and where data goes. When an app's behaviour changes, update its pages here in the
> same change — the app's source lives in a separate private repository, so nothing enforces that
> automatically.
