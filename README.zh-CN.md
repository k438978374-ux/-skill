# 微信小程序 Skill 说明

这是一个简短但分层的 Codex skill，用来在之后写微信小程序时快速调用官方框架、组件和 API 准则。

## 文件结构

- `wechat-mini-program/SKILL.md`：主入口。触发 skill 后先读它。
- `wechat-mini-program/references/code-rules.md`：代码支持、编译模型、生命周期、目录结构、分包、兼容性。
- `wechat-mini-program/references/components-and-tools.md`：内置组件、WeUI、组件化、插件、npm、云开发、开发者工具。
- `wechat-mini-program/references/wechat-info-apis.md`：微信信息调用，例如登录、openid、头像、昵称、手机号、地址、位置、订阅、分享、支付和隐私。
- `wechat-mini-program/references/api-map.md`：常见 `wx.*` API 能力地图。

## 使用方式

把 `wechat-mini-program` 文件夹放到你的 Codex skills 目录后，之后可以这样要求 Codex：

```text
用 wechat-mini-program skill 写一个微信小程序登录页，包含头像昵称授权和手机号绑定。
```

或者：

```text
用 wechat-mini-program skill 审查这个小程序页面，重点看 setData、生命周期、权限和 wx API 是否符合规范。
```

## 设计原则

这个 skill 没有把官方文档全文塞进去，而是压缩成“主入口 + 可选参考块”。这样用的时候只加载相关部分：写页面读代码规则，做 UI 读组件工具，调用微信用户信息读信息 API，需要全局查能力再读 API 地图。

官方文档会更新。涉及头像、昵称、手机号、地址、位置、支付、隐私、基础库版本等能力时，实施前仍应查当前微信官方文档确认最新限制。

官方入口：https://developers.weixin.qq.com/miniprogram/dev/framework/
