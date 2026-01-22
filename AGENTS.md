# 个人站点架构设计

## 系统架构

系统分为三个独立部分：
- **C端前端**：纯展示页面，供访客浏览
- **B端前端**：管理后台，用于维护站点数据
- **后端服务**：提供 API 接口

## 技术栈

### 后端
- **语言**: Java 17+
- **框架**: Spring Boot 3.x
- **ORM**: MyBatis Plus
- **数据库**: MySQL 8.0
- **缓存**: Redis

### C端前端（展示站点）
- **框架**: Vue 3 + Vite
- **UI 组件库**: Element Plus
- **状态管理**: Pinia
- **路由**: Vue Router
- **HTTP 客户端**: Axios

### B端前端（管理后台）
- **框架**: Vue 3 + Vite
- **UI 组件库**: Element Plus
- **状态管理**: Pinia
- **路由**: Vue Router
- **HTTP 客户端**: Axios

---

## C端功能模块

### 1. 首页
- 个人简介卡片
- 最新文章列表
- 热门工具推荐
- 项目展示轮播
- 访客统计

### 2. 文章
- 文章分类浏览
- 文章详情页（支持 Markdown）
- 文章搜索
- 文章归档
- 相关文章推荐

### 3. 工具
- 工具分类浏览
- 工具详情（使用指南、优缺点）
- 工具搜索

### 4. 项目
- 项目列表展示
- 项目详情（技术栈、亮点、演示）
- 项目截图/演示视频
- GitHub/在线演示链接

### 5. 关于我
- 个人介绍
- 技能图谱
- 工作经历
- 教育背景
- 联系方式

---

## B端功能模块

### 1. 登录
- 管理员登录
- 权限验证

### 2. 文章管理
- 文章列表（支持筛选、搜索）
- 文章编辑器（Markdown）
- 文章发布/下架
- 文章置顶
- 分类管理
- 标签管理

### 3. 工具管理
- 工具列表（支持筛选、搜索）
- 工具编辑
- 工具分类管理

### 4. 项目管理
- 项目列表（支持筛选、搜索）
- 项目编辑
- 项目技术栈管理
- 项目截图管理

### 5. 个人资料管理
- 个人信息编辑
- 技能管理
- 工作经历管理
- 教育背景管理

### 6. 站点设置
- 站点基本信息配置
- SEO 配置
- 社交媒体链接配置

### 7. 数据统计
- 访问统计
- 文章阅读统计
- 热门内容排行

---

## 数据库设计

### 用户表

