# Lunex — Complete Feature Reference

official Website https://lunex-browser.base44.app

> **The details behind the browser.** A practical inventory of browsing tools, privacy modes, integrations, interface behavior, and performance characteristics. For the introduction, screenshots, and project overview, see the main [README](README.md).

**Reference release:** `1.2.0` · **Web engine:** `Chromium` · **Desktop foundation:** `Electron` (documented release) · **Development:** active

> [!NOTE]
> **Release accuracy:** This document distinguishes documented functionality from capabilities whose exact behavior or completion still needs confirmation against the current build. An interface control is not proof that the underlying feature has passed testing. Items labeled **Verify in build** should be checked before publishing this as a definitive release specification.

## At a glance

| Area | Lunex capability | In practice |
| :-- | :-- | :-- |
| Browser engine | Chromium-based | Modern web rendering and JavaScript compatibility. |
| Browsing profiles | Normal / Private / Tor | Choose a different environment for a different task. |
| Private browsing | RAM-focused nonpersistent sessions | Designed to minimize persistent local browsing data. |
| Network privacy | Integrated Tor routing | Dedicated browsing environment with Tor relay connectivity. |
| Extensions | Supported Chromium extensions | Chrome Web Store integration; compatibility varies. |
| AI | In-browser assistant panel | Access supported AI tools alongside a page. |
| Search | Multiple search engine choices | Select the provider used for searches. |
| Permissions | Restrictive sensitive-device defaults | Camera, microphone, and location access are controlled. |
| Downloads | Mode-aware restrictions | Downloads are restricted in Private and Tor modes in the documented design. |
| UI | Custom tabbed desktop experience | Lunex's own navigation and panel layout. |
| Performance | Near-Brave local benchmark result | Approximately **97.5%** of Brave's score in the reported comparison. |

---

## 01 / Browsing essentials

The everyday features matter too. A browser without the basics is just a very expensive window frame.

| Feature | What it does | Notes |
| :-- | :-- | :-- |
| Address bar | Open web addresses and initiate searches from one place. | Search behavior depends on selected provider. |
| Standard website navigation | Follow links, open pages, and move between sites. | Chromium-powered. |
| Back / forward | Return to previously visited pages in the current tab. | Standard navigation history. |
| Reload | Refresh the active page. | Useful when a site needs a second chance. |
| Multiple tabs | Keep several pages open in one window. | Custom Lunex tab strip. |
| Active-tab indicator | Identify the page currently in focus. | Part of the custom UI. |
| Tab switching | Move between open pages without reopening them. | — |
| Tab closing | Dismiss pages you no longer need. | — |
| Favicons | Identify sites visually in tabs and navigation. | Private-mode caching requires verification. |
| Page titles | Show recognizable page names in tabs. | — |
| Search engine selection | Change which search service receives queries. | Multiple providers are supported. |
| Browsing history | View previously visited sites in normal browsing. | **Verify in build:** full search, deletion, and persistence behavior. |
| Session restoration | Reopen tabs after an unexpected shutdown. | **Verify in build:** crash-recovery reliability was a known issue. |
| Fullscreen pages | Use websites and videos in fullscreen. | **Verify in build:** a tab-strip layout bug was previously reported after exiting YouTube fullscreen. |
| Desktop installation | Install Lunex as a Windows desktop app. | Setup `.exe` is the preferred distribution format; check current release assets. |

## 02 / Three browsing environments

| | **Normal** | **Private** | **Tor** |
| :-- | :-- | :-- | :-- |
| Primary purpose | Everyday browsing | Reduced local persistence | Tor-routed browsing |
| Session model | Standard profile | RAM-focused / nonpersistent design | Separate Tor environment |
| Browsing history | Normal history behavior | Not intended to persist | Not intended to persist; verify implementation |
| Network route | Ordinary connection | Ordinary connection | Tor network for supported traffic |
| Public IP hidden from websites | No | No | Typically via Tor exit relay, subject to routing correctness |
| Downloads | Standard behavior | Restricted in documented design | Restricted in documented design |
| Extension behavior | Supported extensions | Must be separately controlled | Must be separately controlled |
| Privacy guarantee | No anonymity claim | No anonymity claim | Not equivalent to official Tor Browser |

### Normal Mode

