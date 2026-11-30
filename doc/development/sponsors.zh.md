# 爱发电名单维护

公开鸣谢使用爱发电账号昵称。账号改名后，在爱发电后台核对是同一账号，再手动运行「同步赞助者名单」并保留 `dry_run=true`。对照 `sponsor-sync-preview` 中的拟发布名单，确认只有预期变化后，用 `dry_run=false` 和 `allow_removal=true` 同步。正式运行会重新查询爱发电，完成后核对提交的名单差异。

收到取消展示请求时，把该账号的爱发电 `user_id` 加入 GitHub Actions secret `AFDIAN_HIDDEN_USER_IDS`。多个 ID 用英文逗号分隔。已公开的条目按上面的预览和确认步骤移除。账号以后改名、续费或转档时仍会被排除。已有 `profiles` 中的昵称隐藏项可以在确认对应账号 ID 并配置 secret 后迁移。

核对 ¥10 爱心档人数时，运行「同步赞助者名单」并启用 `diagnose_love`。任务日志中的 `Love tier reconciliation` 汇总已成功的爱心档订单、对应的不同账号和这些账号在赞助者名单中的去向。自选金额和其他方案实付 ¥10 的订单有各自的计数。核对过程只输出汇总数字，不生成名单预览或提交修改。档位变更时，在 `.github/data/afdian_sync.json` 的 `planTiers` 中同步登记确认发放爱心档留名权益的公开方案 ID。
