## django-admin命令
* django-admin startproject 项目名称 # 创建新项目
* django-admin startapp 应用名称 # 创建新应用
* django-admin check # 检查项目配置
* django-admin makemigrations 应用名 # 创建迁移文件
* django-admin migrate manage.py或python manage.py migrate        # 应用迁移到数据库，会查看 settings.py中的[INSTALLED_APPS]配置，并根据 settings.py 文件中的数据库配置和随应用提供的数据库迁移文件，创建任何必要的数据库表
* python manage.py runserver [IP:端口] # 启动开发服务
## 项目结构
<img width="1660" height="477" alt="image" src="https://github.com/user-attachments/assets/be49da33-cb0c-4289-8c3d-d1114c49d599" />

* manage.py 是 Django 项目的命令行工具入口
* settings.py 是 Django 项目的配置文件
* urls.py（URL 调度中心）
* wsgi.py 是WSGI（Web Server Gateway Interface）配置，用于传统同步服务器（如 Gunicorn、uWSGI）。生产环境通过此文件启动项目。
* asgi.py 是 ASGI（Asynchronous Server Gateway Interface）配置，支持异步服务器（如 Daphne、Uvicorn）。用于 WebSocket 或异步视图。
## django-demo1-编写一个视图
1. 执行django-admin startproject djangotutorial，创建项目
2. 执行django-admin startapp polls，创建应用
3. 编写视图代码

polls/views.py
```python
from django.http import HttpResponse

def index(request):
    return HttpResponse("Hello world,you're at the polls index.")
```
polls/urls.py
```python
from django.urls import path
from . import views
urlpatterns = [
    path("", views.index, name="index")
]
```
djangotutorial/urls.py
```python
from django.contrib import admin
from django.urls import include,path

urlpatterns = [
    path("polls/", include("polls.urls")),
    path('admin/', admin.site.urls),
]
```
4. 执行python manage.py runserver，启动项目，或在pycharm中配置，后续无需用命令启动
<img width="951" height="445" alt="image" src="https://github.com/user-attachments/assets/28d57f8e-6d75-48ae-8948-127dece418a4" />
<img width="661" height="228" alt="image" src="https://github.com/user-attachments/assets/3d7262c3-7b43-4908-8fb6-e69010f1daab" />

## django-demo2 - 数据库配置&操作（mysql）
1.创建一个项目名为HelloWorld,创建一个app为TestModel,创建一个数据库testdb

2.安装mysql驱动： pip install pymysql

3.代码配置

HelloWorld/settings.py
```python
....
# 数据库配置
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',    # 数据库引擎
        'NAME': 'testdb', # 数据库名称
        'HOST': '127.0.0.1', # 数据库地址，本机 ip 地址 127.0.0.1
        'PORT': 3306, # 端口
        'USER': 'root',  # 数据库用户名
        'PASSWORD': 'xxx', # 数据库密码
    }
}
# 应用配置
INSTALLED_APPS = [
    'TestModel.apps.TestmodelConfig', # 添加此项
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
```
<img width="1933" height="630" alt="image" src="https://github.com/user-attachments/assets/e66f2eef-441e-4d84-8db3-a649dd08defb" />

HelloWorld/__init__.py
```python
import pymysql
pymysql.install_as_MySQLdb()
```
TestModel/models.py
```python
from django.db import models
class Test(models.Model): # 表名组成结构为：应用名_类名（如：testmodel_test）
    name = models.CharField(max_length=20) # CharField（相当于varchar）、DateField（相当于datetime）， max_length 参数限定长度
```
4.执行命令创建表

* python manage.py makemigrations TestModel #创建迁移文件
<img width="1323" height="852" alt="image" src="https://github.com/user-attachments/assets/194fb241-66c8-44c4-b845-ef184518829b" />

* python manage.py sqlmigrate TestModel 0001 # 查看迁移文件会执行的SQL语句
<img width="1816" height="242" alt="image" src="https://github.com/user-attachments/assets/44bd8229-70b8-4938-9f08-7b753cbbb0de" />

* python manage.py migrate #创建模型里的数据表
<img width="701" height="97" alt="image" src="https://github.com/user-attachments/assets/2cfd1661-853b-46b1-ae4a-1804953faf5e" />

5. 对数据表做增删改查操作
settings.py同级目录下创建testdb.py文件，同级目录下urls.py添加路径配置：
```python
from django.contrib import admin
from django.urls import path
from . import testdb

urlpatterns = [
    path('admin/', admin.site.urls),
    path('testdb/', testdb.testdb),
]
```
testdb.py操作数据表
* 添加
```python
# -*- coding: utf-8 -*-
from django.http import HttpResponse
from TestModel.models import Test
def testdb(request):
    test1 = Test(name="abc")
    test1.save()
    return HttpResponse("<p>数据添加成功！</p>")
```
* 查询
```python
# 数据库操作
def testdb(request):
    # 初始化
    response = ""
    response1 = ""
    
    
    # 通过objects这个模型管理器的all()获得所有数据行，相当于SQL中的SELECT * FROM
    listTest = Test.objects.all()
        
    # filter相当于SQL中的WHERE，可设置条件过滤结果，返回QuerySet，不会立即查询
    response2 = Test.objects.filter(id=1)
    # 进行迭代时，才会执行查询
    for obj in response2:
        print(obj.name) 
    
    # 获取单个对象
    response3 = Test.objects.get(id=1) 
    
    # 限制返回的数据 相当于 SQL 中的 OFFSET 0 LIMIT 2;
    Test.objects.order_by('name')[0:2]
    
    #数据排序
    Test.objects.order_by("id")
    
    # 上面的方法可以连锁使用
    Test.objects.filter(name="runoob").order_by("id")
    
    # 输出所有数据
    for var in listTest:
        response1 += var.name + " "
    response = response1
    return HttpResponse("<p>" + response + "</p>")
```
* 修改
```python
    # 修改数据，可以用save()或update()
    test2 = Test.objects.get(id=1)
    test2.name = 'haha'
    test2.save() # 方式1
    Test.objects.filter(id=2).update(name='Google') # 方式2
    return HttpResponse("<p>数据修改成功！</p>")
```
* 删除
```python
    # 删除
    test3 = Test.objects.get(id=1) 
    test3.delete() # 方式1

    Test.objects.filter(id=2).delete() # 方式2
```




