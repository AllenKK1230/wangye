# 技术架构文档

## 1. 架构概述

采用 Vue 3 + TypeScript + Tailwind CSS 构建现代化单页应用，遵循组件化开发原则。

## 2. 目录结构

```
src/
├── components/          # 组件目录
│   ├── NavBar.vue      # 导航栏组件
│   ├── HeroSection.vue # Hero区域组件
│   ├── Features.vue    # 特性展示组件
│   ├── About.vue       # 关于我们组件
│   ├── Contact.vue     # 联系表单组件
│   └── Footer.vue      # 页脚组件
├── App.vue             # 根组件
├── main.ts             # 入口文件
└── style.css           # 全局样式
```

## 3. 组件职责

| 组件 | 职责 |
|------|------|
| NavBar | 顶部导航，包含Logo和导航链接，支持响应式 |
| HeroSection | 主视觉区域，展示标题、副标题和CTA |
| Features | 特性卡片展示，包含图标、标题和描述 |
| About | 公司介绍区域 |
| Contact | 联系表单，包含验证逻辑 |
| Footer | 底部信息，版权和社交链接 |

## 4. 技术选型

| 类别 | 技术 | 版本 |
|------|------|------|
| 框架 | Vue | 3.x |
| 语言 | TypeScript | 5.x |
| 样式 | Tailwind CSS | 3.x |
| 构建 | Vite | 6.x |

## 5. 设计规范

- 使用 CSS 变量管理主题色
- 响应式断点: 移动端(<768px), 平板(768-1024px), 桌面(>1024px)
- 动画效果使用 CSS transitions