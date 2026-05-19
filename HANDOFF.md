# TradingView Charting Library Integration Examples — Handoff

This document captures, for each example in this repository, exactly how the TradingView Charting Library is wired into a host project: how the library files reach the runtime, where the chart container DOM element lives, how the widget is constructed, how the datafeed is supplied, and the framework-specific patterns required to keep it working (SSR avoidance, lifecycle cleanup, typing, etc.).

The Charting Library itself is **not** in this repo — every example provides a `copy_charting_library_files.sh` (or equivalent manual step for native mobile) that clones `https://github.com/tradingview/charting_library/` and drops the runtime files into a per-example location.

---

## Table of Contents

1. [Common Concepts](#common-concepts)
2. [Web — React family](#web--react-family)
   - [react-javascript](#react-javascript)
   - [react-typescript](#react-typescript)
   - [nextjs (Next 13+)](#nextjs-next-13)
   - [nextjs-javascript (Next ≤12 pattern)](#nextjs-javascript-next-12-pattern)
3. [Web — Vue family](#web--vue-family)
   - [vuejs (Vue 2)](#vuejs-vue-2)
   - [vuejs3 (Vue 3)](#vuejs3-vue-3)
   - [nuxtjs (Nuxt 2)](#nuxtjs-nuxt-2)
   - [nuxtjs3 (Nuxt 3)](#nuxtjs3-nuxt-3)
4. [Web — Other frameworks](#web--other-frameworks)
   - [angular](#angular)
   - [sveltekit](#sveltekit)
   - [solidjs-typescript](#solidjs-typescript)
5. [Server-rendered](#server-rendered)
   - [ruby-on-rails](#ruby-on-rails)
6. [Mobile](#mobile)
   - [android](#android)
   - [ios-swift](#ios-swift)
   - [react-native](#react-native)
7. [Cross-cutting summary tables](#cross-cutting-summary-tables)

---

## Common Concepts

The library is constructed everywhere with the same shape:

```js
new widget({
  symbol: 'AAPL',
  interval: 'D',
  container: <DOM node OR element id string>,
  datafeed: new Datafeeds.UDFCompatibleDatafeed('https://demo_feed.tradingview.com'),
  library_path: '/charting_library/',   // path varies by framework
  locale: getLanguageFromURL() || 'en',
  disabled_features: ['use_localstorage_for_settings'],
  enabled_features:  ['study_templates'],
  charts_storage_url: 'https://saveload.tradingview.com',
  charts_storage_api_version: '1.1',
  client_id: 'tradingview.com',
  user_id:   'public_user_id',
  fullscreen: false,
  autosize: true,
});
```

Two artifacts must be reachable at runtime:

| Artifact | Provided as | Notes |
| -------- | ----------- | ----- |
| `charting_library/` folder | ESM `widget` import (web) **or** loaded by `<script>` (mobile/Rails) | Drops in `window.TradingView` when used as a script |
| `datafeeds/udf/dist/bundle.js` | `<script>` tag → `window.Datafeeds.UDFCompatibleDatafeed` | Some web examples import the UDF source instead of using the bundle |

Every web example also adds the "Check API" demo button via `tvWidget.onChartReady → headerReady → createButton()` and tears down with `tvWidget.remove()` on unmount.

---

## Web — React family

### react-javascript

- **Stack**: CRA (`react-scripts` 5.0.1), React 19.0.0, plain JSX.
- **Entry → component path**: `src/index.js` → `src/App.jsx` → `src/components/TVChartContainer/index.jsx`.
- **Widget construction** (`src/components/TVChartContainer/index.jsx:49`):
  - Imported as `import { widget } from '../../charting_library'` (line 3).
  - All construction sits inside a single `useEffect` (lines 28–71) with **no dependency array** → runs every render. Cleanup at lines 68–70 calls `tvWidget.remove()`.
- **Container**: `useRef()` at line 12; div with `ref={chartContainerRef}` rendered at lines 74–78; passed in as `container: chartContainerRef.current`.
- **Datafeed**: `new window.Datafeeds.UDFCompatibleDatafeed(...)` (line 32). The bundle is loaded via `<script src="%PUBLIC_URL%/datafeeds/udf/dist/bundle.js">` in `public/index.html:5`.
- **Library files**: `copy_charting_library_files.sh` shallow-clones master and copies **both** `charting_library/` and `datafeeds/` into `public/`, **plus** `charting_library/` into `src/` (so the ESM `import { widget } from '../../charting_library'` resolves).
- **Notable gotcha**: Effect re-runs on every render because the dependency array is omitted. Acceptable for the demo but would need fixing in production.

### react-typescript

- **Stack**: CRA + TypeScript 5.7.3, React 19, same `react-scripts` 5.0.1.
- **Entry → component path**: `src/index.tsx` → `src/App.tsx` → `src/components/TVChartContainer/index.tsx`.
- **Widget construction** (`src/components/TVChartContainer/index.tsx:73`): identical config to react-javascript, but with full typing.
- **Typed imports** (lines 3–8): `widget`, `ChartingLibraryWidgetOptions`, `LanguageCode`, `ResolutionString` come from `../../charting_library` (the copied folder).
- **`ChartContainerProps` interface** (lines 11–26): every prop typed via index-access into `ChartingLibraryWidgetOptions`, so the demo stays in sync with library typings.
- **Container ref** (lines 35, 58): `useRef<HTMLDivElement>()`; container passed as `chartContainerRef.current`.
- **Datafeed**: `new (window as any).Datafeeds.UDFCompatibleDatafeed(...)` — `(window as any)` cast because the UDF bundle doesn't ship ambient types.
- **Library files / copy script**: identical pattern to react-javascript — files copied to **both** `public/` and `src/`.
- **Notable gotcha**: line 35 casts the ref to `MutableRefObject<HTMLInputElement>` (likely a copy/paste typo — DOM node is actually a `div`).

### nextjs (Next 13+)

- **Stack**: Next.js 15.1.6, React 19, TypeScript 5.7.3. Engine pinned to Node ≥22 (`package.json:6`). Dev server on port 3001.
- **Pages router** (still on Next's pages dir, but Next 15-compatible):
  - `pages/_app.tsx`, `pages/_document.tsx`, `pages/index.tsx`.
- **SSR handling** (`pages/index.tsx:24-28`): the `TVChartContainer` is loaded via `next/dynamic` with `ssr: false`. Without this, Next would try to render the chart on the server, where `window`/`Datafeeds` don't exist.
- **Datafeed bundle loading** (`pages/index.tsx:37-42`): uses Next's `<Script src="/static/datafeeds/udf/dist/bundle.js" strategy="lazyOnload" onReady={...} />`. State (`useState`) tracks readiness so the chart only mounts once `window.Datafeeds` is defined (line 44).
- **Widget construction** (`components/TVChartContainer/index.tsx:35`):
  - Inside `useEffect` with the props as dependencies (line 59) → re-initialises when props change.
  - Cleanup returns `() => tvWidget.remove()`.
- **Datafeed config** is richer here (lines 13–20):
  ```ts
  new (window as any).Datafeeds.UDFCompatibleDatafeed(
    "https://demo_feed.tradingview.com",
    undefined,
    { maxResponseLength: 1000, expectedOrder: "latestFirst" }
  )
  ```
- **Library files**: `copy_charting_library_files.sh` copies both `charting_library/` and `datafeeds/` into `public/static/` — that's why all runtime paths begin with `/static/`.
- **TypeScript imports** (line 3): `import type { ChartingLibraryWidgetOptions, IChartingLibraryWidget } from '@/public/static/charting_library'` — path alias `@/*` from `tsconfig.json`.

### nextjs-javascript (Next ≤12 pattern)

- **Stack**: Next.js 15.1.6, React 19, plain JS, no TypeScript. Dev server on port 3001.
- **Component style**: class component extending `React.PureComponent` (`components/TVChartContainer/index.jsx:11`) — kept this way to demonstrate the legacy lifecycle pattern.
- **SSR handling** (`pages/index.js:4-8`): `dynamic(() => import('../components/TVChartContainer'), { ssr: false })`.
- **Datafeeds bundle loading**: not the Next `<Script>` component — straight `<script>` tag inside `pages/_document.js:8`, i.e. injected into `<Head>`.
- **Widget construction** in `componentDidMount` (lines 34–74), `tvWidget.remove()` in `componentWillUnmount` (lines 76–81).
- **Container**: `React.createRef()` at constructor (line 31), `<div ref={this.ref} className={styles.TVChartContainer}>` at line 89.
- **`defaultProps`** (lines 12–24) sets the standard symbol/interval/library_path/storage block as static class props.
- **Library files**: same `copy_charting_library_files.sh` as the TS Next example — files land in `public/static/`.

---

## Web — Vue family

### vuejs (Vue 2)

- **Stack**: Vue 2.7.16 + Vite 5.3.5 (`@vitejs/plugin-vue2`). `"type": "module"`.
- **Component path**: `src/main.js` → `src/App.vue` → `src/components/TVChartContainer.vue`.
- **API style**: Options API.
- **Widget construction** (`src/components/TVChartContainer.vue:87-88`, inside `mounted()` lines 65–111):
  ```js
  const tvWidget = new widget(widgetOptions);
  this.tvWidget = tvWidget;
  ```
  Cleanup in `destroyed()` (lines 112–117) calls `this.tvWidget.remove()`.
- **Imports** (lines 6–7): `widget` and `UDFCompatibleDatafeed` are both ESM-imported directly from `../../public/charting_library` and `../../public/datafeeds/udf/src/udf-compatible-datafeed` — note the UDF *source*, not the prebuilt bundle.
- **Container**: template ref `<div class="TVChartContainer" ref="chartContainer" />` (line 2); resolved via `this.$refs.chartContainer` and passed as the DOM node.
- **Library files**: `copy_charting_library_files.sh` copies `charting_library/` and `datafeeds/` into `public/`.

### vuejs3 (Vue 3)

- **Stack**: Vue 3.4.35 + Vite 5.3.5 (`@vitejs/plugin-vue`).
- **API style**: Composition API with `<script setup>`.
- **Widget construction** (`src/components/TVChartContainer.vue:82`, inside `onMounted()` lines 63–105):
  - Local variable `chartWidget = new widget(widgetOptions)`.
  - `onUnmounted()` (lines 107–112) calls `chartWidget.remove()`.
- **Imports** (lines 3–4): same dual import — `widget` from `../../public/charting_library`, `UDFCompatibleDatafeed` from `../../public/datafeeds/udf/src/udf-compatible-datafeed`.
- **Container**: `const chartContainer = ref()` (line 60), `<div class="TVChartContainer" ref="chartContainer" />` at line 116; passed as `chartContainer.value` (line 68).
- **Props**: `defineProps({...})` covering symbol/interval/datafeedUrl/library_path/storage settings/etc. (lines 14–58).
- **Library files**: same copy script targeting `public/`.

**Vue 2 vs Vue 3 diff** is mostly syntactic (Options vs Composition / `mounted` vs `onMounted` / template ref via `$refs` vs `ref().value`). Both pass the actual DOM element as `container`.

### nuxtjs (Nuxt 2)

- **Stack**: Nuxt 2.18.1 (Vue 2.7.16 + webpack under the hood).
- **Pages auto-routing**: `pages/index.vue` is `/`.
- **Plugin pattern** (`plugins/TVChart.js`):
  ```js
  import { widget } from '~/static/charting_library'
  export default ({ app }, inject) => inject('TVChart', { Widget: widget })
  ```
  Registered in `nuxt.config.js` as `{ src: '~/plugins/TVChart.js', mode: 'client' }` so it never runs server-side.
- **Datafeed bundle**: injected via `head.script` in `nuxt.config.js:17` — `{ src: '/datafeeds/udf/dist/bundle.js' }`. Becomes `window.Datafeeds` in the browser only.
- **Component**: `components/TVChartContainer.vue` — Options API.
  - Container uses **string id**: `<div :id="containerId" class="TVChartContainer" />` with default `'tv_chart_container'`. This is the SSR-safety move: no DOM ref is read during render.
  - `mounted()` (lines 67–93) destructures the injected plugin (`const { $TVChart: { Widget } } = this`) and constructs `new Widget(widgetOptions)` with `container: this.containerId` and `datafeed: new window.Datafeeds.UDFCompatibleDatafeed(...)`.
- **Library files**: copied to `static/charting_library/` and `static/datafeeds/` (Nuxt 2 serves `static/` at root).

### nuxtjs3 (Nuxt 3)

- **Stack**: Nuxt 3.12.4 (Vue 3 + Vite). TypeScript config (`nuxt.config.ts`).
- **Root**: minimal `app.vue` — no `pages/` dir is needed for this demo.
- **Plugin** (`plugins/TVChart.js`):
  ```js
  import * as widget    from '@/public/charting_library/charting_library'
  import * as datafeeds from '@/public/datafeeds/udf/dist/bundle'
  export default defineNuxtPlugin(() => ({ provide: { widget, datafeeds } }))
  ```
  Registered as `{ src: '~/plugins/TVChart.js', mode: 'client' }` (`nuxt.config.ts:21`).
- **Datafeed bundle** also added as a head script (`nuxt.config.ts:18`): `{ src: '/datafeeds/udf/dist/bundle.js' }`. The component reads `window.Datafeeds` at mount time.
- **Component** (`components/TVChartContainer.vue`): Options API + string container id (same SSR-safe approach as Nuxt 2).
  - `mounted()` builds widgetOptions and runs `new TradingView.widget(widgetOptions)` at line 90.
  - `unmounted()` calls `.remove()`.
- **Library files**: copied to `public/charting_library/` and `public/datafeeds/` (Nuxt 3 uses `public/`, not `static/`).

**Nuxt 2 vs Nuxt 3 diff**: `static/` → `public/`, classic plugin injection → `defineNuxtPlugin` + `provide`, JS config → TS config. Both keep the chart strictly client-side via `mode: 'client'` plugins and container *ids* (not DOM refs) in templates.

---

## Web — Other frameworks

### angular

- **Stack**: Angular 18.1.2 (CLI). Node ≥18.20.3. TypeScript 5.5.4.
- **App composition**: `app.module.ts` declares `AppComponent`, `AppHeaderComponent`, `TvChartContainerComponent`; `app.component.html` is just `<app-header></app-header><app-tv-chart-container></app-tv-chart-container>`.
- **Chart component** (`src/app/tv-chart-container/tv-chart-container.component.ts`):
  - Typed imports from `'../../assets/charting_library'` (line 8) — Angular serves `src/assets/` at the app root.
  - All widget options are exposed as `@Input()` setters (lines 30–83) with private backing fields, defaults set on declaration.
  - `ngOnInit()` (lines 85–128) builds `widgetOptions` and runs `new widget(widgetOptions)` (line 110). `ngOnDestroy()` (lines 130–135) calls `_tvWidget.remove()`.
  - **Container is a string id** (`'tv_chart_container'`, line 27), matching the template `<div class="app-tv-chart-container" id="tv_chart_container"></div>`. Datafeed: `new (window as any).Datafeeds.UDFCompatibleDatafeed(this._datafeedUrl)`.
  - **`library_path` is `'/assets/charting_library/'`** — different from every other example because Angular CLI exposes `src/assets/` under `/assets/`.
- **Datafeeds bundle**: loaded in `src/index.html:9` — `<script src="/assets/datafeeds/udf/dist/bundle.js"></script>`.
- **angular.json** assets array (lines 25–28) includes `src/assets`, so the copied folders ship as static assets in `ng build`.
- **Library files**: `copy_charting_library_files.sh` copies both `charting_library/` and `datafeeds/` into **`src/assets/`** (not `public/` or `static/`). This is the one feature unique to Angular.

### sveltekit

- **Stack**: SvelteKit 2.5.18 + Svelte 4.2.18 + Vite 5.3.5, `adapter-auto`.
- **Routes**: `src/routes/+page.svelte` imports the chart component plus `version` (for the header) from `$lib/charting_library`.
- **Chart component** (`src/components/TVChartContainer.svelte`):
  - `import { widget } from "$lib/charting_library"` and `import { UDFCompatibleDatafeed } from "$lib/datafeeds/udf/src/udf-compatible-datafeed"` — pulled from `$lib` (which maps to `src/lib/`).
  - All construction inside `onMount(() => { ... })`.
  - **Container is a string id** (`"tv-chart-container"`); template at line 46: `<div id="tv-chart-container" />`. CSS sets its height (`100vh - 41px`).
  - Datafeed initialised with the same `{ maxResponseLength: 1000, expectedOrder: "latestFirst" }` extras as the Next 13 example.
- **SSR safety**: SvelteKit prerenders by default; `onMount` only ever runs in the browser, so it's safe. No `+page.ts` `ssr=false` toggle is needed because there's no top-level access to `window` outside `onMount`.
- **No script tag in `app.html`** — the UDF datafeed is imported as source, not via the prebuilt bundle.
- **Library files**: `copy_charting_library_files.sh` copies into **three** places:
  - `static/charting_library/` (for runtime asset serving)
  - `src/lib/charting_library/` (so the `$lib` ESM import resolves)
  - `src/lib/datafeeds/` (so the UDF source import resolves)
- **Notable gotcha**: the SvelteKit component is the **only** web example with no teardown — it never calls `tvWidget.remove()`. Fine for a single-page demo, but a leak risk if you re-mount this component (e.g. inside a route that's revisited with SvelteKit's client-side navigation).

### solidjs-typescript

- **Stack**: Solid.js 1.9.4 + Vite 6 + TypeScript 5.5.4. Plugin: `vite-plugin-solid`.
- **Entry**: `src/index.tsx` mounts `<App />`; `App.tsx` renders header (with `version()` from charting_library) plus `<TVChartContainer/>`.
- **Chart component** (`src/components/TVChartContainer/index.tsx`):
  - Typed imports from `'../../charting_library'` (lines 1–7) — i.e. files copied into `src/`.
  - `onMount` (lines 52–90) builds options and calls `tvWidget = new widget(widgetOptions)`. `onCleanup` (lines 92–94) calls `tvWidget?.remove()`.
  - **Container is the real DOM element**, captured via Solid's callback-ref pattern:
    ```tsx
    let chartContainerRef: HTMLDivElement;
    ...
    return <div ref={(v) => (chartContainerRef = v)} class={classes.TVChartContainer}/>
    ```
  - Datafeed: `new (window as any).Datafeeds.UDFCompatibleDatafeed(defaultProps.datafeedUrl)`.
- **Datafeeds bundle**: loaded by `<script src="/datafeeds/udf/dist/bundle.js"></script>` in `index.html:12` (the Vite root HTML).
- **Library files**: `copy_charting_library_files.sh` mirrors React-TS — copies `charting_library/` and `datafeeds/` into `public/`, plus `charting_library/` into `src/` for the typed ESM import. **Important quirk**: the script uses an `git@github.com:` SSH URL (`copy_charting_library_files.sh:9`) — needs SSH keys configured, unlike most other examples that use HTTPS.

---

## Server-rendered

### ruby-on-rails

- **Stack**: Rails 7.0.4.2 on Ruby 3.2.0. Asset pipeline: Sprockets + Importmap-rails (Importmap is included but not actually exercised by the demo). Puma 6, SQLite 1.6.
- **Routing**: `config/routes.rb:7` — `root "chart#index"`.
- **Controller**: `app/controllers/chart_controller.rb` is empty (`class ChartController < ApplicationController; end`); Rails autoresolves `index` → `app/views/chart/index.html.erb`.
- **View** (`app/views/chart/index.html.erb`): mostly logos and header, with the chart container at line 12:
  ```erb
  <div class="page-tv-chart-container" id="tv_chart_container"></div>
  ```
- **Layout** (`app/views/layouts/application.html.erb`): below `<%= yield %>` it loads three scripts in this order:
  1. `<script src="charting_library/charting_library.standalone.js">` (line 16)
  2. `<script src="datafeeds/udf/dist/bundle.js">` (line 17)
  3. `<%= javascript_include_tag "application" %>` (line 18)
- **Widget init**: `app/assets/javascripts/tv-chart-widget-init.js`. Compiled into `application.js` via Sprockets. Builds the standard widget config (`symbol: 'AAPL'`, `library_path: '/charting_library/'`, UDF datafeed, demo storage, locale-from-URL) inside an `initOnReady()` function bound to `DOMContentLoaded` at the bottom of the file. Adds the same "Check API" custom button.
- **Datafeed**: `new window.Datafeeds.UDFCompatibleDatafeed('https://demo_feed.tradingview.com')`.
- **Library files**: `copy_charting_library_files.sh` copies `charting_library/` and `datafeeds/` into **`public/`** (i.e. Rails public directory), so they're served as static assets at `/charting_library/` and `/datafeeds/`. Both are `.gitignore`d.
- **Where you'd hook a real backend**: the controller is the empty class; the JS in `tv-chart-widget-init.js` is where you'd swap the UDF URL for your own backend, or replace `UDFCompatibleDatafeed` with a custom JavaScript datafeed implementation.

---

## Mobile

### android

- **Stack**: Kotlin 2.2.21, Android Gradle Plugin 8.13.0, compileSdk/targetSdk 36, minSdk 21. Java 17 source compat. View Binding enabled.
- **UI**: single `MainActivity` with `activity_main.xml` = a full-screen `<WebView android:id="@+id/webview">`.
- **WebView config** (`app/src/main/java/com/tradingview/android/MainActivity.kt`):
  - Line 25: `webView.settings.javaScriptEnabled = true`.
  - Line 26: `allowFileAccessFromFileURLs = true` (needed because the library is loaded from `file://`).
  - Line 30: `textZoom = 100` — referenced TradingView issue #3267 (prevents font scaling distortion).
  - Custom `WebViewClient` (lines 36–59) waits for page load, then `evaluateJavascript(...)` subscribes to `tvWidget.chart().onIntervalChanged()` and bounces the value back through the JS bridge.
- **Bridge**: `JSApplicationBridge.kt`. Registered with `webView.addJavascriptInterface(jsBridge, "ApplicationBridge")` (line 34). Exposes `@JavascriptInterface fun onIntervalChanged(newInterval: String)` which shows a `Toast` — i.e. the demo shows interval changes inside the chart raising a native UI event.
- **Chart load**: line 77 — `webView.loadUrl("file:///android_asset/charting_library/index.html")`. The `index.html` lives inside the cloned library bundle itself.
- **Library files**: `copy_charting_library_files.sh` shallow-clones the entire `charting_library` repo into `app/src/main/assets/charting_library/` — full repo contents (including its own `index.html`) ship into the APK assets.

### ios-swift

- **Stack**: Plain Xcode project (`Example.xcodeproj`), Swift, WKWebView. No CocoaPods/SPM dependencies.
- **UI**: `ViewController.swift`:
  - Builds a `WKWebView` lazily (lines 14–37):
    - `configuration.preferences.setValue(true, forKey: "allowFileAccessFromFileURLs")` (KVC because there's no public API).
    - `configuration.preferences.isElementFullscreenEnabled = true` (lets the chart go fullscreen on a tap).
    - `scrollView.contentInsetAdjustmentBehavior = .never` so the chart hugs the safe area without weird offsets.
    - Sets `navigationDelegate`/`uiDelegate` to self; `isInspectable = true` for Safari Web Inspector.
  - Loads chart (lines 32–36):
    ```swift
    guard let url = Bundle.main.url(forResource: "index", withExtension: "html") else { return }
    webView.loadFileURL(url, allowingReadAccessTo: url)
    ```
  - Layout (`viewDidLayoutSubviews`, lines 39–49) manually sets the webview frame to respect `safeAreaInsets` on all sides.
  - `WKNavigationDelegate` (53–71): tradingview.com links are bounced out to Safari via `UIApplication.shared.open(...)`; same-origin navigation is allowed.
  - `WKUIDelegate` (75–87): handles `createWebViewWith` by routing the requested URL back through the existing webview.
- **Library files**: per `README.md` (lines 10–17), the user manually drags the library files into Xcode using "Create folder references" (not "Copy items into project") — required because the library contains files with identical names in different sub-folders, and Xcode would otherwise flatten them. There is **no** copy script in `ios-swift/` — this is the only example without one.

### react-native

- **Stack**: React Native 0.71.2, React 18.2.0, TypeScript. WebView via `react-native-webview ^11.26.1`. Android: AGP 7.3.1, compileSdk 33, minSdk 21. iOS: Hermes + Flipper enabled.
- **App** (`App.tsx`): a single component that wraps a `WebView`:
  ```tsx
  <WebView
    style={{flex: 1}}
    source={{uri}}
    allowFileAccessFromFileURLs={true}
    domStorageEnabled={true}
    allowFileAccess={true}
    allowUniversalAccessFromFileURLs={true}
    originWhitelist={['*']}
    onShouldStartLoadWithRequest={() => true}
  />
  ```
  Exports two specializations:
  - `AndroidApp` → `uri: 'file:///android_asset/index.html'`
  - `IOsApp`    → `uri: 'index.html'` (resolved against bundle root)
- **Registration** (`index.js`): `AppRegistry.registerComponent(appName, () => Platform.OS === 'android' ? AndroidApp : IOsApp)`.
- **Chart HTML**: `android/app/src/main/assets/index.html` contains the entire widget bootstrap inline — it pulls `charting_library/charting_library.standalone.js` and `datafeeds/udf/dist/bundle.js` (relative paths inside the assets folder), then constructs `new TradingView.widget({ fullscreen: true, symbol: 'AAPL', interval: '1D', container: 'tv_chart_container', datafeed: new Datafeeds.UDFCompatibleDatafeed(datafeedUrl), library_path: 'charting_library/', locale, disabled_features: ['use_localstorage_for_settings'], theme })`. The `dataUrl`, `lang`, and `theme` query params are read from `window.location.search`.
- **Library files**: README instructs you to copy the library files manually into `android/app/src/main/assets/` and into the iOS app bundle (Xcode "Add Files…" with folder references, same caveat as `ios-swift`). No `copy_charting_library_files.sh`.
- **JS↔Native bridge**: not implemented in this demo. The `react-native-webview` `onMessage`/`postMessage` and `injectedJavaScript` props are available if you need bidirectional communication (e.g. to replicate the Android-native interval bridge).

---

## Cross-cutting summary tables

### Where each example puts the library files

| Example | `charting_library/` | `datafeeds/` | Extra `charting_library/` for ESM import? |
| --- | --- | --- | --- |
| react-javascript | `public/` | `public/` | yes — `src/` |
| react-typescript | `public/` | `public/` | yes — `src/` |
| nextjs | `public/static/` | `public/static/` | no (imported by type only) |
| nextjs-javascript | `public/static/` | `public/static/` | no |
| vuejs | `public/` | `public/` | imported directly from `public/` |
| vuejs3 | `public/` | `public/` | imported directly from `public/` |
| nuxtjs | `static/` | `static/` | imported via plugin from `static/` |
| nuxtjs3 | `public/` | `public/` | imported via plugin from `public/` |
| angular | `src/assets/` | `src/assets/` | served at `/assets/charting_library/` |
| sveltekit | `static/` | `src/lib/datafeeds/` | yes — `src/lib/charting_library/` |
| solidjs-typescript | `public/` | `public/` | yes — `src/` |
| ruby-on-rails | `public/` | `public/` | n/a — script tag only |
| android | `app/src/main/assets/charting_library/` (entire repo) | (same) | n/a |
| ios-swift | Xcode bundle (folder reference) | (same) | n/a — no copy script |
| react-native | `android/app/src/main/assets/` + iOS bundle | (same) | n/a — no copy script |

### How the widget gets its `container`

| Example | Container shape |
| --- | --- |
| react-javascript / react-typescript / nextjs / nextjs-javascript | DOM ref (`useRef`/`createRef`) |
| vuejs / vuejs3 | DOM ref (`$refs` / `ref()`) |
| nuxtjs / nuxtjs3 | **String id** (SSR-safe) |
| angular | **String id** |
| sveltekit | **String id** |
| solidjs-typescript | DOM ref (Solid callback ref) |
| ruby-on-rails | `document.getElementById(...)` (string id in the markup) |
| mobile examples | `'tv_chart_container'` string id inside the HTML page running in the WebView |

### Where the UDF datafeed comes from

| Example | Source |
| --- | --- |
| react-* / nextjs-* / angular / solidjs-typescript / nuxtjs / nuxtjs3 / ruby-on-rails | Prebuilt `datafeeds/udf/dist/bundle.js` via `<script>` → `window.Datafeeds` |
| vuejs / vuejs3 / sveltekit | UDF **source** (`datafeeds/udf/src/udf-compatible-datafeed`) imported as ESM |
| android / ios-swift / react-native | Prebuilt bundle loaded by `<script>` inside the WebView's HTML |

### SSR / hydration handling

| Example | Approach |
| --- | --- |
| react-javascript / react-typescript | CSR-only; no concern |
| nextjs / nextjs-javascript | `next/dynamic(..., { ssr: false })` around the chart component |
| vuejs / vuejs3 | CSR-only with Vite |
| nuxtjs / nuxtjs3 | `mode: 'client'` plugin + string-id container so SSR HTML renders an empty `<div>` |
| angular | CSR by default with Angular CLI |
| sveltekit | All chart code inside `onMount` → only runs in the browser |
| solidjs-typescript | CSR-only with Vite |
| ruby-on-rails | The widget is initialised in a browser `DOMContentLoaded` handler in static JS |

### Engine/runtime requirements

| Example | Pinned in `package.json`? |
| --- | --- |
| nextjs | Node ≥22 |
| angular | Node ^18.20.3, npm ^10.2.3, pnpm ^9.3.0 |
| android | Java 17, Gradle (Kotlin DSL), AGP 8.13.0 |
| ios-swift | Xcode native, no package manager |
| react-native | RN 0.71.2 (Node + CocoaPods + Android SDK 33) |

---

## What's missing / where to extend

1. **No example replaces the demo datafeed with a custom JS datafeed**. The library exposes `IBasicDataFeed`/`IDatafeedChartApi`; if you need bring-your-own data, you'd subclass or implement that interface instead of `new UDFCompatibleDatafeed(...)`.
2. **Only the Android native example demonstrates the JS↔native bridge**. React Native and iOS Swift both have everything wired *to make* the bridge possible (`postMessage`/`WKScriptMessageHandler`) but no working example.
3. **No example shows `charts_storage_url` actually persisting**. Every demo points at TradingView's public `https://saveload.tradingview.com` with the same `client_id`/`user_id` — you'd swap those for your own service.
4. **None of the web examples ship the library types as a published `@types/...` package**. Each one imports types from the copied `charting_library/` folder (or casts via `(window as any)`), which is why `copy_charting_library_files.sh` exists and why every TS example needs the folder duplicated into `src/`.
5. **iOS Swift and React Native have no `copy_charting_library_files.sh`** — adding one would require either a build phase script or a pre-install hook to keep them in sync with the other examples.
