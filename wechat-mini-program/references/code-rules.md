# Code Rules

## Supported Code Model

- Use native Mini Program files: `.wxml` for view structure, `.wxss` for styles, `.js` for logic, `.json` for config, `.wxs` for small view-layer helpers, and `.wxml` templates for reusable markup.
- Project-level `app.json` declares pages, window, tabBar, subpackages, permission text, plugins, workers, required background modes, and related global config.
- `app.js` defines `App({ ... })`; each page defines `Page({ ... })`; custom components define `Component({ ... })`.
- JavaScript runs in the Mini Program logic layer, not a normal browser window. Avoid DOM/BOM assumptions such as `document`, `window`, cookies, normal history routing, or direct element mutation.
- WXML is data binding plus directives: `{{ }}`, `wx:if`, `hidden`, `wx:for`, `wx:key`, `template`, `import`, `include`, event bindings, and component slots.
- WXSS is CSS-like but Mini Program scoped. Use `rpx`, local page/component styles, shared `app.wxss`, and platform-safe selectors. Avoid unsupported browser-only CSS features unless verified.
- Native npm is supported through Mini Program build tooling, but browser packages that rely on DOM, Node built-ins, or large bundles often fail or bloat packages.

## Compilation And Runtime Rules

- Treat the framework as two layers: view layer renders WXML/WXSS/components; logic layer runs JS and communicates by data/events.
- Update rendered state with `this.setData({ key: value })`; direct mutation of `this.data` is not enough for UI updates.
- Keep `setData` small and infrequent. Avoid huge arrays, deeply nested updates, high-frequency timers, and sending unused fields to the view.
- Use dot/bracket paths for targeted updates: `this.setData({ 'user.name': name, ['items[3].checked']: true })`.
- Put computed-heavy logic in JS before `setData`; use WXS only for lightweight view formatting/filtering.
- Use lifecycle hooks intentionally:
  - App: `onLaunch`, `onShow`, `onHide`, `onError`, `onPageNotFound`, `onUnhandledRejection`, `onThemeChange`.
  - Page: `onLoad`, `onShow`, `onReady`, `onHide`, `onUnload`, `onPullDownRefresh`, `onReachBottom`, `onShareAppMessage`, `onShareTimeline`, `onResize`, `onTabItemTap`.
  - Component: `lifetimes`, `pageLifetimes`, `observers`, `properties`, `data`, `methods`, `relations`, `externalClasses`, `options`.
- Clean up timers, intervals, observers, audio contexts, WebSocket listeners, BLE listeners, and event channels in hide/unload/detached hooks.

## Navigation And Structure

- Register every page in `app.json` or the relevant subpackage config.
- Use `wx.navigateTo` for stack push, `wx.redirectTo` for replacement, `wx.reLaunch` for reset, `wx.switchTab` for tab pages, and `wx.navigateBack` for popping.
- Pass simple route params in query strings; use `eventChannel`, storage, global state, or server data for larger payloads.
- Split large apps into subpackages; put first-screen-critical pages in the main package and lazy features in subpackages.
- Use independent subpackages only when they truly need independent startup.

## Data, Network, And Security

- Use `wx.request` for HTTPS calls. Configure legal request domains in the Mini Program admin console.
- Never put app secrets, payment keys, admin credentials, or privileged signatures in client code.
- Store durable lightweight data with `wx.setStorage` / `wx.getStorage`; do not store sensitive secrets unless encrypted and necessary.
- Prefer server/cloud functions for login exchange, payment signing, sensitive user data handling, and business authority checks.
- Handle offline, timeout, retry, duplicate submission, expired login state, and API version compatibility.

## Compatibility

- Check base library support before using newer APIs/components.
- Guard optional APIs with `wx.canIUse`.
- Use graceful degradation for Android/iOS differences, WeChat version differences, dark mode, safe area, keyboard behavior, and native component quirks.

