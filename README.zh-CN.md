<!-- skill-i18n:start -->

<!-- product-guide:20261209:start -->

## 如何选择此工作流

### `amazon-product-research-suite`

面向产品负责人：比单点选品或利润工具多用统一证据及交接契约串联调研、研发、供应与经济测算。

**案例结果及限制.** 磁吸手机支架合成案例：24 个相关竞品、证据与试验、报价假设和首单经济测算串联多阶段，不是已验证上市项目。

[正式 Skill 入口](https://github.com/PDBen-Auto/amazon-product-research-agent-skills/blob/main/skills/amazon-product-research-suite/SKILL.md) · [英文案例](https://pdben-auto.github.io/skillhub-cases/amazon-product-research/en.html) · [中文案例](https://pdben-auto.github.io/skillhub-cases/amazon-product-research/zh-CN.html)

### `amazon-product-differentiation-rd`

面向设计团队：比泛创意列表多建立证据、设计机制、验证与终止门槛的对应。

**案例结果及限制.** 同一磁吸支架合成案例中的模块阶段：证据→差异机制→试验与终止门槛；不是独立模块专例或已证实产品优势。

[正式 Skill 入口](https://github.com/PDBen-Auto/amazon-product-research-agent-skills/blob/main/skills/amazon-product-differentiation-rd/SKILL.md) · [英文案例](https://pdben-auto.github.io/amazon-product-research-agent-skills/examples/magnetic-car-phone-mount/decision-report.html) · [中文案例](https://pdben-auto.github.io/skillhub-cases/amazon-product-research/zh-CN.html)

### `amazon-supplier-feasibility`

面向采购团队：比最低价排序多核对工艺、MOQ、质量、交期证据并形成样品门槛。

**案例结果及限制.** 同一磁吸支架合成案例的模块阶段：报价与工艺假设→供应商问题及样品门槛；不保证供应商或量产就绪。

[正式 Skill 入口](https://github.com/PDBen-Auto/amazon-product-research-agent-skills/blob/main/skills/amazon-supplier-feasibility/SKILL.md) · [英文案例](https://pdben-auto.github.io/amazon-product-research-agent-skills/examples/magnetic-car-phone-mount/decision-report.html) · [中文案例](https://pdben-auto.github.io/skillhub-cases/amazon-product-research/zh-CN.html)

### `amazon-unit-economics-cashflow`

面向投资决策：比只看毛利多联动贡献利润、广告盈亏平衡和首单现金需求。

**案例结果及限制.** 同一磁吸支架合成案例的模块阶段：成本及广告假设→贡献、盈亏平衡与现金情景；预测不是已实现利润。

[正式 Skill 入口](https://github.com/PDBen-Auto/amazon-product-research-agent-skills/blob/main/skills/amazon-unit-economics-cashflow/SKILL.md) · [英文案例](https://pdben-auto.github.io/amazon-product-research-agent-skills/examples/magnetic-car-phone-mount/unit-economics-quick-case.html) · [中文案例](https://pdben-auto.github.io/skillhub-cases/amazon-product-research/zh-CN.html)

<!-- product-guide:20261209:end -->

[简体中文](README.zh-CN.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Português](README.pt.md)

### 完整规范

- [证据驱动的产品差异化](skills/amazon-product-differentiation-rd/references/i18n/zh-CN.md) · `amazon-product-differentiation-rd`
- [Amazon 产品研究套件](skills/amazon-product-research-suite/references/i18n/zh-CN.md) · `amazon-product-research-suite`
- [供应商可行性与样品闸门](skills/amazon-supplier-feasibility/references/i18n/zh-CN.md) · `amazon-supplier-feasibility`
- [单件经济与首单现金](skills/amazon-unit-economics-cashflow/references/i18n/zh-CN.md) · `amazon-unit-economics-cashflow`

按用户明确指定的语言输出，否则跟随请求语言。保留命令、技能 ID、JSON 键、枚举值、单位和来源原文；翻译与原文分开，不通过语言推定国家、币种或司法辖区。先读取完整规范中与任务相关的详细引用，执行原有校验和授权要求。

这是本技能的本地化操作指南，覆盖用途、依赖、输入输出、步骤、示例及边界，不是全部引用文档的逐句翻译。详细技术引用、历史案例、脚本错误、示例网页及图片保留原文；助手可按请求解释它们。本次文档经过结构、链接和关键约束核对，尚无逐语种母语人工审校。
<!-- skill-i18n:end -->

# Amazon 产品研究 Agent Skills

把 Amazon 市场、评论、产品、供应商和成本证据，转成可审计的打样或 Go/No-Go 决策。

[![Release](https://img.shields.io/github/v/release/PDBen-Auto/amazon-product-research-agent-skills?style=flat-square)](https://github.com/PDBen-Auto/amazon-product-research-agent-skills/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/PDBen-Auto/amazon-product-research-agent-skills/total?style=flat-square)](https://github.com/PDBen-Auto/amazon-product-research-agent-skills/releases)
[![Validate](https://img.shields.io/github/actions/workflow/status/PDBen-Auto/amazon-product-research-agent-skills/validate.yml?branch=main&style=flat-square&label=validate)](https://github.com/PDBen-Auto/amazon-product-research-agent-skills/actions/workflows/validate.yml)

**1 个路由器、7 个专业 Skill、统一证据契约和一条完整决策链。** 单一问题使用专业 Skill；当问题跨越市场、用户、研发、外观风险、供应链、财务和阶段门时，使用统一路由器。

[下载最新 ZIP](https://github.com/PDBen-Auto/amazon-product-research-agent-skills/releases/latest/download/amazon-product-research-agent-skills.zip) · [查看单位经济速览案例](https://pdben-auto.github.io/amazon-product-research-agent-skills/examples/magnetic-car-phone-mount/unit-economics-quick-case.html) · [在线查看完整决策案例](https://pdben-auto.github.io/amazon-product-research-agent-skills/examples/magnetic-car-phone-mount/decision-report.html) · [English](README.md)

想从完整案例中的单位经济测算开始，先安装 `amazon-unit-economics-cashflow`：

```bash
npx skills add PDBen-Auto/amazon-product-research-agent-skills --skill amazon-unit-economics-cashflow
```

要复算[演示案例](examples/magnetic-car-phone-mount/unit-economics-quick-case.html)，下载并解压 ZIP，在解压后的仓库根目录运行（需 Python 3.10+）：

```bash
python skills/amazon-unit-economics-cashflow/scripts/unit_economics.py examples/magnetic-car-phone-mount/input/unit-economics-assumptions.json --pretty
```

这组虚构输入得到单件基础贡献 $6.68；退货率上升时为 $4.00，广告成本上升时为 $3.38。用于实际决策前，请把 JSON 换成有来源的费用和成本数据。

![Amazon 产品决策案例预览](examples/magnetic-car-phone-mount/preview.png)

> 图片来自公开演示数据，用于展示工作流和输出契约，不代表实时 Amazon 市场结论。

## 解决什么问题

大多数工具只能回答其中一段：市场工具说明需求，评论分析说明痛点，成本表说明毛利。但产品经理最终需要判断的是：同一个产品是否有明确差异、是否可生产、是否赚钱，以及是否值得进入下一阶段。

```text
市场边界 -> 用户证据 -> 差异化规格 -> 设计/IP 预筛
  -> 供应链可行性 -> 单位经济与现金 -> 打样或 Go/No-Go
```

## 一分钟安装

安装跨模块路由器：

```bash
npx skills add PDBen-Auto/amazon-product-research-agent-skills --skill amazon-product-research-suite
```

检查仓库是否正确暴露 4 个内置 Skill：

```bash
npx skills add PDBen-Auto/amazon-product-research-agent-skills --list
```

然后输入：

```text
使用 $amazon-product-research-suite 评估这个 Amazon US 产品。
只路由会影响决策的工作，先列出缺失证据和输出计划，
不要在没有授权时进行实时采集。
```

路由器本身不需要 Amazon 登录、Seller Central 账号、API Key 或私有服务。专业 Skill 进行实时采集时，可能需要公开网络、用户授权的导出文件或其文档中明确说明的工具。官方 `skills` CLI 会向 [skills.sh](https://www.skills.sh/docs/faq) 上报匿名汇总安装统计，用于目录排名；设置 `DISABLE_TELEMETRY=1` 可以退出。

## 1 个路由器 + 7 个专业 Skill

| 产品问题 | Skill | 输出 |
| --- | --- | --- |
| 应该运行哪些研究模块，先后顺序是什么？ | `amazon-product-research-suite` | 路由计划、缺失证据、执行顺序、统一证据契约 |
| 真实直接市场由哪些产品组成？ | `sellersprite-bi-market-research` | 候选清单、相关性判断、父 ASIN 去重、覆盖闸门、BI HTML |
| 用户反复抱怨什么？ | `amazon-review-scraper` | 评论原文证据、JSON、Excel、离线 VOC HTML |
| 应该做什么差异化产品？ | `amazon-product-differentiation-rd` | 证据到机制映射、可测规格、实验、淘汰标准 |
| 外观是否接近已有设计权？ | `design-patent-search-and-design-around` | 搜索日志、图纸分析、风险拆分、结构性规避方向 |
| 供应商能否按 MOQ、质量和交期生产？ | `amazon-supplier-feasibility` | RFQ、报价归一化、制造风险、样品验收门槛 |
| 产品能否赚钱，首单需要多少现金？ | `amazon-unit-economics-cashflow` | 贡献毛利、盈亏平衡 ACOS、退货敏感性、首单现金 |
| 应该打样、投入还是停止？ | `amazon-product-decision-gateway` | 证据契约、阶段门状态、正式决策交接 |

三个新模块可以单独安装：

```bash
npx skills add PDBen-Auto/amazon-product-research-agent-skills --skill amazon-product-differentiation-rd
npx skills add PDBen-Auto/amazon-product-research-agent-skills --skill amazon-supplier-feasibility
npx skills add PDBen-Auto/amazon-product-research-agent-skills --skill amazon-unit-economics-cashflow
```

## 核心优势

- **从决策开始**：单一问题只用一个专业 Skill，跨模块问题才使用路由器。
- **证据可以跨 Skill 交接**：保留来源、日期、范围、观察、计算、推断、假设、覆盖率和置信度。
- **差异化能够验证和淘汰**：痛点会转成产品机制、量化规格、实验和预先声明的失败标准。
- **下单前验证供应链**：统一 MOQ、模具、报价口径、交期、质量证据和样品门槛，而不是只比较单价。
- **利润和现金分开计算**：确定性计算器区分单件贡献毛利与首单资金需求。
- **遇到缺证据就停止**：验证码、过期数据、费用缺失、法律不确定性和供应商证据不足都会变成显式阻断。
- **仓库安装器没有隐藏追踪**：`scripts/install_suite.py` 不包含遥测、回调、凭证收集、隐藏提示词或后门；官方 `skills` CLI 的匿名安装统计和退出方式已公开说明。

## 可复现案例

磁吸车载手机支架案例包含产品简报、跨 Skill 路由、证据包、基础与下行情景单位经济，以及无需服务器即可打开的 HTML 决策报告。结论为 `CONDITIONAL_GO_FOR_SAMPLE`：只有在确认当前费用、供应商报价和外观专利预筛后，才进入下一阶段。

可先看[单位经济速览案例](examples/magnetic-car-phone-mount/unit-economics-quick-case.html)：$29.99 的合成售价对应基础单件贡献 $6.68；退货率或广告成本单独上升时，贡献分别降至 $4.00 和 $3.38。首单现金需求 $12,550 单独计算。页面链接了输入和结果 JSON。评论采集可使用独立的 [Amazon 评论洞察 Skill](https://github.com/PDBen-Auto/amazon-review-intelligence-skill)；其合成评论案例不是车载支架案例的数据来源。

```bash
python scripts/validate_artifact.py route-plan examples/magnetic-car-phone-mount/route-plan.json
python scripts/validate_artifact.py evidence-bundle examples/magnetic-car-phone-mount/evidence-bundle.json
python -m unittest discover -s tests -v
```

## 固定版本安装器

可选 Python 安装器下载目录中固定的 Commit 或 Release，而不是随时变化的 `main`。已有本地 Skill 默认不会被覆盖，只有显式使用 `--force` 才会替换。

```bash
python scripts/install_suite.py --list
python scripts/install_suite.py --dry-run
python scripts/install_suite.py --skill unit-economics-cashflow
python scripts/install_suite.py --check
```

## 安全与边界

不要提交 Amazon Cookie、私有导出、供应商联系人、客户数据、API Token、签名私钥或私有 Engine 地址。公开仓库只包含可复用工作流、Schema、演示数据和确定性计算；内部评分权重和专有阈值不公开。

本套件不提供法律意见、认证批准、Amazon 结算数据、供应商履约保证或市场结果保证。仓库采用 source-available 许可，重新分发或商业嵌入前请阅读 [LICENSE](LICENSE)。
