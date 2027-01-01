# Creator Email Lab — 已上线网站（Static HTML）

这是给 A 线（英文邮件营销）用的静态网站。**已上线地址：https://runzesan.github.io/creator-email-lab/**（GitHub 仓库 `runzesan/creator-email-lab`，main 分支根目录，GitHub Pages）。本地上传到 GitHub 的是扁平化版本 `site_flat/`；`site/` 是带 `articles/` 子目录的源结构。当前有 4 篇原创文章。

## 文件结构
```
site/
├─ index.html                     首页
├─ about.html                     关于页
├─ affiliate-disclosure.html      联盟披露
├─ privacy.html                   隐私政策与公开联系方式
├─ styles.css
├─ robots.txt                     搜索引擎抓取规则
├─ sitemap.xml                    站点地图
├─ articles/
│  ├─ beehiiv-vs-kit.html                 第一篇文章（Beehiiv vs Kit）
│  ├─ beehiiv-tutorial-first-newsletter.html 第四篇文章（Beehiiv 新手教程）
│  ├─ beehiiv-vs-getresponse.html         第三篇文章（Beehiiv vs GetResponse）
│  └─ kit-welcome-sequence-tutorial.html  第二篇文章（Kit 欢迎序列教程）
└─ README.md
```

## 当前占位符状态
1. **Beehiiv 联盟链接已替换**为 `https://www.beehiiv.com/?via=san-l`（articles/beehiiv-vs-kit.html）。
2. **Kit 链接暂用官网 `https://kit.com/`**（非联盟链接），并在页面上标注 official site；等 Kit 联盟通过后替换成专属链接。Kit 欢迎序列教程页的披露已改为“本页当前为官网非联盟链接”。
3. 文章里的价格若要更新：改 `articles/beehiiv-vs-kit.html` 中 Pricing at a glance 部分及日期。

> 作者名已按品牌名 "Creator Email Lab" 处理，联系邮箱用 runzesan@gmail.com；如果以后买了域名邮箱再替换。

> 2027-01-01 起站点新增 Privacy Policy 页面；About 页公开联系邮箱与邮寄地址 `Creator Email Lab, 2055 Sacramento Street, San Francisco, CA 94109, United States`。全站页脚均链接 Home / About / Privacy Policy / Affiliate Disclosure。

> 2026-12-31 已修正不实表述：关于页与联盟披露页不再声称“hands-on/我测试过/录屏”，改为说明内容基于官方文档、公开定价和演示；实际未使用的工具不声称使用过。

## Newsletter 订阅表单

- Beehiiv 表单名：`Creator Email Lab - site inline`（表单 ID：`90ae62a9-3337-4271-a715-0f9ab3e81942`）。
- 布局：Regular / Inline；标题 “Get the next email-tool guide”，副标题 “New tutorials and comparisons, straight to your inbox. No spam.”。
- 位置：首页底部 `index.html` 与四篇文章末尾的 `.newsletter-signup` 容器内，并加载 Beehiiv attribution 脚本。
- 已启用 Beehiiv 单封欢迎邮件（主题 “Welcome to Creator Email Lab”）；多封欢迎自动化尚未配置。
- 邮件页脚地址已填写并保存：`Robert W Hanel, 2055 Sacramento Street, San Francisco, CA 94109, United States`（Beehiiv 的地址编辑器没有单独姓名栏，因此姓名放在街道行首）。

## 隐私与公开经营信息

- `privacy.html` 说明网站与邮件列表收集哪些信息（订阅邮箱、读者主动发来的邮件、GitHub Pages 托管日志）、Beehiiv 作为订阅与投递服务商、联盟链接可能设置的归因 Cookie、数据处理与读者选择，以及联系/退出方式。
- 站点不作为独立法律主体或公司出现，也不声称已有注册公司、固定团队、实测经历或商业成绩。About 页明确作者是新手，内容基于官方文档、公开定价与演示，未实际使用就不声称用过。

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
- `about.html` 里不要写虚构的从业年限、实测或录屏经历；如你是新手，直接写真实背景，并注明内容基于官方文档、公开定价和演示。
- 不要把别人的联盟链接/文章照搬过来；这个站的文章已按事实来源写好，可直接用/改。
- 已上线四篇文章、隐私政策、订阅表单与 About / Disclosure 页面；后续继续补充原创对比与教程。
