# 🌙 Lunex

### The web, on your terms.

**A different approach to everyday browsing.**

Lunex is an independent desktop browser project built around Chromium and Electron. It brings everyday browsing, privacy-focused sessions, Tor connectivity, customization, and integrated AI tools into one modern interface.

No overloaded workspace. No complicated setup just to browse privately. No unnecessary distractions.

Just a browser designed to give you more control over how you experience the web.

![Version](https://img.shields.io/badge/version-0.8.12-8B5CF6?style=for-the-badge)
![Status](https://img.shields.io/badge/status-active_development-2563EB?style=for-the-badge)
![Engine](https://img.shields.io/badge/engine-Chromium-4285F4?style=for-the-badge)
![Framework](https://img.shields.io/badge/framework-Electron-47848F?style=for-the-badge)

---

## Meet Lunex

Most browsers offer a private window. Lunex takes a broader approach.

Instead of treating privacy as a single switch, Lunex is being developed around different browsing environments, each designed for a different purpose.

Regular browsing when you want convenience. Private sessions when you want less local persistence. Tor browsing when you want an additional layer of network privacy.

All accessible from a unified desktop experience.

**One browser. Different ways to explore.**

> Lunex is an independent project in active development. It is not affiliated with Google, the Chromium project, the Tor Project, or Electron.

---

## A browser that feels different

*Add an actual Lunex interface screenshot here.*

`docs/assets/lunex-preview.png`

The interface is an important part of Lunex.

Lunex aims to combine the familiarity of a Chromium-based browser with its own visual identity: clean tabs, balanced spacing, subtle visual effects, accessible controls, and a browsing experience that feels modern without becoming distracting.

The goal isn't to redesign the web.

It's to make the browser around it better.

---

## Three ways to browse

Privacy isn't the same for everyone, and it isn't the same in every situation.

Lunex is designed around three browsing modes.

| | 🌐 Normal | 🕶️ Private | 🧅 Tor |
|---|---|---|---|
| Purpose | Everyday browsing | Reduced local persistence | Network privacy |
| Browsing session | Regular | RAM-focused | Tor-connected |
| Persistent history | Supported | Designed to avoid it | Designed to avoid it |
| Network routing | Direct | Direct | Tor network |
| Identity separation | Standard profile | Separate environment | Separate environment |
| Main benefit | Convenience | Local privacy | Network-level privacy |

### 🌐 Normal Mode

Your everyday browsing environment.

Use your preferred search engine, manage tabs, browse familiar websites, and access supported browser extensions.

Designed for regular use without sacrificing the visual consistency of Lunex.

### 🕶️ Private Mode

A browsing environment designed to minimize persistent session data.

Lunex's RAM-only private-session architecture is intended to keep temporary browsing information in memory rather than maintaining an ordinary persistent browsing profile.

The aim is simple: private sessions should leave less browsing information behind on the device.

**Important:** RAM-only sessions do not guarantee that no traces remain anywhere on the operating system. Private browsing also does not hide your IP address from websites or your internet provider.

### 🧅 Tor Mode

A separate browsing environment designed to route supported browser traffic through the Tor network.

Tor can help obscure your public IP address from destination websites and reduce direct network traceability.

But Tor connectivity alone does not make a browser equivalent to Tor Browser.

Lunex is not Tor Browser and does not currently claim the same level of anonymity, fingerprinting protection, or security auditing.

---

## Built for more than browsing

### 🧩 Chrome extension support

Lunex is being developed with support for compatible Chrome extensions.

The objective is to let users extend the browser without sacrificing its own interface and identity.

Extension compatibility can vary, and individual extensions may introduce additional privacy or security risks.

### 🤖 AI within reach

Lunex explores integrated access to AI assistants directly from the browsing interface.

The goal is to make it easier to work with AI tools without constantly switching between separate windows.

Planned and evolving integrations may include services such as:

- ChatGPT
- Gemini
- Microsoft Copilot
- Other web-based AI services

Availability and compatibility depend on the development version and the respective services.

AI services are external providers and may process information according to their own privacy policies.

### 🎨 A customizable experience

Lunex is designed to feel personal without becoming unnecessarily complicated.

From its visual appearance to the way browsing controls are organized, customization is part of the project's direction.

The long-term goal is to provide meaningful choices while preserving a consistent and recognizable interface.

### 📑 Tab management without the clutter

Tabs should be easy to understand, easy to reach, and comfortable to use.

Lunex focuses on a compact, visually organized tab interface, with attention to active-tab visibility, spacing, and window management.

### 🔍 Your search, your choice

Lunex supports the idea of search engine choice rather than forcing every user into the same browsing workflow.

Search engine availability and configuration may vary between releases.

---

## Under the hood

Lunex does not attempt to build an entirely new web-rendering engine.

Instead, it builds a distinct browser experience using established technologies.

| Component | Technology | Role |
|---|---|---|
| Web engine | Chromium | Website rendering and compatibility |
| Desktop framework | Electron | Application windows and desktop integration |
| Interface | Web technologies | Browser UI and interaction |
| Private browsing | In-memory session architecture | Reduced local session persistence |
| Tor integration | Tor network | Privacy-focused network routing |
| Extensions | Chromium extension ecosystem | Browser customization |

### Why Chromium?

Because web compatibility matters.

Chromium provides a mature rendering foundation with support for modern websites, web standards, and a large existing ecosystem.

Using Chromium allows Lunex development to focus on its own interface, browsing environments, and user-facing functionality.

### Why Electron?

Electron makes it possible to combine Chromium-based rendering with desktop application capabilities.

It also comes with trade-offs.

Electron applications can use more memory than lightweight native applications, and their security depends heavily on correct configuration, process isolation, dependency maintenance, and timely updates.

Lunex is not intended to hide those trade-offs.

---

## Privacy is a design decision, not a marketing promise

Lunex is privacy-focused in its goals and architecture.

That does **not** mean every feature has been independently audited, every tracking technique is blocked, or every browsing mode provides anonymity.

A few important distinctions:

**Private browsing is not anonymity.**  
A private session can reduce local data persistence without hiding network activity from websites or network operators.

**Tor routing is not complete fingerprint protection.**  
A website may still recognize a browser through its configuration, behavior, or exposed browser characteristics.

**Chromium-based does not automatically mean secure.**  
Security depends on the Chromium version, Electron version, update process, application configuration, and the handling of untrusted web content.

**External services have their own rules.**  
Search engines, extensions, websites, and AI integrations may collect or process data independently of Lunex.

Lunex's objective is to build a browser where privacy boundaries are clearer and users have more control over their browsing environments.

Security claims will need to be supported by implementation details, testing, and review as the project matures.

---

## Development status

**Current development version: `v0.8.12`**

Lunex is an evolving software project, not a finished commercial browser.

The project has progressed beyond an initial interface concept and includes ongoing work on browsing modes, browser controls, integrations, and the overall desktop experience.

However, development builds may contain bugs, incomplete features, unexpected behavior, and security limitations.

### Development priorities

| Area | Direction |
|---|---|
| Browser interface | Improve consistency, usability, and responsiveness |
| Private sessions | Refine isolation and data persistence behavior |
| Tor integration | Improve routing reliability and privacy boundaries |
| Extensions | Expand compatibility and stability |
| AI integration | Improve access and usability |
| Performance | Reduce unnecessary startup and runtime overhead |
| Security | Review isolation, permissions, and dependency updates |
| Customization | Expand useful appearance and interface options |

These are development priorities, not guaranteed release commitments.

---

## Performance matters

A browser should feel responsive from the moment it opens.

Lunex development pays attention to startup behavior, tab interaction, interface responsiveness, and memory usage.

Because Lunex is built with Electron and Chromium, performance will depend on the operating system, hardware, number of active tabs, extensions, and application version.

**No unsupported performance claims.**

Lunex does not currently claim to be faster, lighter, or more memory-efficient than Chrome, Firefox, Brave, or other established browsers without reproducible benchmark evidence.

Future performance comparisons should document hardware, browser versions, test conditions, and methodology.

---

## What Lunex is — and what it isn't

**Lunex is:**

- An independently developed Chromium/Electron desktop browser.
- A project focused on interface design, browsing flexibility, and privacy-oriented functionality.
- An evolving alternative browser experience.
- A work in progress with its own design direction and technical challenges.

**Lunex is not:**

- A completely new browser engine.
- An official Google, Chromium, Electron, or Tor product.
- A replacement for the Tor Browser's tested anonymity model.
- A guarantee of total anonymity or complete protection against tracking.
- A finished or independently security-certified browser.

---

## Frequently asked questions

### What exactly is Lunex?

Lunex is an independently developed desktop web browser project that uses Chromium and Electron as its technical foundation.

It combines standard browsing functionality with a custom interface and additional browsing environments focused on privacy and flexibility.

### Is Lunex based on Chrome?

Lunex uses Chromium, the open-source browser project that also provides the foundation for Google Chrome and several other browsers.

However, Lunex is not simply a renamed version of Google Chrome.

Its desktop application structure, interface, and project-specific functionality are developed around Chromium through Electron.

### Is Lunex a Chromium fork?

Not necessarily in the traditional sense.

A browser built using Electron's embedded Chromium runtime is different from maintaining a direct fork of Chromium's complete browser source code.

Lunex is more accurately described as a **Chromium-based browser built with Electron**, unless the project separately maintains a modified Chromium fork.

### Is Lunex safe?

Lunex is designed with privacy and security considerations in mind, but its development status is important.

The use of Chromium does not independently verify the security of the full application.

Without a completed security audit, verified update process, and thorough testing of browsing-mode isolation, Lunex should be treated as experimental software.

For sensitive activities, users should prefer a stable, fully maintained browser until Lunex's security properties have been independently validated.

### Does Lunex collect user data?

A definitive answer requires a documented review of the application's own telemetry, logging, crash reporting, update checks, and integrations.

Using a RAM-only private session does not, by itself, establish a no-data-collection policy.

A formal privacy policy and technical documentation should clarify exactly which data Lunex processes, stores, or transmits.

### Is Lunex completely anonymous?

No browser can responsibly promise complete anonymity.

Lunex's Tor integration is intended to provide additional network privacy, but anonymity depends on more than routing traffic through Tor.

Browser fingerprinting, external services, user behavior, and implementation details can all affect privacy.

### Is Lunex the same as Tor Browser?

No.

Tor Browser is a specialized browser developed by the Tor Project with protections designed specifically for anonymity and resistance to tracking.

Lunex's Tor mode is a separate implementation and should not be assumed to provide equivalent protections.

### Is Lunex open source?

The availability and terms of its source code depend on the repository and the license published by the project.

A public GitHub repository does not automatically mean software is open source.

The project should publish an explicit license and contribution guidelines before describing itself as open source.

### Can Lunex use Chrome extensions?

Extension compatibility is part of Lunex's development.

Because Electron is not identical to the full Google Chrome browser, some Chrome extensions may not function correctly or may require additional compatibility work.

### Who develops Lunex?

Lunex is an independent browser development project.

It is not a product of Google, Microsoft, Mozilla, the Tor Project, or the Electron maintainers.

### Is Lunex ready for everyday use?

Some core browsing functionality may already be usable, but version `0.8.12` remains a development build.

Users should expect incomplete functionality and should not rely on Lunex as their only browser for security-sensitive tasks at this stage.

---

## The direction

Lunex started with a simple idea:

**A browser should be more than a window for websites.**

It should offer a clear interface, meaningful choices, useful integrations, and better control over how different browsing activities are handled.

The project is still evolving. Not every feature is complete, and not every technical challenge has been solved.

But the direction is clear.

Build something recognizable. Make it useful. Improve it with every release.

And keep the experience focused on the person using it.

---

## Contributing and feedback

Ideas, bug reports, and constructive feedback can help shape Lunex.

If you discover a problem, open a GitHub Issue with the relevant version, operating system, reproduction steps, and expected behavior.

Contributions should follow the repository's published contribution and licensing rules.

For security vulnerabilities, use a private reporting channel when one is available rather than publishing exploit details in a public Issue.

---

<sub>Lunex Browser · Development version 0.8.12</sub>

<sub>Independent project. Chromium, Electron, Tor, and other product names belong to their respective owners.</sub>

**Made to explore differently. 🌙**
