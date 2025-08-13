# 模块一：用户与团队管理 (User & Team Management)

本文档包含与用户身份认证、授权和团队协作相关的所有用户故事和技术任务拆分。

---

## 1. 用户故事 (User Stories)

### 1.1. 用户注册 (US-1)
> **作为** 一名新用户,
> **我想要** 通过电子邮箱和密码注册一个新账户,
> **以便** 我可以开始使用这个系统。

**验收标准 (Acceptance Criteria):**
- 用户必须提供一个有效的、未被注册的电子邮箱。
- 密码必须满足一定的安全要求（例如，最小长度为8位）。
- 注册成功后，用户应自动登录或被引导至登录页面。

### 1.2. 用户登录 (US-2)
> **作为** 一名已注册用户,
> **我想要** 使用我的电子邮箱和密码登录系统,
> **以便** 我可以访问我的项目和数据。

**验收标准 (Acceptance Criteria):**
- 提供正确的邮箱和密码组合才能成功登录。
- 登录失败时，系统应显示明确的错误提示。
- 登录成功后，系统应发放一个用于后续请求认证的凭证（如JWT）。

### 1.3. 角色与权限 (US-3)
> **作为** 一名系统管理员 (Admin),
> **我想要** 系统能区分管理员和普通标注员 (Annotator) 两种角色,
> **以便** 实施权限控制，确保只有合适的用户可以管理项目和团队。

**验收标准 (Acceptance Criteria):**
- 系统中有 `Admin` 和 `Annotator` 两种角色。
- `Admin` 角色可以访问所有管理功能。
- `Annotator` 角色只能访问被分配到的项目进行标注作业。
- 用户的角色在注册时默认为 `Annotator`，可由管理员在后台调整（V1.0范围外，但数据库需支持）。

### 1.4. 团队协作 (US-4)
> **作为** 一名项目管理员 (Admin),
> **我想要** 将已注册的用户按邮箱添加到我创建的项目中,
> **以便** 我可以组建我的标注团队。

**验收标准 (Acceptance Criteria):**
- 管理员可以在项目管理界面输入用户的邮箱来邀请成员。
- 只有系统中已存在的用户才能被成功添加。
- 添加成功后，该用户（标注员）就能在自己的项目列表中看到这个项目。

---

## 2. 技术任务拆分 (Technical Task Breakdown)

### 任务关联: US-1 (用户注册)
- **数据库 (PostgreSQL)**
    - **Task-DB-1.1**: 设计并创建 `User` 表。
        - **文件**: `migrations/001_create_users_table.sql`
        - **实现**: 编写 SQL `CREATE TABLE` 语句，包含 `id`, `email`, `username`, `password_hash`, `role`, `created_at` 字段。`email` 字段需要有唯一约束。`role` 默认值为 'Annotator'。
- **后端 (C++)**
    - **Task-BE-1.1**: 创建 `UserController` 类文件。
        - **文件**: `src/controllers/UserController.h`, `src/controllers/UserController.cpp`
    - **Task-BE-1.2**: 在 `UserController` 中实现 `registerUser` 方法。
        - **实现**: 接收 `email` 和 `password`。对密码进行哈希处理（例如，使用 `bcrypt` 库）。将新用户信息存入数据库。处理邮箱已存在等错误情况。
    - **Task-BE-1.3**: 创建并暴露 `POST /auth/register` RESTful API 端点。
        - **文件**: `src/main.cpp` (或路由配置文件)
        - **实现**: 将该端点路由到 `UserController::registerUser` 方法。
- **前端 (Vue.js)**
    - **Task-FE-1.1**: 创建 `RegisterView.vue` 视图组件。
        - **文件**: `src/views/RegisterView.vue`
        - **实现**: 包含一个表单，有 "邮箱"、"密码" 输入框和一个 "注册" 按钮。
    - **Task-FE-1.2**: 实现注册视图的逻辑。
        - **文件**: `src/views/RegisterView.vue` (`<script setup>`)
        - **实现**: 调用后端 `/auth/register` API。处理加载状态、成功反馈和错误消息提示。

