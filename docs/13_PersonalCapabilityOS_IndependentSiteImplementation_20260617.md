# 个人能力 OS 独立站实施参考

## 1. 文档目的

本文是实施参考文档，用于记录本次独立站从文档到代码的具体落地方式。

命名格式遵守：

`Number_Project_Function_Date.md`

本文件对应：

1. `Number`：`13`
2. `Project`：`PersonalCapabilityOS`
3. `Function`：`IndependentSiteImplementation`
4. `Date`：`20260617`

相关方案文档：

`docs/12_PersonalCapabilityOS_IndependentSiteMVP_20260617.md`

## 2. 当前实施范围

本次只实施一页式可上线 MVP，不做完整内容站。

已规划并已写入本地文件的内容：

1. `docs/12_PersonalCapabilityOS_IndependentSiteMVP_20260617.md`
   - 产品与站点方案文档。
2. `site/`
   - Astro 静态站点源码目录。
3. `.github/workflows/deploy.yml`
   - GitHub Pages 自动发布 workflow。
4. `.gitignore`
   - 排除系统文件、依赖目录、构建产物。

暂不实施：

1. 在线支付。
2. 后端表单接口。
3. 会员系统。
4. 多页面博客。
5. CMS。
6. 自动邮件系统。

## 3. 目录结构

当前目标结构：

```text
.
├── .github/
│   └── workflows/
│       └── deploy.yml
├── .gitignore
├── docs/
│   ├── 12_PersonalCapabilityOS_IndependentSiteMVP_20260617.md
│   └── 13_PersonalCapabilityOS_IndependentSiteImplementation_20260617.md
└── site/
    ├── astro.config.mjs
    ├── package.json
    ├── tsconfig.json
    └── src/
        ├── pages/
        │   └── index.astro
        └── styles/
            └── global.css
```

## 4. 技术选型

### Astro

选择 Astro 的原因：

1. 默认输出静态文件，适合 GitHub Pages。
2. MVP 首屏和内容页不需要复杂客户端状态。
3. 后续可以自然扩展文章、案例、产品页。
4. 依赖面较小，适合 one person company 长期维护。

### GitHub Pages

部署方式：

1. 用户主页仓库：`yongfang190-eng.github.io`
2. 目标远程：`git@github.com:yongfang190-eng/yongfang190-eng.github.io.git`
3. 目标域名：`https://yongfang190-eng.github.io/`
4. Pages Source：GitHub Actions

因为使用用户主页模式，Astro 的 `base` 保持 `/`。

## 5. 文件职责

### `site/package.json`

职责：

1. 定义 Astro 项目。
2. 提供开发、构建、预览、检查命令。

核心命令：

```bash
npm run dev
npm run build
npm run preview
npm run check
```

### `site/astro.config.mjs`

职责：

1. 配置站点域名。
2. 配置静态输出。
3. 保持 GitHub 用户主页的根路径部署。

关键配置：

```js
site: "https://yongfang190-eng.github.io"
base: "/"
output: "static"
```

### `site/src/pages/index.astro`

职责：

1. 首页内容结构。
2. 六层能力 OS 数据。
3. 双入口产品数据。
4. 公开工作流证据。
5. Coffee Chat 区块。
6. 站内表单与 `mailto:` 提交逻辑。

页面区块：

1. Hero
2. Manifest
3. Capability OS
4. Offers
5. Proof of Work
6. Coffee Chat
7. Intake Form
8. FAQ

### `site/src/styles/global.css`

职责：

1. 全站视觉系统。
2. 响应式布局。
3. 首屏、卡片、表单、FAQ 样式。
4. 页面进入动效和 hover 动效。

视觉方向：

`编辑部档案柜 + 个人操作系统`

避免：

1. 默认 SaaS 模板感。
2. 泛紫色白底渐变。
3. 过度圆角卡片堆叠。
4. 只有系统字体的默认排版。

### `.github/workflows/deploy.yml`

职责：

1. 监听 `main` 分支推送。
2. 在 `site/` 下安装依赖。
3. 构建 Astro 静态站。
4. 上传 `site/dist` 到 GitHub Pages。
5. 使用 `actions/deploy-pages@v4` 发布。

触发范围：

```yaml
paths:
  - "site/**"
  - ".github/workflows/deploy.yml"
```

### `.gitignore`

职责：

1. 排除 `.DS_Store`。
2. 排除依赖目录。
3. 排除构建产物。
4. 排除本地 Astro 缓存。

## 6. 页面内容实现

### Hero

主句：

`把真实问题变清楚，把下一步动作变轻。`

副句：

`这里记录一个人的赚钱、成长、传播和连接实验：用 AI 提速执行，用慢思考定义价值，把一次交付沉淀成可复用的能力资产。`

主 CTA：

1. 查看双入口
2. 发起连接

状态卡：

1. `STATUS PUBLIC MVP`
2. `DOMAIN yongfang190-eng.github.io`
3. `MODE signal -> product -> asset`
4. `RULE no fuzzy middle value`

### 六层能力 OS

六层固定为：

1. Signal：识别真实问题。
2. Judgment：选择高价值问题。
3. Project：变成可交付任务。
4. Execution：借助 AI 快速执行。
5. Sedimentation：沉淀成资产。
6. Enlargement：放大为业务。

### 双入口产品

#### 商家诊断单

定位：

`给发了内容却没人来问的中小商家，先看清卡在卖点、主页还是咨询入口。`

价格：