- **Persistent everyday profile:** Intended for ordinary browsing across launches.
- **Convenience-first behavior:** Standard navigation, history, and supported extensions.
- **Search flexibility:** Choose from multiple search providers.
- **Integrated tools:** Use Lunex's panels and navigation features without changing browsers.
- **Ordinary network connection:** Does not route traffic through Tor by default.

### Private Mode

- **RAM-focused session:** Temporary browser state is designed to live in nonpersistent memory-backed storage instead of a regular saved profile.
- **Separate session context:** Private activity should not share its cookies or website storage with Normal Mode.
- **Reduced history persistence:** Private pages are not intended to enter the normal browsing-history database.
- **Temporary cookies:** Session cookies are intended to be discarded when the private session ends.
- **Temporary site storage:** Local storage, IndexedDB, cache, and service workers must respect the private partition; **verify each storage type in build**.
- **Private session cleanup:** Closing the session should release its temporary state; **verify in build**.
- **Restricted downloads:** Designed to prevent persistent file downloads from private browsing.
- **Sensitive permission controls:** Camera, microphone, and location access are restricted by the documented privacy configuration.
- **No false invisibility promise:** Websites, internet providers, operating-system swap files, crash dumps, and external services may still retain information.

<details>
<summary><strong>Technical detail: what “RAM-only” does — and does not — mean</strong></summary>

A nonpersistent Electron session can avoid writing ordinary profile data to a persistent browser partition. That is different from proving that *every byte* stays in physical RAM. Operating-system paging, crash diagnostics, third-party integrations, and application logging can introduce other persistence paths. Lunex should describe this as a **RAM-focused, nonpersistent browser session** until a full storage and leak audit establishes stronger guarantees.

**Privacy review checklist:** cookies · cache · localStorage · IndexedDB · service workers · DNS behavior · thumbnails · favicons · autofill · clipboard · downloads · logs · crash reporting · extension storage · session recovery.

</details>

### Tor Mode

- **Built-in Tor integration:** Access Tor connectivity from within Lunex.
- **Dedicated browsing environment:** Separate mode rather than a normal tab with a new color.
- **Multi-relay routing:** The documented design uses a three-relay Tor circuit.
- **Exit-relay IP:** Destination websites generally see the Tor exit relay's public IP when traffic is correctly routed.
- **Mode separation:** Cookies, cache, and site data must not leak into Normal or Private Mode; **verify in build**.
- **Restricted downloads:** Downloads are disabled in the documented Tor-mode design.
- **Controlled permissions:** Sensitive browser permissions are intended to remain restricted.
- **No Tor Browser equivalence:** Tor connectivity alone does not provide the official Tor Browser's fingerprinting defenses or hardening.
- **Leak testing required:** DNS, WebRTC, proxy bypasses, extensions, and application requests must be checked before making anonymity claims.

---

## 03 / Tabs, sessions & navigation

- **Custom tab strip:** Tabs are presented through Lunex's own desktop interface.
- **Compact tab layout:** Designed to keep navigation organized without consuming excessive screen space.
- **Tab focus management:** Active tab is visually distinguished from background tabs.
- **Multiple-page workflow:** Keep browsing contexts open side by side in the same window.
- **Tab close and switching actions:** Basic tab lifecycle controls.
- **Session recovery design:** Attempts to restore pages after an unexpected exit; **reliability still needs confirmation**.
- **Fullscreen transitions:** Supports fullscreen content; **post-fullscreen layout fix needs confirmation**.
- **Tab drag-and-drop:** Listed as an improvement area; **verify in build** before advertising as complete.
- **Tab restoration boundaries:** Private and Tor sessions should not be written into normal persistent recovery files; **verify in build**.
- **Layout polish:** Soft shadows, spacing, and compact controls form part of the Lunex UI direction.

## 04 / Search, history & page data

- **Multiple search providers:** Search is not tied to one engine.
- **Address-bar search:** Use the main navigation field for queries.
- **Direct URL navigation:** Visit a website without first opening a search page.
- **Normal browsing history:** A dedicated history feature is part of the application.
- **History management:** Search, deletion, and clear-all behavior require current-build confirmation.
- **Session-aware data storage:** The architecture distinguishes ordinary browsing from nonpersistent contexts.
- **Cookie boundaries:** Site cookies should remain within their respective browsing environments.
- **Cache boundaries:** Temporary mode caches should not populate a normal profile.
- **Site storage boundaries:** Web storage and databases require mode-specific handling.
- **Search suggestion privacy:** Suggestions must not inadvertently persist or disclose private-mode queries; **verify in build**.

