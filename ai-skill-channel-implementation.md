# 已实现的双渠道通信模块

代码位于`<CRM_PROJECT_ROOT>/outbound/`，与原客服`src/`入口分开。共享同一工作区的产品、客户、资料及通信记录，两个渠道都从同一客户ID取得上下文。

- 启动：项目根目录`npm run outbound`，默认本地3100端口。
- 初始化：`npm run outbound:provision -- init`，再用workspace子命令将提取码写入本地私有文件。
- 中文配置：`outbound/docs/接入指南.md`。
- API路由：`outbound/docs/API.md`。
- 连接/发送：`outbound/providers.ts`。
- 客户、审批、调度与回执：`outbound/service.ts`。
- 工作区隔离、AES-GCM凭证及SQLite：`outbound/store.ts`。
- 界面/API：`outbound/app.ts`和`outbound/public/`。
- 测试：`npm run outbound:test`；原项目回归`npm test`与`npm run build`。

可通过当前工作区的`/api/prospects`、`/api/products`、`/api/drafts`衔接Skill的真实研究与本地化文稿。未经公开来源核实的测试数据不得作为真实潜客导入。

本次用户明确要求AI接口先保留：运行时没有调用AI生成/分类服务。可人工/由Skill准备产品画像及中外文草稿；`IntelligenceHooks.generateDraft`为共享产品与客户上下文预留入口，未注入时返回明确未接入状态，不输出假AI结果。

未配置Google OAuth与Meta凭证时，实际连接状态为Blocked。代码和离线模拟通过不证明OAuth、真实Webhook或真实授权外发成功。每次使用必须检查当前工作区的真实状态，不能把旧任务或所有者自己的Gmail连接当成客户连接。

销售研究与策略记录的现有接口和使用方法见 [销售智能流程](ai-skill-sales-intelligence.md)。工作台已提供记录界面；记录由人或调用Skill的智能体填写，未接入AI时不自动研究或生成。

WhatsApp 配置界面支持按工作区加密保存 Meta App ID、密钥、业务账号和号码 ID、令牌与验证令牌；检查令牌、权限、业务账号、号码归属、订阅和模板。公网 HTTPS、真实来信和真实测试发送需分别验收；号码注册状态与企业认证尚未由本模块自动确认。共享 Meta App/WABA 的多工作区路由尚未实现，配置时主动拒绝跨工作区复用；入站媒体元数据保存后，可通过受限的官方接口按需下载（真实账号未验收）；没有自动识图或文档理解。若无 AI 接口，目录、价格、MOQ 和样品的简单关键词标签仅供人工复核，不更新已成交或采购意向状态。
