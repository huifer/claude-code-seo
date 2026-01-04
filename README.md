# Claude Code SEO Assistant

<div align="center">

**一个权威性的 SEO 助手工具，为 Next.js 项目提供全面的 SEO 优化支持**

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/your-repo)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Next.js](https://img.shields.io/badge/Next.js-Ready-black.svg)](https://nextjs.org/)

</div>

## 📋 目录

- [功能特性](#功能特性)
- [快速开始](#快速开始)
- [安装方式](#安装方式)
- [使用方法](#使用方法)
- [核心功能](#核心功能)
- [评分系统](#评分系统)
- [双语支持](#双语支持)
- [贡献指南](#贡献指南)

---

## 🚀 功能特性

### 核心功能

- **🔍 自动检测** - 自动识别 Next.js 路由系统（App Router / Pages Router）
- **🌐 双语支持** - 支持中文和英文 SEO 优化建议
- **📊 SEO 评分** - 100 分制评分系统，覆盖 6 个维度
- **⚡ 快速分析** - 一键生成 SEO 审计报告

### SEO 功能模块

#### 1. 基础 SEO (P0)
- ✅ 元数据优化（Title, Description, OG, Twitter Cards）
- ✅ 结构化数据生成和验证
- ✅ robots.txt 和 llm.txt 生成
- ✅ 图片优化检查

#### 2. 内容优化 (P0)
- ✅ 标题结构分析（H1-H6）
- ✅ 关键词密度和分布
- ✅ 内链机会识别
- ✅ 可读性评估

#### 3. E-E-A-T 权威性建设 ⭐
- ✅ 经验（Experience）评估
- ✅ 专业能力（Expertise）检查
- ✅ 权威性（Authoritativeness）分析
- ✅ 信任度（Trustworthiness）审计
- ✅ 作者简介页面生成

#### 4. 内容策略 ⭐
- ✅ 支柱页面（Pillar Pages）分析
- ✅ 集群内容（Topic Clusters）建议
- ✅ 内容日历规划
- ✅ 关键词蚕食检测
- ✅ Featured Snippets 优化

#### 5. 客座博客
- ✅ 机会搜索和分析
- ✅ 投稿邮件模板
- ✅ Google 高级搜索语法生成

#### 6. 站外 SEO ⭐
- ✅ 竞争对手外链分析
- ✅ 断链建设策略
- ✅ 摩天大楼技术实施
- ✅ HARO 机会分析
- ✅ 行业目录提交
- ✅ 社交信号分析
- ✅ 品牌提及监测
- ✅ 外链跟踪管理

#### 7. 本地 SEO ⭐
- ✅ NAP 一致性检查
- ✅ 本地关键词优化
- ✅ Google Business Profile 优化
- ✅ LocalBusiness Schema 生成
- ✅ 地图嵌入代码

---

## 🏁 快速开始

### 前提条件

- Claude Code CLI 已安装
- Next.js 项目（推荐）
- 或者任何 Web 项目

### 三种安装方式

#### 1. Plugin 模式（推荐）

```bash
# 克隆仓库到你的插件目录
git clone https://github.com/your-repo/claude-code-seo.git \
  ~/.claude/plugins/claude-seo-assistant

# 或者手动复制
cp -r claude-code-seo ~/.claude/plugins/
```

#### 2. 项目级配置

```bash
# 复制到你的项目根目录
cp -r claude-code-seo /path/to/your/project/.claude-seo/

# 在 Claude Code 中启动项目时自动加载
```

#### 3. 个人级配置

```bash
# 复制到用户配置目录
cp -r claude-code-seo ~/claude-code-seo/
```

---

## 💡 使用方法

### Skills（自动触发）

Skills 会在检测到相关上下文时自动激活：

```
# 当你打开或编辑包含元数据的文件时
metadata-optimizer 和 seo-auditor 会自动分析
```

### Slash Commands（手动调用）

#### 基础 SEO 命令

```bash
# 快速 SEO 检查
/seo-check [文件路径]

# 全面 SEO 审计
/seo-audit [目录路径]

# 生成元数据
/metadata [页面路径]

# 生成结构化数据
/structured-data [页面路径] [schema-type]

# 生成 robots.txt
/robots-txt [域名]

# 生成 llm.txt
/llm-txt [--verbose]
```

#### 内容策略命令

```bash
# 内容策略分析
/content-strategy [--deep-analysis]

# 支柱页面分析
/pillar-pages [主题] [--analyze]

# 集群内容分析
/topic-clusters [--analyze] [--suggest]

# E-E-A-T 审计
/ee-audit [--detailed]

# 生成作者简介
/author-bio [作者姓名]
```

#### 站外 SEO 命令

```bash
# 竞争对手外链分析
/competitor-backlinks [竞争对手URL] [--deep]

# 断链建设
/broken-links [--niche <主题>] [--template]

# 摩天大楼技术
/skyscraper [--topic <主题>] [--template]

# HARO 机会
/haro-opportunities [--category <分类>] [--recent]

# 外链跟踪
/link-tracker [--add] [--status] [--report]
```

#### 本地 SEO 命令

```bash
# 本地 SEO 审计
/local-seo-audit [--deep]

# NAP 一致性检查
/nap-check [--standardize]

# 本地关键词优化
/local-keywords [--city <城市>] [--analyze]

# GBP 优化
/gbp-optimizer [--analyze] [--review-template]
```

### Sub-agents（深度分析）

```bash
# 启动 SEO 分析专家
Agent: seo-analyzer

# 启动内容优化专家
Agent: content-optimizer
```

---

## 📦 核心功能

### 1. SEO 评分系统

工具会生成 0-100 分的 SEO 评分，涵盖 6 个维度：

```
SEO 评分: 78/100

├─ 元数据完整性: 18/20
├─ 结构化数据: 12/15
├─ 内容质量: 20/25
├─ E-E-A-T 权威性: 14/20
├─ 内容策略: 6/10
└─ 技术 SEO: 8/10

优先修复建议：
1. [E-E-A-T] 添加案例研究和实际经验展示 (+2 分)
2. [E-E-A-T] 完善作者信息和关于页面 (+2 分)
3. [内容策略] 优化集群内容的内部链接结构 (+2 分)
```

### 2. 自动路由检测

工具会自动检测你的 Next.js 项目使用的路由系统：

```
检测到 Next.js App Router
扫描目录: app/
发现 15 个页面和 10 个组件
```

### 3. 双语 SEO 建议

根据内容语言提供差异化建议：

```
检测到中文内容
- Title 建议: 20-30 字符
- 关键词密度: 2-4%
- 搜索引擎: 百度、搜狗、Google

检测到英文内容
- Title 建议: 50-60 字符
- 关键词密度: 1-2%
- 搜索引擎: Google、Bing
```

---

## 📊 文件结构

```
claude-code-seo/
├── .claude-plugin/
│   └── plugin.json              # Plugin 配置
├── skills/                      # 7 个 Skills
│   ├── metadata-optimizer/
│   ├── seo-auditor/
│   ├── structured-data/
│   ├── content-optimizer/
│   ├── guest-blogger/
│   ├── off-page-seo/           ⭐
│   └── local-seo/              ⭐
├── commands/                    # 27 个 Slash Commands
│   ├── seo-check.md
│   ├── seo-audit.md
│   ├── metadata.md
│   └── ...
├── agents/                      # 2 个 Sub-agents
│   ├── seo-analyzer.md
│   └── content-optimizer.md
├── templates/                   # 13 个模板
│   ├── guest-blog-pitch.md
│   ├── author-bio-template.md  ⭐
│   ├── broken-link-outreach.md ⭐
│   └── ...
├── resources/                   # 5 个资源文件
│   ├── guest-blog-sources.md
│   ├── ee-at-checklist.md      ⭐
│   └── ...
└── README.md
```

**总计：56 个文件**

---

## 🎯 评分系统详解

### 评分维度

| 维度 | 分数 | 说明 |
|------|------|------|
| 元数据完整性 | 20 | Title、Description、OG、Twitter Cards |
| 结构化数据 | 15 | JSON-LD、必需字段、验证 |
| 内容质量 | 25 | 标题结构、长度、关键词、链接、多媒体 |
| E-E-A-T 权威性 | 20 | 经验、专业能力、权威性、信任度 |
| 内容策略 | 10 | 集群结构、日历、关键词蚕食 |
| 技术 SEO | 10 | robots.txt、图片、URL、移动友好 |

### 优先级建议

根据评分差异，工具会提供优先级排序的修复建议：

```
🔴 高优先级（+3 分以上）
- 缺少关键的元数据
- 没有结构化数据
- E-E-A-T 权威性严重不足

🟡 中优先级（+1-2 分）
- 优化现有元数据
- 添加 Featured Snippets
- 改进内链结构

🟢 低优先级（+1 分以下）
- 图片 alt 优化
- 社交分享按钮
- 页面加载速度
```

---

## 🌏 双语支持

### 支持的语言

- 🇨🇳 简体中文（zh-CN）
- 🇺🇸 英语（en-US）

### 语言检测

工具会自动检测内容语言：

1. 分析中文字符比例
2. 检查 HTML lang 属性
3. 识别 URL 结构（/zh/、/en/）

### 差异化建议

| 功能 | 中文 SEO | 英文 SEO |
|------|---------|---------|
| Title 长度 | 20-30 字符 | 50-60 字符 |
| Description | 70-80 字符 | 150-160 字符 |
| 关键词密度 | 2-4% | 1-2% |
| 搜索引擎 | 百度、搜狗 | Google、Bing |
| 标题结构 | H1-H4 | H1-H6 |

---

## 📚 使用示例

### 示例 1: 快速 SEO 检查

```bash
# 检查当前目录
/seo-check

输出：
✅ 扫描完成
📄 发现 12 个页面
⚠️  3 个页面缺少 Description
⚠️  5 个页面标题过长
✅ 10 个页面有 OG 标签
```

### 示例 2: E-E-A-T 审计

```bash
/ee-audit --detailed

输出：
E-E-A-T 总评分: 65/100

专业度展示: 15/25
⚠️  缺少案例研究
✅ 技术准确性良好
❌ 作者信息不完整

权威性建立: 18/25
✅ 内容独特
⚠️  外部引用不足
⚠️  支柱页面不完整

信任度建设: 20/25
✅ 内容定期更新
✅ 数据来源透明
✅ 联系信息清晰
```

### 示例 3: 本地 SEO 审计

```bash
/local-seo-audit

输出：
✅ 检测到本地商家信息
📍 地址: 123 Main Street, San Francisco, CA 94102
📞 电话: +1 (415) 555-0123

NAP 一致性: ⚠️ 发现 2 处不一致
- 页脚: "San Francisco" vs "SF"
- 关于页面: "+1 415" vs "(415)"

本地关键词建议:
✓ plumber san francisco
✓ san francisco plumbing services
✓ emergency plumber 94102
✓ best plumber in san francisco

GBP 优化: 缺少 3 项关键信息
- [ ] 营业时间
- [ ] 商家照片
- [ ] Q&A 部分
```

---

## 🤝 贡献指南

我们欢迎所有形式的贡献！

### 贡献方式

1. 报告 Bug
2. 提出新功能建议
3. 提交代码改进
4. 完善文档
5. 分享使用经验

### 开发流程

1. Fork 本仓库
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 开启 Pull Request

### 代码规范

- 遵循现有代码风格
- 添加适当的注释
- 更新相关文档
- 确保所有功能正常工作

---

## 📝 许可证

本项目采用 MIT 许可证 - 查看 [LICENSE](LICENSE) 文件了解详情

---

## 🙏 致谢

- [Next.js](https://nextjs.org/) - React 框架
- [Schema.org](https://schema.org/) - 结构化数据标准
- [Google Search Central](https://developers.google.com/search) - SEO 指南

---

## 📮 联系方式

- GitHub Issues: [提交问题](https://github.com/your-repo/issues)
- Email: your-email@example.com
- Website: [https://yourwebsite.com](https://yourwebsite.com)

---

<div align="center">

**让 SEO 优化变得简单高效** ⚡

Made with ❤️ by Claude Code SEO Team

</div>
