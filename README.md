# 🌙 LUNEX

### Your browser. Your rules.

**A modern Chromium-based desktop browser built for freedom, privacy, and a better browsing experience.**

Lunex brings together a carefully designed interface, multiple browsing environments, Tor connectivity, browser extensions, and AI integration.

Built independently. Designed with purpose. Constantly evolving.

<p align="center">
  <img src="https://img.shields.io/badge/LUNEX-v1.2.0-8B5CF6?style=for-the-badge&labelColor=111827" alt="Lunex Version">
  <img src="https://img.shields.io/badge/ENGINE-Chromium-4285F4?style=for-the-badge&labelColor=111827" alt="Chromium">
  <img src="https://img.shields.io/badge/FRAMEWORK-Electron-9FEAF9?style=for-the-badge&labelColor=111827" alt="Electron">
  <img src="https://img.shields.io/badge/STATUS-In_Development-22C55E?style=for-the-badge&labelColor=111827" alt="Development Status">
</p>

---

## Not just another browser.

The modern web has become increasingly complex. Browsers are packed with features, services, and interfaces that don't always make the experience better.

Lunex takes a different direction.

It's built around the idea that a browser should be **beautiful, flexible, familiar, and under your control**.

Rather than forcing everything into one browsing environment, Lunex provides different ways to explore the internet — from regular everyday browsing to private sessions and Tor connectivity.

All within one application.

**Less friction. More control. A browser that feels like yours.**

---

## ✦ What makes Lunex different?

| | Feature | Experience |
|---|---|---|
| 🌙 | **Distinctive interface** | A modern visual identity with carefully designed controls, tabs, and layouts. |
| 🛡️ | **Separate browsing environments** | Normal, Private, and Tor modes for different browsing needs. |
| 🕶️ | **RAM-only private sessions** | Designed to reduce persistent local browsing data. |
| 🧅 | **Integrated Tor connectivity** | Access Tor-based network routing without switching applications. |
| 🧩 | **Extension support** | Compatibility with supported Chromium extensions. |
| 🤖 | **AI integration** | Convenient access to supported AI assistants from the browser interface. |
| 🎨 | **Customization** | An interface designed to adapt to different preferences. |
| ⚡ | **Chromium foundation** | Modern web compatibility through an established rendering engine. |

Lunex is not trying to replace every feature of every browser.

It's building a more focused experience around the features that matter.

---

## Three modes. One browser.

Different activities require different levels of privacy and convenience.

Lunex brings them together without making the experience unnecessarily complicated.

```text
                    L U N E X
                         │
          ┌──────────────┼──────────────┐
          │              │              │
      🌐 NORMAL      🕶️ PRIVATE       🧅 TOR
          │              │              │
     Everyday        RAM-focused     Tor network
      browsing        sessions         routing
          │              │              │
     Convenience     Local privacy   Network privacy
          │              │              │
          └──────────────┼──────────────┘
                         │
                 ONE EXPERIENCE
```

### 🌐 Normal — Everything you need, every day.

The standard Lunex browsing experience.

Designed for regular web use with a familiar workflow, search engine options, tab management, and supported extensions.

**Comfortable. Flexible. Familiar.**

### 🕶️ Private — Leave less behind.

Private Mode uses a RAM-focused session architecture designed to minimize persistent browsing information.

Instead of relying on an ordinary persistent profile, temporary session data is intended to remain in memory.

This can help reduce locally retained browsing history and session information.

Private Mode does not hide your IP address or guarantee that the operating system, websites, or network providers retain no information.

**Less local persistence. More separation.**

### 🧅 Tor — A different route through the web.

Tor Mode introduces a separate browsing environment with Tor network connectivity.

Tor routes traffic through a network of relays, helping to obscure the user's public IP address from destination websites.

Lunex's Tor integration is separate from the official Tor Browser and should not be assumed to provide equivalent anonymity or fingerprinting protections.

**Another layer of network privacy.**

---

## Designed around the experience

A browser is something you interact with constantly.

Every tab, animation, menu, and transition contributes to how it feels.

Lunex focuses on a consistent interface where visual design and functionality belong together.

### A cleaner workspace

A compact tab interface, clear active-tab indicators, carefully balanced spacing, and reduced visual clutter.

### Useful controls, where you need them

Browsing modes, search, tabs, and essential browser actions are designed to remain accessible without dominating the screen.

### A recognizable identity

Lunex isn't intended to look like a generic Electron application.

Its interface is part of the project itself, with an evolving design language built around simplicity, contrast, and subtle visual details.

### Personal by design

Customization is part of the long-term direction, allowing the experience to evolve without sacrificing usability or visual consistency.

---

## Beyond the address bar

### 🧩 Extensions