```sql
CREATE TABLE user (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    email VARCHAR(100) NOT NULL UNIQUE,
    avatar VARCHAR(500),
    role VARCHAR(20) DEFAULT 'admin' COMMENT '角色：admin',
    status TINYINT DEFAULT 1 COMMENT '状态：1-正常 0-禁用',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### 文章表

```sql
CREATE TABLE article (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(200) NOT NULL,
    slug VARCHAR(200) NOT NULL UNIQUE,
    content TEXT NOT NULL,
    summary VARCHAR(500),
    cover_image VARCHAR(500),
    category_id BIGINT,
    author_id BIGINT NOT NULL,
    views INT DEFAULT 0,
    status TINYINT DEFAULT 1 COMMENT '状态：1-已发布 0-草稿 -1-已删除',
    is_top TINYINT DEFAULT 0 COMMENT '是否置顶',
    published_at TIMESTAMP NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_slug (slug),
    INDEX idx_category (category_id),
    INDEX idx_author (author_id),
    INDEX idx_status (status),
    INDEX idx_published_at (published_at),
    FULLTEXT INDEX ft_title_content (title, content)
);
```

### 文章分类表

```sql
CREATE TABLE category (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    slug VARCHAR(50) NOT NULL UNIQUE,
    description VARCHAR(200),
    sort_order INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 文章标签表

```sql
CREATE TABLE tag (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    slug VARCHAR(50) NOT NULL UNIQUE,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE article_tag (
    article_id BIGINT NOT NULL,
    tag_id BIGINT NOT NULL,
    PRIMARY KEY (article_id, tag_id),
    FOREIGN KEY (article_id) REFERENCES article(id) ON DELETE CASCADE,
    FOREIGN KEY (tag_id) REFERENCES tag(id) ON DELETE CASCADE
);
```

### 工具表

```sql
CREATE TABLE tool (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    website_url VARCHAR(500),
    github_url VARCHAR(500),
    icon VARCHAR(500),
    category_id BIGINT,
    author_id BIGINT NOT NULL,
    views INT DEFAULT 0,
    status TINYINT DEFAULT 1 COMMENT '状态：1-已发布 0-草稿',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_slug (slug),
    INDEX idx_category (category_id)
);
```

### 工具分类表

```sql
CREATE TABLE tool_category (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(50) NOT NULL,
    slug VARCHAR(50) NOT NULL UNIQUE,
    icon VARCHAR(50),
    sort_order INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 项目表

```sql
CREATE TABLE project (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    name VARCHAR(100) NOT NULL,
    slug VARCHAR(100) NOT NULL UNIQUE,
    description TEXT,
    content TEXT,
    cover_image VARCHAR(500),
    demo_url VARCHAR(500),
    github_url VARCHAR(500),
    screenshots JSON COMMENT '截图URL数组',
    status TINYINT DEFAULT 1 COMMENT '状态：1-已发布 0-草稿',
    is_featured TINYINT DEFAULT 0 COMMENT '是否精选',
    views INT DEFAULT 0,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    INDEX idx_slug (slug),
    INDEX idx_status (status),
    INDEX idx_featured (is_featured)
);
```

### 项目技术栈表

```sql
CREATE TABLE project_tech (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    project_id BIGINT NOT NULL,
    tech_name VARCHAR(50) NOT NULL,
    tech_icon VARCHAR(50),
    sort_order INT DEFAULT 0,
    FOREIGN KEY (project_id) REFERENCES project(id) ON DELETE CASCADE,
    INDEX idx_project (project_id)
);
```

### 访问日志表

```sql
CREATE TABLE visit_log (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    path VARCHAR(200) NOT NULL,
    ip VARCHAR(50),
    user_agent VARCHAR(500),
    referer VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    INDEX idx_created_at (created_at),
    INDEX idx_path (path)
);
```

### 个人资料表

```sql
CREATE TABLE profile (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    user_id BIGINT NOT NULL UNIQUE,
    real_name VARCHAR(50),
    job_title VARCHAR(100),
    company VARCHAR(100),
    location VARCHAR(100),
    phone VARCHAR(20),
    wechat VARCHAR(50),
    github VARCHAR(200),
    linkedin VARCHAR(200),
    twitter VARCHAR(200),
    resume_url VARCHAR(500),
    skills JSON COMMENT '技能列表',
    experiences JSON COMMENT '工作经历',
    education JSON COMMENT '教育背景',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES user(id)
);
```

### 站点配置表

```sql
CREATE TABLE site_config (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    config_key VARCHAR(100) NOT NULL UNIQUE,
    config_value TEXT,
    description VARCHAR(200),
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

---

## 后端 API 设计

### 认证管理

```java
POST   /api/admin/auth/login           // 管理员登录
POST   /api/admin/auth/logout          // 管理员登出
GET    /api/admin/auth/profile         // 获取当前用户信息
PUT    /api/admin/auth/profile         // 更新用户信息
POST   /api/admin/auth/change-password // 修改密码
```

### C端 - 文章

```java
GET    /api/articles             // 文章列表（分页，仅已发布）
GET    /api/articles/{id}        // 文章详情
GET    /api/articles/slug/{slug} // 通过 slug 获取文章
GET    /api/articles/archive     // 文章归档
GET    /api/articles/search      // 搜索文章
GET    /api/articles/hot         // 热门文章
GET    /api/categories           // 分类列表
GET    /api/categories/{id}/articles // 分类下的文章
GET    /api/tags                 // 标签列表
GET    /api/tags/{id}/articles   // 标签下的文章
```

### C端 - 工具

```java
GET    /api/tools                // 工具列表（仅已发布）
GET    /api/tools/{id}           // 工具详情
GET    /api/tools/slug/{slug}    // 通过 slug 获取工具
GET    /api/tools/search         // 搜索工具
GET    /api/tools/hot            // 热门工具
GET    /api/tool-categories      // 工具分类列表
GET    /api/tool-categories/{id}/tools // 分类下的工具
```

### C端 - 项目

```java
GET    /api/projects             // 项目列表（仅已发布）
GET    /api/projects/featured    // 精选项目
GET    /api/projects/{id}        // 项目详情
GET    /api/projects/slug/{slug} // 通过 slug 获取项目
```

### C端 - 个人资料

```java
GET    /api/profile              // 获取个人资料
GET    /api/stats                // 站点统计数据
```

### B端 - 文章管理

```java
GET    /api/admin/articles            // 文章列表（全部）
GET    /api/admin/articles/{id}       // 文章详情
POST   /api/admin/articles            // 创建文章
PUT    /api/admin/articles/{id}       // 更新文章
DELETE /api/admin/articles/{id}       // 删除文章
PUT    /api/admin/articles/{id}/publish   // 发布文章
PUT    /api/admin/articles/{id}/unpublish // 下架文章
PUT    /api/admin/articles/{id}/top    // 置顶/取消置顶
GET    /api/admin/categories          // 分类列表
POST   /api/admin/categories          // 创建分类
PUT    /api/admin/categories/{id}     // 更新分类
DELETE /api/admin/categories/{id}     // 删除分类
GET    /api/admin/tags                // 标签列表
POST   /api/admin/tags                // 创建标签
PUT    /api/admin/tags/{id}           // 更新标签
DELETE /api/admin/tags/{id}           // 删除标签
```

### B端 - 工具管理

```java
GET    /api/admin/tools               // 工具列表（全部）
GET    /api/admin/tools/{id}          // 工具详情
POST   /api/admin/tools               // 创建工具
PUT    /api/admin/tools/{id}          // 更新工具
DELETE /api/admin/tools/{id}          // 删除工具
PUT    /api/admin/tools/{id}/publish  // 发布工具
PUT    /api/admin/tools/{id}/unpublish // 下架工具
GET    /api/admin/tool-categories     // 工具分类列表
POST   /api/admin/tool-categories     // 创建分类
PUT    /api/admin/tool-categories/{id} // 更新分类
DELETE /api/admin/tool-categories/{id} // 删除分类
```

### B端 - 项目管理

```java
GET    /api/admin/projects            // 项目列表（全部）
GET    /api/admin/projects/{id}       // 项目详情
POST   /api/admin/projects            // 创建项目
PUT    /api/admin/projects/{id}       // 更新项目
DELETE /api/admin/projects/{id}       // 删除项目
PUT    /api/admin/projects/{id}/publish   // 发布项目
PUT    /api/admin/projects/{id}/unpublish // 下架项目
PUT    /api/admin/projects/{id}/featured  // 设置/取消精选
```

### B端 - 个人资料管理

```java
GET    /api/admin/profile            // 获取个人资料
PUT    /api/admin/profile            // 更新个人资料
GET    /api/admin/profile/skills     // 获取技能列表
PUT    /api/admin/profile/skills     // 更新技能列表
GET    /api/admin/profile/experiences // 获取工作经历
PUT    /api/admin/profile/experiences // 更新工作经历
GET    /api/admin/profile/education  // 获取教育背景
PUT    /api/admin/profile/education  // 更新教育背景
```

### B端 - 站点设置

```java
GET    /api/admin/site/config        // 获取站点配置
PUT    /api/admin/site/config        // 更新站点配置
GET    /api/admin/site/stats         // 获取统计数据
GET    /api/admin/site/visit-stats   // 获取访问统计
```

### 文件上传

```java
POST   /api/admin/upload             // 上传图片/文件
```

---

## C端前端路由设计

```typescript
const routes = [
  {
    path: '/',
    component: () => import('@/views/Home.vue'),
    meta: { title: '首页' }
  },
  {
    path: '/articles',
    component: () => import('@/views/ArticleList.vue'),
    meta: { title: '文章' }
  },
  {
    path: '/articles/:slug',
    component: () => import('@/views/ArticleDetail.vue'),
    meta: { title: '文章详情' }
  },
  {
    path: '/articles/category/:slug',
    component: () => import('@/views/ArticleList.vue'),
    meta: { title: '分类文章' }
  },
  {
    path: '/articles/tag/:slug',
    component: () => import('@/views/ArticleList.vue'),
    meta: { title: '标签文章' }
  },
  {
    path: '/articles/archive',
    component: () => import('@/views/ArticleArchive.vue'),
    meta: { title: '文章归档' }
  },
  {
    path: '/tools',
    component: () => import('@/views/ToolList.vue'),
    meta: { title: '工具' }
  },
  {
    path: '/tools/:slug',
    component: () => import('@/views/ToolDetail.vue'),
    meta: { title: '工具详情' }
  },
  {
    path: '/projects',
    component: () => import('@/views/ProjectList.vue'),
    meta: { title: '项目' }
  },
  {
    path: '/projects/:slug',
    component: () => import('@/views/ProjectDetail.vue'),
    meta: { title: '项目详情' }
  },
  {
    path: '/about',
    component: () => import('@/views/About.vue'),
    meta: { title: '关于我' }
  },
  {
    path: '/search',
    component: () => import('@/views/Search.vue'),
    meta: { title: '搜索' }
  }
]
```

---

## B端前端路由设计

```typescript
const routes = [
  {
    path: '/login',
    component: () => import('@/views/Login.vue'),
    meta: { title: '登录' }
  },
  {
    path: '/',
    component: () => import('@/views/Layout.vue'),
    redirect: '/dashboard',
    meta: { requiresAuth: true },
    children: [
      {
        path: 'dashboard',
        component: () => import('@/views/Dashboard.vue'),
        meta: { title: '仪表盘' }
      },
      {
        path: 'articles',
        component: () => import('@/views/articles/Index.vue'),
        meta: { title: '文章管理' }
      },
      {
        path: 'articles/create',
        component: () => import('@/views/articles/Edit.vue'),
        meta: { title: '新建文章' }
      },
      {
        path: 'articles/:id/edit',
        component: () => import('@/views/articles/Edit.vue'),
        meta: { title: '编辑文章' }
      },
      {
        path: 'categories',
        component: () => import('@/views/categories/Index.vue'),
        meta: { title: '分类管理' }
      },
      {
        path: 'tags',
        component: () => import('@/views/tags/Index.vue'),
        meta: { title: '标签管理' }
      },
      {
        path: 'tools',
        component: () => import('@/views/tools/Index.vue'),
        meta: { title: '工具管理' }
      },
      {
        path: 'tools/create',
        component: () => import('@/views/tools/Edit.vue'),
        meta: { title: '新建工具' }
      },
      {
        path: 'tools/:id/edit',
        component: () => import('@/views/tools/Edit.vue'),
        meta: { title: '编辑工具' }
      },
      {
        path: 'tool-categories',
        component: () => import('@/views/tool-categories/Index.vue'),
        meta: { title: '工具分类管理' }
      },
      {
        path: 'projects',
        component: () => import('@/views/projects/Index.vue'),
        meta: { title: '项目管理' }
      },
      {
        path: 'projects/create',
        component: () => import('@/views/projects/Edit.vue'),
        meta: { title: '新建项目' }
      },
      {
        path: 'projects/:id/edit',
        component: () => import('@/views/projects/Edit.vue'),
        meta: { title: '编辑项目' }
      },
      {
        path: 'profile',
        component: () => import('@/views/profile/Index.vue'),
        meta: { title: '个人资料' }
      },
      {
        path: 'settings',
        component: () => import('@/views/settings/Index.vue'),
        meta: { title: '站点设置' }
      },
      {
        path: 'stats',
        component: () => import('@/views/stats/Index.vue'),
        meta: { title: '数据统计' }
      }
    ]
  }
]
```

---

## 配置管理

### 应用配置文件 (application.yml)

```yaml
spring:
  application:
    name: personal-site

  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:3306/personal_site?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai
    username: root
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: 10
      minimum-idle: 5

  data:
    redis:
      host: localhost
      port: 6379
      password: ${REDIS_PASSWORD}
      database: 0

server:
  port: 8080
  servlet:
    context-path: /api

mybatis-plus:
  configuration:
    map-underscore-to-camel-case: true
    log-impl: org.apache.ibatis.logging.stdout.StdOutImpl
  global-config:
    db-config:
      logic-delete-field: deleted
      logic-delete-value: 1
      logic-not-delete-value: 0

# 自定义配置
site:
  title: 个人技术站点
  subtitle: 分享技术，记录成长
  author: Your Name
  avatar: /avatar.jpg
  description: 个人技术博客、工具分享、项目展示
  keywords: Java, Spring Boot, Vue, 前端, 后端

# 文件上传
file:
  upload:
    path: /uploads
    max-size: 10MB
    allowed-types: jpg,jpeg,png,gif,svg
```

---

## 性能优化

### 1. 数据库优化
- 合理使用索引
- 分页查询
- Redis 缓存热点数据
- 慢查询监控

### 2. 前端优化
- 路由懒加载
- 组件按需引入
- 图片懒加载和压缩
- CDN 加速静态资源
- Gzip 压缩

### 3. 缓存策略
- C端数据缓存（文章详情、分类标签）
- 站点统计缓存
- 热门内容缓存

---

## 部署建议

### C端前端部署
- **Vercel** / **Netlify**：免费额度，自动化部署
- **GitHub Pages**：完全免费
- **CDN**：全球加速

### B端前端部署
- **Vercel** / **Netlify**：付费版（支持密码保护）
- **Nginx**：Basic Auth 保护
- **云服务器**：独立部署

### 后端部署
- **Docker**：容器化部署
- **轻量云服务器**：1核2G（$5-10/月）
- **Serverless**：按量付费

### 数据库部署
- **云数据库**：阿里云 RDS / 腾讯云 MySQL
- **自建**：Docker MySQL

### 缓存部署
- **云 Redis**：阿里云 Redis / 腾讯云 Redis
- **自建**：Docker Redis

---

## 成本估算

### C端前端
- Vercel 免费版：$0/月
- 域名：$10-15/年

### B端前端
- Vercel Pro：$20/月（或 Nginx 自建 $0/月）
- 域名：$10-15/年（可共用）

### 后端
- 轻量云服务器（1核2G）：$5-10/月
- 数据库（自建）：$0/月
- Redis（自建）：$0/月

### 总计
- 最低成本：$5-10/月（$60-120/年）
- 使用 Vercel Pro：约 $25-30/月

---

## 开发计划

### Phase 1：后端基础（2 周）
- 项目初始化
- 数据库设计
- 用户认证
- 基础 API 开发

### Phase 2：C端开发（2-3 周）
- 首页
- 文章模块
- 工具模块
- 项目模块
- 关于我

### Phase 3：B端开发（2-3 周）
- 登录页面
- 文章管理
- 工具管理
- 项目管理
- 个人资料
- 站点设置

### Phase 4：优化和部署（1 周）
- 性能优化
- 响应式适配
- 部署上线
- 监控告警

---

## 安全考虑

### C端安全
- XSS 防护
- SQL 注入防护
- 访问日志记录

### B端安全
- 登录鉴权
- JWT Token 验证
- 接口权限控制
- 文件上传限制
- 密码加密（BCrypt）
- HTTPS 部署
- 防止暴力破解
- CSRF 防护

---

## 总结

本个人站点采用前后端分离架构，分为 C 端和 B 端：

**C端（展示站点）**：
- 纯展示页面，访客浏览使用
- Vue 3 + Vite，部署成本低（可免费部署）

**B端（管理后台）**：
- 站点数据维护管理
- 完整的 CRUD 功能
- 权限保护和数据安全

**后端**：
- Java + Spring Boot + MyBatis，稳定可靠，易于维护

适合作为个人技术博客、作品集、知识分享平台的解决方案，总成本控制在 $5-30/月。
