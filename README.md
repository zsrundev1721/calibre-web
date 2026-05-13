# Calibre-Web 电子书管理

> **calibre-web** — 基于 `python:3.12-slim` 构建，服务端口 `8083`

---

## 项目介绍

Calibre-Web 是一个基于 Calibre 数据库的电子书管理 Web 应用。它提供简洁直观的界面，支持电子书浏览、在线阅读、下载和管理。具备完善的用户权限系统、OPDS 订阅源、Kobo 同步等丰富功能，是搭建个人/团队电子书库的绝佳选择。

### 核心特性

- 现代化的响应式 Bootstrap 界面
- 完善的用户权限管理系统
- 支持 20+ 语言界面
- OPDS 订阅源支持
- 元数据自动抓取与编辑
- 多格式电子书在线阅读
- Kobo 设备同步支持

---

## 项目架构

Calibre-Web 基于 Flask 框架开发，采用 MVC 架构模式。
- 后端：Flask + SQLAlchemy ORM，支持 SQLite/MySQL/PostgreSQL
- 前端：Bootstrap 3 + jQuery，响应式设计
- 数据库层：直接操作 Calibre 的 SQLite 数据库文件
- 缓存：可配置 Redis/Memcached 缓存
- 任务队列：导入/转换等耗时操作使用 Celery 异步执行

---

## Dockerfile 使用指南

### 环境要求

- Docker Engine 20.10+
- 任意架构（amd64 / arm64 / armv7）

### 构建镜像

```bash
docker build -t calibre-web:latest .
```

### 运行容器

```bash
docker run -d -p 8083:8083 --name calibre-web calibre-web:latest
```

### 访问服务

容器启动后，浏览器访问 `http://localhost:8083` 即可使用服务。

### Dockerfile 说明

- 基础镜像选择 `python:3.12-slim`，在保证兼容性的同时尽可能减小镜像体积
- 多阶段构建（如适用）以最小化最终镜像大小
- 暴露端口 `8083` 作为服务入口
- 容器以非特权用户运行，遵循安全最佳实践

---

## 使用场景

1. **个人/团队自部署** — 完全掌控数据和服务
2. **内网服务集成** — 配合反向代理实现统一入口
3. **NAS 环境** — 低资源占用，适合长期运行
4. **开发测试** — 快速搭建开发环境

---

## 注意事项

- 首次启动后，请根据服务提示完成初始配置
- 建议通过反向代理（Nginx/Caddy）配置 HTTPS
- 定期备份数据卷中的内容
- 关注项目更新，及时获取安全补丁

---

> 本 README 由项目维护团队编写，如有问题请提交 Issue。
