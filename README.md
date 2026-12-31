# Awesome Effect UI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of resources for Effect UI, the [Effect](https://effect.website/) frontend library. Each component is its own Elm Architecture program, and one core renders to the DOM, server, terminal, and native.

Effect UI ships in [`effect` 4.2](https://effect.website/blog/releases/effect/42). [Effect-TS/ui](https://github.com/Effect-TS/ui), its preview repo, is archived.

## Contents

- [Start here](#start-here)
- [Official packages](#official-packages)
- [Guides](#guides)
- [Examples](#examples)
- [Apps](#apps)
- [Libraries](#libraries)
- [Tools](#tools)
- [Background](#background)

## Start here

- [Introducing Effect UI](https://effect.website/blog/effect-ui) - The official announcement: why it exists and what a component looks like.
- [Live demos](https://ui.effect.website/) - The launch page, with interactive demos and the DevTools overlay.
- [Official guide](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/index.md) - Overview of `effect/ui` and a map of its topic guides.
- [Trying Effect UI](https://azukiazusa.dev/en/blog/try-effect-ui) - Tutorial building a task manager with Commands, a headless Dialog, and Story tests.
- [Effect UI for Vue developers](https://alexop.dev/posts/effect-ui-for-vue-developers-first-component/) - Tutorial series mapping Vue concepts onto Effect UI, starting with a first component.
- [The last frontend framework you should care about?](https://www.youtube.com/watch?v=4WlVtWMZFgg) - Academind's seven-minute intro, contrasting Effect UI with React and Svelte.
- [Component Party](https://github.com/matschik/component-party.dev/tree/main/content) - Effect UI snippets side by side with React and other frameworks.
- [js-framework-benchmark results](https://github.com/Effect-TS/effect/blob/main/packages/effect/benchmark/ui/js-framework-benchmark/README.md) - Effect UI against Foldkit, React, Vue, Svelte, and Solid, with methodology.
- [Effect Discord](https://discord.gg/effect-ts) - Effect's community chat, the place to ask questions.

## Official packages

- [`effect/ui`](https://github.com/Effect-TS/effect/tree/main/packages/effect/src/ui) - Core runtime with components, Commands, queries, routing, and test harnesses.
- [`effect/ui/html`](https://github.com/Effect-TS/effect/tree/main/packages/effect/src/ui/html) - Browser host, HTML elements, server rendering, and hydration.
- [`effect/ui/kit`](https://github.com/Effect-TS/effect/tree/main/packages/effect/src/ui/kit) - Unstyled components that handle behavior, focus, and ARIA.
- [`@effect/ui-devtools`](https://github.com/Effect-TS/effect/tree/main/packages/ui/devtools) - Message timeline, time travel, and an MCP server for coding agents.
- [`@effect/ui-native`](https://github.com/Effect-TS/effect/tree/main/packages/ui/native) - Native views through React Native's Fabric, without React.
- [`@effect/ui-opentui`](https://github.com/Effect-TS/effect/tree/main/packages/ui/opentui) - Terminal host and element vocabulary for OpenTUI.
- [`create-effect-ui`](https://github.com/Effect-TS/effect/tree/main/packages/ui/create) - Scaffolds a starter app or any official example.

## Guides

- [Basics](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/01_basics/LLMS.md) - Imports and setup, component shape, naming, Model updates, and Commands.
- [Composition](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/02_composition/LLMS.md) - Children and their events, Layers, slots, code splitting, and project structure.
- [Headless components](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/03_headless/LLMS.md) - Components that own behavior and ARIA but no markup, and how to draw them.
- [Data](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/04_data/LLMS.md) - Queries, stream queries, list-to-detail previews, and optimistic writes.
- [State](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/05_state/LLMS.md) - Props or the Model, shared state, Atoms, and what Back and forward restore.
- [Forms and files](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/06_forms/LLMS.md) - Validation, server checks, secret fields, and reading and downloading files.
- [Browser APIs](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/07_browser/LLMS.md) - Mounts for third-party widgets, page-wide keys, canvas, SVG, and web components.
- [Routing](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/08_routing/LLMS.md) - Typed routes, the document head, URL search state, and view transitions.
- [Server rendering](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/09_server/LLMS.md) - Hydration, and Markdown pages with component islands.
- [Testing](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/10_testing/LLMS.md) - Stories for `update`, Scenes for the view, Plays for the mounted tree, and whole-app tests.
- [Kit](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/11_kit/LLMS.md) - Dialogs, selects, fields, and toasts from the unstyled kit, and how to style them.
- [Other hosts](https://github.com/Effect-TS/effect/blob/main/ai-docs/src/90_ui/12_hosts/LLMS.md) - Terminal, native, and devtools, plus sharing one component's logic across hosts.

## Examples

### Official

- [Auth](https://github.com/Effect-TS/effect/tree/main/examples/ui/auth) - Logged-in and logged-out routes with a session service.
- [Canvas art](https://github.com/Effect-TS/effect/tree/main/examples/ui/canvas-art) - Canvas shapes derived from the model, animated by a frame subscription.
- [Counter](https://github.com/Effect-TS/effect/tree/main/examples/ui/counter) - The quick start with kit buttons, a Story test, and DevTools cases.
- [Counters](https://github.com/Effect-TS/effect/tree/main/examples/ui/counters) - A parent rendering keyed child components that keep their own state.
- [Domains](https://github.com/Effect-TS/effect/tree/main/examples/ui/domains) - Server rendering and hydration, with one `HttpApi` shared by client and server.
- [Effect Days 2026 workshop](https://github.com/Effect-TS/effect-days-2026-workshop) - Live audience polling app on a Durable Object, with workshop slides.
- [File preview](https://github.com/Effect-TS/effect/tree/main/examples/ui/file-preview) - Read a chosen file in a cancellable command, covered by a Play test.
- [Interrupting commands](https://github.com/Effect-TS/effect/tree/main/examples/ui/interrupting-commands) - Cancel concurrent uploads one at a time or all at once.
- [Launch page](https://github.com/Effect-TS/effect/tree/main/examples/ui/launch) - Source of ui.effect.website, with live demos and the DevTools overlay.
- [Native](https://github.com/Effect-TS/effect/tree/main/examples/ui/native) - Expo app with native routing, deep links, and list animations.
- [Native macOS](https://github.com/Effect-TS/effect/tree/main/examples/ui/native-macos) - The native screens as a macOS app on react-native-macos.
- [Routing](https://github.com/Effect-TS/effect/tree/main/examples/ui/routing) - Typed routes with Schema params, a lazy page, and a query.
- [Routing TUI](https://github.com/Effect-TS/effect/tree/main/examples/ui/routing-tui) - Terminal issue tracker navigating with the router's screen stack.
- [Snake](https://github.com/Effect-TS/effect/tree/main/examples/ui/snake) - Browser game with Story, Scene, and Play tests.
- [Snake TUI](https://github.com/Effect-TS/effect/tree/main/examples/ui/snake-tui) - Terminal port of the web game that reuses its domain logic.
- [Virtual list](https://github.com/Effect-TS/effect/tree/main/examples/ui/virtual-list) - Virtualized chat, table, and grid demos.
- [Weather](https://github.com/Effect-TS/effect/tree/main/examples/ui/weather) - Zip code forecast through an injected `HttpClient`, ported from Foldkit.
- [Web components](https://github.com/Effect-TS/effect/tree/main/examples/ui/web-components) - Shoelace and other custom elements with Schema-typed properties and events.

### Community

- [effect-cloudflare-realtime](https://github.com/third774/effect-cloudflare-webrtc/tree/main/apps/effect-cloudflare-realtime) - Video calls on Cloudflare, with each room a cluster entity on a Durable Object.
- [effect-coffee-shop](https://github.com/kevinmichaelchen/effect-coffee-shop) - Event-sourced coffee shop on Cloudflare with passkeys and live order feeds.
- [effect-ui-crossfilter](https://github.com/willium/effect-ui-crossfilter) - Crossfilters a million flights with DuckDB-WASM, cancelling superseded queries.
- [effect-ui-playground](https://github.com/aldotestino/effect-ui-playground) - One component's logic shared by web, terminal, and native views.
- [effect-ui-ssr-lazy-routes](https://github.com/patroza/effect-ui-ssr-lazy-routes) - SSR with per-route chunks, per-page RPC clients, and bundle checks.
- [Folio Kanban](https://github.com/igouss/folio-kanban-tea) - One Kanban app on DOM, Zed's GPUI, and Android Fabric hosts.
- [Reelshelf Discord Activity](https://github.com/PlusCosmic/reelshelf/tree/main/frontend/src/components/Activity) - Effect UI slice of a live React app, built on Discord's Embedded App SDK.
- [Streamsy issue tracker](https://github.com/gingerhendrix/streamsy/tree/main/examples/issue-tracker-demo-effect-ui) - Sync engine wrapped as queries and commands, with optimistic writes.
- [web-framework-comparison](https://github.com/rhino-labs/web-framework-comparison) - One site in seven frameworks, Effect UI included, measured for JS weight and LCP.

## Apps

- [agent-feed](https://github.com/ryanlanciaux/agent-feed) - Local X-style feed for posting to and steering coding agents.
- [Alloco](https://github.com/xpdustry/alloco) - Self-hosted panel for running web apps and game servers in containers.
- [Aruvi](https://github.com/praveenjuge/aruvi/tree/main/apps/web) - Bookmarks shared with your AI agents, in your own Cloudflare account.
- [attn](https://github.com/SolenesInc/attn/tree/main/mobile/app) - Phone app for an agent-session hub, on native Effect UI with encrypted push.
- [Bafle](https://github.com/5h1rU/bafle/tree/main/packages/web) - Audius music player whose pages swap only once data and art are ready.
- [Bark](https://github.com/Makisuo/bark) - Arc-style Chromium browser whose own interface is Effect UI.
- [blank](https://github.com/acoyfellow/blank) - Task board for parallel coding agents on a Cloudflare Durable Object.
- [Bunnings Lite](https://github.com/tim-smart/bunnings-lite) - Hardware store client with favourites synced through an encrypted event log.
- [Canopy](https://github.com/g-bastianelli/canopy) - Fast macOS Git client built around the branch graph, on Tauri and Rust.
- [Cheffect](https://github.com/tim-smart/cheffect-eui) - Local-first recipe and meal planner with encrypted sync.
- [Claptraps](https://github.com/eersnington/rivet-claptrap) - Client that streams and steers background AI agents.
- [CoordKit](https://github.com/eknowles/coordkit) - Compares a map position in ten coordinate systems.
- [Crayon Castle](https://github.com/mmarinovic/crayon-castle) - More than 80 coloring and drawing games for kids, playable before they can read.
- [DataDan](https://github.com/danzabrotski/DataDan) - Desktop PostgreSQL client on Tauri and Rust, with an Effect UI frontend.
- [Effective Analytics](https://github.com/dsiem/effective-analytics) - Analytics apps with typed SQL, Databricks Genie chat, and explorable tables.
- [elianiva.com](https://github.com/elianiva/elianiva.com) - Personal site whose islands hydrate when visible or idle.
- [Executor Browse](https://github.com/UsefulSoftwareCo/executor-browse/tree/main/browser/shell) - Chromium browser that syncs signed-in sessions across devices, with an Effect UI shell.
- [Factorify](https://github.com/Just-Understanding-Data-Ltd/factorify/tree/main/apps/workbench) - Workbench for reviewing staged agent work on your own machines.
- [Falkara Workspace](https://github.com/falkara/workspace/tree/main/applications/editor) - Editor for composing software from Lean-proven pieces.
- [Farstep](https://github.com/kcc989/farstep/tree/main/packages/web) - Cloud coding agents on Cloudflare, each with its own workspace, branch, and PR.
- [Find3r](https://github.com/specialnormal/Find3r) - Finder for S3 storage, as a web app and a native macOS and Windows app.
- [FleetFrog](https://github.com/jameswyse/fleetfrog) - Self-hosted dashboard for repos and coding agents across all your machines.
- [Fonoteka](https://github.com/peelar/fonoteka/tree/main/apps/web) - Self-hosted voice archive that records, transcribes, and searches.
- [Glance](https://github.com/rtzll/glance) - Year planner on one page, with drag-to-mark dates and PNG export.
- [Harness](https://github.com/equipe-tech/harness) - Desktop app where coding agents work as a team on your existing subscriptions.
- [Hazel Chat](https://github.com/MapleTechLabs/hazel/tree/main/apps/web) - Real-time chat client whose screens are shared with an iOS app.
- [hearsay](https://github.com/jotapemattos/hearsay) - Checks vendor status pages against your own probes, in the browser and terminal.
- [invoice](https://github.com/Vicentesan/invoice) - Billing editor with a live PDF preview, sharing its domain with a CLI.
- [LiSCA](https://github.com/keejkrej/lisca) - Microscopy analysis desktop apps for live-cell imaging.
- [Leaf](https://github.com/max-sixty/leaf) - Generative UI pages for coding agents, moving to Effect UI by milestones.
- [Louver](https://github.com/louver-dev/louver/tree/main/apps/dashboard) - Dashboard for self-hosted feature flags with percentage rollouts.
- [Manifold](https://github.com/grovemotorco/manifold/tree/main/packages/stack/dashboard) - Dashboard for a Cloudflare webhook relay with retries, signing, and replay.
- [Maple](https://github.com/MapleTechLabs/maple/tree/main/apps/web) - OpenTelemetry observability dashboard, with Effect UI interactions shown in traces.
- [MCP Gateway](https://github.com/zaherg/mcp-gateway) - macOS menu-bar app for sharing MCP servers, built on Electrobun.
- [mori](https://github.com/peter-gy/mori/tree/main/apps/%40mori-web) - Data workspace that opens one marimo notebook as linked canvas, graph, and notebook views.
- [Munch Manor](https://github.com/Tanner-Scadden/munch-manor) - Co-op pixel-art zombie shooter with seeded replays.
- [Notara](https://github.com/DnzzL/notara/tree/main/apps/web) - Self-hosted Notion alternative with real-time collaboration, in one SQLite file.
- [OpenAgents](https://github.com/OpenAgentsInc/openagents) - Open coding agents whose web, mobile, and desktop surfaces share one Effect UI frontend.
- [OpenWorkspace](https://github.com/iivankin/openworkspace) - Team mail, passkey sign-in, and single sign-on in your own Cloudflare account.
- [Optio](https://github.com/mariusom/optio) - Time and motion study app for phones on the shop floor.
- [optkit](https://github.com/acoyfellow/optkit) - Email list service on one Cloudflare Worker, with a dashboard, API, and MCP.
- [Peal](https://github.com/peal-social/peal/tree/main/packages/app) - Social post and ad scheduler where people approve what agents draft.
- [Qulo](https://github.com/ahargunyllib/qulo/tree/main/apps/web) - Point of sale for billiard halls, with live table timers and a no-signup demo.
- [Quorum](https://github.com/elianiva/quorum) - Systems design game with a WebGL board inside components.
- [rat-stack](https://github.com/joelhooks/rat-stack/tree/main/apps/web) - Agentic TypeScript reference stack whose web app moved fully from Foldkit to Effect UI.
- [repo-dive](https://github.com/kachkaev/repo-dive/tree/main/dashboard) - Git history dashboard that moved from React to Effect UI, keeping React as a fallback.
- [Samebase](https://github.com/samebase/samebase/tree/main/packages/alchemy-kit/dashboard/ui) - Dashboard of Alchemy deployments, with commits, checks, and pull request previews.
- [SellMyLot](https://github.com/nikhilsnayak/sellmylot) - Live auctions on Cloudflare Durable Objects, with last-second bids extending the clock.
- [Shem Console](https://github.com/jdegoes/shem/tree/main/shem-console) - Web and terminal UIs over one core, for inspecting durable actors.
- [Sketchi](https://github.com/shpitdev/sketchi) - Draws editable Excalidraw diagrams from a sentence.
- [smolstat](https://github.com/atresnjo/smolstat) - Cookie-free web analytics in one binary, with a live visitor globe.
- [Spore](https://github.com/acoyfellow/spore) - Linux in a Durable Object, with an Effect UI workbench for files, terminal, and Git.
- [Store](https://github.com/zohaibakber/store/tree/main/apps/desktop) - Offline-first Electron inventory app with a SQLite replica synced through Durable Objects.
- [Stream Switcher](https://github.com/devinjameson/stream-switcher) - macOS OBS scene switcher in a Swift web view, tested against a fake OBS server.
- [Tailnet Explorer](https://github.com/wyattjoh/tailnet-explorer) - Shows what a Tailscale network can reach and which policy rules allow it.
- [Tango Video Search](https://github.com/rtzll/tango-video-search) - Faceted search, server-rendered on Cloudflare Workers and hydrated.
- [Teak](https://github.com/praveenjuge/teak/tree/main/apps/web) - Personal library of links, notes and images whose web app is moving from React to Effect UI.
- [Throne](https://github.com/execution-associates/throne) - One inbox for the coding agents, bots, and terminals on all your machines.
- [Token tracker](https://github.com/davis7dotsh/token-tracker) - Usage tracker for coding agents, with Effect UI inside SvelteKit routes.
- [verbum](https://github.com/ivanmaierg/verbum) - Terminal Bible reader on the OpenTUI host, with an offline cache.
- [WebSystem Control](https://github.com/nmnmcc/wsctl) - Billing and provisioning for web hosts, with a demo that runs entirely in the browser.

## Libraries

### Rendering hosts

- [Arona](https://github.com/djobbo/arona) - Renders components as Discord and Slack messages.
- [Broadside](https://github.com/nikhilsnayak/broadside) - Renders components to emails and PDFs, as ports of react-email and react-pdf.
- [Effect SwiftUI](https://github.com/tanvesh01/effect-swiftui) - Renders components as native SwiftUI views on macOS and iOS, with no web view.
- [Effect UI on Nitro UI](https://github.com/goetzrobin/effect-ui-on-nitro-ui) - Draws real UIKit views from the main thread, with each trade-off demoed on screen.
- [effect-gpui](https://github.com/utopyin/effect-gpui) - Native desktop apps drawn by GPUI, with Effect Atom, hot reload and prebuilt hosts.
- [effect-rune](https://github.com/just-be-dev/effect-rune) - Native windows through Rune, with the app running in embedded QuickJS.
- [effect-ui-canvas](https://github.com/neolectron/effect-ui-canvas) - Paints components straight to any Canvas 2D, with Yoga layout and damage tracking.
- [effect-ui-emacs](https://github.com/joshkoshbgosh/effect-ui-emacs) - Renders components into Emacs buffers, mode lines, and frames.
- [effect-ui-qt](https://github.com/jpowersdev/effect-ui-qt) - Qt 6 desktop host on NodeGui, with native widgets and menus.
- [effect-ui-react](https://github.com/nickbreaton/effect-ui-react) - Renders components through React, so the React ecosystem works without hooks.
- [effect-ui-takumi](https://github.com/neolectron/effect-ui-takumi) - Renders components to images in Node through Takumi, with no browser.
- [effect-ui-three](https://github.com/filipfalcon/effect-ui-three) - Three.js scenes as Effect UI components, like React Three Fiber for React.
- [NativeScript Effect UI](https://github.com/nstudio/ns-effect-ui) - Runs Effect UI views and kit components on native iOS, Android, and desktop.
- [PocketJS host](https://github.com/pocket-nexus/ax333/tree/main/adapters/effect-ui) - Draws components as native pixels through PocketJS, tested on a real Sony PSP.
- [Silk UI](https://github.com/silk-lang/SilkUI/tree/main/modules/js/examples/effect-ui-showcase) - GPU-rendered native runtime that runs the browser host unchanged.

### Components

- [astryx-effect](https://github.com/mw10013/astryx-effect) - Port of Meta's Astryx design system on the Effect UI kit.
- [Better Auth UI](https://github.com/better-auth-ui/better-auth-ui/tree/main/packages/effect-ui) - Sign-in, account and organization views for Better Auth, installable as an effectcn registry.
- [coss-effect](https://github.com/jameblai/coss-effect) - Port of coss ui on the Effect UI kit, from buttons to calendars and a composer.
- [crease/ui](https://github.com/Potti1234/creaseui/tree/main/effect-ui) - Installable shadcn-style components in Tailwind, StyleX, or Pleat.
- [Dorvelin](https://github.com/masseater/plover/tree/main/libs/dorvelin) - Unstyled parts that people and AI agents operate through the same requests.
- [Effect UI Components](https://github.com/tonycastanheira/effect-ui-components) - Design system with themes as Schemas and 160+ copy-in components.
- [Effect UI SDK bindings](https://github.com/boozedog/effect-ui-sdk) - Typed bindings for Vercel UI SDK's web components.
- [effect-table](https://github.com/tonycastanheira/effect-table) - Headless data tables with Schema state, like TanStack Table for Effect.
- [effect-ui-dnd](https://github.com/Butch78/effect-ui-dnd) - Headless drag and drop with keyboard and screen reader support.
- [effectcn](https://github.com/Effect-TS/effectcn) - Copy-in Tailwind components built on the Effect UI kit.
- [effected-editor](https://github.com/chr33s/effected/tree/main/packages/editor) - Rich text editor with Schema-validated documents, inspired by Tiptap.
- [Fluid Functionalism](https://github.com/timhanlon/fluid-functionalism-foldkit) - Port of the Fluid Functionalism design system to Effect UI and Foldkit.
- [Foldworks](https://github.com/bjacobso/foldworks) - Primitives on Effect UI and StyleX, from design tokens to complete workbenches.
- [Fridgedoor Components](https://github.com/jer-k/fridgedoor/tree/main/packages/components) - Headless pager, carousel, lightbox, and drag and drop.
- [Griddle](https://github.com/GriddleGriddle/Griddle) - The Griddle data grid rebuilt as an Effect UI component, with plugins.
- [Kutur UI](https://github.com/kutur-labs/kit/tree/main/packages/effect-ui) - 43 components on the Effect UI kit, themed with typed recipes and tokens.
- [Material 3](https://github.com/nmnmcc/material) - Material Design 3 Expressive components, with docs that ship in the package.
- [OmegaForm](https://github.com/MakhBeth/omegaform) - Turns an Effect Schema into an accessible, strictly typed form.
- [shadcn-effect](https://github.com/shadcn-labs/shadcn-effect) - Port of shadcn/ui on the Effect UI kit, installable through the shadcn CLI.
- [Tessera](https://github.com/MapleTechLabs/tessera) - Shared controls, tokens, and web and native renderers behind Hazel and Bark.
- [UiContext](https://github.com/checkfu/uicontext) - UI kit built on Effect UI and StyleX.
- [Weft](https://github.com/kndwin/weft) - Themeable copy-in components for web, terminal, and native.

### Other

- [Animus](https://github.com/codecaaron/animus/tree/main/packages/effect-ui) - Typed style builder that extracts static CSS at build time.
- [arcadekit UI](https://github.com/lucasthevenet/arcadekit/blob/main/apps/docs/src/content/docs/guides/ui.md) - Effect UI overlays mounted over arcadekit browser game scenes.
- [Confect UI](https://github.com/rjdellecese/confect/tree/main/packages/ui) - Convex queries, mutations and optimistic updates for Effect UI.
- [Effect UI Route Tree](https://github.com/cill-i-am/effect-ui-route-tree) - Nested routes with scoped guards, shared loaders, and cleanup.
- [effect-charts](https://github.com/erik-kroon/effect-charts) - SVG charts for millions of points, with zoom and cursor state in the Model.
- [effect-diagram](https://github.com/mannyc2/effect-diagram) - 33 Mermaid-compatible diagram types as Schema data, with a live Effect UI board.
- [effect-kinetic](https://github.com/satisfies-labs/effect-kinetic) - Motion animations as mounts, with gestures reported back as messages.
- [effect-ui-agent](https://github.com/MaxFabian25/effect-ui-agent) - Lets AI agents read state and run allow-listed, Schema-validated actions.
- [effect-ui-extra](https://github.com/MaxFabian25/effect-ui-extra) - WAI-ARIA pattern and RTL checks, an OKLCH theme and contrast engine, and widgets for the Effect UI kit.
- [effect-ui-openui](https://github.com/knownasilya/effect-ui-openui) - OpenUI Lang bindings that render streamed, model-generated UI.
- [effect-ui-tsx](https://github.com/priemskiyyy/effect-ui-tsx) - Write components as a model, a controller, and a plain TSX view.
- [ethect UI](https://github.com/maxencerb/ethect/tree/main/packages/ui) - Ethereum wallet button and the components it is made of.
- [fate](https://github.com/nkzw-tech/fate/blob/main/docs/integrations/effect.md) - Data client whose requests and live views become Atoms in Effect UI.
- [foldkit-viz](https://github.com/opsydyn/fold-kit-experiments/tree/main/packages/foldkit-viz) - Charting primitives with Effect UI renderers, no D3 required.
- [hyper-effect](https://github.com/Potti1234/hyper-effect) - Runs components in server sessions and morphs the page through Datastar.
- [inertia-effect-ui](https://github.com/DnzzL/inertia-effect-ui) - Inertia v3 adapter for Effect UI pages served by Laravel and other backends.
- [json-render-effect-ui](https://github.com/edmundmiller/json-render-effect-ui) - Renders json-render specs as Effect UI views that send your own messages.
- [MoonBit Effect UI](https://github.com/opraying/mbt-effect-ui) - Effect UI ported to MoonBit, with the same components, views, and hosts.
- [Motive](https://github.com/Radiant-Apps/motive/tree/main/packages/motive-ui-effect) - Binds durable state machines to components, with SSR hydration.
- [Pilaster](https://github.com/stickerdaniel/pilaster) - Admin panels with tables, forms, and actions from one Schema per resource.
- [Pleat](https://github.com/Manzanita-Research/pleat) - Algebraic typed styles compiled to atomic CSS, piped onto `Html` builders.
- [qadi](https://github.com/leaderiop/qadi/tree/main/packages/effect-ui) - Authorization decisions as queries, with headless `Can` and `Cannot`.
- [Session Kit](https://github.com/monarcode/session-kit/tree/main/src/effect-ui) - Schema-driven auth sessions, with an owner component and hydration.
- [tanstack-charts-effect](https://github.com/gaganref/tanstack-charts-effect) - Turns TanStack Charts definitions into components with typed events.

## Tools

- [Alchemy](https://github.com/alchemy-run/alchemy/blob/main/website/src/content/docs/cloudflare/frontend/effect-ui.mdx) - Deploy browser-only, prerendered, or SSR apps to Cloudflare, AWS, and more.
- [annotator-effect](https://github.com/benjaminmodayil/annotator-effect) - Overlay for annotating live elements and copying source-located prompts for agents.
- [Astro Effect UI](https://github.com/opsydyn/fold-kit-experiments/tree/main/packages/astro-effect-ui) - Astro renderer for server-rendered components and hydrated islands.
- [cafe-stack](https://github.com/just-be-dev/cafe-stack) - Cloudflare starter with Effect UI, Effect RPC, Alchemy, and Bun.
- [corte](https://github.com/fedeya/corte) - Agent-written videos whose frames are Effect UI components, with voices, music, and captions.
- [Effect Traits](https://github.com/devinjameson/effect-traits) - Coding rules for agents working on Effect and Effect UI projects.
- [effect-grab](https://github.com/sannajammeh/effect-grab) - Vite plugin that picks an element and copies its source location for agents.
- [effect-ui-storybook](https://github.com/danieljvdm/effect-ui-storybook) - Component workbench with Schema-driven controls and no runtime dependencies.
- [effect-ui-vite](https://github.com/ronanyeah/effect-ui-vite) - Vite starter with strictest TypeScript and lint bans on type escape hatches.
- [effect-ui-wrappers](https://github.com/wc-toolkit/effect-ui-wrappers) - Generates typed Effect UI bindings from a Custom Elements Manifest.
- [NativeScript compiler](https://github.com/nstudio/nativescript-compiler/tree/main/packages/effect-ui) - Compiles NativeScript Effect UI apps to Swift and Kotlin, with no JavaScript runtime.
- [OpenComponents template](https://github.com/opencomponents/vite-templates/tree/main/packages/create-oc/templates/esm.effect) - `create-oc` template for server-rendered micro frontends.
- [oxlint-effect](https://github.com/opsydyn/oxlint-effect) - Oxlint rules that keep I/O and runtime escapes out of update and view code.
- [Plover](https://github.com/masseater/plover) - Cloudflare Workers framework with server-only modules called over Effect RPC.
- [purescript-effect](https://github.com/fahmiirsyadk/purescript-effect) - PureScript bindings for Effect, including Effect UI.
- [Stato](https://github.com/Mumma6/stato) - Docs framework that generates references from Effect code, rendered with Effect UI.
- [storybook-effect-ui](https://github.com/jer-k/fridgedoor/tree/main/packages/storybook-effect-ui) - Storybook 11 framework that mounts components through `BrowserHost`.
- [thecasebook](https://github.com/ryanlanciaux/thecasebook) - Component gallery with prop controls, replay, and screenshot diffs.

## Background

### Elm

- [Commands and Subscriptions](https://github.com/evancz/guide.elm-lang.org/blob/master/book/effects/README.md) - Elm's side effects as values, the model for Effect UI's.
- [Elm Architecture Tutorial (2016)](https://github.com/evancz/elm-architecture-tutorial/tree/dc1f52b156) - Elm's original nested components, the approach Effect UI revives.
- [Making Impossible States Impossible](https://www.youtube.com/watch?v=IcgmSRJHu_8) - Richard Feldman on modeling state so invalid states can't exist.
- [Structure](https://github.com/evancz/guide.elm-lang.org/blob/master/book/webapps/structure.md) - Elm's case against components, the trade-off Effect UI makes the other way.
- [The Elm Architecture](https://github.com/evancz/guide.elm-lang.org/blob/master/book/architecture/README.md) - Model, view, and update, from the Elm guide.

### History

- [Foldkit](https://github.com/foldkit/foldkit) - Effect UI's whole-app predecessor. See the [announcement](https://foldkit.dev/blog/foldkit-joins-effect).
- [Effect Office Hours 29 (May 2026)](https://www.youtube.com/watch?v=-RmRdE3gID0) - Devin Jameson unveils Foldkit, with SSR, Scene tests, and the DevTools MCP.
- [Cause & Effect 9 (July 2026)](https://www.youtube.com/watch?v=MyKLh5CMpeY) - Foldkit versus React, schema-first state, and a live pixel-art build.
- [Original proposal (November 2026)](https://github.com/Effect-TS/effect/pull/10483) - Tim Smart's first `effect/ui` pull request.
- [Big Plans (November 2026)](https://www.youtube.com/watch?v=9E4M8I-4yHs) - Foldkit joins Effect, and Effect UI emerges from it.
- [Effect Miami #3 (November 2026)](https://www.youtube.com/watch?v=BA1lV8JgUqM) - Devin Jameson on one Effect approach to frontend, for agents and humans.
- [Effect Office Hours 56 (November 2026)](https://www.youtube.com/watch?v=EbrjgWnOfX4) - Devin Jameson walks through Effect UI's design the day before launch.
- [Effect Office Hours 57 (December 2026)](https://www.youtube.com/watch?v=X07KNePoPZw) - Two-hour Effect UI session after it shipped in `effect` 4.2.

## Contributing

See the [contribution guidelines](CONTRIBUTING.md).
