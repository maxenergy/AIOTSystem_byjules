# 模块二：项目与数据管理 (Project & Data Management)

本文档包含与创建项目、管理数据和定义类别相关的所有用户故事和技术任务拆分。

---

## 1. 用户故事 (User Stories)

### 1.1. 创建新项目 (US-5)
> **作为** 一名登录用户 (管理员),
> **我想要** 创建一个新的标注项目，并为其指定名称和描述,
> **以便** 我可以启动一个新的数据标注任务。

**验收标准 (Acceptance Criteria):**
- 只有角色为 `Admin` 的用户才能看到并使用创建项目的功能。
- 项目名称是必填项。
- 创建成功后，项目会出现在项目列表中。

### 1.2. 定义项目类别 (US-6)
> **作为** 一名项目管理员,
> **我想要** 为我创建的项目预设需要标注的物体类别 (Label Classes),
> **以便** 标注员可以为标注框正确地分配标签。

**验收标准 (Acceptance Criteria):**
- 用户可以在项目设置中添加或删除类别。
- 每个类别只有一个名称（例如：“猫”、“狗”）。
- 这些类别将显示在标注界面的标签选择器中。

### 1.3. 批量上传图片 (US-7)
> **作为** 一名项目管理员,
> **我想要** 向我的项目中批量上传本地的图片,
> **以便** 准备好需要标注的数据。

**验收标准 (Acceptance Criteria):**
- 用户可以选择一个或多个图片文件进行上传。
- 上传过程中应有进度提示。
- 上传成功后，图片会出现在项目的图片列表中。
- 上传的图片文件需要被存储到对象存储服务（如MinIO/S3）中。

### 1.4. 查看数据状态 (US-8)
> **作为** 一名项目管理员,
> **我想要** 以列表或看板的形式查看项目中的所有图片及其标注状态,
> **以便** 我可以跟踪整个项目的进度。

**验收标准 (Acceptance Criteria):**
- 页面上应展示图片的缩略图、文件名和标注状态（如：未标注、标注中、已完成）。
- 用户可以点击任意一张图片进入标注界面。

---

## 2. 技术任务拆分 (Technical Task Breakdown)

### 任务关联: US-5 (创建新项目)
- **数据库 (PostgreSQL)**
    - **Task-DB-5.1**: 设计并创建 `Project` 表。
        - **文件**: `migrations/002_create_projects_table.sql`
        - **实现**: 编写 SQL `CREATE TABLE` 语句，包含 `id`, `name`, `description`, `owner_id` (外键关联 `User` 表), `created_at` 等字段。
- **后端 (C++)**
    - **Task-BE-5.1**: 在 `ProjectController` 中实现 `createProject` 方法。
        - **文件**: `src/controllers/ProjectController.cpp`
        - **实现**: 接收项目名称和描述。从认证信息中获取 `owner_id`。将新项目信息存入数据库。
    - **Task-BE-5.2**: 创建并暴露 `POST /api/projects` API 端点。
        - **文件**: `src/main.cpp` (或路由配置文件)
        - **实现**: 将该端点路由到 `ProjectController::createProject` 方法。使用 `AuthFilter` 和 `RoleFilter(Admin)` 进行保护。
- **前端 (Vue.js)**
    - **Task-FE-5.1**: 创建 `ProjectListView.vue` 视图组件。
        - **文件**: `src/views/ProjectListView.vue`
        - **实现**: 显示项目列表，并包含一个 "创建新项目" 的按钮（仅Admin可见）。
    - **Task-FE-5.2**: 创建 `CreateProjectModal.vue` 对话框组件。
        - **文件**: `src/components/CreateProjectModal.vue`
        - **实现**: 包含项目名称和描述的表单，用于创建新项目。
    - **Task-FE-5.3**: 实现调用创建项目API的逻辑。
        - **文件**: `src/components/CreateProjectModal.vue` (`<script setup>`)
        - **实现**: 调用后端 `POST /api/projects` 接口。成功后刷新项目列表。

