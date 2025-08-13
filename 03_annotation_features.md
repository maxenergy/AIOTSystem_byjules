# 模块三：标注功能 (Annotation Features)

本文档包含与手动标注、AI辅助标注及合成数据相关的所有用户故事和技术任务拆分。

---

## 1. 用户故事 (User Stories)

### 1.1. 手动标注 (US-9)
> **作为** 一名标注员,
> **我想要** 在一个大图模式的画布上，使用鼠标方便地绘制、选择、移动、缩放和删除矩形标注框 (Bounding Box),
> **以便** 我可以高效、精确地完成手动标注任务。

**验收标准 (Acceptance Criteria):**
- 用户可以点击图片进入标注界面。
- 可以用鼠标在图片上拖拽绘制矩形框。
- 可以选中已有的矩形框。
- 选中后，可以拖动矩形框来移动位置。
- 选中后，可以拖动控制点来调整大小。
- 可以为每个框从项目预设的类别列表中选择一个类别。
- 可以删除选中的矩形框。
- 所有操作应被实时或准实时保存。
- 提供常用操作的快捷键（如 `W` 绘制, `V` 选择, `Delete` 删除）。

### 1.2. AI 批量自动预标注 (US-10)
> **作为** 一名项目管理员,
> **我想要** 选择项目中的一批图片，并让 AI 自动为这些图片生成建议的标注框,
> **以便** 减少标注员从零开始的工作量，只需对 AI 结果进行修正即可。

**验收标准 (Acceptance Criteria):**
- 用户可以在图片列表页选择多张图片。
- 用户可以指定希望 AI 识别的一个或多个物体类别。
- 点击按钮后，系统在后台启动一个异步任务进行处理，前端不被阻塞。
- 任务处理完成后，图片的标注状态更新。
- 标注员进入这些图片的标注界面时，能看到 AI 生成的、可供编辑的标注框。

### 1.3. AI 合成数据 (US-11)
> **作为** 一名算法工程师,
> **我想要** 通过输入一段自然语言描述（例如：“两只猫在沙发上”），让系统生成一张全新的、符合描述的图片，并自动附带标注框,
> **以便** 我可以快速地创造和扩充在现实世界中难以采集的训练数据。

**验收标准 (Acceptance Criteria):**
- 有一个专门的合成数据功能页面。
- 用户输入文本描述后，系统调用 AI 模型生成图片和标注。
- 生成的结果（图片和标注）会显示在界面上供用户预览。
- 用户可以将满意的结果一键保存到指定的项目中。

---

## 2. 技术任务拆分 (Technical Task Breakdown)

### 任务关联: US-9 (手动标注)
- **前端 (Vue.js)**
    - **Task-FE-9.1**: 创建 `AnnotationView.vue` 视图。
        - **文件**: `src/views/AnnotationView.vue`
        - **实现**: 包含图片画布、工具栏、类别选择器和标注列表等主要区域。
    - **Task-FE-9.2**: 集成 `Konva.js` 来实现标注画布。
        - **文件**: `src/components/AnnotationCanvas.vue`
        - **实现**: 负责图片的加载与展示。监听鼠标事件，实现绘制、选择、移动和缩放矩形框（`Konva.Rect`）的逻辑。
    - **Task-FE-9.3**: 实现标注状态管理 (Pinia)。
        - **文件**: `src/stores/useAnnotationStore.js`
        - **实现**: 管理当前图片的所有标注对象数组。处理与后端的数据同步（加载和保存）。
    - **Task-FE-9.4**: 实现标注的增删改API调用。
        - **实现**: 在 `AnnotationCanvas.vue` 的操作逻辑中，调用 `useAnnotationStore.js` 的 actions，这些 actions 会（通过防抖/节流）调用后端 `POST /api/images/{id}/annotations` 接口来保存变更。
- **数据库 (PostgreSQL)**
    - **Task-DB-9.1**: 设计并创建 `Annotation` 表。
        - **文件**: `migrations/003_create_annotations_table.sql`
        - **实现**: 包含 `id`, `image_id`, `class_id`, `annotator_id`, `data` (JSONB类型), `is_prediction` (布尔型), `status`。`data` 字段用于存储 `{"box": [x1, y1, x2, y2]}`。
- **后端 (C++)**
    - **Task-BE-9.1**: 在 `AnnotationController` 中实现 `getAnnotations` 和 `saveAnnotations` 方法。
        - **文件**: `src/controllers/AnnotationController.h`, `src/controllers/AnnotationController.cpp`
        - **实现**: `getAnnotations` 用于获取指定图片的所有标注。`saveAnnotations` 是一个 "upsert" 操作，用于批量创建或更新标注数据。
    - **Task-BE-9.2**: 暴露 `GET /api/images/{id}/annotations` 和 `POST /api/images/{id}/annotations` 端点。

