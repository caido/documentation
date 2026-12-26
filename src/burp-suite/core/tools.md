---
description: "Map Burp Suite Pro tools to Caido equivalents."
---

# Tools

Burp Suite Pro tools — Proxy, Repeater, Intruder, utilities, and related features — and their Caido equivalents.

## Available

### Command Palette

Burp provides a quick-access launcher for tools, settings, and actions via the keyboard.

Caido includes a native command palette opened with `Ctrl/Cmd+K`. It exposes navigation, plugin commands, and shortcuts rather than Burp's tool-centric launcher, but serves the same quick-access purpose.

#### Resources

- [Command Shortcuts](/app/reference/command_shortcuts.md)

### Search

Burp provides global search across its tools for requests, issues, and configuration.

Caido offers native **Search** with **HTTPQL** to query captured traffic across your project. Search replaces Burp's cross-tool search with a traffic-focused query language rather than a unified issue-and-config index.

#### Resources

- [Search](/app/quickstart/search.md)
- [HTTPQL](/app/reference/httpql.md)
- [Search Filtering](/app/guides/search_filtering.md)

### Context Menu

Burp offers right-click actions on requests, responses, and site map entries.

Caido provides native context menu actions on requests and responses in HTTP History, Replay, and related views. Available actions depend on the current view and installed plugins.

#### Resources

- [Context Menu Options](/app/reference/context_menu.md)

### Filter Settings

Burp applies shared filter configuration across its tables and views.

Caido offers native **Filters** that apply across traffic tables and can be combined with HTTPQL. Filters are view-scoped rather than a single global filter profile shared by every Burp tool.

#### Resources

- [Filters](/app/quickstart/filters.md)
- [Applying Filters](/app/guides/filters_applying.md)
- [Defining Filters](/app/guides/filters_defining.md)

### Proxy

Burp captures HTTP/S traffic through an intercepting proxy between your browser and target applications.

Caido offers native **Intercept** and **HTTP History** to handle proxied traffic capture. Intercept pauses traffic for review; HTTP History stores the full log. Together they cover Burp Proxy's core workflow without a separate Proxy tool tab.

#### Resources

- [Intercept](/app/quickstart/intercept.md)
- [HTTP History](/app/quickstart/http_history.md)
- [Intercepting Traffic](/app/guides/intercept_traffic.md)

### Proxy Intercept

Burp lets you pause, inspect, and modify individual requests and responses in flight.

Caido offers native **Intercept** to pause, inspect, and forward or drop individual requests and responses. Behavior matches Burp's intercept queue, integrated into Caido's main traffic workflow.

#### Resources

- [Intercept](/app/quickstart/intercept.md)
- [Intercepting Traffic](/app/guides/intercept_traffic.md)

### HTTP History

Burp maintains a persistent log of all proxied HTTP traffic with filtering and search.

Caido offers native **HTTP History** as the persistent traffic log. It supports filtering, search, and sending entries to Replay or Automate. It is the primary workspace for reviewing proxied HTTP traffic.

#### Resources

- [HTTP History](/app/quickstart/http_history.md)
- [Filtering HTTP History](/app/guides/http_history_filtering.md)

### WebSockets History

Burp captures and inspects WebSocket messages proxied through the proxy.

Caido offers native **WS History** to capture WebSocket frames proxied through the instance. It provides a dedicated view for WebSocket traffic separate from HTTP History.

#### Resources

- [WS History](/app/quickstart/ws_history.md)

### Match and Replace

Burp automatically modifies requests or responses matching defined rules as they pass through the proxy.

Caido offers native **Match & Replace** to apply rules to traffic in transit, similar to Burp's match-and-replace rules. Rules can target requests, responses, and specific scopes.

#### Resources

- [Match & Replace](/app/quickstart/match_replace.md)
- [Match & Replace Reference](/app/reference/match_replace.md)
- [Testing Match & Replace Rules](/app/guides/match_replace_testing.md)

### Repeater

Burp lets you manually modify and resend individual HTTP requests to observe response changes.

Caido offers native **Replay** to edit and resend individual requests. Replay is accessed from HTTP History and the context menu rather than a dedicated Repeater tab, but supports the same manual request manipulation workflow.

#### Resources

- [Replay](/app/quickstart/replay.md)
- [Resending Requests](/app/guides/replay_resending.md)
- [Sending Requests to Replay](/app/guides/replay_requests.md)

### Repeater Request Groups

Burp lets you group multiple requests and send them sequentially or in parallel for race condition testing.

Caido offers native **Replay Pipelines** to group multiple requests into a single run. Pipelines support **Sequential** execution, **Single Packet Attack** and **Last Byte Synchronization** for race condition testing.

#### Resources

