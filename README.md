# FLEXTAIL Workbench (cloud)

加密静态站点：index.html + data.enc.json（AES-256-GCM，PBKDF2-SHA256 200k，浏览器本地解密，不上传）。

访问口令不在仓库内，保存在本机 E:/DSH/portal/.password.txt；如需更换口令，重新运行 build-cloud.mjs 并 force push。

## 数据口径（2026-12-14 快照）

- 主口径 = GPT 工作台月报 buildPeriodReport（来源 checkout：E:/系统/site-reply-sync-20261206/.sites-checkout/web）。
- 2026-10：确认触达 360、发现 336、回复事件 7、回复率 1.7%。
- 2026-11：确认触达 119、发现 79、回复事件 2、回复率 0.8%。
- 2026-12：工作台快照内 0（本地账本另有 172 条发送行，仅在记录页展示，标注为非工作台口径）。
- 累计：确认触达 479 / 500；可审计回复 9（人工 7 / 自动 1 / 未分类 1）；历史待跟进回复客户 12 家；回复率 2.5%。

## 更新

```
node E:/DSH/flextail-dashboard/build.mjs
node E:/DSH/flextail-dashboard/build-cloud.mjs <口令>
cd E:/DSH/portal && git add -A && git commit -m update && git push
```
