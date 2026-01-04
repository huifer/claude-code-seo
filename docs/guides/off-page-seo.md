# 站外 SEO 指南

本指南介绍如何通过外链建设、客座博客和其他站外策略提升网站的搜索引擎表现。

---

## 📋 目录

- [站外 SEO 概述](#站外-seo-概述)
- [竞争对手外链分析](#竞争对手外链分析)
- [断链建设](#断链建设)
- [摩天大楼技术](#摩天大楼技术)
- [HARO 策略](#haro-策略)
- [客座博客](#客座博客)
- [行业目录提交](#行业目录提交)
- [社交信号](#社交信号)

---

## 站外 SEO 概述

站外 SEO 指在网站外部进行的优化活动，主要是建立高质量的外链。

### 为什么重要

- ✅ 提升搜索排名
- ✅ 增加网站权威性
- ✅ 带来推荐流量
- ✅ 建立品牌影响力

### 外链质量因素

| 因素 | 高质量 | 低质量 |
|------|-------|--------|
| 域名权威性 | DA 50+ | DA < 20 |
| 相关性 | 高相关 | 不相关 |
| 链接类型 | Dofollow | Nofollow |
| 位置 | 正文内容 | 页脚/侧边栏 |
| 锚文本 | 自然 | 精确匹配/过度优化 |

---

## 竞争对手外链分析

### 使用命令

```bash
/competitor-backlinks https://competitor.com --deep
```

### 分析步骤

**1. 识别竞争对手**

```bash
# 找到主要竞争对手
关键词: "SEO 优化工具"
├─ competitor1.com
├─ competitor2.com
└─ competitor3.com
```

**2. 分析外链来源**

```bash
/competitor-backlinks https://competitor1.com --deep
```

输出：
```
📊 外链分析报告

竞争对手: competitor1.com
总外链数: 1,234
域名权威性: DA 65

🔍 高价值外链来源
├─ techcrunch.com (DA 94) ⭐⭐⭐⭐⭐
├─ producthunt.com (DA 89) ⭐⭐⭐⭐⭐
├─ moz.com (DA 91) ⭐⭐⭐⭐⭐
├─ backlinko.com (DA 85) ⭐⭐⭐⭐⭐
└─ medium.com (DA 96) ⭐⭐⭐⭐⭐

💡 获取机会
├─ [ ] TechCrunch 可以评测我们的产品
├─ [ ] Product Hunt 适合发布
├─ [ ] Moz 社区可以投稿客座文章
└─ [ ] Medium 可以发布原创内容
```

**3. 制定策略**

```markdown
## 外链接取策略

优先级 P0（高 DA，易获取）
├─ [ ] Product Hunt 发布
├─ [ ] Medium 客座文章
└─ [ ] 行业博客投稿

优先级 P1（中 DA，中等难度）
├─ [ ] Moz 社区参与
├─ [ ] Reddit AMA
└─ [ ] Hacker News 讨论

优先级 P2（低 DA，长期建设）
├─ [ ] 问答平台活跃
├─ [ ] 论坛参与
└─ [ ] 社交媒体互动
```

---

## 断链建设（Broken Link Building）

### 流程

**1. 找到断链**

```bash
/broken-links --niche "SEO"
```

**2. 联系网站管理员**

使用模板：[断链建设邮件模板](../../templates/broken-link-outreach.md)

**3. 提供替代内容**

```markdown
主题: 发现您网站上有断链 - 提供替代资源

Hi [姓名],

我最近浏览您的网站 [网站名]，发现了一些很有价值的内容！

不过我注意到有一篇文章中的链接已经失效：
[文章标题]: [URL]
失效链接: [断链 URL]

我最近写了一篇关于 [主题] 的综合指南，
可能是一个很好的替代资源：
[你的内容 URL]

如果您觉得有价值，可以考虑替换。
我想这会对您的读者有帮助。

祝好，
[你的名字]
```

---

## 摩天大楼技术（Skyscraper Technique）

### 步骤

**1. 找到优秀内容**

```bash
# 分析竞争对手的流行内容
/competitor-backlinks https://competitor.com --deep
```

**2. 创建更好的内容**

```markdown
## 原内容 vs 我们的内容

竞争对手文章：
├─ 1,500 字
├─ 基础技巧
├─ 无截图
└─ 2 年前更新

我们的内容：
├─ 3,000+ 字 ✅
├─ 详细步骤 + 代码示例 ✅
├─ 多张截图和视频 ✅
└─ 持续更新 ✅
```

**3. 推广内容**

```bash
/skyscraper --topic "SEO 优化" --template
```

使用模板：[摩天大楼推广邮件](../../templates/skyscraper-pitch.md)

---

## HARO 策略

### HARO（Help a Reporter Out）

记者和作家的资源平台，通过回答记者问题获得媒体引用。

### 使用命令

```bash
/haro-opportunities --category "技术" --recent
```

### 回应技巧

**1. 快速响应**

```markdown
⚡ HARO 机会：SEO 优化工具

记者：TechCrunch
截止：24 小时内

问题：什么是 2025 年最重要的 SEO 趋势？

✅ 快速回应（2 小时内）
❌ 慢速回应（20 小时后）
```

**2. 简明扼要**

```markdown
主题: Re: SEO 优化工具

Hi [记者姓名],

关于 2025 年 SEO 趋势，我认为最关键的是：

1. **AI 辅助 SEO** - 使用 Claude、ChatGPT 等工具
   进行关键词研究和内容优化

2. **E-E-A-T 权威性** - Google 更重视内容质量和
   作者专业性

3. **Core Web Vitals** - 用户体验成为排名重要因素

我是 Claude Code SEO 的创始人，我们的工具帮助
5,000+ 开发者优化网站 SEO。

如需更多信息，请随时联系。

[你的名字]
[你的头衔]
[联系方式]
```

**3. 提供价值**

使用模板：[HARO 响应模板](../../templates/haro-response.md)

---

## 客座博客

### 寻找机会

```bash
# 搜索客座博客机会
site:github.com "contributing" SEO
inurl:write-for-us "SEO"
intitle:"guest post" "SEO optimization"
```

使用技能：[guest-blogger](../../skills/guest-blogger/SKILL.md)

### 投稿流程

**1. 研究目标博客**

```markdown
博客名称: TechBlog
├─ 受众: 开发者和 SEO 从业者
├─ 话题: 技术 SEO、工具推荐
├─ 字数要求: 1,500-2,500 字
└─ 回复时间: 1-2 周
```

**2. 提交提案**

使用模板：[客座博客 Pitch](../../templates/guest-blog-pitch.md)

**3. 撰写内容**

```markdown
## 客座文章结构

1. **吸引人的标题**
   "10 个 Next.js SEO 优化的最佳实践"

2. **简短介绍**
   2-3 句话说明文章价值

3. **正文内容**
   清晰的结构，代码示例，截图

4. **作者简介**
   简短的个人介绍 + 链接

5. **行动号召**
   鼓励读者访问你的网站
```

---

## 行业目录提交

### 查找目录

```bash
/directories
```

输出推荐目录网站。

### 提交策略

**高优先级目录：**
- GitHub (开源项目)
- Product Hunt
- Hacker News
- Reddit (r/SEO)
- Indie Hackers

**中优先级目录：**
- 行业特定目录
- 本地商业目录
- 工具聚合网站

**低优先级目录：**
- 通用目录
- 付费目录（谨慎）

---

## 社交信号

### 社交媒体策略

**1. 内容分享**

```markdown
分享频率：
├─ Twitter: 每日 3-5 条
├─ LinkedIn: 每周 2-3 条
└─ Facebook: 每周 1-2 条

内容类型：
├─ 博客文章链接
├─ 案例研究
├─ 行业见解
└─ 互动问答
```

**2. 参与讨论**

```markdown
参与平台：
├─ Reddit (r/SEO, r/webdev)
├─ Hacker News
├─ Indie Hackers
└─ LinkedIn Groups
```

**3. 影响者合作**

```bash
# 品牌提及监测
/brand-entions

# 联系模板
/brand-mention-outreach
```

使用模板：[品牌提及推广邮件](../../templates/brand-mention-outreach.md)

---

## 外链跟踪

### 管理外链接取进度

```bash
/link-tracker --add
```

使用模板：[外链跟踪表格](../../templates/link-tracking-sheet.md)

### 跟踪指标

```markdown
外链接取记录

| 日期 | 目标网站 | DA | 状态 | 预期 |
|------|---------|-----|------|------|
| 1/5 | example.com | 65 | 已联系 | 等待回复 |
| 1/8 | blog.com | 50 | 已获得 | ✅ |
| 1/10 | news.com | 80 | 草稿中 | 1 周内 |
```

---

## 最佳实践

### 1. 质量优先

```markdown
✅ 高质量外链
├─ 相关性高
├─ DA 50+
├─ 真实流量
└─ Dofollow

❌ 避免低质量外链
├─ 链接农场
├─ 私人博客网络（PBN）
├─ 购买链接
└─ 自动化工具
```

### 2. 自然增长

```markdown
外链接取速度：
├─ 新网站: 每月 5-10 个
├─ 成长期: 每月 10-20 个
└─ 成熟期: 每月 20-30 个

锚文本分布：
├─ 60% 品牌词 / URL
├─ 20% 长尾词
├─ 15% 相关关键词
└─ 5% 精确匹配
```

### 3. 多样化

```markdown
外链接入类型：
├─ 客座博客: 30%
├─ 社交媒体: 25%
├─ 目录提交: 15%
├─ 媒体提及: 15%
├─ 论坛参与: 10%
└─ 其他: 5%
```

---

## 🔧 实用命令

```bash
# 竞争对手分析
/competitor-backlinks [URL] [--deep]

# 断链建设
/broken-links [--niche <主题>] [--template]

# 摩天大楼技术
/skyscraper [--topic <主题>] [--template]

# HARO 机会
/haro-opportunities [--category <分类>] [--recent]

# 外链跟踪
/link-tracker [--add] [--status] [--report]
```

---

## 📚 相关资源

- [Moz 外链建设指南](https://moz.com/beginners-guide-to-link-building)
- [Backlinko 外链策略](https://backlinko.com/link-building)
- [Ahrefs 外链分析](https://ahrefs.com/backlink-checker)

---

**相关指南：**
- [E-E-A-T 建设指南](ee-at-building.md)
- [内容策略指南](content-strategy.md)

---

**需要帮助？** 访问 [GitHub Issues](https://github.com/huifer/claude-code-seo/issues)
