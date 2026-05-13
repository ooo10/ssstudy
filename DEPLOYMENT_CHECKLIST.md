# 生产环境部署检查清单

## 📋 部署前准备

### 1. 代码仓库配置
- [ ] 确保代码已推送到 GitHub 仓库
- [ ] 确认 main 分支是生产分支
- [ ] 启用 GitHub Container Registry (GHCR)

### 2. 环境变量配置 (GitHub Secrets)
- [ ] `JWT_SECRET` - JWT密钥（至少32位随机字符串）
- [ ] `JWT_EXPIRES_IN` - Token过期时间（如: 24h）
- [ ] `SSH_HOST` - 生产服务器IP地址
- [ ] `SSH_USERNAME` - SSH登录用户名
- [ ] `SSH_PRIVATE_KEY` - SSH私钥
- [ ] `SSH_PORT` - SSH端口（默认22）

### 3. 服务器准备
- [ ] 安装 Docker 和 Docker Compose
- [ ] 创建部署目录: `mkdir -p /opt/mlp`
- [ ] 克隆仓库到服务器
- [ ] 创建 SSL 证书目录: `mkdir -p /opt/mlp/nginx/ssl`
- [ ] 配置 SSL 证书（Let's Encrypt）

### 4. SSL证书配置
- [ ] 使用 Certbot 获取 Let's Encrypt 证书
- [ ] 将证书复制到 `/opt/mlp/nginx/ssl/`
  - fullchain.pem
  - privkey.pem

---

## 🚀 部署步骤

### 1. 手动部署测试（首次部署）
```bash
# 进入部署目录
cd /opt/mlp

# 创建环境变量文件
cat > .env << EOF
JWT_SECRET=your-super-secret-key-here
JWT_EXPIRES_IN=24h
EOF

# 启动服务
docker-compose -f docker-compose.prod.yml up -d
```

### 2. 验证部署
- [ ] 检查容器状态: `docker-compose -f docker-compose.prod.yml ps`
- [ ] 检查日志: `docker-compose -f docker-compose.prod.yml logs -f`
- [ ] 测试 API: `curl https://yourdomain.com/`
- [ ] 测试前端: 访问 https://yourdomain.com

---

## ✅ 部署验证检查清单

### 安全性检查
- [ ] HTTPS 已启用
- [ ] HTTP 自动重定向到 HTTPS
- [ ] HSTS 头部已配置
- [ ] X-Frame-Options 已设置为 DENY
- [ ] X-XSS-Protection 已启用
- [ ] X-Content-Type-Options 已设置为 nosniff

### 功能检查
- [ ] 用户注册功能正常
- [ ] 用户登录功能正常
- [ ] 课程列表加载正常
- [ ] 收藏功能正常
- [ ] 评论功能正常

### 性能检查
- [ ] 静态资源有正确的缓存策略
- [ ] Gzip 压缩已启用
- [ ] HTTP/2 已启用
- [ ] 后端健康检查已配置

### 监控检查
- [ ] 容器重启策略已设置 (unless-stopped)
- [ ] 日志记录已配置
- [ ] 健康检查已配置

---

## 🛠️ 运维命令

```bash
# 查看服务状态
docker-compose -f docker-compose.prod.yml ps

# 查看日志
docker-compose -f docker-compose.prod.yml logs -f

# 重启服务
docker-compose -f docker-compose.prod.yml restart

# 停止服务
docker-compose -f docker-compose.prod.yml down

# 查看资源使用
docker stats

# 更新代码并重启
git pull origin main
docker-compose -f docker-compose.prod.yml up -d --build
```

---

## 🔒 安全最佳实践

1. **密钥管理**
   - 不要将敏感信息硬编码到代码中
   - 使用 GitHub Secrets 管理敏感配置
   - 定期轮换 JWT_SECRET

2. **访问控制**
   - 限制 SSH 访问仅允许特定IP
   - 使用密钥认证，禁用密码登录
   - 最小权限原则配置用户权限

3. **定期更新**
   - 定期更新 Docker 镜像
   - 定期更新系统安全补丁
   - 定期更新依赖包

4. **备份策略**
   - 定期备份数据库文件
   - 备份配置文件
   - 测试备份恢复流程
