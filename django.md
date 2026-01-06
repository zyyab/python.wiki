## django-admin命令
* django-admin startproject 项目名称 # 创建新项目
* django-admin startapp 应用名称 # 创建新应用
* django-admin check # 检查项目配置
* django-admin makemigrations  # 创建迁移文件
* django-admin migrate        # 应用迁移到数据库
* python manage.py runserver [IP:端口] # 启动开发服务
## 项目结构
<img width="1660" height="477" alt="image" src="https://github.com/user-attachments/assets/be49da33-cb0c-4289-8c3d-d1114c49d599" />

* manage.py 是 Django 项目的命令行工具入口
* settings.py 是 Django 项目的配置文件
* urls.py（URL 调度中心）
* wsgi.py 是WSGI（Web Server Gateway Interface）配置，用于传统同步服务器（如 Gunicorn、uWSGI）。生产环境通过此文件启动项目。
* asgi.py 是 ASGI（Asynchronous Server Gateway Interface）配置，支持异步服务器（如 Daphne、Uvicorn）。用于 WebSocket 或异步视图。

