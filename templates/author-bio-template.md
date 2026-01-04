# 作者简介页面模板

本文件提供专业的作者简介页面模板，包含 E-E-A-T 要素和 Schema.org 标记。

---

## HTML 模板

```html
---
title: "[作者姓名] - [专业领域]专家"
description: "了解[作者姓名]，[简短描述]"
---

# [作者姓名]

[职位头衔] | [公司/组织名称]

## 关于我

[第一人称专业介绍]

- **专业领域**: [核心专长]
- **经验年限**: [X]+ 年
- **所在地区**: [城市，国家]

## 专业背景

### 教育经历
- [学位] - [专业]，[学校名称]，[年份]

### 工作经历
- **[当前职位]** - [公司名称]（[年份]至今）
  - [主要职责和成就]
- **[前任职位]** - [公司名称]（[年份]-[年份]）

## 专业领域

### 核心专长
1. [专长领域 1]
   - [子领域或成就]
2. [专长领域 2]
   - ...

### 认证和奖项
- [认证名称]（[年份]）
- [奖项名称]（[年份]）

## 代表作品

### 文章和出版
1. "[文章标题]" ([年份])
   - [简要描述]
   - [链接]

2. ...

### 项目和案例
1. "[项目名称]" ([年份])
   - [项目描述]
   - [成果和影响]

2. ...

## 联系方式

- **邮箱**: [email@example.com]
- **LinkedIn**: [linkedin.com/in/username]
- **Twitter**: [@username]
- **GitHub**: [github.com/username]
- **个人网站**: [https://yourwebsite.com]

## 采访和媒体

- [媒体名称] - "[采访标题]" ([年份])
- [播客名称] - Episode #X ([年份])

## 兴趣和爱好

[个人兴趣，增加人性化元素]

---

*最后更新: [日期]*
```

## Schema.org 标记示例

```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "[作者姓名]",
  "jobTitle": "[职位]",
  "worksFor": {
    "@type": "Organization",
    "name": "[公司名称]"
  },
  "url": "https://yourwebsite.com/author/[slug]",
  "sameAs": [
    "https://linkedin.com/in/username",
    "https://twitter.com/username",
    "https://github.com/username"
  ],
  "description": "[简短个人描述]",
  "knowsAbout": [
    "[专长领域 1]",
    "[专长领域 2]"
  ]
}
```
