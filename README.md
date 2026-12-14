# 外贸客户开发 Skill 与知识库

[下载两套 Skill 完整包](./customer-development-skills.zip?raw=true) · [查看 DIRECTIVE 自主测试与修复规范](./DIRECTIVE.md)

## 按任务选入口

| 你要做什么 | 打开哪套 Skill | 重点核对 |
| --- | --- | --- |
| 从产品目录出发，确定市场、买家类型和沟通策略 | [通用外贸客户开发 · ai-skill](./ai-skill.md) | 产品卖点、目标客户、当地语言和审批要求 |
| 找到具体企业，核实采购线索，准备开发信 | [自动开发客户 · auto-customer-development](./auto-customer-development.md) | 官网证据、匹配评分、业务联系方式和待审核草稿 |

两套 Skill 的评分口径不同。比较线索时，以买家的产品、渠道和采购证据为准。发送邮件或 WhatsApp 消息前，先核对收件人、文案和授权范围。

## 查阅配套资料

- **客户研究**　[通用开发需求](./ai-skill-source-spec.md) · [销售研究流程](./ai-skill-sales-intelligence.md) · [销售助手规范](./ai-skill-sales-agent-source.md)
- **线索管理**　[数据与发送控制](./ai-skill-data-and-controls.md) · [本地引擎与数据格式](./auto-customer-development-engine.md)
- **渠道接入**　[Gmail 与 WhatsApp 接口](./ai-skill-channel-api-spec.md) · [双渠道模块说明](./ai-skill-channel-implementation.md) · [WhatsApp Cloud API](./ai-skill-whatsapp-cloud-source.md)
- **开发与验收**　[多租户需求](./ai-skill-saas-source.md) · [应用实施与验收](./ai-skill-implementation-and-tests.md) · [自主测试与修复](./DIRECTIVE.md)
- **技能配置**　[ai-skill 显示名称与默认提示词](./ai-skill-openai.yaml)

## 在另一台电脑上恢复

1. 下载并解压上方 ZIP。仓库首页的文件方便在线阅读，ZIP 内保留了原始文件名和目录层级。
2. 打开解压后的 `skills/`，把需要的 `ai-skill/` 或 `auto-customer-development/` 整个文件夹复制到 Codex 的技能目录。遇到同名版本时先备份，比较差异后再决定是否替换。
3. 在 Codex 新会话中试用下方指令，确认能加载技能和配套资料。

> 使用 $ai-skill，根据我提供的产品目录，列出三类潜在买家、判断依据和待核实的问题。只准备草稿，不发送消息，不调用付费服务。

完整包包含两套技能定义、11 份参考文档和 1 份界面配置，另附使用说明和文件校验清单。客户数据库、账号凭据和外部应用源码均未打包。实际收发消息需另行接入并验证对应服务。
