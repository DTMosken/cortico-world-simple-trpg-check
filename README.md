<!-- Owner: src/definition.ts, src/world.ts, src/config.ts, src/request.ts, src/model.ts, src/multilingual-laya.ts, src/ENV_PROMPT.md, src/display.ts, src/contest.ts -->

# Simple TRPG Check

Cortico 的 TRPG 技能检定 World 扩展，检定规则由COC7规则启发。agent 提供角色背景、技能证据和当前情境，本地或远程决策模型估计角色的技能水平，扩展据此进行 d100 检定，返回骰值、结果和可直接展示的文本。

支持单项检定、组合检定、对抗检定，以及奖励骰、惩罚骰和困难／极难任务。技能名可以自定义，不需要预先填写数值角色卡。

使用前须配置评分后端。默认使用远程 Jev，需填写服务密钥；使用本地 Laya 时须安装对应依赖或 Python 环境。

## 安装与配置

要求 Node.js 22 或更新版本，以及 Cortico World API 6。在 Cortico 仓库的 `extensions/` 目录安装：

```powershell
Set-Location "<Cortico 仓库路径>\extensions"
corepack pnpm add --ignore-workspace cortico-world-simple-trpg-check
```

在目标部署的“扩展”页启用本 World，重启进程，再进入 World 的配置页选择判定模型。

| 判定模型 | 配置方式 |
| --- | --- |
| 远程 Jev（默认） | 选择 TypeSafe、OpenRouter 或自定义服务，填写对应密钥与模型 ID。自定义服务还需配置服务地址。 |
| 多语言 Laya | 选择已安装 `laya` 的 Conda Python 环境。首次使用可能下载模型权重，后续使用本地缓存。 |
| 英文 Laya | 选择“本地 Laya（英文）”，通过可选依赖 `@receptron/laya` 在本机运行。 |

现有评测中，本地 Laya 对不同技能水平证据的区分较弱，建议使用 Jev。选择后点击“测试连接”验证服务与密钥；该操作不掷骰。

部署中已保存的 `backend` 保持原值；未配置该键时使用 Jev。需要保留原默认后端的部署应显式设置 `worlds.simple-trpg-check.backend: "laya-multilingual"`。

“决策模型”输入框提供预设，也接受其他模型 ID；留空使用所选服务的默认 JEV 模型。OpenRouter 支持 Luna Decisions 预设 `openai/gpt-6-luna-decisions`。自定义服务须支持 SystemOne 请求和答案格式。配置键 `backend: "jev"`、`jevSource`、`jevEndpoint` 继续使用，模型 ID 保存在 `jevModel`。

默认 JEV 模型使用现有技能评分校准。Luna 与其他模型显示“未校准”，按档位代表值取期望；财富与信用评级仍使用专用标尺。

在配置页选择决策服务，输入该服务的 API Key 并点击“保存密钥”。同一服务的模型共用密钥。填写并保存后，下一次模型请求读取密钥。

| 决策服务 | 密钥变量 |
| --- | --- |
| TypeSafe | `CORTICO_JEV_TYPESAFE_API_KEY` |
| OpenRouter | `CORTICO_JEV_OPENROUTER_API_KEY` |
| 自定义 | `CORTICO_JEV_API_KEY` |

“强制适配多语言”要求 agent 用英文填写请求内容，不翻译已有输入。切换判定方式或 Python 环境后需要重启进程；远程服务与模型 ID 保存后从下一次请求生效。Laya 空闲释放时间默认 10 分钟；同一进程内共用模型时取各使用者中最长的保留时间。

## World 兼容性

