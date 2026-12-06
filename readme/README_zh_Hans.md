# HappyHorse by Ace Data Cloud：OpenCode 原生插件

## 直连 HappyHorse

这个插件已停止维护。OpenCode 可以直接连接持续维护的 HappyHorse MCP，地址为 `https://happyhorse.mcp.acedata.cloud/mcp`。从 [Ace 应用页面](https://platform.acedata.cloud/console/applications) 获取应用 Key，在启动 OpenCode 的环境中设置 `ACEDATACLOUD_API_KEY`。

**OpenCode 2.x** 在项目目录运行以下命令，再打开新会话。

```sh
opencode mcp add happyhorse --url https://happyhorse.mcp.acedata.cloud/mcp --header 'Authorization=Bearer {env:ACEDATACLOUD_API_KEY}'
```

**OpenCode 1.x** 将以下条目合并到项目的 `opencode.json`，再运行 `opencode mcp list`。

```json
{
  "mcp": {
    "happyhorse": {
      "type": "remote",
      "url": "https://happyhorse.mcp.acedata.cloud/mcp",
      "oauth": false,
      "headers": {
        "Authorization": "Bearer {env:ACEDATACLOUD_API_KEY}"
      }
    }
  }
}
```

确认直连成功后，2.x 用户可以用 `opencode plugin remove` 移除原先安装的插件。已有生成任务可用 `happyhorse_get_task` 查询，在 `task_id` 中传入原任务 ID。[工具清单](https://happyhorse.mcp.acedata.cloud/.well-known/mcp/server-card.json) · [旧版插件](https://github.com/AceDataCloud/HappyHorseOpenCode/releases/tag/v0.1.0)

## 旧版插件使用说明

适用于 **OpenCode 2.0.26+**：原生 `/connect` 凭据、托管 MCP、同任务查询 Skill。
复用 [HappyHorseMCP](https://github.com/AceDataCloud/HappyHorseMCP)，不复制 API、Schema 或计费实现。
这是 Ace 提供的独立集成，不是 HappyHorse / OpenCode 官方产品。[English](../README.md)。

## 1. 安装已合并插件

要求 **OpenCode 2.0.26+**，先 `opencode --version` 核对。OpenCode 1 的插件API不同。
[官方插件管理器](https://opencode.ai/v2/docs/plugins/)。

实现已进入 `main`，可通过官方Git包机制安装：

```bash
opencode plugin add github:AceDataCloud/HappyHorseOpenCode
```

需要固定版本时使用 **v0.1.0** Git版本：

```bash
opencode plugin add 'github:AceDataCloud/HappyHorseOpenCode#v0.1.0'
```

HTTPS快捷地址受本机网络影响时，可沿用已有GitHub SSH访问：

```bash
opencode plugin add 'git+ssh://git@github.com/AceDataCloud/HappyHorseOpenCode.git#v0.1.0'
```

[发行说明与源码归档](https://github.com/AceDataCloud/HappyHorseOpenCode/releases/tag/v0.1.0)。
Git版本与npm发布分开记，本文不宣称npm已发布；[官方社区目录投稿](https://github.com/anomalyco/opencode/pull/56666)已关闭，未合并。
此前装过候选分支时先用 `opencode plugin remove` 移除原完整目标，再装正式目标，只保留一份。
安装添加 **HappyHorse by Ace Data Cloud** 的原生Key/env入口、固定托管MCP与任务Skill，不替你选择聊天模型，也不自动授权生成。

## 2. 注册登录与API Token

打开 [Ace Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=opencode_happyhorse_zh_key)，
找到 **General application（通用应用）**。
检查 HappyHorse 权限、余额与 [当前价](https://platform.acedata.cloud/models?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=opencode_happyhorse_zh_pricing)。
复制 API Key，或 **Manage Keys → Create** 单独创建 `OpenCode HappyHorse`。

![复制Key或进入管理，Ace账号真实截图](../assets/get-api-key-en.png)

核对过期时间和用量限制。若启用 Allowed APIs，基本流程需 `/happyhorse/videos`、`/happyhorse/tasks`，进阶工具可能需其他API。

![创建独立Key，真实凭据已遮挡](../assets/create-api-key-en.png)

图片来自作者自有 SunoDify 固定commit `8d3d03570e73324220f111f7fe343da0792a8071`，2026-10-18复用；这是Ace账号图，不是OpenCode。
图中名称Dify tutorial仅为原示例，这里填OpenCode HappyHorse。复制纯Token，不加Bearer、空格、引号；platform-管理Token不能替代应用Key。不保证赠送额度。

## 3. OpenCode里粘贴

reload后 `/connect` → **HappyHorse by Ace Data Cloud → Ace Data Cloud API Token — HappyHorse**，粘贴原始Token。
由OpenCode保存，插件只在内存中向固定服务地址使用；不写项目或提示词。未连Key时MCP关闭，`/mcp`检查状态。
环境变量为 `ACEDATACLOUD_HAPPYHORSE_API_TOKEN`，必须传给服务进程。旧后台不会继承另一个shell变量，首次可 `opencode --standalone`。

![OpenCode官方终端原图参考，非本插件或Ace调用](../assets/opencode-original-1.png)

2026-10-17收集，拍摄日期/版本未知；仅真实宿主参考。原生弹窗截图待协调串行拍摄，不制作假图。详见[SOURCES](../docs/SOURCES.md)。

## 4. 首用与同任务终态

先只看工具Schema或模型信息，**不生成媒体**。聊天模型对话本身仍可能收费。
明确批准当前价格/预算后，`happyhorse_generate_video`只提交一次并保留task_id；后续 `happyhorse_get_task` 用同一 `task_id` 查询，直到确认成功及最终媒体链接。
pending/processing不代表失败，预览URL不算完成；不要再生成来轮询，不自动收费重试，不加fallback。
归一状态由现有MCP处理，以当前返回为准。

401/403查Token/权限/有效期/限制/余额；429/5xx/超时先查原task，不向支持人员发Key。用户已有同名MCP优先，插件不覆盖。
聊天费与服务费分开；安装/连接不证明最终结果、唯一账单或营收。[反馈](https://github.com/AceDataCloud/HappyHorseOpenCode/issues)。

[复现无需凭据/生成的真实宿主包检查](../docs/VERIFY.md)，不等于完整生成、官方收录或账单验收。
