# E-E-A-T 权威性建设指南

本指南详细介绍如何提升网站的经验（Experience）、专业能力（Expertise）、权威性（Authoritativeness）和信任度（Trustworthiness）。

---

## 📋 目录

- [E-E-A-T 概述](#e-e-a-t-概述)
- [经验（Experience）](#经验experience)
- [专业能力（Expertise）](#专业能力expertise)
- [权威性（Authoritativeness）](#权威性authoritativeness)
- [信任度（Trustworthiness）](#信任度trustworthiness)

---

## E-E-A-T 概述

E-E-A-T 是 Google 评估内容质量和网站权威性的重要框架。

### 为什么重要

- ✅ YMYL（Your Money or Your Life）内容的关键
- ✅ 影响搜索排名
- ✅ 建立用户信任
- ✅ 长期品牌建设

### 评分占比

在 SEO 评分系统中，E-E-A-T 占 **20/100 分**。

---

## 经验（Experience）

### 展示真实经验

**1. 案例研究**

```markdown
## SEO 优化实战案例

### 背景
某电商网站，日访问量 500，转化率 0.5%

### 实施过程
#### 第 1-2 周：技术 SEO
- 实施结构化数据
- 优化页面加载速度
- 修复 404 错误

#### 第 3-4 周：内容优化
- 优化产品描述
- 添加用户指南
- 创建 FAQ 页面

### 结果
- 3 个月后：日访问 5,000+（10 倍增长）
- 转化率提升至 2.5%（5 倍增长）
- ROI: 850%
```

**2. 失败经验分享**

```markdown
## 我们犯过的错误

❌ 错误 1: 关键词堆砌
2019 年，我们过度优化关键词，导致排名下降。
**教训:** 内容质量优先，关键词自然融入。

❌ 错误 2: 忽视移动端
早期版本没有优化移动体验，损失 40% 移动流量。
**教训:** 移动优先索引至关重要。
```

**3. 数据和结果**

```markdown
## 项目成果展示

| 项目 | 时间 | 流量增长 | 转化率提升 |
|------|------|---------|-----------|
| 电商 A | 3 个月 | +450% | +200% |
| SaaS B | 6 个月 | +890% | +350% |
| 本地商家 C | 2 个月 | +230% | +180% |
```

### 使用命令

```bash
# E-E-A-T 审计
/ee-audit --detailed

# 生成作者简介
/author-bio [作者姓名]
```

---

## 专业能力（Expertise）

### 展示专业资质

**1. 作者简介**

```typescript
// app/about/author/page.tsx
export const metadata = {
  title: '张三 - SEO 专家 | Claude Code SEO',
}

export default function AuthorPage() {
  return (
    <div>
      <h1>张三 - SEO 专家</h1>

      <section>
        <h2>教育背景</h2>
        <p>计算机科学硕士 - 清华大学（2015-2018）</p>
      </section>

      <section>
        <h2>专业认证</h2>
        <ul>
          <li>Google Analytics 认证（2020）</li>
          <li>HubSpot SEO 认证（2021）</li>
          <li> SEMrush SEO 认证（2022）</li>
        </ul>
      </section>

      <section>
        <h2>工作经历</h2>
        <p><strong>高级 SEO 专家</strong> - ABC 公司（2020-至今）</p>
        <p><strong>SEO 专员</strong> - XYZ 公司（2018-2020）</p>
      </section>

      <section>
        <h2>专业技能</h2>
        <ul>
          <li>技术 SEO（Next.js、React）</li>
          <li>内容策略和关键词研究</li>
          <li>数据分析和 A/B 测试</li>
        </ul>
      </section>

      <section>
        <h2>公开发表</h2>
        <ul>
          <li><a href="#">SEO 优化完整指南</a> - 技术博客，2024</li>
          <li><a href="#">Next.js SEO 最佳实践</a> - 开发者大会，2023</li>
        </ul>
      </section>
    </div>
  );
}
```

**2. 技术准确性**

```markdown
## 确保内容准确性

✅ 做法：
- 引用官方文档（Google、Schema.org）
- 链接到权威来源
- 定期更新过时信息
- 提供代码示例和测试结果

❌ 避免：
- 未经验证的声明
- 夸大其词的宣传
- 过时的信息
- 错误的技术建议
```

**3. 持续学习**

```markdown
## 最新 SEO 趋势（2025）

基于 Google 搜索中心最新指南：
- AI 生成内容的 SEO 最佳实践
- E-E-A-T 在 YMYL 内容中的应用
- Core Web Vitals 最新标准
```

---

## 权威性（Authoritativeness）

### 建立行业权威

**1. 外部引用**

```markdown
## 参考资源

我们的方法基于以下权威来源：

- [Google 搜索质量指南](https://developers.google.com/search/docs/essentials/quality-guidelines)
- [Moz SEO 指南](https://moz.com/beginners-guide-to-seo)
- [Backlinko 排名因素研究](https://backlinko.com/google-ranking-factors)
```

**2. 高质量外链**

```bash
# 分析竞争对手外链
/competitor-backlinks https://competitor.com --deep

# 断链建设
/broken-links --niche "SEO"

# 摩天大楼技术
/skyscraper --topic "SEO 优化"
```

**3. 支柱内容**

```markdown
## 我们的支柱内容

完整的 SEO 优化指南，涵盖：
- 技术 SEO
- 内容策略
- 链接建设
- 本地 SEO
- 数据分析
```

**4. 媒体提及**

```markdown
## 媒体报道

我们的工作被以下媒体报道：
- TechCrunch（2024）
- Product Hunt（2024）
- Hacker News（2023）
```

---

## 信任度（Trustworthiness）

### 建立用户信任

**1. 透明的联系信息**

```typescript
// app/contact/page.tsx
export const metadata = {
  title: '联系我们 - Claude Code SEO',
}

export default function ContactPage() {
  return (
    <div>
      <h1>联系我们</h1>

      <section>
        <h2>联系信息</h2>
        <ul>
          <li>📧 Email: contact@claude-code-seo.com</li>
          <li>📱 电话: +1 (415) 555-0123</li>
          <li>📍 地址: 123 Main St, San Francisco, CA 94102</li>
        </ul>
      </section>

      <section>
        <h2>社交媒体</h2>
        <ul>
          <li>Twitter: @claudeseo</li>
          <li>LinkedIn: /company/claude-code-seo</li>
          <li>GitHub: claude-code-seo</li>
        </ul>
      </section>
    </div>
  );
}
```

**2. 隐私政策**

```typescript
// app/privacy/page.tsx
export const metadata = {
  title: '隐私政策 - Claude Code SEO',
}

export default function PrivacyPage() {
  return (
    <div>
      <h1>隐私政策</h1>
      <p>最后更新：2025年1月4日</p>

      <section>
        <h2>信息收集</h2>
        <p>我们收集哪些信息以及如何使用...</p>
      </section>

      <section>
        <h2>Cookies</h2>
        <p>我们如何使用 Cookies...</p>
      </section>

      <section>
        <h2>数据安全</h2>
        <p>我们如何保护您的数据...</p>
      </section>
    </div>
  );
}
```

**3. 用户评价**

```markdown
## 用户评价

### 张三 - CTO, TechCorp
"使用 Claude Code SEO 后，我们的有机流量提升了 300%！"
⭐⭐⭐⭐⭐

### 李四 - 创始人, StartupInc
"强大的工具，易于使用，效果显著。强烈推荐！"
⭐⭐⭐⭐⭐

### 王五 - 营销总监, AgencyCo
"节省了大量时间，SEO 效率提升 5 倍。"
⭐⭐⭐⭐⭐
```

**4. 数据透明**

```markdown
## 我们的方法论

所有优化建议都基于：
- ✅ 真实项目数据
- ✅ A/B 测试结果
- ✅ 行业最佳实践
- ✅ Google 官方指南

我们从不：
- ❌ 使用黑帽 SEO 技术
- ❌ 夸大效果承诺
- ❌ 隐藏重要信息
```

---

## 最佳实践

### 1. 渐进式建设

```
第 1-3 月：基础建设
├─ 创建作者简介
├─ 添加案例研究
└─ 建立联系页面

第 4-6 月：内容建设
├─ 发布支柱内容
├─ 获取外部引用
└─ 收集用户评价

第 7-12 月：权威建设
├─ 建设高质量外链
├─ 媒体报道和提及
└─ 行业影响力
```

### 2. 定期审计

```bash
# 每季度
/ee-audit --detailed

# 评分目标
# 3 个月: 70/100
# 6 个月: 80/100
# 12 个月: 90/100
```

---

## 🔧 实用命令

```bash
# E-E-A-T 审计
/ee-audit --detailed

# 生成作者简介
/author-bio [作者姓名]

# 竞争对手分析
/competitor-backlinks [URL]
```

---

## 📚 相关资源

- [Google E-E-A-T 指南](https://developers.google.com/search/docs/appearance/e-e-a-t)
- [搜索质量评估指南](https://static.googleusercontent.com/media/guidelines.raterhub.com/pdf//searchqualityevaluatorguidelines.pdf)
- [YMYL 内容说明](https://developers.google.com/search/docs/appearance/e-e-a-t#your-money-or-your-life)

---

**相关指南：**
- [内容策略指南](content-strategy.md)
- [元数据优化指南](metadata-optimization.md)

---

**需要帮助？** 访问 [GitHub Issues](https://github.com/huifer/claude-code-seo/issues)