Lunex includes ongoing work on Chromium extension compatibility, including Chrome Web Store integration.

Extensions make it possible to adapt browsing to individual needs, from productivity tools to additional website controls.

Because Lunex uses Electron, extension compatibility is not identical to Google Chrome. Some extensions may require additional support or may not function correctly.

### 🤖 AI, without leaving your workflow

Lunex explores integrated access to web-based AI services through a dedicated interface.

The goal is to make AI assistance available alongside browsing, rather than forcing constant switching between unrelated applications.

The integration architecture is intended to remain flexible as AI services evolve.

Support for specific services depends on compatibility, provider requirements, and the Lunex release.

### 🔎 Search freedom

Different people prefer different search engines.

Lunex is designed around the ability to choose how searches are performed, rather than assuming one search provider fits everyone.

### 🔐 Permission boundaries

The browser's development includes attention to separating permissions and capabilities between browsing environments.

This is especially relevant to sensitive capabilities such as location, camera, microphone, and downloads.

The exact protections depend on the mode and implementation. They should be verified before being relied upon as security guarantees.

---

## Built on a familiar foundation

Lunex uses established web technologies to create its own desktop browser experience.

```mermaid
flowchart TD
    A["🌙 LUNEX BROWSER"] --> B["Lunex Interface"]
    A --> C["Browsing Environments"]
    A --> D["Browser Integrations"]

    B --> E["Tabs · Navigation · Customization"]

    C --> F["Normal Mode"]
    C --> G["Private Mode"]
    C --> H["Tor Mode"]

    D --> I["Extensions"]
    D --> J["AI Services"]
    D --> K["Search Engines"]

    F --> L["Electron / Chromium"]
    G --> L
    H --> L
    L --> M["Modern Web Platform"]
```

### Chromium — The web engine

Chromium provides the rendering technology behind Lunex, enabling compatibility with modern web standards and websites.

### Electron — The desktop foundation

Electron provides the application framework that combines Chromium with desktop capabilities and custom application logic.

### Lunex — The browser experience

The Lunex project builds the user interface, browsing-mode integration, application behavior, and additional features around that foundation.

This approach enables independent browser development without maintaining an entirely new web-rendering engine.

---

## Privacy, explained properly

Privacy is an important part of Lunex, but it's important to distinguish between **privacy-oriented design** and **verified security guarantees**.

| Question | What you should know |
|---|---|
| Does Private Mode hide my IP? | No. Private browsing alone does not provide network anonymity. |
| Does Tor Mode hide my public IP? | Tor routing can conceal it from destination websites when traffic is correctly routed. |
| Is Tor Mode equivalent to Tor Browser? | No. Equivalent anonymity protections have not been established. |
| Does RAM-only mean zero traces? | No. Operating systems and external services may retain information. |
| Does Chromium make Lunex secure? | Not automatically. Application security depends on implementation and updates. |
| Are extensions completely isolated? | Extension permissions and behavior require separate evaluation. |
| Has Lunex passed an independent security audit? | No such audit is documented here. |

### Security is an ongoing process.

A browser handles untrusted websites, external content, and potentially sensitive user information.

For Lunex, important engineering priorities include:

- Reliable separation between browsing environments.
- Secure handling of browser permissions.
- Keeping Chromium and Electron dependencies updated.
- Preventing unnecessary persistence of private-session data.
- Reviewing Tor traffic routing and potential leaks.
- Testing extension compatibility and isolation.
- Documenting data handling and security limitations.

Lunex should not be considered independently security-certified simply because it uses established technologies.

---

## Performance without the hype

Speed is more than a benchmark number.

It's how quickly a browser starts, how smoothly tabs respond, how consistently pages load, and how efficiently resources are handled.

Lunex development focuses on improving:

**Startup responsiveness** · **Tab interaction** · **Interface performance** · **Memory management** · **Application stability**

Because Lunex is based on Electron and Chromium, it inherits both their capabilities and their resource requirements.

Performance varies with hardware, operating system, active websites, extensions, and application version.

Lunex does not claim to outperform established browsers without reproducible benchmark results.

---

## The journey so far

<text>**Current release: v1.2.0**</text>

Lunex has grown from an independent browser concept into an evolving desktop application with its own interface, browsing environments, and integrations.

Version 1.2.0 represents the current development milestone.

The project remains under active development. Features may be incomplete, experimental, or subject to change.

### Development roadmap

The following roadmap describes intended directions rather than guaranteed release dates.

