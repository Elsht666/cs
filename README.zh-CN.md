<div align="center">

# 🎮 CS2 控制台指令速查

一键复制 · 12 个分类 · 中英双语 · 零依赖单文件

[English](README.md) · **简体中文**

</div>

纯静态的 **CS2（Counter-Strike 2）控制台指令速查页**。100+ 条常用指令按 12 个分类整理，点一下就能复制，粘进游戏控制台直接用。整个项目只有一个 `index.html`，无框架、无构建、无外部依赖。

## ✨ 功能特性

- 📋 **一键复制** — 每条指令右侧都有复制按钮，复制成功有视觉反馈
- 🗂 **12 个分类** — 从练习作弊、道具练习组合到宠物鸡仔，分类 Tab 切换
- 🧨 **道具练习组合** — 粘贴一次即配好穿墙飞行、无限弹药、金钱和 `buddha`；**F10** 键一键开关飞行，不用再回来找 `noclip`
- 🔗 **SteamID 转 `connect`** — 粘贴含 `[A:1:xxxx:xxxxx](xxxxxxxxxx)` 的文本（如 `status` 输出），自动生成 `connect` 指令
- 🌐 **中英双语** — 右上角「中文 / EN」切换，默认跟随浏览器语言，选择结果本地记忆
- 🎨 **拟态 UI** — Gemini 风格浅色拟态 + 粒子背景 + 液晶胶囊按钮
- 📱 **响应式** — 桌面与手机都能正常使用；过长指令以省略号截断，不会溢出遮挡分隔符
- 🧩 **零依赖** — 纯原生 HTML / CSS / JavaScript，单个文件即开即用

## 🗂 指令分类

| 分类 | 主要内容 |
| --- | --- |
| ⚡ 常用指令 | `status`、`bot_kick`、`mp_restartgame`、`sv_cheats`、`clear`、消音器模式 |
| 🔧 练习与作弊 | `sv_cheats 1`、`buddha 1;healme 100`、`noclip`、无限弹药、手雷轨迹、弹着点 |
| 🧨 道具练习组合 | 一键穿墙练习配置 + `bind F10 noclip`（F10 开关飞行；空格恢复跳跃、F1 解除绑定） |
| 🔪 改刀指令 | 各类刀具模型切换 |
| 🗺️ 地图切换 | 常用练习 / 竞技地图，含 `de_cbble`、`de_poseidon`、`de_debris`、`de_eldorado` |
| 🤖 机器人管理 | 添加、踢出、难度、冻结机器人 |
| 🎮 对局控制 | 重开对局、冻结时间、回合时长、加时、友伤、C4 时间、重生、`mp_spectators_max` |
| 💰 经济与物品 | 购买时间、随处购买、金钱上限、掉落设置 |
| 🌐 服务器与连接 | `status` 查看服务器与玩家信息、`disconnect` 断开连接 |
| 🖥️ 显示与界面 | `cl_draw_only_deathnotices` 只保留击杀提示（隐藏其余 HUD） |
| 📢 语音通讯 | 全局语音、死亡语音、`sv_voiceenable` 语音开关、屏蔽敌方语音 |
| ⚡ 其他实用指令 | `kill` 自杀、`clear` 清屏、`kick` 踢人 |
| 🐔 宠物鸡仔 | `cl_ent_scale` 改变鸡仔模型大小 |

> 指令会随游戏更新变化，个别指令可能在特定版本或服务器上失效。

**游戏内开启控制台**：`设置 → 游戏 → 启用开发者控制台 → 是`，游戏中按 `~` 呼出。

## 🔄 指令更新（2026-11）

对照从当前游戏版本提取的数据库逐一核对后，已替换 CS:GO 时代的失效指令：

| 旧指令（失效） | 替代指令 |
| --- | --- |
| `god` | `buddha 1`（配合 `healme 100` 消除红叉） |
| `voice_enable 1/0` | `sv_voiceenable 1/0` |
| `mp_allowspectators 1` | `mp_spectators_max 9` |

数据来源：`source2.wiki/Convars`（build 11228971）、`csbepro.com`（build 1.41.7.6）、`cs2.app`、`s2v.app/SchemaExplorer/cs2/convars`。页面底部过时的 VDC 维基链接已移除。

## ⌨️ 道具组合按键说明

组合指令把飞行绑定到 **F10**：粘贴一次后飞到投掷点位，按 F10 落地，再按 F10 继续飞，不用回来复制 `noclip`。组合里同时用 `bind space "+jump"` 把空格恢复为默认跳跃，并用 `unbind F1` 解除旧的 F1 绑定。若只想**取消某一个键的绑定**，用 `unbind F10`（只解 F10，其他键不变）；若取消全部练习键绑定，执行 `unbind F10; unbind F1; bind space "+jump"`。

若要清空**全部**按键绑定，用 `unbindall`——但注意它会同时清掉 WASD、跳跃、开火甚至 `~` 控制台键。推荐的安全写法是同一行接上 `binddefaults`：`unbindall; binddefaults`，清空后立刻恢复默认布局，控制台键也会回来。单独执行 `binddefaults` 则只恢复默认按键，灵敏度等其他设置保持不变。`exec config_default.cfg` 在 CS2 中无效，游戏并不自带这个文件。

## 🌐 中英切换机制

| 方式 | 说明 |
| --- | --- |
| URL 参数 | `?lang=en` 强制英文，`?lang=zh` 强制中文（便于分享给不同语言的玩家） |
| 右上角按钮 | 点「中文 / EN」，选择结果写入 `localStorage`（键名 `cs2_lang`） |
| 默认 | 未指定时跟随浏览器语言 `navigator.language` |

## ➕ 添加自己的指令

在对应分类的 `<div class="tab-content" id="...">` 里追加一段 `cmd-row code-grid`：

```html
<div class="cmd-row code-grid">
    <code class="cmd-code">sv_cheats 1</code>
    <span class="code-divider" aria-hidden="true"></span>
    <div class="cheat-info">
        <span class="cheat-name comment">开启作弊指令</span>
    </div>
    <span class="code-divider" aria-hidden="true"></span>
    <button class="copy-btn" data-cmd="sv_cheats 1">复制</button>
</div>
```

- `data-cmd` 才是真正被复制的内容，务必与 `<code>` 里的指令保持一致
- 想让英文模式下也显示英文注释，把中文注释原文加进页面脚本的 `DICT` 字典，例如 `"开启作弊指令": "Enable cheats"`
- 新增分类需要同时添加一个 `tab-btn` 和对应的 `tab-content`

## ⚠️ 注意事项

- 标注「仅本地 / 人机」的指令通常需要先执行 `sv_cheats 1`，在官方匹配中无效
- 在官方服务器使用作弊类指令可能触发 VAC 封禁，请自行判断风险
- 指令以当前 CS2 版本实测整理，游戏更新后可能失效
- 本项目与 Valve / Counter-Strike 官方无任何关联

## 📄 License

MIT — 随意使用、修改、分发。
