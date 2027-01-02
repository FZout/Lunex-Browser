<h1 align="center"><img src="./lunex-readme/banner.png" width="100%" alt="🌙 Lunex"></h1>

![Version 1.2.0 · Engine Chromium · Framework Electron · Active Development](./lunex-readme/status.png)

<h2 align="center">The web, on your terms.</h2>

<p align="center"><strong>Your space. Your privacy. Your way to explore.</strong></p>

The web is yours to explore. Your browser should feel that way, too.

Lunex is an independent, Chromium-based desktop browser that brings together a distinctive interface, flexible browsing environments, privacy-focused features, and useful integrations.

Not another browser trying to do everything.

**A browser built to do things differently.**

![Lunex new tabs with the savanna, canyon and lake backgrounds. The middle window shows the search engine menu.](./lunex-readme/windows.png)

---

## More than a window to the web.

Your browser is where you discover new things, build ideas, get work done, and spend a surprising amount of your day.

So why should it feel like everyone else's?

Lunex is being built around a simple idea:

**Browsing should feel effortless, personal, and in your control.**

A beautiful interface shouldn't come at the expense of functionality. Privacy shouldn't require navigating endless settings. And powerful features shouldn't make a browser feel complicated.

That's the experience Lunex is working toward.

**Less noise. More freedom. A web that feels like yours.**

---

## ✦ One browser. Different ways to explore.

Different moments call for different ways to browse.

Sometimes you want convenience. Sometimes you want less information left behind. And sometimes you want to take a different route through the internet.

Lunex brings those choices together.

![Lunex — One browser. Different ways to explore. Normal — Everyday freedom. Your everyday browsing space. Private — Less left behind. RAM-focused private sessions. Tor — A different route. Tor network connectivity.](./lunex-readme/modes.png)

### 🌐 Normal Mode — Your everyday space.

The familiar browsing experience, built around convenience and flexibility.

Browse websites, manage tabs, use supported extensions, and choose how you search the web.

Everything you need for everyday browsing, wrapped in the Lunex interface.

**Simple when you want it. Powerful when you need it.**

### 🕶️ Private Mode — Less left behind.

Some browsing sessions aren't meant to become part of your permanent history.

Lunex's RAM-focused private-session architecture is designed to reduce the amount of browsing information stored persistently on your device.

Instead of using a conventional persistent browsing profile, temporary session information is intended to remain in memory.

Private browsing does not hide your IP address or guarantee that no traces remain elsewhere on your computer or network.

**Your session. Your space. Less local persistence.**

### 🧅 Tor Mode — Explore another way.

Tor Mode introduces a separate browsing environment designed to use the Tor network.

By routing supported traffic through Tor relays, it can help obscure your public IP address from destination websites.

Lunex's Tor integration is not the official Tor Browser and should not be assumed to provide the same fingerprinting resistance or anonymity protections.

**A different route. Another layer of privacy.**

---

## Made to feel different.

A browser shouldn't just work.

It should feel good to use.

Lunex is designed with attention to the details that shape everyday browsing: the way tabs behave, how controls are organized, how the interface responds, and how everything fits together.

### ✨ A distinctive interface

A clean, recognizable visual identity with balanced spacing, subtle effects, and a focus on clarity.

### 📑 Tabs without the clutter

An organized tab interface designed to make navigation comfortable and keep the active page easy to identify.

### 🎨 Your browser, your style

Customization is part of Lunex's direction, with the goal of giving users meaningful control over their browsing experience.

<p align="center">
  <a href="./lunex-readme/savanna.webp"><img width="32%" src="./lunex-readme/savanna.webp" alt="Savanna background with search and shortcuts"></a>
  <a href="./lunex-readme/lake.webp"><img width="32%" src="./lunex-readme/lake.webp" alt="Lake background with an analog clock and date"></a>
  <a href="./lunex-readme/search.webp"><img width="32%" src="./lunex-readme/search.webp" alt="Canyon background with tabs and the search engine menu"></a>
</p>

<details>
<summary>View full-size screenshots</summary>

![Lunex with a savanna background and a shortcut dock](./lunex-readme/savanna.webp)

![Lunex with a lake background, clock and date](./lunex-readme/lake.webp)

![Lunex with the search engine menu open](./lunex-readme/search.webp)

</details>

### ⚡ Familiar foundations, fresh experience

Chromium provides modern website compatibility, while Lunex focuses on building its own interface and application behavior around it.

**The web you know. An experience that feels new.**

---

## Everything within reach.

Lunex brings together features that would otherwise be scattered across different tools and browsing workflows.

