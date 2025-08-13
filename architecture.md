# 架构设计文档 (ADD) - AI视觉数据集自动标注系统 V1.3

**版本**: 1.3 (适配 C++/Vue3 技术栈)
**日期**: 2025年8月13日

## 1. 引言

### 1.1. 文档目的
本文档为“AI视觉数据集自动标注系统”提供高层级的架构设计方案，定义系统组件、技术栈、接口和服务交互方式，指导后续的详细设计与开发工作。

### 1.2. 架构驱动力
本架构方案主要受以下因素驱动：
- **极致性能**: 后端核心API服务需具备高并发、低延迟特性。
- **生态兼容**: 必须无缝集成Python主导的AI模型生态系统。
- **技术专长**: 充分利用开发团队在 C++ 和 Vue3 领域的现有专业知识。
- **可扩展性与可维护性**: 系统各组件应能独立开发、部署和扩展。

## 2. 架构概览

### 2.1. 架构风格
本系统采用**多语言（Polyglot）微服务架构**。该架构将系统拆分为多个独立的、围绕业务能力构建的服务，每个服务都可以采用最适合其应用场景的技术栈来实现。

### 2.2. 系统逻辑视图
系统主要由以下逻辑组件构成：
- **前端应用 (SPA)**: 用户交互的唯一入口，负责所有界面展示。
- **核心API服务**: 系统的“大脑”，处理业务逻辑、用户认证和数据库交互。
- **异步任务服务**: 处理所有耗时、非实时的任务，如AI标注和数据导出。
- **AI推理服务**: 专用的计算密集型服务，封装AI模型并提供推理能力。
- **支撑服务**: 数据库、消息队列、对象存储等基础服务。

### 2.3. 部署视图
+----------------+      +-------------------+      +-------------------------+
|                |      |                   |      |                         |
|   用户浏览器    |----->|   Load Balancer   |----->|   Web/API服务器 (C++)   |
|     (Vue3)     |      |     (Nginx)       |      | (Drogon, 多个容器, CPU)   |
+----------------+      +-------------------+      +------------+------------+
|
+------------------+------------------+
|                  |                  |
+----------------------+                      V                  V                  V
|                      |      +-----------------+    +-----------------+    +-----------------+
|  对象存储 (MinIO/S3) |<---->| 后台工作者(Python)|<-->| 消息队列 (Redis)  |<-->|  数据库 (Postgres)  |
| (存储图片文件)         |      | (Celery, CPU)   |    | (任务调度)        |    | (存储元数据/标注)     |
+----------------------+      +-------+---------+    +-----------------+    +-----------------+
|
| (gRPC)
|
+-------------V-------------+
|                           |
|   AI推理服务 (Python/gRPC)  |
| (独立容器, 需要GPU)         |
+-----------------------------+
## 3. 技术栈选型

| 组件类别 | 技术选型 | 备注 |
| :--- | :--- | :--- |
| **前端应用** | **Vue.js 3** | Pinia (状态管理), Konva.js (标注画布) |
| **核心API服务** | **C++ (Drogon 框架)** | libpqxx (DB驱动), nlohmann/json (JSON库) |
| **异步任务服务** | **Python (Celery)** | 消费由C++后端产生的任务，编排AI调用流程 |
| **AI推理服务** | **Python (gRPC Server)** | PyTorch, Grounding DINO v2, LayoutDiffusion-v2 |
| **数据库** | **PostgreSQL** | 存储所有元数据和标注信息 |
| **消息队列** | **Redis** | Celery的Broker，用于任务分发 |
| **文件存储** | **MinIO / AWS S3** | 存储海量图片及其他二进制文件 |
| **服务间通信** | **gRPC** | 用于后端服务与AI服务间的高性能通信 |
| **容器化** | **Docker, Docker Compose** | 用于开发环境编排和生产环境部署 |

## 4. 数据模型设计 (Schema)

- **`User`**: (id, email, username, password_hash, role, created_at)
- **`Project`**: (id, name, description, annotation_type, owner_id, created_at)
- **`ProjectMember`**: (id, project_id, user_id)
- **`LabelClass`**: (id, project_id, name, color)
- **`Image`**: (id, project_id, filename, filepath, width, height, status)
- **`Annotation`**: (id, image_id, class_id, annotator_id, data, is_prediction, status, created_at)
  - `data`: JSONB类型, 存储坐标, e.g., `{"box": [x1, y1, x2, y2]}`

## 5. 服务接口定义

### 5.1. 外部API接口 (RESTful)
C++核心API服务对外暴露以下主要接口：
- `POST /auth/register`: 用户注册
- `POST /auth/login`: 用户登录
- `GET /api/projects`: 获取项目列表
- `POST /api/projects`: 创建新项目
- `POST /api/projects/{id}/images/upload`: 上传图片
- `GET /api/images/{id}/annotations`: 获取图片标注
- `POST /api/images/{id}/annotations`: 创建/更新标注
- `POST /api/projects/{id}/auto-annotate`: **触发**后台自动标注任务
- `GET /api/jobs/{id}/status`: 查询后台任务状态
- `GET /api/projects/{id}/export`: **触发**后台数据导出任务

### 5.2. 内部服务接口 (gRPC)
Python AI推理服务对内提供以下gRPC接口：
- **`VisionComprehensionService`**:
  - `rpc LocateObjects(LocateRequest) returns (LocateResponse)`
    - `LocateRequest`: `{ image_bytes, text_prompt }`
    - `LocateResponse`: `{ repeated LocatedObject }`
- **`SyntheticDataService`**:
  - `rpc GenerateImageFromPrompt(GenerateRequest) returns (GenerateResponse)`
    - `GenerateRequest`: `{ text_prompt }`
    - `GenerateResponse`: `{ image_bytes, repeated LocatedObject }`

## 6. 非功能性需求
- **性能 (Performance)**: 核心API响应时间应低于100ms。标注画布即使在加载百级别标注对象时，帧率也应保持流畅。AI推理任务需通过异步处理，不得阻塞API。
- **可伸缩性 (Scalability)**: Web/API服务、Celery工作者、AI推理服务均设计为无状态，可通过增加容器实例进行水平扩展。
- **可靠性 (Reliability)**: 关键数据存储于高可用的PostgreSQL集群。使用对象存储确保文件安全。异步任务机制确保即使服务短暂中断，任务也不会丢失。
- **安全性 (Security)**: 所有API需通过JWT进行认证和授权。项目数据严格隔离。
