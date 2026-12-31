# Creator Email Lab — 最小网站（Static HTML）

这是给 A 线（英文邮件营销）用的最小网站，`site/` 目录可直接部署到任何静态托管。

## 文件结构
```
site/
├─ index.html                     首页
├─ about.html                     关于页（含作者占位符）
├─ affiliate-disclosure.html      联盟披露
├─ styles.css
├─ articles/
│  ├─ beehiiv-vs-kit.html                 第一篇文章（Beehiiv vs Kit）
│  └─ kit-welcome-sequence-tutorial.html  第二篇文章（Kit 欢迎序列教程）
└─ README.md
```

## 上线前要替换的占位符
1. **`[BEEHIIV_AFF_LINK]`**（articles/beehiiv-vs-kit.html，共 2 处）→ Beehiiv 联盟链接。
2. **`[KIT_AFF_LINK]`**（articles/beehiiv-vs-kit.html，共 2 处）→ Kit 联盟链接。
3. 文章里的价格若要更新：改 `articles/beehiiv-vs-kit.html` 中 Pricing at a glance 部分及日期。

> 作者名已按品牌名 "Creator Email Lab" 处理，联系邮箱用 runzesan@gmail.com；如果以后买了域名邮箱再替换。

> 建议在拿到联盟链接前先不放 `href="#"` 让用户点到空链接；要么先隐藏 CTA，要么先放官网非联盟链接（`https://www.beehiiv.com` / `https://kit.com`）并保留占位注释。上线前替换成你自己的联盟链接。

## 部署方式（任选一个）
### A. Cloudflare Pages（免费、国内访问一般较稳）
1. 注册 Cloudflare → Pages → Create project → Direct Upload → 上传 `site` 文件夹（或先上传 zip）。
2. 得到 `*.pages.dev` 临时域名；绑定自定义域名（需在 Cloudflare 买/转入域名或改 NS）。
### B. Netlify Drop（最快）
1. 打开 app.netlify.com/drop；2. 把 `site` 文件夹拖进去；3. 得到 `*.netlify.app` 子域名；可再绑定自定义域名。
### C. GitHub Pages
1. 新建仓库 → 上传 `site` 内全部文件到仓库根目录；2. Settings → Pages → Deploy from branch main；3. 得到 `*.github.io` 地址；可绑自定义域名。
### D. 自有主机 / 宝塔
把 `site` 里所有文件上传到网站根目录即可（纯静态，无需数据库）。

## 关联步骤
- 网站上线后，把网址填到：
  - Beehiiv Partner 申请/资料；
  - PartnerStack Network 申请（要求可访问、属于你的业务网站）；
  - YouTube 频道"链接"里；
  - Beehiiv/Kit 个人资料。
- 建议配一个域名邮箱（如 `hello@yourdomain.com`），通过 Cloudflare Email Routing 免费转发到你的常用邮箱——能提高申请通过率，也比 QQ 邮箱显得专业。

## 注意
- `about.html` 里不要写"虚构的从业 10 年"之类经历；如你是新手，可写 "I'm a creator who has spent too many weekends comparing email tools..." 或改成你的真实背景。
- 不要把别人的联盟链接/文章照搬过来；这个站的文章已按事实来源写好，可直接用/改。
- 上线后把 `https://yourdomain.com` 发给我，我继续补第二篇文章、隐私政策等（如需）。