### 任务关联: US-2 (用户登录)
- **后端 (C++)**
    - **Task-BE-2.1**: 在 `UserController` 中实现 `loginUser` 方法。
        - **文件**: `src/controllers/UserController.cpp`
        - **实现**: 接收 `email` 和 `password`。从数据库查询用户，验证密码哈希。成功后，生成 JWT (JSON Web Token)。
    - **Task-BE-2.2**: 创建并暴露 `POST /auth/login` RESTful API 端点。
        - **文件**: `src/main.cpp` (或路由配置文件)
        - **实现**: 将该端点路由到 `UserController::loginUser` 方法。
- **前端 (Vue.js)**
    - **Task-FE-2.1**: 创建 `LoginView.vue` 视图组件。
        - **文件**: `src/views/LoginView.vue`
        - **实现**: 包含 "邮箱"、"密码" 输入框和一个 "登录" 按钮。
    - **Task-FE-2.2**: 实现登录视图的逻辑。
        - **文件**: `src/views/LoginView.vue` (`<script setup>`)
        - **实现**: 调用 `/auth/login` API。成功后，将收到的 JWT 保存到 Pinia store 和 localStorage，并跳转到主界面。
    - **Task-FE-2.3**: 创建 `useAuthStore.js` (Pinia) 状态管理模块。
        - **文件**: `src/stores/useAuthStore.js`
        - **实现**: 管理用户的认证状态（是否登录）、JWT 和用户信息。

### 任务关联: US-3 (角色与权限)
- **数据库 (PostgreSQL)**
    - **Task-DB-3.1**: 在 `User` 表的 `role` 字段上添加 `CHECK` 约束。
        - **文件**: `migrations/001_create_users_table.sql`
        - **实现**: 确保 `role` 字段的值只能是 'Admin' 或 'Annotator'。
- **后端 (C++)**
    - **Task-BE-3.1**: 实现一个中间件 (Middleware) 或过滤器 (Filter) 来验证 JWT。
        - **文件**: `src/filters/AuthFilter.h`, `src/filters/AuthFilter.cpp`
        - **实现**: 检查请求头中的 `Authorization` 字段，解析并验证 JWT。将用户信息附加到请求上下文中。
    - **Task-BE-3.2**: 实现一个基于角色的访问控制 (RBAC) 过滤器。
        - **文件**: `src/filters/RoleFilter.h`, `src/filters/RoleFilter.cpp`
        - **实现**: 检查用户角色，并与端点所需的角色进行比较。例如，保护 `/api/projects` 的创建接口只对 `Admin` 开放。

### 任务关联: US-4 (团队协作)
- **数据库 (PostgreSQL)**
    - **Task-DB-4.1**: 设计并创建 `ProjectMember` 关联表。
        - **文件**: `migrations/002_create_projects_table.sql` (假设与项目表一起创建)
        - **实现**: 包含 `id`, `project_id`, `user_id`。设置外键约束，并建立 `(project_id, user_id)` 的唯一索引。
- **后端 (C++)**
    - **Task-BE-4.1**: 创建 `ProjectController` 类文件。
        - **文件**: `src/controllers/ProjectController.h`, `src/controllers/ProjectController.cpp`
    - **Task-BE-4.2**: 在 `ProjectController` 中实现 `addMemberToProject` 方法。
        - **实现**: 接收 `project_id` 和 `user_email`。根据 email 查找 `user_id`，然后将 `(project_id, user_id)` 插入 `ProjectMember` 表。需要权限检查，确保只有项目所有者或Admin可以添加成员。
    - **Task-BE-4.3**: 创建并暴露 `POST /api/projects/{id}/members` API 端点。
        - **文件**: `src/main.cpp` (或路由配置文件)
        - **实现**: 将该端点路由到 `ProjectController::addMemberToProject` 方法，并使用 `AuthFilter` 和 `RoleFilter` 进行保护。
- **前端 (Vue.js)**
    - **Task-FE-4.1**: 在项目设置页面创建 "添加成员" 的 UI 组件。
        - **文件**: `src/views/ProjectSettings.vue` (假设)
        - **实现**: 包含一个输入框用于填写成员邮箱和一个 "添加" 按钮。
    - **Task-FE-4.2**: 实现调用添加成员API的逻辑。
        - **文件**: `src/views/ProjectSettings.vue` (`<script setup>`)
        - **实现**: 调用后端 `POST /api/projects/{id}/members` 接口，并处理成功/失败的提示信息。
