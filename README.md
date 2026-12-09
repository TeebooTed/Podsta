<p align="center"><img src="docs/assets/banner.png" alt="Podsta banner" width="100%"></p>

<h1 align="center">Podsta</h1>

<p align="center"><strong>Your posts. Your Pod. Your rules.</strong></p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/github/license/TeebooTed/Podsta"></a>
  <a href="https://github.com/TeebooTed/Podsta/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/TeebooTed/Podsta/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/TeebooTed/Podsta/actions/workflows/pages.yml"><img alt="Deploy GitHub Pages" src="https://github.com/TeebooTed/Podsta/actions/workflows/pages.yml/badge.svg"></a>
  <img alt="Language: JavaScript" src="https://img.shields.io/github/languages/top/TeebooTed/Podsta?logo=javascript&amp;logoColor=white">
  <img alt="React 18" src="https://img.shields.io/badge/React-18-61DAFB?logo=react&amp;logoColor=white">
  <a href="https://solidproject.org"><img alt="Built on Solid" src="https://img.shields.io/badge/built%20on-Solid-7C4DFF"></a>
</p>

<p align="center">
  <a href="https://teebooted.github.io/Podsta/"><strong>Try the live app</strong></a> ·
  <a href="https://teebooted.github.io/Podsta/start/">New to Solid?</a> ·
  <a href="CONTRIBUTING.md">Contributing</a>
</p>

