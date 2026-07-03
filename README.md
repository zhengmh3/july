# July - 财务管理系统

July 是一个基于 Jeecg-Boot 低代码开发平台构建的财务管理系统。

## 项目简介

本项目是一个企业级财务管理解决方案，提供完整的财务业务流程支持，包括账务管理、报表分析、预算控制等功能模块。

## 技术栈

### 后端技术
- **基础框架**: Spring Boot 2.1.3.RELEASE
- **持久层框架**: Mybatis-plus 3.1.2
- **安全框架**: Apache Shiro 1.4.0, JWT 3.7.0
- **数据库连接池**: Alibaba Druid 1.1.10
- **缓存框架**: Redis
- **日志框架**: Logback
- **其他工具**: FastJSON, Apache POI, Swagger-ui, Quartz, Lombok

### 开发环境
- **语言**: Java 8
- **IDE**: Eclipse (安装 Lombok 插件) 或 IDEA
- **依赖管理**: Maven
- **数据库**: MySQL 5.0 / Oracle 11g
- **缓存**: Redis

## 项目结构

```
/workspace
├── README.md                 # 项目说明文档
└── jeecg-boot/              # 主项目目录
    ├── jeecg-boot-base-common/      # 公共模块
    ├── jeecg-boot-module-system/    # 系统业务模块
    ├── db/                    # 数据库脚本
    ├── logs/                  # 日志目录
    ├── pom.xml               # Maven 配置文件
    └── Dockerfile            # Docker 构建文件
```

## 快速开始

### 1. 环境准备

确保已安装以下软件：
- JDK 1.8+
- Maven 3.5+
- MySQL 5.0+ 或 Oracle 11g
- Redis

### 2. 克隆项目

```bash
git clone <repository-url>
cd /workspace
```

### 3. 数据库配置

在 `jeecg-boot` 目录下找到数据库配置文件，修改数据库连接信息：

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/jeecg_boot?characterEncoding=UTF-8&useUnicode=true&useSSL=false
spring.datasource.username=root
spring.datasource.password=your_password
spring.datasource.driver-class-name=com.mysql.jdbc.Driver
```

### 4. 导入数据库脚本

执行 `jeecg-boot/db/` 目录下的 SQL 脚本初始化数据库。

### 5. 启动 Redis

确保 Redis 服务已启动并运行在默认端口 6379。

### 6. 编译运行

```bash
cd jeecg-boot
mvn clean install
mvn spring-boot:run
```

### 7. 访问系统

启动成功后，访问：http://localhost:8080

## 功能特性

- ✅ 用户权限管理
- ✅ 财务报表生成
- ✅ 预算管理
- ✅ 账务处理
- ✅ 数据导出（支持 Excel）
- ✅ 代码生成器
- ✅ RESTful API 接口

## 主要模块

### jeecg-boot-base-common
公共基础模块，包含：
- 通用工具类
- 基础实体类
- 公共配置
- 异常处理

### jeecg-boot-module-system
系统业务模块，包含：
- 用户管理
- 角色权限
- 菜单管理
- 财务业务逻辑

## 技术文档

- **在线演示**: http://boot.jeecg.com
- **官方文档**: http://doc.jeecg.com/1273753
- **常见问题**: http://bbs.jeecg.com/forum.php?mod=viewthread&tid=7816

## QQ 交流群

- 群①: 284271917
- 群②: 769925425

## 许可证

本项目遵循开源协议，详见 [LICENSE](jeecg-boot/LICENSE) 文件。

## 版本信息

- 当前版本：2.2.0
- 发布日期：2020-05-06

---

**注意**: 本项目基于 Jeecg-Boot 低代码开发平台进行二次开发，更多详细信息请参考官方文档。
