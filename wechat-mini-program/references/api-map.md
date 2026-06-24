# API Map

Use this as a compact checklist, then verify exact signatures in the current official docs before implementation.

## App And Page

- App/page lifecycle: `App`, `Page`, `Component`, `getApp`, `getCurrentPages`.
- Routing: `wx.navigateTo`, `wx.redirectTo`, `wx.reLaunch`, `wx.switchTab`, `wx.navigateBack`.
- UI feedback: `wx.showToast`, `wx.showLoading`, `wx.hideLoading`, `wx.showModal`, `wx.showActionSheet`.
- Navigation bar: title, color, loading, menu button/safe area information where supported.
- Pull-down/reach-bottom/page scroll: page config and lifecycle hooks.

## Network And Data

- HTTP: `wx.request`, upload/download file APIs, request task abort/progress where supported.
- Realtime: WebSocket connect/send/close/message/error APIs.
- Storage: sync/async storage set/get/remove/clear/info APIs.
- File system: file manager, temp files, saved files, read/write/copy/remove APIs where supported.
- Cache/offline: combine storage, file system, and server cache headers deliberately.

## Account, Open Capability, And Commerce

- Login/session: `wx.login`, `wx.checkSession`.
- User data: profile/avatar/nickname/phone/address/location flows with user consent.
- Payment: `wx.requestPayment`.
- Sharing: share menu APIs plus page share handlers.
- Subscriptions: subscription message request APIs.
- Open channels/business features: use only when app category, plugin/config, and privacy rules allow them.

## Device And Platform

- System info: system/window/device/app/base library APIs.
- Clipboard, vibration, screen brightness, keep screen on.
- Network status: get/listen APIs.
- Keyboard: show/hide/listen APIs where supported.
- Sensors: accelerometer, compass, gyroscope, device motion.
- Location: current location, choose/open location, geocoder via server if needed.
- Media: choose/preview/save images/videos, camera, recorder, audio, video, live APIs.
- Canvas: canvas node/context, drawing, export image.
- Map: map context, markers, polyline, region events.
- Bluetooth/BLE, NFC, Wi-Fi, beacon, scan code, phone call, calendar/contact APIs where supported.

## Cloud And Backend

- Cloud init/call function/database/storage/open APIs when using WeChat Cloud Development.
- Keep trusted logic in cloud functions or server APIs.
- Use cloud/database rules and server authority checks; do not trust client-side checks alone.

## Permissions And Privacy

- Settings/authorization: `wx.getSetting`, `wx.authorize`, `wx.openSetting` where applicable.
- Privacy: configure declarations and request flows for sensitive personal information.
- Check support: `wx.canIUse`, base library version comparison, platform checks.

## Debugging APIs And Tools

- Console logging, DevTools network/storage/performance panels.
- Update manager for version updates.
- Error handling hooks: `onError`, `onUnhandledRejection`, request failures, API `fail` callbacks.
- Performance APIs and reporting where available.