**Contents:** [Overview](#overview) · [Features](#features) · [Screenshots](#screenshots) · [Quick start](#quick-start) · [How it works](#how-it-works) · [Development](#development) · [Project structure](#project-structure) · [Roadmap](#roadmap) · [Contributing](#contributing) · [License](#license) · [Acknowledgements](#acknowledgements)

## Overview

Podsta is a photo-and-text app that stores everything in your [Solid Pod](https://solidproject.org). There is no Podsta server and no central directory. The signed-in browser talks to your Pod, and to the Pods of people you follow, with Web Access Control.

**Live app:** [https://teebooted.github.io/Podsta/](https://teebooted.github.io/Podsta/)

A new profile is Hidden. You choose Contacts or Public later. A post cannot be more open than the profile. New posts stay private unless you pick Contacts or Public.

## Features

- Home is the following feed. Your own posts live on Profile as a grid. A weekly photo prompt appears there only when someone you follow posted in the last seven days. You can skip it until next week. It stays on this device, with no extra notification.
- Text posts, and photo posts of up to ten pictures, with a carousel in the feed and in the viewer.
- One-tap looks while you write a post: As shot, Cream, Sunshine, Coral, Berry, Plum, Mint, and Soft, each with a live thumbnail. Square or 4:5, brightness, and warmth sit next to them. The look is drawn into the photo on this device before it is uploaded. Leaving a photo as shot adds no extra taps.
- Crop and rotate before upload. Large photos are resized in the browser and a smaller thumbnail is what the feed loads. Camera metadata is not kept on the copy stored in the Pod. Drag-and-drop works on a desktop, and a progress bar stays short of 100% until the Pod responds. A failed upload can be retried without sending photos that already landed.
- Per-post audience: Only me, Contacts, or Public, capped by the profile.
- If the pod is unreachable or the device is offline, a new post, like, or comment stays on this device, shows as waiting to send, and goes out when the connection returns. A failed upload does not throw away the caption or the photos.
- Instagram import on Profile. Choose the JSON zip or the unzipped folder from Instagram's download, preview the posts, and save the ones you pick. Original dates and captions are kept, camera location is removed, and new posts start as Only me unless you choose otherwise. Posts already saved are skipped, and a stopped import can continue.
- Comments live in the commenter's Pod. The author publishes the list with the same audience as the post, and can hide one or block that person. Other people cannot write the author's Pod.
- Likes stored in the liker's Pod. The count stays on the author's Pod unless they turn on "Show like counts". Home stays newest first.
- In-app notifications for new posts from people you follow, comments and likes on your posts, and contact requests or approvals. The app polls. After you post, follow, like, or comment, this device can show a badge and a notification for new comments, likes, and contact requests. It does not run a notification server.
- Saved posts. The list is a private file in your Pod (`podsta/favorites.ttl`). It stores the post address and the time you saved it, not a copy of the photo or the caption. A post you can no longer read shows as unavailable.
- Captions and notes can include `#tags`. A tag page lists only posts you can already read: yours, including private ones, and posts from people you follow. There is no central tag directory.
- Share a public or contacts post to another app on your device. A private post is not offered. A contacts post shares the link only, not the caption. Nothing is sent to a Podsta server.
- Each photo can have a description for someone who cannot see it. The description is stored with the photo, uses the same audience, and is not the caption.
- Discover by WebID, with copy-my-WebID, invite links, and a QR code. Opening an invite follows the inviter, approves them as a contact, and posts a notice to their inbox. Their app follows back and approves the new person. A short name like `@ada` is derived from the WebID. It is not a registered handle.
- A sign-up guide for people without a Pod. Solid Community is the recommended host. An existing Web Access Control Pod can sign in directly.
- Phone layout with Home, Discover, New post, and Profile. Desktop uses the header. Keyboard: `h` home, `d` discover, `p` profile, `s` saved, `n` new post. Shortcuts are ignored while you are typing or a dialog is open. Saved posts are also in the account menu.

Podsta can be installed. The production build registers a service worker, and the feed and your own posts are kept on this device so a Pod that does not answer does not leave a blank page.

Podsta can be installed. The production build registers a service worker, and the feed and your own posts are kept on this device so a Pod that does not answer does not leave a blank page.

## Screenshots

Signed-out start, and a signed-in feed, from the current build.

![Sign in on a desktop](docs/screenshots/sign-in-desktop.png)

![Sign in on a phone](docs/screenshots/sign-in-phone.png)

![Home feed with a two-photo post](docs/screenshots/home-desktop.png)

![Home feed on a phone](docs/screenshots/home-phone.png)

![Notifications](docs/screenshots/notifications-desktop.png)

![Profile on a phone](docs/screenshots/profile-phone.png)

The guide for someone without a Pod is at `/start`.

![Create a Pod on Solid Community](docs/screenshots/start-desktop.png)

![The same guide on a phone](docs/screenshots/start-phone.png)

## Quick start

**Use it now:** open the live app at [https://teebooted.github.io/Podsta/](https://teebooted.github.io/Podsta/).

You need a Solid Pod on a server that uses Web Access Control.

**No Pod yet.** Open Podsta and choose **Create my Pod**. That opens [Solid Community](https://solidcommunity.net). Tap **Sign up**, register with an email and a password, then tap **Create pod** and pick a short name before **Continue authentication**. Come back to Podsta and tap **Sign in**, choose that address, and tap **Authorize**. Accounts created after December 2024 sign in with that email. Podsta never sees the password. Your address looks like `https://ada.solidcommunity.net/profile/card#me`, which Podsta shows as `@ada`.

**You already have an account.** Choose **I already have an account**, type your name such as `@ada`, and choose **Sign in**. A blank name opens Solid Community. A name from somewhere else looks like `@ada@solidweb.org`. That only picks the host. It does not look the name up, and it is not a registry. Other hosts are under **Advanced**. [solidweb.org](https://solidweb.org) also uses Web Access Control. Inrupt PodSpaces is listed so you can see why it is not supported: it uses access policies this app cannot write.

After sign-in you can skip the short tour. The profile starts Hidden. Copy your WebID from Home or Discover and send it to someone, or follow a WebID you already know. Invite links use `/invite?webid=`. Signing in through one follows that person once, approves them as a contact, and opens Home. A notice in their inbox asks their app to follow back and approve you. It does not also send a contact request. Public posts can show there. A private profile stays private. Undo is on Home. A starter pack is a public file in your pod, `podsta/packs/starter.ttl`, with up to 50 addresses. Its link and QR code open `/pack?url=`. Follow all and each person use the same follow rules as Discover.

## How it works

Podsta is a static React app (React 18, React Router 6, Vite 5 and Tailwind 3). After sign-in, the browser talks to Solid Pods with `@inrupt/solid-client` and `@inrupt/solid-client-authn-browser`. There is no Podsta API.

- **Everything lives in your Pod** under a `podsta/` folder: posts as Turtle files, photos, your profile, contacts, likes, saved posts and indexes. Public and contacts-only posts are listed in index files so people who can read them can find them.
- **Access rules are Web Access Control.** Sharing writes WAC `.acl` files. That is why Pod hosts that use other access systems, such as Inrupt PodSpaces, are not supported.
- **Comments and likes live in the Pod of the person who wrote them.** The author publishes the list with the same audience as the post. Other people cannot write to the author's Pod.
- **Notifications are polled.** The app checks for new posts, comments, likes and contact requests. It does not run a notification server.
- **Routes** (`src/lib/navigation.js`): Home, Discover, Profile, a person's page, a post, the sign-up guide at `/start`, invites, notifications, saved posts, tag pages and starter packs.
- **Hosting.** The production build is a static site served by GitHub Pages at `/Podsta/`. `vercel.json` is also included for static hosting with a rewrite to `index.html` and security headers.

The full Pod layout, access rules and notification polling are documented in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Development

Node.js 22. That is the version CI uses.

```bash
npm ci
npm run dev       # http://localhost:5173
npm test          # node --test tests/*.test.js
npm run test:e2e  # Playwright against the production build, including two local pods
npm run lint      # eslint src
npm run build     # static files in dist/
npm run preview   # serve the production build
```

`npm run dev` opens a browser tab. Solid sign-in on localhost has to stay on `localhost`, not `127.0.0.1`, because the OIDC client is registered for that origin. The end-to-end run starts a Community Solid Server on this machine and signs in two accounts.

`dist/` is a static site. GitHub Pages serves it at `/Podsta/`. `vercel.json` rewrites every route to `index.html` and sets a Content-Security-Policy, `X-Frame-Options: DENY`, and a referrer policy. The Pages build injects the same policy as a meta tag, because Pages cannot set response headers. Production needs HTTPS. Localhost is the exception Solid allows for development.

GitHub Pages builds with `PAGES_BASE=/Podsta/`. That workflow copies `index.html` to `404.html`, so `/invite`, `/post`, and `/pack` still open. The Solid client id for that origin is `public/solid-client-id.json`. Localhost and CI stay at `/`, and localhost keeps dynamic registration.

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for the Pod layout, access rules, and notification polling. See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a change, and [CHANGELOG.md](CHANGELOG.md) for what shipped. [docs/IMPROVEMENT_PLAN.md](docs/IMPROVEMENT_PLAN.md) records what is still open.

The Playwright run uses the installed Google Chrome when run locally and the bundled browser in CI. `npm run test:e2e` builds the app, serves it on port 4173, and starts the local Community Solid Server from `e2e/solidServer.js`.

## Project structure

```text
Podsta/
├── src/
│   ├── App.jsx, SignedOut.jsx, main.jsx  # App shell and entry
│   ├── pages/        # Home, Discover, Profile, Post, Person, Notifications, Saved, Tag, Pack, Login, Signup
│   ├── components/   # Composer, PostCard, PhotoCarousel, Lightbox, Instagram import, and more
│   ├── hooks/        # Likes, outbox, notifications, theme, pull to refresh, and more
│   ├── lib/          # Solid and Pod logic: ACLs, posts, comments, likes, feed, invites, import, offline store
│   ├── preview/      # Preview screens used by the end-to-end build
│   ├── assets/       # Fonts, hero art, illustrations
│   └── styles/       # Tailwind entry stylesheet
├── tests/            # Unit tests (node --test)
├── e2e/              # Playwright tests and a local Solid server
├── public/           # Manifest, icons, robots.txt, sitemap, Solid client id
├── brand/            # Brand guide, logos, icons, illustrations
├── docs/             # ARCHITECTURE.md, IMPROVEMENT_PLAN.md, screenshots, copy, research, seo
├── scripts/          # Build helpers for GitHub Pages and the theme script
├── .github/workflows # CI and GitHub Pages deploy
├── vite.config.js, tailwind.config.js, postcss.config.js, eslint.config.js, playwright.config.js
├── vercel.json
└── package.json
```

## Roadmap

The repository has no open issues. The items below come from the "Remaining" list in [docs/IMPROVEMENT_PLAN.md](docs/IMPROVEMENT_PLAN.md), which records what is still open:

- **Inrupt PodSpaces / ACP support.** Sharing is WAC `.acl` Turtle, and an ACP writer is a separate project.
- **Conditional feed fetch.** Indexes are still refetched with `cache: 'no-store'`, with no per-friend ETag cursor.
- **Light theme.** The Tailwind `darkMode: 'class'` setting is unused.
- **TypeScript** at the Pod boundary, once the data shapes stop changing.
- **Inrupt client major upgrade**, with a WAC smoke test.
- **In-app shortcut help.**
- **Distinct alt text.** A photo description is still the caption.

## Contributing

Contributions are welcome. Podsta is a static React app and changes are reviewed as pull requests.

1. Use Node.js 22 and run `npm ci`.
2. Make your change and run `npm run lint`, `npm test`, `npm run build` and `npm run test:e2e`. CI runs these on every push and pull request.
3. Open a pull request. If your change alters the Pod layout, an access rule, or a screen people see, update `README.md` and `docs/ARCHITECTURE.md` in the same pull request, and add user-facing work to `CHANGELOG.md`.

Read [CONTRIBUTING.md](CONTRIBUTING.md) first. It lists what to keep true, such as keeping new posts private by default and not adding a handle registry.

## License

[MIT](LICENSE). Copyright 2026 Matthew Nielsen.

## Acknowledgements

Podsta is built on the [Solid](https://solidproject.org) specifications and the [Inrupt JavaScript client libraries](https://github.com/inrupt/solid-client-js). Sign-up is guided through [Solid Community](https://solidcommunity.net). The interface uses [React](https://react.dev/), [Vite](https://vite.dev/) and [Tailwind CSS](https://tailwindcss.com/).
