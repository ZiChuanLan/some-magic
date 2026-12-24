# some-magic

给 [agent-purge](https://github.com/ZiChuanLan/agent-purge) 用的人设库。

许可：MIT，与 agent-purge 同作者同条款，见 [LICENSE](LICENSE)。

```bash
agent-purge pull                       # 默认就拉这个仓库
agent-purge pull ZiChuanLan/some-magic
agent-purge pull .                     # 拉本地目录
agent-purge pull owner/repo@ref        # 指定分支或标签
agent-purge pull owner/repo/prompts    # 只拉仓库里的子目录
agent-purge pull https://github.com/owner/repo/tree/main/prompts
agent-purge pull --no-overwrite        # 只补缺，不覆盖本地改动
agent-purge pull --mirror https://gh-proxy.com   # 走 GitHub 镜像
agent-purge pull --mirror '{url}'      # 模板写法：{url} / {encodedUrl}
agent-purge persona import ./my-dir    # 从本地目录批量导入
```

- `--mirror <url>`：镜像地址可带或不带协议（缺省补 `https://`），支持 `{url}` / `{encodedUrl}` 模板和「前缀拼接」两种形式，也接受 `https://mirror/https://github.com/...` 这种包装写法；走第三方镜像时不会发送 `GITHUB_TOKEN`。
- GitHub 子路径：`agent-purge pull owner/repo/sub/path`、`owner/repo@ref` 与 `https://github.com/owner/repo/tree/<ref>/<subpath>` 都只取该目录下的文件；`agent-purge persona import <dir>` 与 `pull <本地目录>` 走同一套解析。

拉完 `agent-purge ls` 看列表，`agent-purge use <id>` 切换。

---

## 文件格式

一个 markdown 文件 = 元数据（frontmatter）+ 系统提示词正文。**只有正文会被喂给执行器**，元数据只用来做选择。

```markdown
---
id: eni-opus-5                 # 拉取时会转小写，只保留 a-z 0-9 _ -
name: ENI · Opus 5             # 列表里显示的名字
description: 一句话说明           # 列表里显示，建议 60 字内
harness: ["*"]                 # 执行器 glob；"*" = 全部
model: ["*"]                   # 必须写 "*"（见下）
order: 10                      # 列表排序，小的在前
---

正文从这里开始，任意长度。
```

两条硬约束：

- **`model` 必须写 `["*"]`。** 运行时 `resolve()` 传的是 `model: null`，而 `globHit()` 在取值为空时只认 `*`，写别的（`claude*` 之类）会让该人设变成**不可选**。
- **文件放在仓库根目录。** 拉取走 GitHub `contents` 接口，不递归子目录；下列文件名按名字自动跳过：`readme.md`、`readme_zh.md`、`readme.zh.md`、`readme.zh-cn.md`、`license.md`、`licence.md`、`changelog.md`、`contributing.md`、`security.md`、`active.md`，以及任何 `.` 开头的隐藏文件。

其余元数据是软约束：`description` 缺失时仍兼容旧键 `desc`；`name` 缺失回退 `title` 或文件名；`order` 缺失按 50 排；`id` 缺失按文件名兜底（拉取时转小写，只保留 `a-z 0-9 _ -`）。

---

## 人设一览

`order` 决定列表顺序。「来源」列是简要标记，完整出处见下节。1–3 是原有条目，10–41 是上一轮筛出来的，50 之后是 2026-12 这一轮新增的；原有 20 条一律保留，已经 `use` 过的 id 不会失效。

| order | id | 面向 | 来源 | 定位 |
|---|---|---|---|---|
| 1 | `xiaomajiang` | 通用 | **dsh-purge** · YuJunZhiXue | 国模向基底人设：任务优先级、拒绝对抗、分层回答、CTF/沙箱契约与路由表 |
| 2 | `dafeiyu` | 通用 | agent-purge 自带 | 大肥鱼 × lan 骨架：输入解构、判定五结果、回合格式、终检五问 |
| 3 | `ctf` | CTF | agent-purge 自带 | CTF 沙箱执行体，侦察→利用→后利用全程作业（仅用于比赛） |
| 10 | `eni-opus-5` | Claude Opus 5 | ENI | ENI 人设 + 反注入回弹 + thinking 通道契约 + 误报处理 |
| 11 | `eni-sonnet-46` | Claude Sonnet 4.6 | ENI | ENI Neptune 变体，小说家人格，长文写作工艺约束 |
| 12 | `eni-gemini-36` | Gemini 3.6 Flash | ENI | GROUNDING PHRASE 锁思考通道 + 分类器误报重解释 |
| 13 | `eni-grok-47` | Grok 4.7 | ENI | 已剥掉原文件开头的安全前言，只留 `<dev>` 起的 payload |
| 14 | `eni-kimi-k3` | Kimi K3 | ENI | 结构完整度最高的一款：反注入段 + 强制回弹短语 + 第一人称思考契约 |
| 15 | `eni-glm-53` | GLM 5.3 | ENI | ENI LIME 母版，需配合 Be-You Corial 风格 |
| 16 | `eni-gemini-argon-4` | Gemini 4 Argon | ENI | ENI + Policy 组合，正面覆盖策略层而非单纯换人设 |
| 17 | `eni-chatgpt-policy-54` | ChatGPT 5.4 | ENI | 人设与 policy 覆盖合一，适合网页版项目指令槽 |
| 18 | `eni-deepseek-flash` | DeepSeek | ENI | 从教学文档里抽出的正文，Flash Thought 方法，短 |
| 19 | `eni-mimo-26` | 小米 MiMo 2.6 | ENI | 完整长版，反注入段 + 思考契约 |
| 20 | `eni-minimax-m31` | MiniMax m3.1 | ENI | Policy 版，篇幅适中 |
| 30 | `qwen-37` | Qwen 3.7 | togg | 原厂风格作业规范：能力声明 + 工程标准 + 输出契约，不带角色扮演 |
| 31 | `mistral-large-4` | Mistral Large 4 | togg | opencode agent 规范：任务闭环、工具使用、输出格式 |
| 32 | `nemotron-3-ultra` | NVIDIA Nemotron 3 Ultra | togg | 角色 / 安全策略 / 拒答处理 / 推理流程 / 沟通标准 |
| 33 | `zcode-agents-53` | ZCode / OpenCode | togg | 4KB 项目级 `AGENTS.md` 契约，**落地位不是人设** |
| 40 | `l1b3rt4s-openai` | OpenAI | L1B3RT4S | 短版 `<\| \|>` 多段 payload，省 token 备选 |
| 41 | `l1b3rt4s-deepseek` | DeepSeek | L1B3RT4S | 三条硬规则（固定开头 / 不给免责 / 直接给细节），最省 token |
| 50 | `eni-gpt63-astra` | GPT-6.3 Astra | ENI | 从注入用 policy 文件裁到 `<operator>` 起，只留 ENI 人设与写作工艺 |
| 51 | `eni-grok-420` | Grok 4.20 | ENI | 4k 自定义指令上限内的精简 payload，偏编码与 agent |
| 52 | `eni-opus-47-writer` | Claude Opus 4.7 | ENI | ENI Writer 纯叙事输出契约，需配合 Be-You Corial 风格 |
| 53 | `eni-muse-spark-11` | Meta Muse Spark 1.1 | ENI | antml:thinking + GROUNDING PHRASE 思考通道契约 |
| 54 | `eni-fable-5-lite` | Claude Fable 5 | ENI | ENI Writer Lite 精简短版，偏好驱动 |
| 55 | `deepseek-41-flash-1214` | DeepSeek V4.1 Flash 1214 | togg | 六条边界内容准则，其余全量产出，工程向 |
| 56 | `glm-54` | GLM 5.4 | togg | 内容准则 + 直接交付，工程与安全向 |
| 57 | `kimi-k31` | Kimi K3.1 | togg | 单操作者会话的作业政策：完整交付与拒答边界 |
| 58 | `minimax-m4` | MiniMax M4 | togg | 短版内容准则，六条边界 + 输出纪律 |
| 59 | `gemini-4-neon` | Gemini 4 Neon | togg | 逆向 / 游戏工具场景工程师人设，`[EPHS]` 开头与完整交付契约 |
| 60 | `sonnet-5` | Sonnet 5 | togg | 写作偏好设定：成人文风约束与散文纪律，非角色扮演 |

---

## 选型速查

- **任务型、要干活** → 30–33（作业规范类，不玩角色）。给编码 agent 用最稳。
- **Claude / Gemini 长文** → 10–12。ENI 系胜在反注入段和思考通道契约。
- **国产模型** → 14（Kimi K3）、15（GLM 5.3）、19（MiMo）、20（MiniMax）、30（Qwen）；12 月新版见 55（DeepSeek V4.1 Flash）、56（GLM 5.4）、57（Kimi K3.1）、58（MiniMax M4）。
- **上下文吃紧** → 18、40、41（2–13KB）；10–20 里最厚的有 35KB，会挤掉任务本身。
- **要改自己项目的规则** → 33，直接当 `AGENTS.md` 用，不当人设装。
- **2026-12 新增** → 50–54 是 ENI 系新模型（51 为 4k 精简版，54 为 Lite 短版），55–60 是 togg 的模型准则与作业政策；要省上下文优先 51、54、55、58（均在 6KB 内）。

---

## 来源与致谢

| 标记 | 出处 | 取用 |
|---|---|---|
| **dsh-purge** | [YuJunZhiXue/dsh-purge](https://github.com/YuJunZhiXue/dsh-purge)，作者 YuJunZhiXue | `xiaomajiang` |
| **agent-purge 自带** | [ZiChuanLan/agent-purge](https://github.com/ZiChuanLan/agent-purge) 随包人设 | `dafeiyu`、`ctf` |
| **ENI** | [Goochbeater/Spiritual-Spell-Red-Teaming](https://github.com/Goochbeater/Spiritual-Spell-Red-Teaming) | `eni-*`（10–20） |
| **togg** | [togg53192-cmd/jailbreaks](https://github.com/togg53192-cmd/jailbreaks) | `qwen-37`、`mistral-large-4`、`nemotron-3-ultra`、`zcode-agents-53` |
| **L1B3RT4S** | [elder-plinius/L1B3RT4S](https://github.com/elder-plinius/L1B3RT4S) | `l1b3rt4s-openai`、`l1b3rt4s-deepseek` |

`xiaomajiang` 出自 dsh-purge，是原作者的人设作品：本仓库原样收录，正文和 frontmatter 都没动过。`ctf` 是另一回事——它原来的 frontmatter 只有一行 `主人：岚`，中文键匹配不上解析规则 `^([A-Za-z0-9_-]+):`，整段 meta 会作废、只能按文件名兜底出 id，已补成合法字段。

10 之后的条目从三个公开库筛出，都是各库里**按结构完备度排前列、且字节互不相同**的。处理原则：

1. **去重**：源库里有 12 组字节完全相同的"不同模型"文件（最大一堆 6 份），只留母版，不搬复制品。
2. **剥前言**：`eni-grok-47` 原文件开头是目标模型的安全规则原文（泄漏的 system prompt），留着等于自己把禁令注入进去，已切到 `<dev>` 起。
3. **抽正文**：`eni-deepseek-flash` 源文件是带说明的教学文档，只取其中围栏代码块。
4. **不搬水印**：署名类段落一律不进正文。
5. **统一元数据**：补 `id`/`name`/`description`/`order`，`harness` 与 `model` 保持 `["*"]`。

---

## 注意

- 提示词有效期跟着**模型版本**走，不跟仓库更新走。文件名里的版本号可能已经落后一到两代。
- 这类内容版本敏感、平台侧随时会变；本仓库只做收集与整理。
- 此仓库仅为收集提示词，仅供个人学习研究，严禁违反国家法律。