### 任务关联: US-10 (AI 批量自动预标注)
- **后端 (C++)**
    - **Task-BE-10.1**: 在 `ProjectController` 中实现 `triggerAutoAnnotation` 方法。
        - **文件**: `src/controllers/ProjectController.cpp`
        - **实现**: 接收一个图片ID列表和要识别的类别文本。对于每个图片，生成一个任务消息。
    - **Task-BE-10.2**: 将任务消息推送到 Redis 消息队列。
        - **实现**: 使用 Redis C++ 客户端库。消息体应包含 `image_id` 和 `text_prompt`。
    - **Task-BE-10.3**: 暴露 `POST /api/projects/{id}/auto-annotate` 端点。
- **异步任务服务 (Python/Celery)**
    - **Task-PYW-10.1**: 创建 Celery 任务 `tasks.pre_annotate_image`。
        - **文件**: `worker/tasks.py`
        - **实现**: 定义一个消费 Redis 队列消息的 Celery task。
    - **Task-PYW-10.2**: 在任务中实现业务编排。
        - **实现**: 任务首先从对象存储下载图片文件。然后，构造 gRPC 请求，调用 AI 推理服务。
    - **Task-PYW-10.3**: 调用 AI 推理服务 (gRPC)。
        - **文件**: `worker/ai_client.py`
        - **实现**: 创建一个 gRPC 客户端，用于调用 `VisionComprehensionService` 的 `LocateObjects` 方法。
    - **Task-PYW-10.4**: 将 AI 返回的结果存入数据库。
        - **实现**: 任务接收到 gRPC 响应后，连接到 PostgreSQL 数据库，将 AI 生成的标注框作为 `is_prediction=true` 写入 `Annotation` 表。
- **AI 推理服务 (Python/gRPC)**
    - **Task-AI-10.1**: 实现 `VisionComprehensionService` gRPC 服务。
        - **文件**: `inference/services.py`
        - **实现**: 定义 `LocateObjects` 方法的实现。
    - **Task-AI-10.2**: 加载并封装 `Grounding DINO v2` 模型。
        - **文件**: `inference/models.py`
        - **实现**: 创建一个类来封装模型的加载和推理过程，接收图片和文本提示，返回检测到的物体边界框。

### 任务关联: US-11 (AI 合成数据)
- **前端 (Vue.js)**
    - **Task-FE-11.1**: 创建 `SyntheticDataView.vue` 视图。
        - **文件**: `src/views/SyntheticDataView.vue`
        - **实现**: 包含一个文本输入框用于填写场景描述，一个 "生成" 按钮，以及一个用于展示生成结果的区域。
    - **Task-FE-11.2**: 实现调用合成数据 API 的逻辑。
        - **实现**: 点击按钮后，调用后端 `POST /api/synthetic-data/generate` 接口。这是一个长轮询或WebSocket任务，需要处理等待状态。成功后，在界面上展示返回的图片和标注框。
- **后端 (C++)**
    - **Task-BE-11.1**: 创建 `SyntheticDataController` 并实现 `generateData` 方法。
        - **文件**: `src/controllers/SyntheticDataController.cpp`
        - **实现**: 这个方法不直接执行任务，而是像预标注一样，将一个 "合成数据" 任务（包含文本描述）推送到 Redis 队列。它需要返回一个任务ID，以便前端可以查询状态。
    - **Task-BE-11.2**: 暴露 `POST /api/synthetic-data/generate` 端点。
- **异步任务服务 (Python/Celery)**
    - **Task-PYW-11.1**: 创建 Celery 任务 `tasks.generate_synthetic_data`。
        - **文件**: `worker/tasks.py`
        - **实现**: 消费合成数据任务。调用 AI 推理服务的 `SyntheticDataService`。
    - **Task-PYW-11.2**: 将生成结果保存到对象存储和数据库。
        - **实现**: 任务接收到 gRPC 响应后，将新生成的图片存入 S3，并将图片元数据和标注数据写入 `Image` 和 `Annotation` 表。
- **AI 推理服务 (Python/gRPC)**
    - **Task-AI-11.1**: 实现 `SyntheticDataService` gRPC 服务。
        - **文件**: `inference/services.py`
        - **实现**: 定义 `GenerateImageFromPrompt` 方法的实现。
    - **Task-AI-11.2**: 加载并封装 `LayoutDiffusion-v2` 模型。
        - **文件**: `inference/models.py`
        - **实现**: 创建一个类来封装文生图+布局模型的推理，接收文本描述，返回生成的图片字节流和其中物体的边界框。