### 任务关联: US-6 (定义项目类别)
- **数据库 (PostgreSQL)**
    - **Task-DB-6.1**: 设计并创建 `LabelClass` 表。
        - **文件**: `migrations/002_create_projects_table.sql`
        - **实现**: 包含 `id`, `project_id` (外键), `name`。建立 `(project_id, name)` 的唯一索引。
- **后端 (C++)**
    - **Task-BE-6.1**: 在 `ProjectController` 中实现 `addLabelClass` 和 `deleteLabelClass` 方法。
        - **文件**: `src/controllers/ProjectController.cpp`
        - **实现**: 分别处理在指定项目中添加和删除类别的逻辑。
    - **Task-BE-6.2**: 暴露 `POST /api/projects/{id}/classes` 和 `DELETE /api/projects/{id}/classes/{class_id}` API 端点。
        - **文件**: `src/main.cpp` (或路由配置文件)
        - **实现**: 路由到相应的方法，并添加权限保护。
- **前端 (Vue.js)**
    - **Task-FE-6.1**: 在 `ProjectSettings.vue` 中创建类别管理UI。
        - **文件**: `src/views/ProjectSettings.vue`
        - **实现**: 显示当前项目的所有类别，并提供添加和删除类别的按钮和输入框。
    - **Task-FE-6.2**: 实现调用类别管理API的逻辑。
        - **文件**: `src/views/ProjectSettings.vue` (`<script setup>`)
        - **实现**: 调用后端的增删API，并实时更新界面。

### 任务关联: US-7 (批量上传图片)
- **后端 (C++)**
    - **Task-BE-7.1**: 在 `ProjectController` 中实现 `uploadImages` 方法。
        - **文件**: `src/controllers/ProjectController.cpp`
        - **实现**: 处理 `multipart/form-data` 请求。对于每个上传的文件，生成一个唯一的文件名（如UUID），然后将其流式传输到对象存储服务 (MinIO/S3)。成功后，将图片的元数据（文件名、存储路径、项目ID等）写入 `Image` 表。
    - **Task-BE-7.2**: 集成 MinIO/S3 C++ SDK。
        - **文件**: `src/services/StorageService.h`, `src/services/StorageService.cpp`
        - **实现**: 封装一个服务类，用于处理与对象存储的连接和文件上传操作。
    - **Task-BE-7.3**: 暴露 `POST /api/projects/{id}/images/upload` API 端点。
- **前端 (Vue.js)**
    - **Task-FE-7.1**: 创建 `ImageUpload.vue` 组件。
        - **文件**: `src/components/ImageUpload.vue`
        - **实现**: 使用文件选择框允许多选。可以拖拽上传。显示上传进度条。
    - **Task-FE-7.2**: 在项目数据视图中集成 `ImageUpload.vue` 组件。
        - **文件**: `src/views/ProjectDataView.vue`
- **数据库 (PostgreSQL)**
    - **Task-DB-7.1**: 设计并创建 `Image` 表。
        - **文件**: `migrations/002_create_projects_table.sql`
        - **实现**: 包含 `id`, `project_id`, `filename`, `filepath`, `width`, `height`, `status` ('unannotated', 'in_progress', 'completed') 等字段。

### 任务关联: US-8 (查看数据状态)
- **后端 (C++)**
    - **Task-BE-8.1**: 在 `ProjectController` 中实现 `getProjectImages` 方法。
        - **文件**: `src/controllers/ProjectController.cpp`
        - **实现**: 从 `Image` 表中查询指定项目的所有图片信息，支持分页。
    - **Task-BE-8.2**: 暴露 `GET /api/projects/{id}/images` API 端点。
- **前端 (Vue.js)**
    - **Task-FE-8.1**: 创建 `ProjectDataView.vue` 视图。
        - **文件**: `src/views/ProjectDataView.vue`
        - **实现**: 调用API获取图片数据。
    - **Task-FE-8.2**: 创建 `ImageGalleryItem.vue` 组件。
        - **文件**: `src/components/ImageGalleryItem.vue`
        - **实现**: 以卡片形式展示单张图片的缩略图、文件名和标注状态。点击卡片可以导航到标注页面 `AnnotationView`。
