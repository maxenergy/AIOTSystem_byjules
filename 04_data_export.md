# 模块四：数据导出 (Data Export)

本文档包含与数据集导出功能相关的所有用户故事和技术任务拆分。

---

## 1. 用户故事 (User Stories)

### 1.1. 导出数据集 (US-12)
> **作为** 一名算法工程师,
> **我想要** 将整个项目的图片和标注数据导出一个压缩文件,
> **以便** 我可以将这些数据用于下游的AI模型训练。

**验收标准 (Acceptance Criteria):**
- 用户可以在项目管理页面触发导出操作。
- 导出是一个后台异步任务。
- 任务完成后，用户可以下载一个包含所有图片和标注文件的 `.zip` 压缩包。

### 1.2. 支持多种格式 (US-13)
> **作为** 一名算法工程师,
> **我想要** 在导出时可以选择不同的标注格式，至少包括 COCO JSON, Pascal VOC XML, 和 YOLO TXT,
> **以便** 适配我使用的不同训练框架和脚本。

**验收标准 (Acceptance Criteria):**
- 用户在导出时可以从一个格式列表中进行选择。
- **COCO**: 生成一个 `annotations.json` 文件，包含所有图片信息和标注。
- **Pascal VOC**: 每张图片对应一个 `.xml` 文件，包含其标注信息。
- **YOLO**: 每张图片对应一个 `.txt` 文件，包含其标注信息，格式为 `class_id x_center y_center width height`。

---

## 2. 技术任务拆分 (Technical Task Breakdown)

### 任务关联: US-12 & US-13 (导出数据集, 多种格式)

- **前端 (Vue.js)**
    - **Task-FE-12.1**: 在项目管理页面添加 "导出数据集" 按钮。
        - **文件**: `src/views/ProjectSettings.vue` (假设)
        - **实现**: 点击按钮后，弹出一个对话框，让用户选择导出的格式。
    - **Task-FE-12.2**: 实现调用导出API的逻辑。
        - **实现**: 调用 `POST /api/projects/{id}/export` 并附带所选格式。由于这是异步任务，需要轮询 `GET /api/jobs/{id}/status` 接口来获取任务状态，直到任务完成或失败。
    - **Task-FE-12.3**: 提供下载链接。
        - **实现**: 当任务状态为 "完成" 时，API会返回一个下载URL。前端界面显示一个可点击的链接，让用户下载导出的zip文件。

- **后端 (C++)**
    - **Task-BE-12.1**: 在 `ProjectController` 中实现 `triggerExport` 方法。
        - **文件**: `src/controllers/ProjectController.cpp`
        - **实现**: 接收 `project_id` 和 `format`。创建一个导出任务消息，包含这些信息，并推送到 Redis 队列。返回一个唯一的 `job_id` 给前端。
    - **Task-BE-12.2**: 实现 `getJobStatus` 方法。
        - **文件**: `src/controllers/JobController.cpp` (新控制器)
        - **实现**: 从一个共享的存储（如Redis或数据库表）中查询指定 `job_id` 的状态。
    - **Task-BE-12.3**: 暴露 `POST /api/projects/{id}/export` 和 `GET /api/jobs/{id}/status` 端点。

- **异步任务服务 (Python/Celery)**
    - **Task-PYW-12.1**: 创建 Celery 任务 `tasks.export_dataset`。
        - **文件**: `worker/tasks.py`
        - **实现**: 消费导出任务消息。
    - **Task-PYW-12.2**: 实现核心导出逻辑。
        - **实现**:
            1.  创建一个临时工作目录。
            2.  从数据库查询项目的所有图片和标注数据。
            3.  从对象存储下载所有相关的图片文件到临时目录。
            4.  根据请求的 `format`，调用相应的格式转换器。
            5.  将生成的标注文件和图片文件打包成一个 `.zip` 文件。
            6.  将最终的 `.zip` 文件上传回对象存储，并设置一个公开可读的URL（或生成一个有时效的预签名URL）。
            7.  更新任务状态，并将下载URL存入任务结果中。
    - **Task-PYW-12.3**: 实现格式转换器 - `COCO`。
        - **文件**: `worker/formatters/coco_formatter.py`
        - **实现**: 编写一个类或函数，接收标注数据，生成符合 COCO 格式的单个 JSON 文件。
    - **Task-PYW-12.4**: 实现格式转换器 - `Pascal VOC`。
        - **文件**: `worker/formatters/voc_formatter.py`
        - **实现**: 遍历每张图片及其标注，为每张图片生成一个对应的 XML 文件。
    - **Task-PYW-12.5**: 实现格式转换器 - `YOLO`。
        - **文件**: `worker/formatters/yolo_formatter.py`
        - **实现**: 编写一个类或函数，遍历每张图片及其标注，为每张图片生成一个对应的 TXT 文件，并进行坐标归一化。