| Priority | Area | Direction |
|---|---|---|
| 🔵 Ongoing | **Interface refinement** | Better consistency, animations, responsiveness, and visual polish. |
| 🔵 Ongoing | **Browser stability** | Improve tab handling, navigation, and reliability. |
| 🔵 Ongoing | **Extension compatibility** | Broader support for Chromium-based extensions. |
| 🟣 Planned | **Stronger session isolation** | Further review and refinement of private and Tor environments. |
| 🟣 Planned | **Expanded customization** | More control over appearance and browsing preferences. |
| 🟣 Planned | **AI workflow improvements** | More seamless integration with supported AI services. |
| 🟣 Planned | **Privacy verification** | Better documentation, testing, and review of privacy boundaries. |
| 🟣 Planned | **Performance optimization** | Reduce unnecessary overhead and improve startup behavior. |
| 🟣 Planned | **Update and release reliability** | Improve the maintenance and release process. |

The roadmap will evolve as features are implemented, tested, and prioritized.

---

## Frequently asked questions

### What is Lunex Browser?

Lunex is an independent Chromium-based desktop web browser developed using Electron.

It aims to combine a modern user interface with separate browsing environments, Tor integration, extension compatibility, customization, and convenient AI access.

The project is currently at version **1.2.0** and remains under active development.

### Is Lunex based on Google Chrome?

Lunex uses Chromium, the open-source browser project that also forms the basis of Google Chrome.

However, Lunex is not Google Chrome and is not developed or maintained by Google.

Its application structure, user interface, and project-specific features are built using Electron and custom browser logic.

### Is Lunex a completely new browser engine?

No.

Lunex does not develop its own rendering engine.

It uses Chromium's web technologies through Electron and focuses development on the desktop browser application, interface, and integrated functionality.

### Is Lunex safe to use?

Lunex is an experimental browser project with security and privacy goals.

However, a secure browser requires more than a reputable rendering engine. Its security also depends on dependency updates, process isolation, permissions, session handling, and correct implementation.

Until those properties have been thoroughly tested and independently reviewed, Lunex should not be treated as a security-certified alternative to established browsers.

For highly sensitive activities, a mature, regularly updated browser is the safer choice.

### Does Lunex track users?

The README alone cannot establish whether Lunex collects or transmits telemetry.

A definitive answer requires reviewing the source code, logging, crash reporting, update checks, and third-party integrations.

A published privacy policy should describe these practices clearly.

### Does Lunex store browsing history?

Normal browsing is intended to support persistent browsing functionality.

Private Mode is designed around temporary, RAM-focused sessions that reduce local persistence.

Exact storage behavior depends on the implementation and should be tested for each release.

### Does Lunex make me anonymous?

No browser can guarantee complete anonymity.

Lunex's Tor Mode is intended to provide additional network privacy, but fingerprinting, traffic leaks, account sign-ins, and other factors may compromise anonymity.

It is not a substitute for the Tor Browser's specialized anonymity protections.

### Why use Electron instead of building directly on Chromium?

Electron provides a practical way to develop a desktop application using Chromium and web technologies.

This allows Lunex to focus on its own interface and functionality without maintaining the complete Chromium browser codebase.

The trade-off is that Electron introduces additional resource requirements and security responsibilities.

### Can Lunex run Chrome extensions?

Lunex is being developed with Chromium extension compatibility and Chrome Web Store integration.

Not all extensions supported by Google Chrome are guaranteed to work in Electron-based applications.

### Does Lunex have built-in AI?

AI integration is part of the Lunex project, with a focus on convenient access to supported AI services.

These services may operate through external providers and remain subject to their own privacy policies and availability.

### Is Lunex open source?

Lunex's licensing status depends on the license published with its source code.

Publicly accessible code is not automatically open source. An explicit open-source license is required to establish reuse, modification, and redistribution rights.

### Who is behind Lunex?

Lunex is an independently developed browser project.

It is not affiliated with Google, Microsoft, Mozilla, the Tor Project, or the Electron maintainers.

### What is the goal of Lunex?

The long-term goal is to build a recognizable, customizable desktop browser that combines modern web compatibility with clearer browsing environments, useful integrations, and thoughtful design.

Lunex is intended to evolve into a practical alternative browser experience rather than a copy of an existing product.

### Is version 1.2.0 a stable release?

Version 1.2.0 is the current development version.

The version number alone does not establish production readiness. Stability, security, and feature completeness require testing and documented release criteria.

---

## Looking ahead

Lunex isn't finished, and that's part of the project.

Every release is an opportunity to refine the interface, improve performance, strengthen privacy boundaries, and rethink features that don't work as well as they should.

The ambition is not to become the biggest browser.

It's to create a browser with its own identity — one that feels considered, useful, and genuinely different.

**Independent by design. Built to evolve.**

---

### 🌙 Lunex Browser

**Your browser. Your rules.**

`Version 1.2.0` · `Chromium` · `Electron` · `Independent Development`

*Lunex is an independent software project. All third-party product names and trademarks belong to their respective owners.*