| Feature | What it brings to Lunex |
|---|---|
| 🛡️ **Browsing environments** | Separate Normal, Private, and Tor browsing experiences. |
| 🕶️ **RAM-focused sessions** | Private browsing designed to reduce persistent local data. |
| 🧅 **Tor integration** | Tor-connected browsing within a dedicated environment. |
| 🧩 **Browser extensions** | Compatibility work for supported Chromium extensions. |
| 🤖 **AI integration** | Convenient access to supported AI assistants. |
| 🔍 **Search engine choice** | Flexibility in how you search the web. |
| 🎨 **Interface customization** | More control over the look and feel of browsing. |
| 🔐 **Permission boundaries** | Development focused on separating sensitive browser capabilities. |

### 🧩 Extensions that make browsing yours.

Everyone uses the web differently.

Lunex is being developed with Chromium extension compatibility, including Chrome Web Store integration.

The aim is to make it possible to extend the browser with tools that fit your workflow.

Because Electron is not identical to the full Google Chrome application, extension compatibility can vary.

### 🤖 AI, right where you need it.

AI is becoming part of how people explore, research, create, and work online.

Lunex is exploring ways to bring supported AI services directly into the browsing experience through an integrated interface.

Instead of treating AI as a separate destination, the goal is to make it accessible alongside the web.

Integrations may involve external providers, each with its own availability, terms, and privacy practices.

![Wikipedia and the Google Gemini sidebar open side by side in Lunex.](./lunex-readme/assistant.webp)

**Less switching. More exploring.**

---

## The technology behind Lunex

Lunex doesn't attempt to reinvent the entire web engine.

It builds on established technology and focuses on creating a different browser experience.

![Lunex Browser — Interface & Experience (Tabs · Navigation · Customization), Browsing Environments (Normal · Private · Tor) and Integrations (Extensions · AI · Search) above Electron Application, Chromium Web Engine and Modern Websites & Web Standards.](./lunex-readme/architecture.png)

### Chromium — The web foundation

Chromium provides the rendering technology that allows Lunex to display modern websites and use established web standards.

### Electron — The desktop framework

Electron combines Chromium with desktop application capabilities, allowing Lunex to implement custom windows, interfaces, and application logic.

### Lunex — The experience built around them

Lunex develops its own interface, browsing-mode integration, and additional functionality on top of that foundation.

This approach makes it possible to focus development on the browser experience rather than maintaining an entirely new rendering engine.

---

## Privacy should be a choice, not a challenge.

Privacy is an important part of Lunex's direction.

But privacy is not a single feature, and it shouldn't be reduced to a marketing promise.

Different technologies protect against different risks.

| Technology | Intended benefit | Important limitation |
|---|---|---|
| Private sessions | Reduce local browsing-data persistence | Does not provide network anonymity |
| Tor connectivity | Obscure public IP from destination websites | Does not guarantee fingerprinting protection |
| Separate environments | Organize browsing into different contexts | Isolation depends on implementation |
| Permission controls | Restrict access to sensitive capabilities | Requires correct configuration and testing |
| Chromium foundation | Established web-rendering technology | Security still depends on updates and application design |

### What does that mean for users?

Private Mode is designed for reduced local persistence, not anonymity.

Tor Mode introduces network privacy, but it is not equivalent to Tor Browser.

And using Chromium does not automatically make every part of Lunex secure.

The project aims to improve these boundaries through ongoing development, testing, and clearer documentation.

**Privacy should be understandable. Security claims should be verifiable.**

---

## Built to evolve.

**Current version: 1.2.0**

Lunex is an independent project in active development.

The browser has grown beyond its initial concept, with work spanning the interface, browsing environments, integrations, and underlying application behavior.

Version 1.2.0 is the current development milestone, not a claim that every planned feature is complete.

### What's next?

The roadmap reflects the project's intended direction. Priorities may change as development continues.

| Area | Focus | Status |
|---|---|---|
| Interface | More consistent visuals, animations, and usability | Ongoing |
| Browsing stability | Improve navigation, tabs, and reliability | Ongoing |
| Extension compatibility | Expand supported Chromium extensions | Ongoing |
| Session isolation | Refine private and Tor browsing boundaries | Planned |
| Customization | More meaningful appearance and interface options | Planned |
| AI integration | Improve supported AI workflows | Planned |
| Privacy testing | Better verification and documentation | Planned |
| Performance | Optimize startup, responsiveness, and memory use | Planned |
| Releases | Improve maintenance and update reliability | Planned |

### The long-term vision

Lunex is intended to become a practical, recognizable browser alternative.

Not by copying every feature of established browsers, but by developing a focused experience with its own identity.

The priorities are straightforward:

**Better usability. Clearer privacy boundaries. Useful features. A design worth opening every day.**

---