## 05 / Extensions & customization

- **Chromium extension support:** Lunex supports a subset of Chromium-compatible extensions.
- **Chrome Web Store integration:** Store-based extension workflows have been part of Lunex since earlier development releases.
- **Extension-powered workflows:** Supported extensions can add site features and productivity tools.
- **Compatibility limits:** Electron does not implement every Chrome extension API; not every extension will work.
- **Extension lifecycle:** Installing, enabling, disabling, removing, and updating should be tested separately; **verify current behavior**.
- **Mode-specific permissions:** Extensions should not automatically gain access to private or Tor sessions; **verify in build**.
- **Extension isolation:** Extension storage and permissions must not bypass browsing-mode boundaries.
- **Custom browser styling:** Lunex has its own visual language rather than using a stock Chromium UI.
- **Interface customization:** Appearance customization is part of the project; the exact set of user-selectable options varies by build.

## 06 / Built-in AI

- **Integrated AI side panel:** AI access is built into the browser layout.
- **Side-by-side workflow:** Keep a webpage visible while working in the assistant panel.
- **Compact panel footprint:** The previously documented panel occupies roughly 25–30% of the browser width.
- **Reduced app switching:** Use supported AI services without constantly moving to another browser tab.
- **External provider support:** Availability and data handling depend on the connected AI service.
- **Page context access:** **Verify in build** whether the assistant can read selected text, current-page content, or neither; do not assume automatic page access.
- **Privacy boundaries:** Private/Tor page contents must not be sent to an AI provider without an explicit, understood action; **verify in build**.

## 07 / Permissions, privacy & security controls

| Control | Purpose | Current documentation |
| :-- | :-- | :-- |
| Location permission | Restrict websites from reading location. | Restricted/disabled by documented defaults. |
| Camera permission | Prevent unsolicited camera access. | Restricted/disabled by documented defaults. |
| Microphone permission | Prevent unsolicited microphone access. | Restricted/disabled by documented defaults. |
| Download restrictions | Limit file persistence in sensitive modes. | Documented for Private and Tor. |
| Session separation | Keep site data out of other modes. | Architectural goal; audit required. |
| Navigation safety | Prevent unsafe navigation from privileged interfaces. | **Verify in build**. |
| External protocol handling | Control links that launch desktop applications. | **Verify in build**. |
| Pop-up handling | Control new windows and redirects. | **Verify in build**. |
| Certificate checks | Validate secure HTTPS connections. | Chromium foundation; app-level verification required. |
| IPC boundaries | Separate untrusted web content from desktop privileges. | **Verify in build**. |
| Sandboxing | Restrict renderer capabilities. | **Verify in build**. |
| Context isolation | Reduce privileged/untrusted code mixing. | **Verify in build**. |
| Dependency maintenance | Keep Chromium/Electron components updated. | Active development; versions must be checked. |

> [!IMPORTANT]
> **Privacy features are not a security certification.** Lunex is an independent browser project. The presence of Tor routing, private sessions, and permission controls does not prove complete anonymity, leak resistance, or protection against every attack.

## 08 / Interface & quality-of-life details

- **Independent UI:** A recognizable Lunex visual identity instead of a default Electron window design.
- **Clean navigation:** Browser controls are grouped around common actions.
- **Compact tabs:** Emphasis on readable tabs and a tidy top bar.
- **Subtle visual effects:** Shadows and spacing are intended to feel modern without overwhelming the page.
- **AI sidebar:** A tool panel integrated with the browsing workspace.
- **Extension entry points:** Supported extension tools are accessible through the browser interface.
- **Search selection:** Search preferences are available without changing browsers.
- **Distinct browsing modes:** Normal, Private, and Tor are selectable environments.
- **Download controls:** Download behavior is constrained by mode.
- **Desktop-first experience:** Designed for Windows desktop usage.
- **Installer distribution:** The project favors a standard `Setup.exe` rather than an MSI installer.
- **Additional widgets:** Compact browser widgets have been part of UI development; **verify which widgets ship**.
- **Weather integration:** Referenced in development notes; **verify availability and behavior**.

---

## 09 / Under the hood