- [**Using Replay Pipelines**](https://docs.caido.io/app/guides/replay_test_race_conditions.html)

### Intruder

Burp performs automated payload injection for fuzzing, brute-forcing, and enumeration attacks.

Caido offers native **Automate** for payload-based attacks. Automate supports wordlists, numeric ranges, multiple payload sets, and preprocessors — covering Burp Intruder's core fuzzing and brute-force workflows with a different UI model.

#### Resources

- [Automate](/app/quickstart/automate.md)
- [Sending Requests to Automate](/app/guides/automate_requests.md)
- [Sending Payloads from a Wordlist](/app/guides/automate_wordlists.md)

### Inspector

Burp provides a structured view of request and response components (headers, parameters, cookies).

Caido does not have a separate Inspector panel. Request and response components are edited inline in **Replay**, **HTTP History**, and **Automate** using built-in structured editors. Headers, parameters, and cookies are accessible without switching to a dedicated tool.

#### Resources

- [Replay](/app/quickstart/replay.md)
- [HTTP History](/app/quickstart/http_history.md)

### Message Editor

Burp lets you edit HTTP messages in raw and parsed form across its tools.

Caido builds native message editors into **Replay**, **Intercept**, and **Automate**. You can switch between structured and raw editing within each view rather than using a shared editor component across separate Burp tabs. The **Hex** community plugin adds hex view and edit modes in HTTP History and Replay.

#### Resources

- [Replay](/app/quickstart/replay.md)
- [Intercept](/app/quickstart/intercept.md)
- [Automate](/app/quickstart/automate.md)
- [Request and Response Modes](/app/guides/request_response_modes.md)
- [Hex](https://github.com/hahwul/Hex) (GitHub)

### Decoder

Burp encodes, decodes, and hashes data in common formats.

Caido offers native **Convert Workflows** to transform data between formats. The **Convert Tools** community plugin adds a Decoder-like toolbox for on-demand encoding, decoding, and format conversion. Unlike Burp's standalone Decoder tab, Caido combines workflow-driven conversion with optional plugin utilities.

#### Resources

- [Convert Workflows](/app/concepts/workflows_intro.md#convert-workflows)
- [Workflows](/app/quickstart/workflows.md)
- [Convert Tools](https://github.com/caido-community/convert-tools) (GitHub)

### Comparer

Burp compares requests, responses, and arbitrary data with word-level and byte-level diffing.

Caido offers the community **Compare** plugin to diff requests and responses. Caido does not ship a native Comparer tab; diffing is handled by a dedicated plugin.

#### Resources

- [Compare](https://github.com/caido-community/Compare) (GitHub)

### Sequencer

Sequencer analyzes the randomness of session tokens and CSRF tokens.

Caido offers the **Sequencer** community plugin to collect tokens from traffic and run statistical randomness tests, similar to Burp Sequencer. Install it from the Community Store in **Plugins**.

#### Resources

- [Sequencer](https://github.com/caido-community/sequencer) (GitHub)
- [Installing Plugins](/app/guides/plugins_installing.md)

### Collaborator

Burp includes an out-of-band interaction server for detecting blind SSRF, XXE, and similar vulnerabilities.

Caido includes a native **OOB** panel for Individual and Team subscriptions. Open **OOB** in the bottom bar, copy the hostname, and review DNS, HTTP, and other interactions in the project. Community plugins such as **QuickSSRF**, **OmniOAST**, and **SLCyber Tools** (Surf for SSRF) remain available when you need another provider.

#### Resources

- [OOB](/app/quickstart/oob.md)
- [Testing with Out-of-Band Interactions](/app/guides/oob_testing.md)
- [QuickSSRF](https://github.com/caido-community/quickssrf) (GitHub)
- [OmniOAST](https://github.com/hahwul/OmniOAST) (GitHub)
- [SLCyber Tools](https://github.com/caido-community/slcyber-tools) (GitHub)

### Logger

Burp captures and reviews traffic from all tools in a unified log.

Caido offers native **Search** that queries all captured traffic across the project, covering much of Burp Logger's review workflow. Caido also supports enhanced logging with custom fields through the **Cerebrum** plugin.

#### Resources

- [Search](/app/quickstart/search.md)
- [Search Filtering](/app/guides/search_filtering.md)
- [Cerebrum](https://github.com/DewSecOff/Caido-Plugin-Cerebrum) (GitHub)

### Organizer

Organizer stores and annotates interesting requests for later review.

Caido offers native **Findings** to track notable requests and issues. Findings serves a similar annotation and review purpose to Burp Organizer, tied to Caido's findings model rather than a separate request collection.

#### Resources

- [Findings](/app/quickstart/findings.md)

### Content Discovery

Burp brute-forces hidden directories and files on a web server.

Caido offers native **Automate** with wordlists to brute-force paths and files, and the **Crawler** community plugin for automated sitemap and endpoint discovery. Together they cover Burp's content discovery and crawl-driven enumeration workflows.

#### Resources

- [Automate](/app/quickstart/automate.md)
- [Sending Payloads from a Wordlist](/app/guides/automate_wordlists.md)
- [Crawler](https://github.com/caido-community/crawler) (GitHub)

### Generate CSRF PoC

Burp builds cross-site request forgery proof-of-concept HTML from captured requests.

Caido offers the **CSRF PoC Generator** community plugin to build CSRF proof-of-concept HTML from captured requests. Install it from the Community Store and generate PoCs from HTTP History or Replay.

#### Resources

- [CSRF PoC Generator](https://github.com/BugBountyzip/CaidoCSRF) (GitHub)

## Indirectly Available

### Dashboard

Burp provides a central hub that shows scan progress, issue summaries, and task status.

Caido does not have a single dashboard tab. Instead, traffic-centric views like HTTP History and Search are the default workspace, and some community plugins ship their own dashboard pages for scanning or authorization testing.

#### Resources

- [Plugins](/app/quickstart/plugins.md)
- [Scanner](https://github.com/caido-community/scanner) (GitHub)
- [Autorize](https://github.com/caido-community/autorize) (GitHub)

### Customizing Burp's Layout

Burp lets you rearrange tabs, split panes, and customize the UI layout.

Caido has a fixed application layout and does not support Burp-style tab rearrangement. For custom views, community plugins can add dedicated pages through the plugin SDK.

#### Resources

- [Creating a Page](https://developer.caido.io/guides/page.html) (developer docs)

### Engagement Tools

Burp bundles a suite of utilities for target analysis, content discovery, and PoC generation.

Caido does not bundle engagement utilities into a single tool suite. Equivalent workflows are spread across native features like **Sitemap** and **Automate**, plus purpose-built plugins such as **Exploit Generator**, **CSRF PoC Generator**, and **Crawler**.

#### Resources

- [Sitemap](/app/quickstart/sitemap.md)
- [Automate](/app/quickstart/automate.md)
- [Exploit Generator](https://github.com/stealthcopter/CaidoExploitGenerator) (GitHub)
- [CSRF PoC Generator](https://github.com/BugBountyzip/CaidoCSRF) (GitHub)
- [Crawler](https://github.com/caido-community/crawler) (GitHub)

### Target Analyzer

Target analyzer summarizes a target's technology stack, content types, and dynamic URLs.

Caido has no dedicated target analyzer. Caido lets you review technology hints in **HTTP History** responses, use passive workflows to flag stack indicators, and install plugins such as **JS Analyzer** or **RetireJS Scanner** for JavaScript and library analysis on captured traffic.

#### Resources

- [HTTP History](/app/quickstart/http_history.md)
- [Passive Workflows](/app/concepts/workflows_intro.md#passive-workflows)
- [JS Analyzer](https://github.com/caido-community/JS-Analyzer) (GitHub)
- [RetireJS Scanner](https://github.com/bensh/caido-retirejs) (GitHub)

### Manual Testing Simulator

The manual testing simulator simulates user interactions for manual testing scenarios.

Caido offers native **Replay** for manual request-level testing, or a **preconfigured browser** for browser-based interaction. The **PwnFox** plugin integrates multi-container browser profiles for parallel sessions. Caido does not ship a dedicated interaction simulator like Burp's manual testing simulator.

#### Resources

- [Replay](/app/quickstart/replay.md)
- [Using a Preconfigured Browser](/app/guides/preconfigured_browser.md)
- [PwnFox](https://github.com/caido-community/pwnfox) (GitHub)

### DOM Invader

Burp supports browser-based testing for DOM XSS, prototype pollution, and web message vulnerabilities.

Caido has no built-in DOM Invader equivalent. The **DOMLogger++** plugin pairs with a browser extension to monitor and debug JavaScript sinks using customizable rules — partial coverage for DOM-focused testing, not Burp's full in-browser attack surface.

#### Resources

- [Replay](/app/quickstart/replay.md)
- [Passive Workflows](/app/concepts/workflows_intro.md#passive-workflows)
- [DOMLogger++](https://github.com/kevin-mizu/domloggerpp-caido) (GitHub)

## Not Available

### Clickbandit

Clickbandit generates clickjacking proof-of-concept overlays against a target page.

Caido has no clickjacking PoC generator. Build PoCs manually with HTML iframes and verify framing protections by replaying requests and inspecting response headers.

#### Resources

- [Replay](/app/quickstart/replay.md)

### Infiltrator

Infiltrator modifies compiled class files to test deserialization and injection in Java applications.

Caido has no equivalent to Infiltrator's bytecode manipulation. Use external Java instrumentation tools for class-level testing and Caido's Replay for HTTP-level request manipulation.

#### Resources

- [Replay](/app/quickstart/replay.md)
