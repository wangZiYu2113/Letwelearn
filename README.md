# Letwelearn

Letwelearn 是一个现代化的网站项目，采用前后端分离的架构。

## 项目结构

- `frontend/` - 前端项目，使用 Vue 3 和 Vite 构建
- `backend/` - 后端项目，基于 Django 框架
- `venv/` - 后端 Python 虚拟环境

## 技术栈

- **前端**: Vue 3, Vite, Node.js
- **后端**: Django, Python
- **数据库**: MySQL

## 环境要求

- Node.js >= 18.0.0
- Python >= 3.10
- MySQL >= 8.0

## 快速开始

### 1. 数据库配置
在 MySQL 中创建数据库 `letwelearn_db`：
```sql
CREATE DATABASE letwelearn_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```
并在 `backend/backend/settings.py` 中更新数据库配置（用户名和密码）。

### 2. 后端启动
```bash
# 激活虚拟环境 (Windows)
.\venv\Scripts\activate

# 安装依赖
pip install -r requirements.txt

# 数据库迁移
cd backend
python manage.py makemigrations
python manage.py migrate

# 启动开发服务器
python manage.py runserver
```

### 3. 前端启动
```bash
cd frontend
npm install
npm run dev
```

## 许可证
MIT License