| Layer | Technology / approach | Why it matters |
| :-- | :-- | :-- |
| Web rendering | **Chromium** | Modern HTML, CSS, JavaScript, and website compatibility. |
| JavaScript execution | **V8** via Chromium | Executes web application JavaScript. |
| Desktop integration | **Electron** in the documented 1.2.0 release | Connects Chromium-based web views with desktop application features. |
| Browser UI | **Custom Lunex application layer** | Tabs, modes, panels, and navigation are implemented by the project. |
| Private browsing | **Nonpersistent session design** | Reduces ordinary browser-profile writes. |
| Tor networking | **Tor relay connectivity** | Provides an alternative network route for supported traffic. |
| Extensions | **Supported Chromium extension APIs** | Adds functionality where Electron compatibility permits. |
| Native-code direction | **Rust migration / C++ fallback** | A development direction for maintainability and performance, **not yet verified as the shipped architecture**. |

### Why Chromium?

- Mature web standards support and broad site compatibility.
- V8 JavaScript engine and Chromium rendering infrastructure.
- Existing browser-engine optimizations and security updates.
- Hardware acceleration where available and correctly configured.
- No need to maintain a brand-new rendering engine. We have enough tabs open already.

### What about Rust?

Lunex's later development plan includes moving appropriate application components to **Rust**, with **C++** where needed. Rust can help with memory-safe native code and predictable ownership, but it does not automatically make Chromium rendering faster. **The current README identifies Electron as the shipped framework; do not label the complete browser “written in Rust” until the source tree and release binary confirm that migration.**

### Performance engineering areas

- **Main-process responsiveness:** Avoid blocking the desktop application event loop.
- **Renderer efficiency:** Reduce unnecessary interface redraws and layout work.
- **Background work:** Keep AI, widgets, and extension tasks from competing unnecessarily with active pages.
- **IPC efficiency:** Minimize redundant cross-process messaging.
- **Memory management:** Identify retained tabs, orphaned resources, and avoidable allocations.
- **GPU acceleration:** Use supported hardware acceleration without disabling safety checks.
- **Thread utilization:** Benefit from Chromium's multi-process and threaded architecture where applicable.
- **Startup optimization:** Reduce initialization and dependency overhead.
- **Version maintenance:** Evaluate compatible Chromium/Electron updates for performance and security.

These are **engineering areas and goals**, not a claim that every optimization is already implemented in the released binary.

## 10 / Performance: near Brave

**Reported local comparison:** Lunex scored approximately **2.5% below Brave** in a browser benchmark. This is a relative result from project testing, not an independently verified cross-browser ranking.

| Browser | Relative benchmark score | Interpretation |
| :-- | --: | :-- |
| **Brave** | **100.0** | Reference baseline. |
| **Lunex** | **97.5** | Approximately **97.5% of Brave's measured performance**. |
| **Firefox** | **Not measured** | Requires a test on the same machine and benchmark version. |

**Quick visual** — relative scores, Brave = 100:

```text
Brave    100.0  ████████████████████████████████████████
Lunex     97.5  ███████████████████████████████████████░
Firefox    —    No comparable measurement available
```

<details>
<summary><strong>Benchmark methodology & what the number means</strong></summary>

The 97.5 figure reflects the **user-reported ~2.5% gap**; it is not a new test performed for this document. Browser results depend on the benchmark version, operating system, CPU, background activity, extensions, power mode, and browser builds.

For a publishable result, record:

- Benchmark name and version (for example, Speedometer 3.1).
- Lunex, Brave, and Firefox version numbers.
- CPU, RAM, GPU, and operating system.
- Number of runs and median score for each browser.
- Identical test conditions and extension settings.
- Date of the measurement.

**Do not infer a Firefox score from the Brave result.** Different browser engines perform differently across workloads.

</details>

### What a 2.5% gap means

- Lunex is **close to Brave in the reported benchmark**.
- This is **not** proof that every website, startup, download, or memory workload is equally fast.
- A 2.5% score deficit requires roughly a **2.56% improvement in Lunex's score** to reach parity, assuming Brave's result stays unchanged.
- Startup time, RAM consumption, page responsiveness, and battery use should be tested separately.

---

## 11 / Feature status & verification

A transparent checklist is more useful than pretending every checkbox has been ticked.

