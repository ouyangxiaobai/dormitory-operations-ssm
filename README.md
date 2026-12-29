# 学生宿舍与晚归管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/46948) · [GitHub](https://github.com/ouyangxiaobai/dormitory-operations-ssm) · [Gitee](https://gitee.com/asdfasdasdfe/dormitory-operations-ssm)

选用原项目中标为完整版的 DormManager 工程。楼栋、宿舍、班级、学生和晚归记录分开维护，主要入口为 BuildController、DormitoryController 与 WanGuiController。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 宿管登录

![宿管登录](docs/1.png)

### 基础资料维护

![基础资料维护](docs/2.png)

### 后台查询

![后台查询](docs/3.png)

### 记录编辑

![记录编辑](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 6 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE dormitory_ssm CHARACTER SET utf8mb4;
USE dormitory_ssm;
SOURCE schema.sql;
~~~

## 部署应用

使用 JDK 8，将 src 设为源码及资源目录，WebContent 设为 Web 根目录。按依赖清单补齐类库后部署到 Tomcat 8.5。 编辑 [db.properties](src/db.properties) 的 jdbc.username、jdbc.password 并核对连接地址。站点入口为 index.jsp。

建议使用隔离的 JDK 8、Tomcat 8.5 和 MySQL 5.7 环境。按文末清单补齐有权使用的依赖，将业务依赖放入 WEB-INF/lib。Servlet 和 JSP API 由容器提供。

若 Tomcat 使用 8080 端口，部署上下文设为 `/DormManager`，访问 `http://localhost:8080/DormManager/`。
请勿将本机数据库口令提交到仓库。

## 功能检查

建立测试楼栋和宿舍，分配一名虚构学生，新增一条晚归记录。检查按日期筛选后的宿舍与学生是否对应。

## 原工程依赖清单

下列文件名从原工程提取，仅用于定位依赖，不包含二进制文件。旧工程可能同时保留同一组件的多个版本，部署前请核对兼容性。

~~~text
ant-1.9.6.jar
ant-launcher-1.9.6.jar
aopalliance-1.0.jar
asm-5.1.jar
aspectjweaver-1.8.4.jar
cglib-3.2.4.jar
commons-dbcp2-2.1.1.jar
commons-fileupload-1.3.3.jar
commons-io-2.6.jar
commons-lang3-3.4.jar
commons-logging-1.2.jar
commons-pool2-2.4.2.jar
jackson-annotations-2.8.6.jar
jackson-core-2.8.6.jar
jackson-databind-2.8.6.jar
javassist-3.21.0-GA.jar
javax.annotation.jar
javax.ejb.jar
javax.jms.jar
javax.persistence.jar
javax.resource.jar
javax.servlet.jar
javax.servlet.jsp.jar
javax.transaction.jar
log4j-1.2.17.jar
log4j-api-2.3.jar
log4j-core-2.3.jar
mybatis-3.4.2.jar
mybatis-spring-1.3.1.jar
mysql-connector-java-5.1.40-bin.jar
mysql-connector-java-8.0.17.jar
ognl-3.1.12.jar
slf4j-api-1.7.22.jar
slf4j-log4j12-1.7.22.jar
spring-aop-4.3.6.RELEASE.jar
spring-aspects-4.3.6.RELEASE.jar
spring-beans-4.3.6.RELEASE.jar
spring-context-4.3.6.RELEASE.jar
spring-core-4.3.6.RELEASE.jar
spring-expression-4.3.6.RELEASE.jar
spring-jdbc-4.3.6.RELEASE.jar
spring-tx-4.3.6.RELEASE.jar
spring-web-4.3.6.RELEASE.jar
spring-webmvc-4.3.6.RELEASE.jar
taglibs-standard-impl-1.2.5.jar
taglibs-standard-spec-1.2.5.jar
~~~

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