`399-599`

交付物：

1. 账号现状诊断。
2. 主页简介改写建议。
3. 10 条优先选题。
4. 咨询入口修正建议。

边界：

`不做代运营，不承诺爆单，不提供无限改稿。`

#### 旺自己工具包

定位：

`给总想重启自己、但总被生活耗掉的人，一套低能量也能执行的状态重建工具。`

价格：

`19.9`

交付物：

1. 低能量自救清单。
2. 表达与边界模板。
3. 30 天重建打卡表。

边界：

`不承诺改命，不替代心理咨询，不提供一对一陪伴。`

### Coffee Chat

定位：

`轻量连接，不制造运营债。`

边界：

1. 是同频交流。
2. 不是长期陪跑。
3. 不是社群承诺。
4. 不作为咨询产品替代。

### 表单

字段：

1. `name`
2. `contact`
3. `intent`
4. `current_problem`
5. `budget_or_priority`
6. `source`

`intent` 可选值：

1. `merchant_diagnosis`
2. `self_rebuild_toolkit`
3. `coffee_chat`

提交方式：

1. 阻止默认提交。
2. 读取表单字段。
3. 生成邮件标题和正文。
4. 使用 `mailto:yongfang190@gmail.com` 打开邮件客户端。

后续替换选项：

1. GitHub Issues
2. Formspree
3. Netlify Forms
4. 自建 API

## 7. 本地运行流程

进入站点目录：

```bash
cd "/Users/a1-6/Documents/New project 3/site"
```

安装依赖：

```bash
npm install
```

运行开发服务器：

```bash
npm run dev
```

构建静态产物：

```bash
npm run build
```

预览构建结果：

```bash
npm run preview
```

类型和 Astro 检查：

```bash
npm run check
```

## 8. GitHub 发布流程

当前本地仓库状态：

1. 本地已有 Git 仓库。
2. 当前分支为 `main`。
3. 当前远程 `origin` 已绑定到 `git@github.com:yongfang190-eng/yongfang190-eng.github.io.git`。
4. GitHub 上 `yongfang190-eng/yongfang190-eng.github.io` 仓库尚未确认存在；若未创建，直接 push 会失败。
5. 本机未安装 `gh` CLI。
6. `site/package-lock.json` 已生成。
7. `npm run build` 已通过。
8. `npm run check` 已通过。
9. `npm audit --audit-level=high --omit=dev` 未发现高危或中危生产依赖问题。
10. 已用 Playwright 验证桌面端和移动端首屏、CTA 意图预选和表单路径。

如果远程仓库已创建，绑定远程：

```bash
git remote add origin git@github.com:yongfang190-eng/yongfang190-eng.github.io.git
```

推送：

```bash
git push -u origin main
```

如果远程仓库不存在，需要先在 GitHub 创建：

```text
Repository name: yongfang190-eng.github.io
Visibility: public
Pages: GitHub Actions
```

发布后访问：

```text
https://yongfang190-eng.github.io/
```

## 9. 验收清单

### 内容验收

1. 首屏 5 秒内能看懂站点定位。
2. 双入口产品没有混成一个模糊服务。
3. 每个产品都有价格、适合对象、交付物和边界。
4. Coffee Chat 没有被包装成社群或长期陪跑。
5. 没有收益保证、爆单承诺、心理治疗承诺或灰产导流。

### 功能验收

1. `npm run build` 成功。
2. `npm run check` 成功。
3. 首页在桌面端可读。
4. 首页在移动端可读。
5. CTA 能跳转到对应区块。
6. 表单能生成邮件。
7. GitHub Actions 能发布 `site/dist`。

### 部署验收

1. GitHub Pages workflow 运行成功。
2. `https://yongfang190-eng.github.io/` 可访问。
3. 首页资源路径正确。
4. 刷新页面不出现 404。
5. 移动端首屏 CTA 可见。

## 10. 当前注意事项

1. `npm install` 曾在 `sharp` 安装脚本阶段长时间无输出，但最终安装成功。
2. `npm audit --audit-level=high --omit=dev` 只报告 2 个低危项，来源是 esbuild 在 Windows 开发服务器场景的 advisory；当前静态生产构建不直接受影响。
3. 不建议执行 `npm audit fix --force`，因为它会强制降级 Astro 到 breaking change 路径。
4. 仓库中已有业务资料、信号池和参考资料，推送公开 GitHub 前应确认哪些内容允许公开。
5. 如果只希望公开站点代码，建议新建干净仓库或只把 `site/`、`docs/`、`.github/` 中必要文件推送到用户主页仓库。
6. 当前表单是 `mailto:` MVP，不具备后台记录能力。

## 11. 下一步执行顺序

推荐顺序：

1. 创建远程仓库 `yongfang190-eng.github.io`，如果尚未创建。
2. 只暂存站点相关文件，避免把业务资料、信号池和参考资料公开推送。
3. 推送到 `main`。
4. 在 GitHub Pages 中选择 GitHub Actions 发布。
5. 访问 `https://yongfang190-eng.github.io/` 完成线上验收。

建议首批暂存范围：

```bash
git add .gitignore .github/workflows/deploy.yml docs/12_PersonalCapabilityOS_IndependentSiteMVP_20260617.md docs/13_PersonalCapabilityOS_IndependentSiteImplementation_20260617.md site/astro.config.mjs site/package.json site/package-lock.json site/tsconfig.json site/src/pages/index.astro site/src/styles/global.css
```
