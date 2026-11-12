# Changelog

All notable changes to this project will be documented in this file.

## [2026.11.12] - 2026-11-12

### 🛡️ Security & Runtime Upgrade (Node.js 22.23.5 Security Hardening)
- **容器基底升級 Node.js 22 (`node:22.23.5-alpine`)**:
  - `Dockerfile` 多階段構建基底映像升級為 `node:22.23.5-alpine`。
  - 完整防護 Node.js 官方 2026-11-11 安全公告修復之多項 High severity 安全性漏洞。