| Feature group | Documented status | Before claiming full completion |
| :-- | :-- | :-- |
| Chromium browsing | Present in project documentation | Confirm bundled Chromium version. |
| Normal / Private / Tor | Described as existing modes | Verify all mode transitions. |
| RAM-focused private sessions | Described as implemented design | Audit persistent writes and cleanup. |
| Tor three-relay integration | Described in development history | Test actual proxy and DNS routing. |
| Multiple search engines | Described as existing | Confirm available providers. |
| AI sidebar | Described as existing | Confirm supported services and permissions. |
| Chrome Web Store integration | Described as existing | Test supported extensions and lifecycle. |
| Location / camera / mic controls | Described as restricted | Test each permission in each mode. |
| Private/Tor download restrictions | Described as existing | Test all download paths. |
| History controls | Under active refinement | Verify view, delete, and clear operations. |
| Crash recovery | Known reliability issue | Verify recovery after forced exits. |
| Fullscreen tab-strip layout | Known bug | Verify fixed layout after fullscreen exit. |
| Rust-based native rewrite | Planned / in progress in development discussions | Confirm actual shipped code and binaries. |
| Setup.exe release | Preferred release format | Confirm latest installer artifact. |
| Firefox performance comparison | Not available | Run matched benchmark. |

## 12 / Small details that matter

<details>
<summary><strong>Session data & cleanup</strong></summary>

- Cookies and per-site storage should follow the selected mode.
- Private-mode history should not become normal-mode history.
- Temporary cache should not silently populate persistent browser profiles.
- Session recovery must not accidentally save private URLs.
- Background services, extension storage, and diagnostics need the same boundaries as visible tabs.
- Closing a private session should release its temporary resources.
- All of the above need implementation-level verification; nonpersistent sessions are not a guarantee of zero operating-system traces.

</details>

<details>
<summary><strong>Website permissions & downloads</strong></summary>

- Camera, microphone, and location are sensitive capabilities with restrictive defaults.
- Download behavior differs by browsing mode.
- Normal browsing can use standard downloads.
- Private and Tor modes are designed to block downloads.
- Pop-ups, redirects, file access, and external protocols are separate security surfaces that should be audited.

</details>

<details>
<summary><strong>Browser compatibility & extensions</strong></summary>

- Chromium provides the underlying website rendering engine.
- Supported extensions can expand browser functionality.
- Chrome Web Store access does not imply 100% Chrome API compatibility.
- Extensions must be tested for compatibility and safe interaction with private browsing.
- Some websites may behave differently from Chrome or Brave because Lunex's application layer is independent.

</details>

<details>
<summary><strong>Performance beyond a benchmark</strong></summary>

- JavaScript benchmarks measure only part of the browsing experience.
- Tab switching and scrolling are important responsiveness indicators.
- Cold startup and warm startup should be measured separately.
- Background tabs and integrated panels can affect memory use.
- GPU acceleration and CPU scheduling depend on the platform and runtime.
- An honest benchmark includes repeat runs and test conditions, not just the highest score. Even if that one looks fantastic.

</details>

---

## Technical peek: quick answers

**Is Lunex just a Chromium skin?**  
No. It uses Chromium's web engine while implementing its own interface, browsing-mode integration, and application features. The documented desktop framework is Electron.

**Is Private Mode fully anonymous?**  
No. It is designed to reduce local persistence. It does not hide your IP address.

**Does Tor Mode equal Tor Browser?**  
No. Tor network connectivity does not automatically provide Tor Browser's anti-fingerprinting protections.

**Does Lunex support every Chrome extension?**  
No. Compatibility depends on the extension APIs supported by the Electron-based application.

**Is Lunex as fast as Brave?**  
**Very close in the reported local test:** approximately 97.5% of Brave's score. Other workloads may differ.

**Is Lunex faster than Firefox?**  
Not established. A matched Firefox benchmark is needed.

**Is Lunex written entirely in Rust?**  
Not confirmed. The documented release uses Chromium and Electron; Rust is part of the later migration plan.

**Where can I find the overview?**  
See [README.md](README.md) for the project introduction and this file for the feature-by-feature reference.

---

<sub>**Lunex** · Feature reference for the documented 1.2.0-era project. Feature availability and implementation details should be checked against the exact release before publishing as verified specifications. Chromium, Electron, Brave, Firefox, and Tor are names of their respective projects or owners; Lunex is independent.</sub>
