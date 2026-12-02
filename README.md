<p align="center">
  <img src="assets/icon.png" width="128" height="128" alt="The Radium app icon">
</p>

<h1 align="center">Radium</h1>

<p align="center">
  <strong>Browsing, sorted.</strong><br>
  A browser for your Mac with a sidebar that tidies itself, a Space for each part of your life,<br>
  and ad blocking and local encryption that are on from the start.
</p>

<p align="center">
  <a href="https://github.com/samuellembke/radium-releases/releases/latest"><strong>Download the latest release</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/samuellembke/radium-releases/releases">All releases</a>
  <br>
  <sub>macOS 14 or later · Apple silicon</sub>
</p>

<p align="center">
  <img src="assets/radium.png" width="880" alt="Radium in the Personal Space: favorites as tiles, pinned tabs and folders, and today's tabs in the sidebar beside the page">
</p>

This repository hosts Radium's signed release builds and release notes. It contains no source code.

## Contents

- [Tabs that tidy themselves](#tabs-that-tidy-themselves)
- [A Space for each part of your life](#a-space-for-each-part-of-your-life)
- [Look without leaving](#look-without-leaving)
- [One field for everything](#one-field-for-everything)
- [A history you can actually search](#a-history-you-can-actually-search)
- [Read it your way](#read-it-your-way)
- [Private, without the homework](#private-without-the-homework)
- [For builders](#for-builders)
- [And the small things](#and-the-small-things)
- [Install](#install)
- [Feedback](#feedback)
- [FAQ](#faq)

## Tabs that tidy themselves

Instead of a crowded strip across the top, your tabs live in a sidebar, split between what you want to keep and what you just opened. Old tabs clear out on their own.

- **Favorites.** The sites you open every day, pinned as tiles. They stay loaded, so they open right away.
- **Pinned tabs and folders.** Tabs you keep, in folders as deep as you like. Close one and it goes to sleep instead of disappearing.
- **Today.** Everything else. Today's tabs fade as they age and archive themselves on a half-life you set, from 12 hours to 30 days.

### Select a handful. Move them in one go.

<img src="assets/multi-select.png" width="420" align="right" alt="Three tabs and a folder selected in the sidebar, with the menu for moving them">

⌘-click to pick tabs and folders one by one, or ⇧-click to select a range.

- **Move it anywhere:** into a folder, up to Pinned, back to Today, or over to another Space.
- **Group into a folder:** Move to New Folder puts everything you selected into a new folder.
- **Drag the lot:** between folders and sections, or out of the window to open a new one.
- **Pin or close together:** deleting a folder asks first.

<br clear="right">

## A Space for each part of your life

Work, home, a research project, or something you'd rather keep private. Each Space gets its own tabs and colour, so you always know which one you're in. Switch with a click or Control-Tab, and the whole window changes.

- **Separate profiles.** Logins, cookies, history and extensions never cross from one Space into another.
- **Your colours.** A Space tints the whole window. Mix its gradient yourself in the Theme Studio.
- **Containers.** Inside a Space, keep several accounts of the same site signed in side by side.
- **A Private Space.** Incognito, as its own Space. Nothing is saved once you close it.

## Look without leaving

Not every link needs a new tab. Open one right over the page you're on, or put two pages side by side, and decide later if it's worth keeping.

<table>
  <tr>
    <td width="50%"><img src="assets/peek.png" alt="Peek: a link opened as a sheet over the search results"></td>
    <td width="50%"><img src="assets/split-view.png" alt="Split View: two tabs side by side in one window"></td>
  </tr>
  <tr>
    <td><strong>Peek</strong> <code>⇧ click</code><br>Shift-click a link and it opens over the page. Keep it as a tab, or dismiss it with Esc.</td>
    <td><strong>Split View</strong> <code>⇧⌘S</code><br>Two tabs in one window. The active side takes on your Space's colour.</td>
  </tr>
</table>

## One field for everything

<img src="assets/command-bar.png" width="460" align="right" alt="The Command Bar finding a tab, a Space and a setting for one query">

Press <kbd>⌘</kbd> <kbd>K</kbd> and type. It finds a tab in any Space, switches Space, opens a folder, runs an action or searches your history.

<br clear="right">

## A history you can actually search

Scroll as far back as you like without lag. Search filters as you type, and you can narrow any stretch of time down to the minute.

<p align="center">
  <img src="assets/history.png" width="880" alt="The History window: search results grouped by day, a custom date range, a Space filter and an Insights column">
</p>

<img src="assets/history-range.png" width="360" align="right" alt="The custom range picker with a calendar, From and To times and a 24-hour activity bar">

- **Any day, down to the minute.** Pick dates on a calendar, type in exact start and end times, or drag two handles across a 24-hour bar of your activity.
- **Built-in insights.** Ask how often you open a site and see the answer next to the results, along with your busiest hour and top sites for that range.
- **One Space or all of them.** Filter History to a single Space. Private Spaces are never recorded.
- **Smooth at any length.** Only the rows on screen are rendered, so years of history scroll smoothly. Everything is calculated on your Mac and never leaves it.

<br clear="right">

## Read it your way

<img src="assets/reader.png" width="440" align="right" alt="Reader Mode showing an article alone on a sepia page">

**Reader Mode** strips a page down to the article. Pick your paper tone, font, size and column width. Another shortcut copies the article as clean Markdown.

**Radium Translate** translates pages on your Mac by default, without sending the text anywhere. Online engines are there if you choose one.

<br clear="right">

## Private, without the homework

Ad blocking is built into the browser, not an extension you have to hunt down. Everything Radium saves is encrypted locally, with keys stored on your Mac.

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/shield.png" alt="Radium Shield listing the requests it blocked on a page"><br><strong>Radium Shield</strong><br>Blocks ads and trackers with a native Rust engine and the uBlock Origin, EasyList and EasyPrivacy lists.</td>
    <td width="50%" valign="top"><img src="assets/locked-space.png" alt="A locked Space asking for Touch ID"><br><strong>Vault and Locked Spaces</strong><br>The Vault encrypts your history, sessions, cookies and site storage. Put a Space behind Touch ID and it locks when you step away.</td>
  </tr>
</table>

- **Global Privacy Control.** Radium tells every site not to sell or share what it collects about you.
- **A Recovery Kit.** A printable key gets you back into the Vault if you ever lose Touch ID and your passphrase.
- **Wallet Shield.** Choose where each extension can run: on all sites, only the ones you pick, or only when you click it.

## For builders

If you build for the web, Radium also includes native debugging tools beside the page, plus a CLI and MCP server so your coding agent can see and control the tab you share with it.

<p align="center">
  <img src="assets/inspector.png" width="880" alt="The Network Inspector docked under a local app, with requests, a waterfall and a decoded GraphQL query">
</p>

<img src="assets/agent-control.png" width="320" align="right" alt="The share sheet for one tab, with a switch for each capability">

- **Network Inspector.** Requests with a waterfall, plus decoded WebSocket, tRPC, GraphQL and Server-Sent Events traffic. Copy any request as cURL, `fetch()` or HAR.
- **Cookie Editor.** Edit, import and export cookies for the site you're on.
- **Agent Control.** Off by default. When it's on, an agent can only reach what you share: a single tab locked to one site, a Space, or a separate Agent Space. You switch each capability on yourself. Locked Spaces and Incognito can never be shared.
- **`radium-ctl`.** Drive the shared tab from your terminal, or run `radium-ctl mcp` as an MCP server for your coding agent.

<br clear="right">

## And the small things

| | |
| --- | --- |
| **Find in Page** <kbd>⌘</kbd> <kbd>F</kbd> | A floating bar over the page with a live match count. |
| **Quick Browse** <kbd>⌥</kbd> <kbd>⌘</kbd> <kbd>L</kbd> | A lightweight window outside your Spaces, for a link you only need once. |
| **Memory Saver** | Idle tabs go to sleep while Favorites stay ready. A sleeping tab resumes from a snapshot. |
| **Extensions** <kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>E</kbd> | Installed per Space. Wallet Shield limits any of them to the sites you choose. |
| **Google Meet link card** | Join a Meet and the clean meeting link is right there with a Copy button. |
| **Rename and rearrange** | Rename any tab, or drag one out into its own window without a reload. |
| **Downloads** <kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>J</kbd> | A searchable list you can drag files straight out of. |
| **Boosts** <kbd>⇧</kbd> <kbd>⌘</kbd> <kbd>B</kbd> | Write your own CSS to tweak any site that bothers you. |
| **Light, dark or System** | Radium follows macOS, and the pages you open follow Radium. |
| **Local files** | Open PDFs, images and text files from Finder, or drop them onto the window. |

Shortcuts are defaults. You can change any of them in Settings.

## Install

1. Download `Radium-<version>-arm64.dmg` from the [latest release](https://github.com/samuellembke/radium-releases/releases/latest).
2. Open it and drag Radium into Applications.
3. After that, Radium updates itself.

Release notes for every version are on the [releases page](https://github.com/samuellembke/radium-releases/releases) and in Radium under **Help › What's New**.

## Feedback

- **Found a bug?** In Radium, choose **Help › Report a Bug…**, or [open a bug report](https://github.com/samuellembke/radium-releases/issues/new?template=bug_report.yml). The form in Radium fills in your Radium and macOS versions for you.
- **Have an idea?** Choose **Help › Suggest a Feature…**, or [suggest a feature](https://github.com/samuellembke/radium-releases/issues/new?template=feature_request.yml).
- **Questions, or want to show how you use Radium?** Head to [Discussions](https://github.com/samuellembke/radium-releases/discussions).

Radium never sends anything on its own. These links open a form on GitHub, and you decide whether to submit it.

## FAQ

<details>
<summary><strong>Which Macs does Radium run on?</strong></summary>
<br>
Macs with Apple silicon on macOS 14 or later. There is no Windows, Linux or Intel build.
</details>

<details>
<summary><strong>Does Radium support extensions?</strong></summary>
<br>
Yes. Radium is built on Chromium with a native Rust and GPUI interface, so extensions install per Space. Wallet Shield lets you choose whether each one runs on all sites, only selected sites, or only when you click it.
</details>

<details>
<summary><strong>What does Radium Shield block?</strong></summary>
<br>
Ads and trackers, using a native Rust blocker with the uBlock Origin, EasyList and EasyPrivacy lists, plus worker blocking and cosmetic filtering. It also sends the Global Privacy Control signal.
</details>

<details>
<summary><strong>What does the Vault encrypt?</strong></summary>
<br>
Your history, sessions, settings, cookies and site storage, all encrypted locally with keys stored in your Mac's Secure Enclave. Locked Spaces also require Touch ID or your Mac password and lock on idle or sleep. And if you ever get locked out, a printable Recovery Kit gets you back in.
</details>

<details>
<summary><strong>Can an AI agent see my tabs?</strong></summary>
<br>
Only the ones you share. Agent Control is off by default. When you turn it on, you pick what to share (a single tab locked to one site, a Space, or a separate Agent Space) and toggle each capability yourself. Locked Spaces and Incognito can never be shared.
</details>

<details>
<summary><strong>Will Radium be open source?</strong></summary>
<br>
I'm still thinking about it. I'm not against open-sourcing Radium, but I haven't decided whether to do it yet.

What I can promise today:

- **Radium has no backend.** There are no Radium accounts, no sync service and no Radium servers that receive your browsing data. Besides the sites you visit, the only things Radium fetches on its own are its update file, new releases from this repository, and the filter lists Radium Shield uses. Anything else, like an extension from the Chrome Web Store or an online translation engine, only happens when you ask for it.
- **No telemetry.** Radium does not connect to any analytics or telemetry service.
- **Nothing changes quietly.** If Radium ever starts collecting telemetry, or even sending crash reports automatically, it will be disclosed clearly and openly to you first.
</details>
