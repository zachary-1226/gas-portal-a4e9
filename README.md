# 燃气服务管理系统 (Gas Utility Portal)

这是一款高效的燃气公用事业消费服务管理系统，支持消费者提交和跟踪服务请求，并为工作人员提供直观的管理与状态更新控制台。

## 快速运行指南

### 1. 激活虚拟环境并安装依赖
```bash
# 激活 Windows 虚拟环境
venv\Scripts\activate

# 安装项目依赖
pip install -r requirements.txt
```

### 2. 初始化数据库与服务
```bash
# 执行数据库迁移
python gas_portal.py migrate

# 创建管理员账户（可选）
python gas_portal.py createsuperuser
```

### 3. 启动本地服务
```bash
python gas_portal.py runserver
```

启动完成后，您可以通过浏览器访问本地控制台：
- 消费者门户：[http://127.0.0.1:8000/](http://127.0.0.1:8000/)
- 系统管理后台：[http://127.0.0.1:8000/admin](http://127.0.0.1:8000/admin)