按 [Cortico World 兼容等级](https://github.com/Pal-AI-Lab/Cortico/blob/main/docs/world-compatibility.md)，本 World 的最低与完整等级均为 **L1**。

宿主须挂载工具，用 `envPromptVars()` 填充 `ENV_PROMPT.md` 并将环境描述加入 system 前缀，调用 `start(host)` / `stop()`。检定返回文本回执，模型评分由本 World 自行执行，不使用事件投递、实时输出或 `WorldHost.cognition`。

挂载时须提供 `WorldContext` 的配置与密钥读取。控制台不计入等级；没有控制台时，在宿主配置中选择评分后端，并按所选后端提供 Python 环境、服务地址、依赖或密钥。

## 使用示例

环境提示词会指导 agent 在结果不确定且情境具有戏剧性时调用检定工具。单项和组合检定使用 `simple_trpg_check_roll`：

```json
{
  "character": {
    "traits": "常年带队登山的向导。",
    "condition": "无。"
  },
  "situation": {
    "weather": "晴天，无风。",
    "gear": "绳索与铁锁齐全，状态良好。",
    "info": "路线与岩点位置已知。",
    "time": "无时限。",
    "senses": "光线充足。"
  },
  "checks": [
    {
      "skill": "攀爬",
      "goal": "攀上岩壁，到达平台。",
      "evidence": "靠带队攀岩谋生，处理过大量同类线路，也能应付少见的难例。"
    }
  ]
}
```

`evidence` 描述已经确立的能力证据，例如训练经历、实操经验和同行评价，不直接填写技能数值或档位名。`character.condition` 与 `situation` 的五个字段都必填，无影响时写“无”，要求英文时写“none”。伤势、工具、天气等临时影响计入 `bonus`，任务本身的难度用 `grade` 表示。单人检定的两项修正都填在对应的 `checks` 条目内，普通难度可省略 `grade`。

回执包含诊断结果，末尾的“显示：”块供 agent 原样展示。例如：

```text
【攀爬检定：80/62 失败】
```

两个会推理、会反应的角色互相比试时使用 `simple_trpg_check_roll_contest`。`actor` 和 `opponent` 各提供 `name`、`traits`、`condition`、`situation` 与 `checks`；每侧的 `bonus`、`joint` 填在该侧顶层。

[环境提示词](src/ENV_PROMPT.md) 包含暗处辨认印记和捉迷藏的例子。检定失败也是有效结果，只有工具报错才按原因修正重试。

## 检定规则

模型根据 `evidence` 估计技能水平，转换成 1–99 的检定阈值，回执中称为“难度”。无修正时，骰值不超过难度即成功；不超过难度的一半为困难成功，四分之一为极难成功。1 固定为大成功，100 固定为大失败。

财富按收入、资产、生活水准和可支配资金评估，使用从贫困到富裕的档位；“信用”“信用评级”和对应英文名也可使用。

| 选项 | 行为 |
| --- | --- |
| `bonus` | 合计优势／劣势与花掉的奖励骰。通常为 −2…2；掷 `1 + |bonus|` 颗 d100，优势取最低、劣势取最高。达到 +3 自动成功，达到 −3 自动失败，均不调用模型、不掷骰。 |
| `grade` | 1 要求至少困难成功，2 要求至少极难成功。大成功与大失败不受影响。不能与 `joint` 同用。 |
| `joint` | 至少两项技能共用一次投骰。`and` 取各项难度和 `bonus` 的最小值，`or` 取最大值。 |
| 对抗 | 每侧投一次骰，先比成功等级，同级比难度数值，数值高者胜；再相等则 `actor` 胜。每侧多项技能必须指定该侧的 `joint`；对抗不接受 `grade`。 |

同一次普通调用中的多项技能默认独立检定。需要“先 A 再 B”时分两次调用，第二次根据变化后的事实重写情境。

奖励骰的授予和记账由 agent 通过外部工具完成，扩展不保存跨调用状态。对抗检定不触发奖励骰；某侧达到自动判定条件时，两侧都不调用模型、不掷骰，胜负规则见环境提示词。

模型不可用、答案无效或输入超出预算时，整次调用返回失败原因，不掷骰。请求按 token 估算限制长度：情境 768、单项问题 256、总输入 1000，检测时预留 10% 余量。对抗的两侧分别检测。

## 本地开发

```sh
corepack pnpm install
corepack pnpm test
corepack pnpm typecheck
corepack pnpm typecheck:web
corepack pnpm build:webui
```

在 Cortico 仓库根目录运行 `corepack pnpm check:extension <本包绝对路径>` 验证扩展。构建控制台前需停止本机正在运行的 bot 进程。

评测方法、语料和离线读出训练见仓库内的 `evals/README.md`。运行时使用包内已有的读出表；`evals/` 和 `tests/` 不随 npm 包发布。

MIT License，见 [LICENSE](LICENSE)。

## Cortico 0.2.1

发布前从 Cortico 仓库运行 `pnpm describe:extension <本包目录>` 和 `pnpm check:extension <本包目录>`。工具与默认提示词通过 `describe.json` 提供给扩展市场；发布规则见 [AGENTS.md](AGENTS.md)，更新说明见 [CHANGELOG.md](CHANGELOG.md)。
