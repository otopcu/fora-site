---
description: Fora — Federation Orchestration and Runtime Architecture. A .NET product family for building, running and operating IEEE 1516-2025 (HLA 4) federations.
hide:
  - navigation
  - toc
---

<div class="fora-hero" markdown>
<div class="fora-hero__text" markdown>

# Fora

<p class="fora-hero__tagline">Federation Orchestration and Runtime Architecture</p>

A .NET product family for building, running and operating **IEEE 1516-2025 (HLA 4)** federations: a federate SDK, a
full-capability RTI server, and host tools to operate it — all speaking the standard HLA 4 Federate Protocol.

[Get started](#where-to-start){ .md-button .md-button--primary }
[Read the manuals](manuals/index.md){ .md-button }
[Browse packages](#packages){ .md-button }

<div class="fora-badges"><span>IEEE 1516-2025 / HLA 4</span><span>.NET 10</span><span>Federate Protocol</span><span>Apache-2.0</span></div>

</div>
<div class="fora-hero__logo"><img src="assets/images/fora-logo.png" alt="Fora logo"></div>
<div class="fora-hero__feedback-row"><a class="fora-hero__feedback" href="https://sites.google.com/view/okantopcu/contact" target="_blank" rel="noopener" title="Questions, issues or ideas? Get in touch."><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M20 2H4c-1.1 0-2 .9-2 2v18l4-4h14c1.1 0 2-.9 2-2V4c0-1.1-.9-2-2-2m0 14H5.17L4 17.17V4h16z"/></svg>Feedback</a><a class="fora-hero__feedback fora-hero__sponsor" href="https://github.com/sponsors/otopcu" target="_blank" rel="noopener" title="Fora is free. Support its development on GitHub Sponsors."><svg viewBox="0 0 24 24" aria-hidden="true"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.27 2 8.5 2 5.41 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.08C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.41 22 8.5c0 3.77-3.4 6.86-8.55 11.53L12 21.35z"/></svg>Sponsor</a></div>
</div>

<span id="user-manuals"></span>

## Where to start

| I want to | Start with |
| :--- | :--- |
| Run an RTI locally or open a terminal dashboard | [`Fora.Rti.Console` (`fora-console`)](manuals/console-user-manual.md#starting-console) |
| Build a .NET HLA federate | [`Fora.Client`](manuals/fora-client-programmers-manual.md#install) |
| Run a headless RTI server | [`Fora.Rti`](manuals/server-user-manual.md#1-quick-start) |
| Script health checks, logs or snapshots | [`Fora.Rti.Admin` (`fora-admin`)](manuals/admin-tool-user-manual.md#quick-start) |
| Build a custom RTI dashboard or management tool | [`Fora.Rti.Admin.Client`](manuals/admin-client-programmers-manual.md#install) |
| Record or analyze a federation run | [`Fora.Telemetry`](manuals/fora-telemetry/index.md) |

## Highlights

<div class="grid cards" markdown>

-   :material-layers-triple-outline:{ .lg .middle } **Built for HLA 4**

    ---

    Every HLA service group — federation, declaration, object, ownership, time and data distribution management,
    synchronization points, save/restore and MOM — over the IEEE 1516-2025 Federate Protocol.

-   :material-check-decagram:{ .lg .middle } **Verified with independent software**

    ---

    Pitch's open-source FedProClient, in Java and C++, runs unmodified against the Fora RTI over TCP, TLS,
    WebSocket and secure WebSocket. 19 findings were traced to the standard and fixed.

-   :material-server-network:{ .lg .middle } **Many federations, one server**

    ---

    Each federation keeps its own FOM modules, time management and saves; nothing crosses between them.

-   :material-connection:{ .lg .middle } **Resilient sessions**

    ---

    Federates survive dropped connections: the client can resume the session within its reconnect deadline, and retained messages are replayed.

-   :material-cloud-check-outline:{ .lg .middle } **Ready to host**

    ---

    Headless server with separate liveness and FP readiness probes, session diagnostics, TLS and HLA authorization.

-   :material-chart-timeline-variant:{ .lg .middle } **Research-friendly**

    ---

    Built-in telemetry for measuring encoding, routing and delivery costs across federates and the RTI.

</div>

## Packages

### Server

<div class="grid cards" markdown>

-   :material-server:{ .lg .middle } **Fora.Rti**

    ---

    Full-capability RTI implementing IEEE 1516-2025 (HLA 4), used by HLA federation development environments such
    as [SimGe](https://sites.google.com/view/okantopcu/simge). Headless server with Federate Protocol listeners,
    health and admin endpoints.

    [:octicons-arrow-right-24: NuGet](https://www.nuget.org/packages/Fora.Rti)

</div>

### Hosts

<div class="grid cards" markdown>

-   :material-monitor-dashboard:{ .lg .middle } **Fora.Rti.Console** · `fora-console`

    ---

    [![Fora.Rti.Console: Inventory tree, live logs, command line and status bar](assets/images/console-tui-thumb.webp){ .fora-card-shot loading=lazy }](manuals/console-user-manual.md#tui-layout)

    Interactive terminal dashboard. Runs the RTI in-process for local development, or attaches to a running server
    for live logs, federations, federates and sessions.

    [:octicons-arrow-right-24: NuGet](https://www.nuget.org/packages/Fora.Rti.Console)

-   :material-console:{ .lg .middle } **Fora.Rti.Admin** · `fora-admin`

    ---

    Automation-ready command line for remote administration, CI/CD health checks, snapshots and JSON status
    reports.

    [:octicons-arrow-right-24: NuGet](https://www.nuget.org/packages/Fora.Rti.Admin)

</div>

### SDKs

<div class="grid cards" markdown>

-   :material-code-braces:{ .lg .middle } **Fora.Client**

    ---

    The .NET SDK for HLA 4 federates: asynchronous API, callback dispatch and automatic session resume over TCP,
    TLS and WebSocket.

    [:octicons-arrow-right-24: NuGet](https://www.nuget.org/packages/Fora.Client)

-   :material-tools:{ .lg .middle } **Fora.Rti.Admin.Client**

    ---

    SDK for custom RTI management tools, dashboards and simulation control utilities.

    [:octicons-arrow-right-24: NuGet](https://www.nuget.org/packages/Fora.Rti.Admin.Client)

-   :material-chart-timeline-variant:{ .lg .middle } **Fora.Telemetry**

    ---

    Telemetry for performance research: event records, run manifests, `.fort` readers and projection helpers.

    [:octicons-arrow-right-24: NuGet](https://www.nuget.org/packages/Fora.Telemetry)

</div>

### Libraries

NuGet restores these libraries with the packages that depend on them. Reference one directly when your project needs its API.

| Library | Direct use |
| :--- | :--- |
| [`Fora.Abstractions`](https://www.nuget.org/packages/Fora.Abstractions) | Implement or mock the federate interfaces. |
| [`Fora.Core`](https://www.nuget.org/packages/Fora.Core) | Load FOM modules or reuse FP framing and sessions. |
| [`Fora.Encoding`](https://www.nuget.org/packages/Fora.Encoding) | Encode and decode HLA attribute and parameter values. |
| [`Fora.Protocol`](https://www.nuget.org/packages/Fora.Protocol) | Read or write FP Protobuf message payloads in tools and tests. |
| [`Fora.Rti.Admin.Abstractions`](https://www.nuget.org/packages/Fora.Rti.Admin.Abstractions) | Implement or mock the admin interfaces. |
| [`Fora.Rti.Core`](https://www.nuget.org/packages/Fora.Rti.Core) | Embed the RTI engine in a custom host or test harness. |

## Getting Started

Install the packages that match your role in the HLA workflow:

<pre><code class="language-powershell"># Build a federate
dotnet add package Fora.Client --version 20261123.0.0

# Run the RTI with a live dashboard
dotnet tool install -g Fora.Rti.Console --version 20261123.0.0

# Administer a running RTI
dotnet tool install -g Fora.Rti.Admin --version 20261123.0.0

# Host the RTI server
dotnet add package Fora.Rti --version 20261123.0.0
</code></pre>

Then connect a federate to the RTI (`fora-console` starts one on `localhost:15164`):

<pre><code class="language-csharp">await using var client = new ForaClient();
var ambassador = new MyFederateAmbassador();

await client.ConnectAsync("localhost:15164", ambassador);
await client.CreateFederationExecutionAsync("DemoFederation", "MyFom.xml");
await client.JoinFederationExecutionAsync("FederateA", "Example", "DemoFederation");
</code></pre>

The [Fora.Client Programmer's Manual](manuals/fora-client-programmers-manual.md) takes it from there.

## Solution Architecture

Fora is organized in four tiers; each builds only on the ones below it.

| Tier | Components |
| :--- | :--- |
| **Hosts** — run or operate an RTI | `Fora.Rti.Console` (`fora-console`), `Fora.Rti.Admin` (`fora-admin`) |
| **Server** — the RTI | `Fora.Rti.Server` (package `Fora.Rti`): Federate Protocol listeners, sessions, request dispatch, callbacks, health and admin endpoints · `Fora.Rti.Core`: the HLA state machine |
| **SDKs** — libraries for your applications | `Fora.Client` for federates, `Fora.Rti.Admin.Client` for management tools |
| **Foundation** — shared building blocks | `Fora.Abstractions` (HLA API contracts), `Fora.Core` (Federate Protocol sessions, FOM loading), `Fora.Encoding` (IEEE 1516.2-2025 data encoding), `Fora.Protocol` (message contracts), `Fora.Rti.Admin.Abstractions`, `Fora.Telemetry` |

## Technical Specifications

| Specification | Details |
| :--- | :--- |
| **Target framework** | .NET 10.0 |
| **Standard** | IEEE 1516-2025 (HLA 4) |
| **Protocol** | IEEE 1516-2025 Federate Protocol, with session resume and heartbeat |
| **Transports** | TCP, TLS, WebSocket, secure WebSocket |
| **Verified interoperability** | Pitch FedProClient (Java and C++), on all four transports |
| **Console UI** | Terminal.Gui, Spectre.Console |
| **Serialization** | Protocol Buffers |
| **Key dependencies** | `Google.Protobuf`, `Microsoft.Extensions.Logging.Abstractions` |

## License & Credits

**Author:** Okan Topcu · **License:** Apache-2.0 · **Copyright** © 2026

Fora is free. If it helps your work, you can [support its development](support.md) on GitHub Sponsors.

!!! note "Disclaimer"

    Fora is a free academic research toolbox provided "as is", without warranty or guaranteed support, for research
    and educational use only. Read the full [Disclaimer](disclaimer.md).
