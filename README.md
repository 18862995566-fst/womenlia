# 我们俩

一个温柔、私密的双人情侣云端记账网站。两个人通过共享邀请码加入同一本账本，支持流水记录、AA 结算、月度分类统计、共同预算、心愿清单、CSV 导出和小票图片。

## 一键部署

[![Deploy to Cloudflare](https://deploy.workers.cloudflare.com/button)](https://deploy.workers.cloudflare.com/?url=https://github.com/18862995566-fst/womenlia)

点击按钮后登录 Cloudflare，确认项目名称并部署。Cloudflare 会自动创建并绑定：

- D1 数据库：保存账本、成员、流水、预算与心愿
- R2 存储桶：保存小票图片
- Workers Builds：以后每次推送到 GitHub 都会自动更新网站

数据库迁移会在部署脚本中自动执行，无需手动建表。

## 本地开发

```bash
npm install
npx wrangler dev
```

首次本地运行前，可执行：

```bash
npx wrangler d1 migrations apply DB --local
```

## 手动部署

```bash
npm install
npm run deploy
```

## 数据与隐私

- 一个账本最多两个人
- 只有持有设备访问令牌的成员可以读取账本
- 每个人只能修改或删除自己创建的流水
- 小票图片不会公开暴露，读取时会校验账本身份
- 数据保存在部署者自己的 Cloudflare 账户中

## 技术栈

Cloudflare Worker + D1 + R2 + Vue 3（浏览器端）。
