# Components And Tools

## Built-In Component Families

- View containers: `view`, `scroll-view`, `swiper`, `movable-area`, `cover-view`, `page-container`, `root-portal`, `match-media`, `share-element`.
- Basic content: `text`, `rich-text`, `icon`, `progress`.
- Forms: `button`, `form`, `input`, `textarea`, `checkbox`, `radio`, `picker`, `picker-view`, `slider`, `switch`, `label`, `editor`, keyboard/security input variants when supported.
- Navigation: `navigator`, page APIs, tabBar config.
- Media: `image`, `video`, `camera`, `live-player`, `live-pusher`, `audio` or audio context APIs where applicable.
- Map/location: `map` plus location APIs and permission text.
- Canvas: `canvas`, canvas context APIs, image export APIs.
- Open capability components: `open-data` where still supported, `web-view`, official open-type buttons, privacy/authorization-related components.
- Accessibility: prefer semantic component usage, visible labels, sufficient tap target size, keyboard/input safe handling, and meaningful loading/error states.

## Component Selection Rules

- Prefer built-in components for native performance and platform integration.
- Use `scroll-view` only when custom scroll behavior is required; normal page scroll is cheaper.
- Use `image` modes intentionally; manage placeholder, error fallback, lazy loading where useful, and CDN sizing.
- Use `button` `open-type` only for supported platform flows; always provide explicit fallback and error handling.
- Remember some native components have special layering or rendering behavior. Test overlays, modals, fixed bars, and animations on device.

## Custom Components

- Use custom components for reusable UI with clear `properties`, private `data`, and public `methods`.
- Emit events with `triggerEvent`; document event detail shape in code comments when non-obvious.
- Use slots for layout composition and `externalClasses` for controlled styling extension.
- Avoid reaching into parent/page state; pass data through properties and events.
- Use `observers` carefully. Avoid observer loops and expensive deep observation.
- For behavior reuse, use `behaviors` or plain JS modules when cleaner.

## WeUI And UI Libraries

- WeUI for Mini Program is the official WeChat-style component library. Use it for standard, familiar WeChat UI such as buttons, cells, dialogs, forms, loading, toast-like patterns, agreement/privacy surfaces, and feedback states.
- Keep WeUI usage consistent with platform interaction language; do not over-customize it until it stops feeling native.
- When importing third-party UI libraries, verify Mini Program compatibility, package size, tree shaking/build output, style isolation, base library support, and maintenance status.
- Prefer fewer dependencies. Native components plus a small set of WeUI components is usually safer than a large generic web UI kit.

## Framework And Rendering Options

- Standard Mini Program framework is enough for most apps.
- Skyline rendering engine and glass-easel component framework can improve modern rendering/component capabilities where supported, but require compatibility checks and device testing.
- Cross-platform frameworks such as Taro/uni-app/mpvue may be useful when one codebase targets multiple Mini Program/app/web platforms. Use them only when the cross-platform requirement is real; otherwise native Mini Program code is simpler and closer to official docs.

## Helpful Built-In Tools

- WeChat DevTools: project creation, compilation, simulator, preview QR code, upload, network panel, console, storage, performance tools, audit/check tools, cloud development panel, npm build, source maps, and real-device debugging.
- Mini Program npm: install supported npm packages, then run the DevTools npm build step.
- Cloud Development: database, cloud functions, cloud storage, cloud calls, login helpers, and admin-side trusted execution.
- Plugins: add official or third-party plugin capabilities through config; review plugin permissions, appid, version, package impact, and privacy effects.
- Workers: use for CPU-heavy logic that should not block the main logic layer, within Mini Program worker constraints.

## Practical UI Rules

- Design for WeChat navigation, safe areas, one-handed taps, slow networks, and permission denial.
- Use loading skeletons or clear loading states for API-driven screens.
- Keep pages small. Extract repeated cells/forms/cards/modals into components.
- Prefer native feedback APIs: `wx.showToast`, `wx.showLoading`, `wx.showModal`, `wx.showActionSheet`, and navigation bar APIs.

