<div align="center">

# 媒体平台 · 后端 v2

仿抖音短视频平台的重构版后端，提供短信登录、视频、点赞、评论、粉丝、消息和后台管理。

![Java](https://img.shields.io/badge/Java-8-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.3.12-6DB33F?logo=springboot&logoColor=white)
![Spring Cloud](https://img.shields.io/badge/Spring%20Cloud-Hoxton.SR12-6DB33F?logo=spring&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?logo=mongodb&logoColor=white)

</div>

> [!NOTE]
> 这是 2022 至 2023 年的个人学习项目，已停止开发，部分功能没有做完，不要直接用于生产环境。

## 相关仓库

| 仓库 | 说明 |
| --- | --- |
| [media-platform](https://github.com/GnaixEuy/media-platform) | 后端 v1：Spring Cloud 微服务，配套现有客户端 |
| **media-platform-v2**（本仓库） | 后端 v2：重构版，配套管理端 |
| [media-admin](https://github.com/GnaixEuy/media-admin) | 管理端：Vue 2 + Element UI |
| [media-user-client](https://github.com/GnaixEuy/media-user-client) | 客户端：Flutter，对接后端 v1 |

## 服务

| 模块 | 服务名 | 网关路径 | 内容 |
| --- | --- | --- | --- |
| `infrastructure/gateway` | `gateway-server` | — | 统一入口（8099），校验登录状态 |
| `service/service_passport` | `passport-server` | `/api/v2/passport/**` | 短信验证码登录，首次登录自动注册 |
| `service/service_users` | `userInfo-server` | `/api/v2/userInfo/**` | 用户资料、头像和背景图 |
| `service/service_vlog` | `vlog-server` | `/api/v2/vlog/**` | 发布、首页、搜索、点赞、公开和私密、关注和朋友的视频 |
| `service/service_comment` | `comment-server` | `/api/v2/comment/**` | 评论、回复、评论点赞 |
| `service/service_fans` | `fans-server` | `/api/v2/fans/**` | 关注、取关、粉丝列表 |
| `service/service_message` | `msg-server` | `/api/v2/msg/**` | 关注、点赞和评论消息 |
| `admin` | `admin-server` | 不经过网关 | [管理端](https://github.com/GnaixEuy/media-admin)使用的接口 |
| `common` | — | — | 公共配置、实体和工具类 |
| `doc` | — | — | 生成数据库文档 |

## 技术栈

- Spring Boot 2.3.12、Spring Cloud Hoxton.SR12、Spring Cloud Alibaba 2.2.8
- Spring Cloud Gateway、OpenFeign、Nacos
- MyBatis-Plus、MySQL、Redis（登录状态和计数）、MongoDB（消息）
- MinIO（图片存储）、腾讯云短信
- Knife4j（接口文档）、screw（数据库文档）

## 运行项目

**环境要求**：JDK 8、Maven、MySQL、Redis、MongoDB、MinIO、Nacos。只运行管理后端 `admin` 时，有 JDK 8、Maven 和 MySQL 就够了。

1. 克隆项目

   ```bash
   git clone https://github.com/GnaixEuy/media-platform-v2.git && cd media-platform-v2
   ```

2. 打开 `common/common_utils/pom.xml`，删除下面这个依赖。它要求 Spring Boot 2.4 以上，不删的话除 `admin` 外的服务都无法启动；接口文档由 `common_config` 里的 Knife4j 提供，不受影响

   ```xml
   <dependency>
       <groupId>com.github.xiaoymin</groupId>
       <artifactId>knife4j-openapi2-spring-boot-starter</artifactId>
   </dependency>
   ```

3. 编译

   ```bash
   mvn clean package -DskipTests
   ```

4. 建库建表。仓库里只有[数据库文档](doc/doc/媒体平台系统数据库文档-v2.doc)，下面的脚本按文档整理

   <details>
   <summary>展开 SQL</summary>

   ```sql
   CREATE DATABASE `media-v2` DEFAULT CHARACTER SET utf8mb4;
   USE `media-v2`;
   CREATE TABLE admin (
     id varchar(128) NOT NULL PRIMARY KEY,
     username varchar(255) NOT NULL,
     password varchar(255) NOT NULL
   );

   CREATE TABLE comment (
     id varchar(36) NOT NULL PRIMARY KEY,
     vloger_id varchar(36) NOT NULL,
     father_comment_id varchar(36) NOT NULL,
     vlog_id varchar(36) NOT NULL,
     comment_user_id varchar(36) NOT NULL,
     content varchar(128) NOT NULL,
     like_counts int NOT NULL,
     create_time datetime NOT NULL,
     deleted bit(1) NOT NULL DEFAULT b'0'
   );

   CREATE TABLE fans (
     id varchar(36) NOT NULL PRIMARY KEY,
     vloger_id varchar(36) NOT NULL,
     fan_id varchar(36) NOT NULL,
     is_fan_friend_of_mine int NOT NULL
   );

   CREATE TABLE my_liked_vlog (
     id varchar(36) NOT NULL PRIMARY KEY,
     user_id varchar(36) NOT NULL,
     vlog_id varchar(36) NOT NULL,
     created_time datetime
   );

   CREATE TABLE users (
     id varchar(36) NOT NULL PRIMARY KEY,
     mobile varchar(32) NOT NULL,
     nickname varchar(16) NOT NULL,
     num varchar(16) NOT NULL,
     face varchar(256) NOT NULL,
     sex int NOT NULL,
     birthday date NOT NULL,
     country varchar(32),
     province varchar(32),
     city varchar(32),
     district varchar(32),
     description varchar(100) NOT NULL,
     bg_img varchar(255),
     can_num_be_updated int NOT NULL,
     created_time datetime NOT NULL,
     updated_time datetime NOT NULL,
     deleted bit(1) NOT NULL DEFAULT b'0'
   );

   CREATE TABLE vlog (
     id varchar(36) NOT NULL PRIMARY KEY,
     vloger_id varchar(36) NOT NULL,
     url varchar(255) NOT NULL,
     cover varchar(255) NOT NULL,
     title varchar(128),
     width int NOT NULL,
     height int NOT NULL,
     like_counts int NOT NULL,
     comments_counts int NOT NULL,
     is_private int NOT NULL,
     created_time datetime NOT NULL,
     updated_time datetime NOT NULL,
     deleted bit(1) NOT NULL DEFAULT b'0',
     recommend int NOT NULL DEFAULT 0
   );
   ```

   </details>

5. 在 `admin` 和 `service` 下每个服务的 `src/main/resources` 中新建 `application-dev.yml`。这个文件已被 Git 忽略

   ```yaml
   server:
     port: 8201 # 每个服务用不同的端口，admin 必须是 8000
   spring:
     datasource:
       driver-class-name: com.mysql.cj.jdbc.Driver
       url: jdbc:mysql://127.0.0.1:3306/media-v2?useUnicode=true&characterEncoding=UTF-8&serverTimezone=Asia/Shanghai&useSSL=false&allowPublicKeyRetrieval=true
       username: root
       password: 你的密码
     redis:
       host: 127.0.0.1
       port: 6379
     data:
       mongodb:
         uri: mongodb://127.0.0.1:27017/media-v2
   minio:
     endpoint: http://127.0.0.1:9000
     fileHost: http://127.0.0.1:9000
     bucketName: media
     accessKey: 你的 AccessKey
     secretKey: 你的 SecretKey
     imgSize: 1024
     fileSize: 1024
   ```

   网关的配置直接写在它自己的 `application.yml` 里，Redis 地址不同时需要修改。

6. 启动 Nacos（`127.0.0.1:8848`），再用 IntelliJ IDEA 启动各个服务，`.run` 目录里有现成的运行配置

发送短信需要设置环境变量 `TENCENT_CLOUD_SECRET_ID` 和 `TENCENT_CLOUD_SECRET_KEY`，并把 `SMSUtils` 里的应用 ID、签名和模板换成自己的。本地调试可以不配置：短信发送失败不影响流程，验证码会打印在 `passport-server` 的日志里。

服务启动后，可以在 `http://localhost:服务端口/doc.html` 查看接口文档。

以上流程已在 JDK 8 下验证，验证时用固定地址代替了 Nacos。

## 已知问题

- 视频搜索直接拼接 SQL，存在注入漏洞
- 推荐权重的排序是反的：权重越大，视频在首页越靠后
- `admin` 的接口没有登录校验，不要暴露到公网
- 网关只对粉丝服务的接口校验登录，视频、评论、用户资料和消息列表都可以直接访问，用户 ID 由请求参数传入
- 管理端查看点赞用户的接口会报错，原因是把点赞记录 ID 当成了用户 ID
- 没有配套的客户端，[media-user-client](https://github.com/GnaixEuy/media-user-client) 对接的是 v1
