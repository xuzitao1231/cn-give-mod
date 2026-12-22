# 中文指令（CN Give + AI）

一个适用于 **Minecraft 1.20.1 Forge** 的客户端模组：按 `T` 打开聊天框，直接用中文说话就能执行指令——给物品、传送、改时间天气、切换模式等。

- CurseForge：https://www.curseforge.com/minecraft/mc-mods/cn-give-ai
- GitHub：https://github.com/xuzitao1231/cn-give-mod
- 下载（1.1.3）：https://github.com/xuzitao1231/cn-give-mod/releases/download/v1.1.3/cn-give-mod-1.1.3-mc1.20.1-forge.jar

## 功能

- **中文给物品（本地规则，无需联网）**
  - `/给我一个钻石` → `/give @s minecraft:diamond 1`
  - `给我64个钻石`、`给我两组绿宝石`（“组”按 64 个计算，支持阿拉伯数字和中文数字）
  - `给Steve 3个面包`（给别人时填游戏内英文 ID，对方需在线）
  - 不写玩家名时默认给自己（`@s`）
  - 普通聊天不会被拦截，例如“给我讲个笑话”会照常发送
  - 以 `/` 开头但没听懂的指令，会在聊天栏给出中文提示
- **AI 理解任意中文指令**
  - 配置 AI Key 后，可以听懂任意中文指令（例如“现在是白天”“把我传送到 100 100 100”“下雨吧”“切成创造模式”等）
  - 生成的命令会先展示给你确认（可点击聊天栏的按钮，或按确认/取消键），确认后才执行
  - 高危命令即使开启了自动执行也会强制要求确认
  - 支持任何 OpenAI 兼容接口（DeepSeek、智谱 GLM、豆包方舟、OpenAI、本地 Ollama 等）
- **可扩展**
  - 物品中文名可在 `config/cngive/items.json` 里自行添加
  - AI 配置在 `config/cngive/ai.json`

## 客户端指令

| 指令 | 作用 |
|---|---|
| `/ai <你想做的事>` | 直接让 AI 理解并生成命令（例如 `/ai 现在是白天`） |
| `/cngive yes [id]` | 确认执行待确认的 AI 命令 |
| `/cngive no [id]` | 取消待确认的 AI 命令 |
| `/cngive key <Key>` | 保存 AI 的 API Key（仅保存在本机） |
| `/cngive auto on\|off` | 低风险命令是否自动执行（默认每条都确认） |
| `/cngive ai on\|off` | AI 翻译总开关 |

## 环境要求

- Minecraft **1.20.1**
- **Forge 47.x**（`loaderVersion [47,)`）
- **Java 17**
- 客户端模组（`side = CLIENT`）

## 安装方法

1. 为 Minecraft 1.20.1 安装 Forge 47.x（`forge-1.20.1-47.4.32-installer.jar` 或启动器自动安装）。
2. 把 `中文指令模组-AI版-1.1.3-MC1.20.1-Forge.jar` 放进游戏目录的 `mods` 文件夹。
3. 启动游戏进入存档，按 `T` 输入 `/给我一个钻石` 测试。

> **注意：** `/give` 等属于管理员指令，单人存档需要“允许作弊”（或对局域网开放并允许作弊），服务器里需要 OP 权限，否则服务器会拒绝执行。

## 配置 AI（可选）

首次运行会生成 `config/cngive/ai.json`：

```json
{
  "enabled": true,
  "baseUrl": "https://api.deepseek.com",
  "apiKey": "",
  "model": "deepseek-flash",
  "timeoutSeconds": 40,
  "requireConfirm": true,
  "autoSlashChinese": true
}
```

- 在游戏里输入 `/cngive key 你的Key` 即可保存（Key 仅保存在本机），或手动编辑 `ai.json` 后重启游戏。
- `baseUrl` / `model` 可换成任意 OpenAI 兼容服务（如智谱、豆包方舟、OpenAI、本地 Ollama）。
- `requireConfirm` 为 `true` 时每条 AI 命令都需要确认；`false` 时低风险命令自动执行，高危命令仍强制确认。

## 添加更多物品中文名

`config/cngive/items.json`：

```json
{
  "萤石": "minecraft:glowstone",
  "黑石块": "minecraft:blackstone",
  "我的模组红宝石": "mymod:ruby"
}
```

物品 ID 可在游戏内按 `F3 + H` 开启高级提示框后，把鼠标悬停在物品上查看。

## 许可证

MIT License，详见 [LICENSE](LICENSE)。