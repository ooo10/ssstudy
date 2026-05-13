# 🚀 GitHub 仓库快速部署指南

## 方案选择

### ⭐ 推荐方案：GitHub Pages + Render（完全免费）

这是最简单、最经济的部署方案，适合个人项目和学习项目。

---

## 📝 步骤一：部署后端到 Render

### 1. 注册 Render
访问 https://render.com，使用 GitHub 账号登录

### 2. 创建 Web Service
1. 点击 "New +" → "Web Service"
2. 连接你的 GitHub 仓库
3. 选择 `lxmm` 仓库
4. 配置如下：

| 配置项 | 值 |
|--------|-----|
| Name | `mlp-backend` |
| Environment | `Node` |
| Region | 选择最近的区域 |
| Build Command | `cd backend && npm ci --only=production` |
| Start Command | `cd backend && npm start` |

### 3. 设置环境变量
在 Environment Variables 部分添加：

```
JWT_SECRET=your-super-secret-key-at-least-32-characters
JWT_EXPIRES_IN=24h
NODE_ENV=production
```

### 4. 部署
点击 "Create Web Service"，等待部署完成（约2-3分钟）

### 5. 获取 API 地址
部署完成后，Render 会提供类似这样的URL：
```
https://mlp-backend-xxxx.onrender.com
```

---

## 📝 步骤二：部署前端到 GitHub Pages

### 1. 更新 API 地址
编辑 `frontend/js/config.js`，将 `production` 改为你的 Render API 地址：

```javascript
const API_CONFIG = {
    development: 'http://localhost:3000/api',
    production: 'https://mlp-backend-xxxx.onrender.com/api',  // 修改这里
    
    getBaseUrl() {
        if (window.location.hostname === 'localhost' || window.location.hostname === '127.0.0.1') {
            return this.development;
        }
        return this.production;
    }
};
```

### 2. 启用 GitHub Pages
1. 进入仓库页面
2. 点击 Settings → Pages
3. 在 Source 下选择：
   - **方式A（推荐）**：选择 `GitHub Actions`
   - **方式B**：选择 `Deploy from a branch` → `gh-pages` → `/ (root)`

### 3. 提交并推送
```bash
git add .
git commit -m "配置生产环境部署"
git push origin main
```

### 4. 等待部署
- 如果选择 GitHub Actions：查看 Actions 标签页，等待构建完成
- 如果选择分支部署：等待约1-2分钟

### 5. 访问网站
部署完成后，访问：
```
https://your-username.github.io/lxmm/
```

---

## 🎯 自定义域名（可选）

### 前端自定义域名
1. 在 GitHub Pages 设置中添加自定义域名
2. 配置 DNS CNAME 记录：
   ```
   www.yourdomain.com → your-username.github.io
   ```

### 后端自定义域名
1. 在 Render 服务设置中添加自定义域名
2. 配置 DNS CNAME 记录指向 Render 提供的地址

---

## ✅ 部署验证清单

- [ ] 后端 API 可访问（访问 Render 提供的 URL）
- [ ] 前端页面可访问（访问 GitHub Pages URL）
- [ ] 用户注册功能正常
- [ ] 用户登录功能正常
- [ ] 课程列表显示正常
- [ ] 收藏功能正常
- [ ] 评论功能正常

---

## 🔧 常见问题

### Q1: Render 部署失败
**A**: 检查以下几点：
- package.json 中的 start 命令是否正确
- 环境变量是否设置完整
- 查看部署日志获取详细错误信息

### Q2: GitHub Pages 显示 404
**A**: 
- 确保仓库是 Public（或使用 GitHub Pro）
- 检查 Pages 设置中的分支和目录是否正确
- 等待几分钟让部署完成

### Q3: 前端无法连接后端 API
**A**:
- 检查 `frontend/js/config.js` 中的 API 地址是否正确
- 确保后端已成功部署
- 检查浏览器控制台的错误信息

### Q4: Render 冷启动慢
**A**: 这是免费版的正常现象。可以升级到付费版获得更好的性能。

---

## 📊 部署架构

```
┌─────────────────┐
│   GitHub Pages  │  ← 前端静态文件
│  (前端服务)      │
└────────┬────────┘
         │ HTTPS
         ↓
┌─────────────────┐
│     Render      │  ← 后端 API 服务
│  (Node.js服务)   │
└─────────────────┘
```

---

## 🔄 自动部署流程

### 前端自动部署
1. 推送代码到 main 分支
2. GitHub Actions 自动触发
3. 构建前端文件
4. 部署到 GitHub Pages

### 后端自动部署
1. 推送代码到 main 分支
2. Render 自动检测到更新
3. 重新构建并部署
4. 服务自动重启

---

## 💰 费用说明

| 服务 | 免费额度 | 超出费用 |
|------|----------|----------|
| GitHub Pages | 无限流量 | 免费 |
| Render | 750小时/月 | $7/月起 |

**总费用**：完全免费！

---

## 📞 获取帮助

- Render 文档：https://render.com/docs
- GitHub Pages 文档：https://docs.github.com/pages
- 项目 Issues：在 GitHub 仓库提交 Issue

---

## 🎉 完成！

现在你的在线学习平台已经部署到云端，任何人都可以访问了！

**访问地址**：
- 前端：`https://your-username.github.io/lxmm/`
- 后端：`https://mlp-backend-xxxx.onrender.com/api/`