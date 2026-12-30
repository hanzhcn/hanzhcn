<div align="center">

# 老韩AI

**「一个 BOT 获客，一个 BOT 成交」· 把 AI 工程与内容生产做成可复用的实战工具**

AI 增长与内容自动化实践者 · Agent Skills 作者 · 只开源自己每天高频在用的东西

[![Website](https://img.shields.io/badge/官网-laohan.ai-0f172a?style=flat-square)](https://laohan.ai)
[![Digital Human](https://img.shields.io/badge/数字人口播-a.hanzhenhua.com-1d4ed8?style=flat-square)](https://a.hanzhenhua.com)
[![Prompts](https://img.shields.io/badge/提示词速查-prompt.hanzhenhua.com-0e7490?style=flat-square)](https://prompt.hanzhenhua.com)
[![GitHub followers](https://img.shields.io/github/followers/hanzhcn?style=flat-square&label=Followers&color=0e7490)](https://github.com/hanzhcn?tab=followers)
[![Douyin](https://img.shields.io/badge/抖音-老韩AI-black?style=flat-square&logo=tiktok&logoColor=white)](https://www.douyin.com/user/MS4wLjABAAAAH5yUDz1lRwM158jy-QNImv77MnxI7fcCyJDfciEdkvM)
[![Bilibili](https://img.shields.io/badge/B站-老韩AI-00A1D6?style=flat-square&logo=bilibili&logoColor=white)](https://space.bilibili.com/3546393739478)

</div>

---

## 🌐 在线产品与公开站点

| 产品 / 站点 | 入口 | 一句话介绍 |
|---|---|---|
| **老韩AI 官网** | [laohan.ai](https://laohan.ai) | **「一个 BOT 获客，一个 BOT 成交」**—— 数字人公域获客 + 微信私域 7×24 接待跟单的完整落地闭环与真实行业案例 |
| **数字人口播智能体** | [a.hanzhenhua.com](https://a.hanzhenhua.com) | **「少一点重复拍摄，多一点爆款复刻」**（中科数驱 × 老韩AI）—— 录一次形象和声音，持续产出配音、口型与字幕成片 |
| **老韩 AI 提示词速查站** | [prompt.hanzhenhua.com](https://prompt.hanzhenhua.com) | **38 条高密度工程与深度思考 Prompt** —— 零依赖纯静态、秒开、一键填空复制，支持 Claude Code / Codex / Antigravity 等全宿主 |

---

## 🛠️ 开源项目

### 1. [laohan-skills](https://github.com/hanzhcn/laohan-skills)

**老韩自用并开源的 9 个实战 Agent Skills** — 不放凑数的提示词壳子，覆盖 30+ 平台视频/文章下载与离线转写、防 AI 瞎编的三路联网查证、`/goal` 任务书拆解，以及口播稿、抖音合规扫描、B-roll 素材、CosyVoice3 音色与爆款评分全链路。支持 Claude Code / Antigravity / Codex / Paseo。

[![Stars](https://img.shields.io/github/stars/hanzhcn/laohan-skills?style=flat-square&label=stars&color=f59e0b)](https://github.com/hanzhcn/laohan-skills/stargazers)
[![Skills](https://img.shields.io/badge/curated_skills-9-2563eb?style=flat-square)](https://github.com/hanzhcn/laohan-skills)
[![License](https://img.shields.io/github/license/hanzhcn/laohan-skills?style=flat-square&label=license)](https://github.com/hanzhcn/laohan-skills/blob/main/LICENSE)

```bash
# 按需挑选安装（推荐）
npx skills add hanzhcn/laohan-skills --skill laohan-xiazai --skill laohan-sousuo --skill laohan-leader
```

### 2. [laohan-skillsdoctor](https://github.com/hanzhcn/laohan-skillsdoctor)

**本地只读 AI Agent Skills 体检与运行证据仪表盘** — 一眼看清所有 skills 的真实来源（自动识别本地 Git 仓、npx、插件与工具托管），揪出失效断链、插件副本污染、双份实体与 Git 漂移，并分开核验宿主真实可见、调用记录与场景验收回执。

[![Stars](https://img.shields.io/github/stars/hanzhcn/laohan-skillsdoctor?style=flat-square&label=stars&color=f59e0b)](https://github.com/hanzhcn/laohan-skillsdoctor/stargazers)
[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![License](https://img.shields.io/github/license/hanzhcn/laohan-skillsdoctor?style=flat-square&label=license)](https://github.com/hanzhcn/laohan-skillsdoctor/blob/main/LICENSE)

```bash
git clone https://github.com/hanzhcn/laohan-skillsdoctor.git
cd laohan-skillsdoctor && npm install && npm run dev
```

### 3. [laohan-prompts](https://github.com/hanzhcn/laohan-prompts)

**老韩 AI 提示词速查站开源源码** — 38 条围绕「开发高频 → 前端体验 → 深度重构 → 调研学习 → 思辨决策」打磨的实战提示词，零外部依赖、纯静态可一键自部署，与 `laohan-skills` 无缝联动。

[![Live](https://img.shields.io/badge/Live-prompt.hanzhenhua.com-0e7490?style=flat-square)](https://prompt.hanzhenhua.com)
[![Prompts](https://img.shields.io/badge/prompts-38-16a34a?style=flat-square)](https://github.com/hanzhcn/laohan-prompts)

---

## 技术栈

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Claude Code](https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square)
![OpenAI Codex](https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white)

## GitHub 数据

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=hanzhcn&show_icons=true&theme=github_dark&hide_border=true&include_all_commits=true" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=hanzhcn&show_icons=true&theme=default&hide_border=true&include_all_commits=true" />
  <img alt="GitHub Stats" height="150" src="https://github-readme-stats.vercel.app/api?username=hanzhcn&show_icons=true&theme=default&hide_border=true&include_all_commits=true" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=hanzhcn&layout=compact&theme=github_dark&hide_border=true&langs_count=8" />
  <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=hanzhcn&layout=compact&theme=default&hide_border=true&langs_count=8" />
  <img alt="Top Languages" height="150" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hanzhcn&layout=compact&theme=default&hide_border=true&langs_count=8" />
</picture>

</div>

## 找到我

| 平台 | 入口 |
|------|------|
| 官网 | [laohan.ai](https://laohan.ai) |
| 数字人口播平台 | [a.hanzhenhua.com](https://a.hanzhenhua.com) |
| 提示词速查站 | [prompt.hanzhenhua.com](https://prompt.hanzhenhua.com) |
| 抖音 | [老韩AI](https://www.douyin.com/user/MS4wLjABAAAAH5yUDz1lRwM158jy-QNImv77MnxI7fcCyJDfciEdkvM) |
| B站 | [老韩AI](https://space.bilibili.com/3546393739478) |
| GitHub | [@hanzhcn](https://github.com/hanzhcn) |

---

<div align="center">
<sub>AI 没有人情世故，但做 AI 工具需要人情味。</sub>
</div>
