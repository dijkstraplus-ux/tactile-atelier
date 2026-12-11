# 质感工坊 · Tactile Atelier

一套基于 Mira 新版主题扩展点（`contributes.themes` 外观选择器直通 + `style` 受控质感参数）打造的双质感浅深色主题插件，零额外权限（Tier 1 纯外观）。

A dual-tactile light & dark theme plugin built for Mira's theme extension point (`contributes.themes` + controlled `style` tokens: `corners`, `depth`, `bubble`), requiring zero permissions.

## 包含主题 · Included Themes

本插件内置两套截然相反的质感语言，每套均配齐浅色与深色（无缝适配「跟随系统」）：

| 主题 | ID | 模式 | 质感参数 `style` | 主底色 `bg` | 边框 `chrome` | 主文字 `fg` | 强调色 `accent` |
|---|---|---|---|---|---|---|---|
| **印稿 · 宣白** | `tactile-atelier--draft-day` | `light` | `sharp` · `flat` · `square` | `#f7f4ed` | `#ece7dc` | `#1b1917` | `#c23b22` |
| **印稿 · 暗房** | `tactile-atelier--draft-night` | `dark` | `sharp` · `flat` · `square` | `#141312` | `#191816` | `#eeeae2` | `#ef6c52` |
| **柔石 · 晨陶** | `tactile-atelier--pebble-day` | `light` | `round` · `raised` · `round` | `#f8f7fc` | `#eae7f4` | `#1b1a29` | `#5046d6` |
| **柔石 · 暮蓝** | `tactile-atelier--pebble-night` | `dark` | `round` · `raised` · `round` | `#11111d` | `#161626` | `#eeedf8` | `#a29bff` |

### 两种质感对比

- **印稿（Draft）**：灵感来自瑞士建筑制图与活版印书，暖宣纸/炭黑暗房底色配国际朱红强调色；启用 `corners: "sharp"`（2/3/4/5px 锐利同心圆角阶梯）、`depth: "flat"`（零阴影、纯 1px 细线构筑层次）与 `bubble: "square"`（利落 3px 方形对话块）。
- **柔石（Pebble）**：灵感来自日光晨陶与暮夜丝绒，雪花石浅底/深邃靛蓝夜底配鸢尾蓝紫强调色；启用 `corners: "round"`（6/9/12/16px 温润大圆角）、`depth: "raised"`（深层接触+浮雕阴影，深色附顶边微光）与 `bubble: "round"`（20px 饱满柔和气泡）。

四套主题均配齐完整表面阶梯、交互层、聊天气泡底色、代码语法配色与终端 16 色 ANSI 调色板，全部 8 组核心文本对比度均通过 WCAG AA 校验。

## 适用版本与安装方式 · Install

- **版本要求**：Mira `v0.0.888-preview.3+` / `v0.0.888+`（完整支持 `contributes.themes` 外观选择器接入与 `style` 质感参数）。
- **从 Mira 插件市场安装**：在 **设置 › 插件 › Mira 插件 › 主题** 中搜索「质感工坊 / Tactile Atelier」并安装（审核通过后可见）。
- **手动添加**：在 **设置 › 插件 › Mira 插件 › 手动添加 › 从 Git 添加** 输入 `dijkstraplus-ux/tactile-atelier`（或从本地目录添加）。
- **使用方式**：安装并启用后，4 套主题直接出现在右下角外观面板与 **设置 › 外观与语言** 中（悬停标注「来自插件「质感工坊」」，随插件启停/卸载自动同步）。

## 许可证 · License

[MIT](LICENSE) © fulin
