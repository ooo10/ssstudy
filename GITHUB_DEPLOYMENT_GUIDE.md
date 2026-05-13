# GitHub 部署指南

## 🚀 三种部署方案

### 方案一：GitHub Pages + Render（推荐，免费）

#### 前端部署到 GitHub Pages
1. **启用 GitHub Pages**
   - 进入仓库 Settings → Pages
   - Source 选择 `GitHub Actions`
   - 或选择 `Deploy from a branch` → `gh-pages` 分支

2. **配置自定义域名（可选）**
   - 在 Pages 设置中添加自定义域名
   - 配置DNS CNAME记录

3. **自动部署**
   - 推送代码到 main 分支
   - GitHub Actions 自动构建并部署

#### 后端部署到 Render
1. **注册 Render 账号**
   - 访问 https://render.com
   - 使用 GitHub 账号登录

2. **创建 Web Service**
   - 点击 "New +" → "Web Service"
   - 连接 GitHub 仓库
   - 选择 `lxmm` 仓库
   - 配置如下：
     ```
     Name: mlp-backend
     Environment: Node
     Build Command: cd backend && npm ci --only=production
     Start Command: cd backend && npm start
     ```

3. **设置环境变量**
   ```
   JWT_SECRET=your-super-secret-key
   JWT_EXPIRES_IN=24h
   NODE_ENV=production
   ```

4. **获取 API URL**
   - 部署完成后，Render 会提供 URL
   - 例如：https://mlp-backend.onrender.com

5. **更新前端 API 地址**
   - 修改 `frontend/js/api.js`
   - 将 `http://localhost:3000` 改为 Render API URL

---

### 方案二：Vercel + Railway

#### 前端部署到 Vercel
1. **安装 Vercel CLI**
   ```bash
   npm i -g vercel
   ```

2. **部署**
   ```bash
   cd frontend
   vercel
   ```

3. **自动部署**
   - 在 Vercel 控制台连接 GitHub 仓库
   - 推送代码自动部署

#### 后端部署到 Railway
1. **注册 Railway**
   - 访问 https://railway.app
   - 使用 GitHub 登录

2. **创建项目**
   - New Project → Deploy from GitHub repo
   - 选择仓库并部署

3. **配置环境变量**
   - 在 Railway 项目设置中添加环境变量

---

### 方案三：自建服务器 + GitHub Actions

#### 前端：GitHub Pages
同方案一

#### 后端：自建服务器
1. **准备服务器**
   - 购买云服务器（阿里云、腾讯云等）
   - 安装 Node.js 和 PM2

2. **配置 GitHub Secrets**
   在仓库 Settings → Secrets and variables → Actions 添加：
   ```
   SSH_HOST: 服务器IP地址
   SSH_USERNAME: SSH用户名
   SSH_PRIVATE_KEY: SSH私钥内容
   SSH_PORT: SSH端口（默认22）
   API_URL: 后端API地址
   ```

3. **配置服务器**
   ```bash
   # SSH 连接服务器
   ssh user@your-server

   # 安装依赖
   sudo apt update
   sudo apt install -y nodejs npm git

   # 安装 PM2
   sudo npm install -g pm2

   # 克隆仓库
   git clone https://github.com/your-username/lxmm.git /opt/mlp
   cd /opt/mlp/backend

   # 安装依赖
   npm ci --only=production

   # 启动服务
   pm2 start src/server.js --name mlp-backend
   pm2 save
   pm2 startup
   ```

4. **自动部署**
   - 推送代码到 main 分支
   - GitHub Actions 自动 SSH 到服务器
   - 拉取代码并重启服务

---

## 📋 部署检查清单

### GitHub Pages 部署
- [ ] 仓库设置为 Public（或使用 GitHub Pro）
- [ ] 启用 GitHub Pages
- [ ] 配置自定义域名（可选）
- [ ] 更新前端 API 地址

### Render 部署
- [ ] 注册 Render 账号
- [ ] 连接 GitHub 仓库
- [ ] 配置构建和启动命令
- [ ] 设置环境变量
- [ ] 测试 API 可访问性

### 自建服务器部署
- [ ] 准备服务器并安装依赖
- [ ] 配置 GitHub Secrets
- [ ] 测试 SSH 连接
- [ ] 配置 PM2 进程管理
- [ ] 测试自动部署

---

## 🔧 常用命令

### GitHub Pages
```bash
# 查看部署状态
# 仓库 → Actions 标签

# 手动触发部署
# 仓库 → Actions → 选择工作流 → Run workflow
```

### Render
```bash
# 查看日志
# Render 控制台 → 选择服务 → Logs

# 重新部署
# Render 控制台 → 选择服务 → Manual Deploy
```

### PM2（自建服务器）
```bash
# 查看状态
pm2 status

# 查看日志
pm2 logs mlp-backend

# 重启服务
pm2 restart mlp-backend

# 停止服务
pm2 stop mlp-backend
```

---

## 🎯 推荐方案

**个人项目/学习项目**：方案一（GitHub Pages + Render）
- ✅ 完全免费
- ✅ 配置简单
- ✅ 自动部署
- ❌ 冷启动延迟（免费版）

**生产环境**：方案三（自建服务器）
- ✅ 性能稳定
- ✅ 完全控制
- ✅ 可扩展
- ❌ 需要维护

**快速原型**：方案二（Vercel + Railway）
- ✅ 部署快速
- ✅ 免费额度
- ✅ 全球CDN
- ❌ 限制较多