# 基于遗传算法的排课系统

[99源码网 · 项目介绍与原系统资料](https://ym.maptoface.com/archives/57064)

教务人员维护课程、教师、班级和教室，再按教学任务组织课表。可从同一班级或同一教室的视角检查时间冲突。

## 原系统运行截图

图片来自原项目的运行记录。公开仓库只提供空表结构，初始化后不会自动出现图中的业务数据。

**图 1　排课系统首页**

![排课系统首页](docs/1.jpg)

**图 2　教学统计图表**

![教学统计图表](docs/2.jpg)

**图 3　教学任务列表**

![教学任务列表](docs/3.jpg)

**图 4　课程表视图**

![课程表视图](docs/4.jpg)

## 架构与源码导航

[后端入口](src/main/java/com/lyk/coursearrange/CoursearrangeApplication.java) 启动服务。[教学任务接口](src/main/java/com/lyk/coursearrange/controller/ClassTaskController.java) 处理任务请求，[Vue 工程](frontend/package.json) 提供课表和统计页面。

### 关键数据关系

`tb_class_task` 表示教学任务，`tb_course_plan` 表示排课结果。核对冲突时需结合 `tb_classroom`、`tb_teacher` 和 `tb_class_info`。

## 在本地运行

建议使用 JDK 8、Maven 3、MySQL 5.7 和 Node.js 14。

### 1. 准备数据库

在 MySQL 客户端中使用独立的测试库，先将 SOURCE 后的路径替换为 [schema.sql](schema.sql) 的绝对路径。脚本共定义 19 张表。

~~~sql
CREATE DATABASE courseScheduling CHARACTER SET utf8mb4;
USE courseScheduling;
SOURCE D:/demo/course-timetable-vue/schema.sql;
SHOW TABLES;
~~~

### 2. 配置与启动

设置 DB_USERNAME 和 DB_PASSWORD，检查 [开发配置](src/main/resources/application-dev.yml) 中的库名。对象存储相关变量仅在启用上传时配置。

~~~sh
mvn spring-boot:run
~~~

另开终端启动前端。

~~~sh
cd frontend
npm install
npm run dev
~~~

### 3. 验证入口与排错

前端默认端口 8081，后端默认端口 8080。若请求失败，检查前端页面里的 localhost 地址和开发服务器配置。管理员表为 tb_admin，需准备本地测试账号。

### 4. 业务验证建议

先添加最小的一组教师、教室、班级与课程，再创建教学任务。生成课表后分别检查教师、班级、教室三个维度是否出现同一时段冲突。

## 适用范围

已核对源码入口、数据库表名和配图路径。以上为本地复现步骤，未完成整套系统的编译、数据库导入与联机测试。旧依赖及原有权限逻辑需要进一步审查，仅建议在隔离环境学习。请使用虚构数据，不要开放公网访问。

## 许可

自有代码使用 [MIT](LICENSE)。保留原作者注释，第三方库、界面组件与素材按各自许可使用。

## 本地配置补充

若使用课程任务批量导入，请在后端运行目录创建 `local-data`，自行准备与导入字段一致的 `课程任务导入模板.xls`。
