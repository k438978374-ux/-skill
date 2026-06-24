---
name: wechat-mini-program
description: Use when building, modifying, or reviewing WeChat Mini Programs, including WXML, WXSS, JS, JSON config, App/Page/Component lifecycles, native components, WeUI, wx APIs, login, user profile, avatar, nickname, address, phone, location, permissions, networking, storage, payment, sharing, debugging, packaging, or compatibility.
---

# WeChat Mini Program

## Overview

Use this skill to write WeChat Mini Programs according to the official platform model: native Mini Program files, lifecycle-driven pages/components, built-in components, and `wx.*` APIs with explicit permission and privacy handling.

## Start Here

1. Identify the task area, then read only the matching reference file.
2. Prefer official Mini Program capabilities over web-only assumptions.
3. Verify API availability, privacy requirements, and base library compatibility before relying on a capability.
4. Build with WeChat DevTools in mind: compile, preview, real-device test, and inspect logs/network/storage.

## Reference Routing

- Read `references/code-rules.md` for supported file types, code model, compilation/runtime rules, lifecycle rules, package rules, and project structure.
- Read `references/components-and-tools.md` for built-in components, WeUI, custom components, plugins, npm, templates, WXS, Skyline/glass-easel, and DevTools workflow.
- Read `references/wechat-info-apis.md` for WeChat identity and sensitive user data: login, openid, avatar, nickname, phone, address, invoice title, location, privacy authorization, subscriptions, sharing, and payment.
- Read `references/api-map.md` for a compact `wx.*` API checklist by domain.

## Non-Negotiables

- Do not treat a Mini Program as a normal browser app. There is no arbitrary DOM, BOM, cookie, or browser-router model in ordinary Mini Program pages.
- Use `setData` for view state updates and keep payloads small; do not mutate data and expect WXML to update.
- Put app/page/component config in JSON and navigation/window/tab behavior in the right config layer.
- Prefer native components and `wx.*` APIs; use WeUI or custom components only when they fit Mini Program constraints.
- Ask for user-triggered consent where required. Never assume avatar, nickname, phone, address, or location can be silently read.
- Keep secret work on the server/cloud side. Do not put app secrets, payment secrets, or privileged calls in client code.
- Test on real devices for permissions, native components, login, payment, location, camera, Bluetooth, and performance-sensitive flows.

## Default Build Checklist

- Confirm required base library version and platform support.
- Create or edit the correct `.wxml`, `.wxss`, `.js`, and `.json` files.
- Use page/component lifecycle hooks for loading, visibility, cleanup, and refresh.
- Wire user actions through event bindings such as `bindtap`, `catchtap`, `bindinput`, and form events.
- Handle `success`, `fail`, and `complete` for async APIs; show clear loading/error/empty states.
- Add permission, privacy, and fallback flows before using sensitive WeChat/user capabilities.
- Run compilation, preview, simulator checks, and real-device checks when behavior depends on native platform APIs.
