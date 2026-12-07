# 队友请就位

网络安全新生破冰活动用的大屏主持端 + 手机参与端。纯静态页面，托管在 GitHub Pages；抽色、匿名便签、点赞、任务核验通过 Supabase Realtime 同步。

- 大屏（主持端）：<https://sleepdayandnight.github.io/team-ready/>
- 手机参与端：在地址后加 `?mode=join`，或用大屏上的二维码进入
- 实时房间：打开大屏时自动生成，例如 `team-ready-2026`

## 目录

```
team-ready/
├── index.html           # 单页应用：大屏端 + 手机端（按 ?mode 切换）
├── supabase-config.js   # Supabase 项目 URL + anon(publishable) key
├── supabase-setup.sql   # 建表、索引、RLS 与 Realtime 发布（可重复执行）
└── assets/
    ├── join-qr.png      # 参与端二维码图
    └── photos/          # 「看图复刻」姿势参考照片
```

## 发布前设置

1. 在 [Supabase](https://supabase.com/) 创建项目。
2. 打开 SQL Editor，新建查询，完整粘贴并运行 `supabase-setup.sql`；之前运行过也可以再跑一次，脚本支持重复执行。
3. 到 Project Settings → API 复制 Project URL 和 anon public key。
4. 填到 `supabase-config.js` 的 `url` 和 `anonKey`，不要使用 `service_role` key。
5. 在 Database → Replication 确认 `rooms`、`players`、`notes`、`task_claims` 已加入 `supabase_realtime` 发布。
6. 推送 `main` 分支，Pages 从 `main` 根目录发布。

## 手机任务核验

进入手机端后先填昵称并抽色，系统会生成一张匿名活动身份卡。主持人在「请问可不可以」页面点击「开始 15 分钟」，同学在任务列表里点「发起核验」，把一次性 6 位验证码给伙伴看；伙伴在自己手机对应任务的输入框里填验证码并确认，任务才计入队伍统计和个人前三名。每个任务只能核验一次，同一伙伴不能重复确认同一人的多个任务；验证码 3 分钟有效且只能使用一次，双方必须是不同的活动身份。

任务核验需要运行更新后的 `supabase-setup.sql`，并在 Replication 页面确认 `task_claims` 已开启。

## 图片

把「看图复刻」的参考照片放进 `assets/photos/`，再把 `index.html` 里对应图片地址改成 `assets/photos/文件名.jpg`。

## 隐私

昵称只用于手机端确认个人抽色和提交记录。大屏只显示队伍颜色、人数、匿名便签内容与点赞数。