## Questions worth answering.

<details>
<summary><strong>What is Lunex?</strong></summary>

Lunex is an independently developed desktop browser built using Chromium and Electron.

It combines standard web browsing with a custom interface, separate browsing environments, privacy-oriented features, and additional integrations.

</details>

<details>
<summary><strong>Is Lunex based on Chrome?</strong></summary>

Lunex uses Chromium, the open-source browser project that also powers Google Chrome and several other browsers.

Lunex itself is a separate application built with Electron and its own interface and application logic.

It is not developed by Google.

</details>

<details>
<summary><strong>Is Lunex a Chromium fork?</strong></summary>

Lunex is more accurately described as a Chromium-based Electron browser unless the project maintains a separate fork of Chromium's source code.

Using Chromium through Electron is not the same as maintaining a complete Chromium browser fork.

</details>

<details>
<summary><strong>Is Lunex secure?</strong></summary>

Lunex is developed with security and privacy considerations, but it remains an experimental browser project.

Application security depends on dependency updates, correct isolation, permission handling, network routing, and testing.

No independent security certification is established by this README.

For highly sensitive browsing, users should rely on a mature, regularly maintained browser until Lunex's security properties have been thoroughly verified.

</details>

<details>
<summary><strong>Does Lunex collect personal information?</strong></summary>

A definitive answer requires a documented review of telemetry, logging, crash reporting, update checks, and third-party integrations.

RAM-only browsing sessions do not automatically establish a no-data-collection policy.

A formal privacy policy should describe these practices.

</details>

<details>
<summary><strong>Does Private Mode leave absolutely no traces?</strong></summary>

No.

Private Mode is designed to reduce persistent local browsing information, but operating systems, external services, websites, and network providers may still retain data.

</details>

<details>
<summary><strong>Does Tor Mode make me anonymous?</strong></summary>

Tor routing can improve network privacy, but it does not guarantee complete anonymity.

Browser fingerprinting, traffic leaks, account sign-ins, and other factors may compromise privacy.

Lunex is not a replacement for the official Tor Browser's specialized anonymity protections.

</details>

<details>
<summary><strong>Can Lunex use Chrome extensions?</strong></summary>

Extension compatibility is part of Lunex development.

Some Chromium extensions may work, while others may be incompatible with Electron or require additional support.

</details>

<details>
<summary><strong>Does Lunex have built-in AI?</strong></summary>

AI integration is part of Lunex's development direction.

The goal is to provide convenient access to supported AI services within the browser interface.

Specific integrations and their capabilities depend on the release and external providers.

</details>

<details>
<summary><strong>Why Electron?</strong></summary>

Electron allows Lunex to combine Chromium's web capabilities with desktop application functionality and a custom interface.

This makes independent browser development more accessible, although it also introduces resource and security trade-offs.

</details>

<details>
<summary><strong>Is Lunex open source?</strong></summary>

The project's licensing status depends on the license published alongside its source code.

A public repository alone does not establish an open-source license.

</details>

<details>
<summary><strong>Who develops Lunex?</strong></summary>

Lunex is an independent browser development project.

It is not affiliated with Google, Microsoft, Mozilla, the Tor Project, or the Electron maintainers.

</details>

<details>
<summary><strong>Is Lunex ready for everyday use?</strong></summary>

Lunex is currently at version 1.2.0 and remains under active development.

Some features may be incomplete, experimental, or subject to change.

The version number alone does not establish production readiness.

</details>

<details>
<summary><strong>What makes Lunex different?</strong></summary>

Lunex combines a custom desktop interface with multiple browsing environments, privacy-oriented architecture, and integrations such as extensions and AI access.

Its distinguishing goal is to bring these capabilities together in an experience that feels cohesive rather than overloaded.

</details>

---

## A browser with its own direction.

Lunex started with an idea.

What if a browser could feel more personal without becoming complicated?

What if privacy choices were easier to understand?

What if useful integrations felt like part of the experience instead of features added just to fill a list?

Those questions continue to shape the project.

Lunex isn't finished. There are features to improve, technical challenges to solve, and ideas still waiting to become real.

But the goal has never been to build another browser that looks and feels exactly like everything else.

**Not built to follow. Built to explore.**

---

<p align="center"><img width="76" src="./lunex-readme/logo.webp" alt="Lunex logo"></p>
<h3 align="center">🌙 Lunex Browser</h3>
<p align="center"><strong>The web, on your terms.</strong></p>
<p align="center"><code>v1.2.0</code> · <code>Chromium</code> · <code>Electron</code> · <code>Independent Development</code></p>

*Lunex is an independent project. Chromium, Electron, Tor, and other third-party names and trademarks belong to their respective owners.*
