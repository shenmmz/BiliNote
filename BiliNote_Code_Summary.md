# BiliNote 项目代码总结

## 1. 项目概述

BiliNote 是一个开源的 AI 视频笔记助手，支持通过哔哩哔哩、YouTube、抖音等视频链接，自动提取内容并生成结构清晰、重点明确的 Markdown 格式笔记。支持插入截图、原片跳转等功能。

**主要功能：**
- 支持多平台：Bilibili、YouTube、本地视频、抖音等
- 支持返回笔记格式选择和风格定制
- 支持多模态视频理解
- 本地模型音频转写（支持 Fast-Whisper）
- GPT 大模型总结视频内容
- 自动生成结构化 Markdown 笔记
- 可选插入截图和原片跳转链接
- 任务记录与历史回看

## 2. 目录结构

项目采用前后端分离架构，主要由前端 React 应用和后端 FastAPI 服务组成，并使用 Tauri 技术将应用打包成桌面应用。

```text
BiliNote/
├── BillNote_frontend/  # 前端 React 应用
│   ├── src/            # 前端源代码
│   ├── src-tauri/      # Tauri 配置和 Rust 代码
│   └── ...
├── backend/            # 后端 FastAPI 服务
│   ├── app/            # 应用核心代码
│   ├── data/           # 数据存储目录
│   └── note_results/   # 笔记结果存储
├── docker-compose.yml  # Docker 部署配置
└── nginx/              # Nginx 配置
```

### 2.1 前端目录结构

前端采用 React + TypeScript 开发，使用 Tailwind CSS 进行样式设计，通过 Tauri 技术支持桌面应用。

```text
BillNote_frontend/src/
├── App.tsx            # 应用主组件
├── components/        # 可复用组件
├── constant/          # 常量定义
├── layouts/           # 布局组件
├── pages/             # 页面组件
│   ├── HomePage/      # 首页
│   ├── NotePage/      # 笔记详情页
│   └── SettingPage/   # 设置页面
├── services/          # API 服务调用
├── store/             # 状态管理
└── utils/             # 工具函数
```

### 2.2 后端目录结构

后端使用 FastAPI 框架，采用模块化设计，包含下载器、转录器、GPT 处理等核心模块。

```text
backend/app/
├── __init__.py        # 应用初始化
├── core/              # 核心功能
├── db/                # 数据库操作
├── downloaders/       # 视频下载器
│   ├── base.py        # 下载器基类
│   ├── bilibili_downloader.py
│   ├── youtube_downloader.py
│   ├── douyin_downloader.py
│   └── local_downloader.py
├── gpt/               # GPT 相关功能
│   ├── base.py        # GPT 基类
│   ├── gpt_factory.py # GPT 工厂类
│   ├── prompt.py      # 提示词模板
│   └── openai_gpt.py  # OpenAI 实现
├── models/            # 数据模型
├── routers/           # API 路由
├── services/          # 业务逻辑
├── transcriber/       # 音频转录
│   ├── base.py        # 转录器基类
│   └── bcut.py        # 必剪转录器实现
└── utils/             # 工具函数
```

## 3. 系统架构与核心流程

BiliNote 采用模块化设计，各功能模块之间通过清晰的接口进行交互，主要数据流和处理流程如下：

```
┌─────────────┐    ┌─────────────┐    ┌─────────────┐    ┌─────────────┐
│  视频链接   │ -> │ 下载器模块  │ -> │ 转录器模块  │ -> │  GPT 总结   │ -> 结构化笔记
└─────────────┘    └─────────────┘    └─────────────┘    └─────────────┘
```

### 3.1 核心模块交互

**NoteGenerator 类**是整个系统的核心，负责协调各个模块完成笔记生成的完整流程：

1. **下载阶段**：根据视频平台选择对应下载器，下载视频或音频
2. **转录阶段**：将音频转换为文字
3. **总结阶段**：使用 GPT 模型对转录内容进行总结
4. **后处理阶段**：根据用户选择插入截图或视频链接
5. **存储阶段**：将结果保存到文件和数据库

## 4. 核心功能模块详解

### 4.1 下载器模块

下载器模块负责从不同平台下载视频或提取音频，采用工厂模式和策略模式实现多平台支持。

**主要实现：**
- `Downloader`：抽象基类，定义下载接口
- `BilibiliDownloader`、`YoutubeDownloader`、`DouyinDownloader`、`LocalDownloader`：特定平台的下载实现
- `SUPPORT_PLATFORM_MAP`：平台与下载器的映射关系

**示例代码：**
```python
# 下载器获取方法
def _get_downloader(self, platform: str) -> Downloader:
    """
    根据平台名称获取对应的下载器实例
    :param platform: 平台标识
    :return: 对应的 Downloader 子类实例
    """
    downloader_cls = SUPPORT_PLATFORM_MAP.get(platform)
    if not downloader_cls:
        raise NoteError("不支持的平台")
    return downloader_cls()
```

### 4.2 转录器模块

转录器模块负责将音频转换为文字，支持多种转录引擎，采用工厂模式实现。

**主要实现：**
- `Transcriber`：抽象基类，定义转录接口
- `BcutTranscriber`：使用 B 站必剪 API 的转录实现
- `get_transcriber()`：工厂函数，根据配置创建转录器实例

**示例代码：**
```python
# 初始化转录器
def _init_transcriber(self) -> Transcriber:
    """
    根据环境变量 TRANSCRIBER_TYPE 动态获取并实例化转写器
    """
    if self.transcriber_type not in _transcribers:
        raise Exception(f"不支持的转写器：{self.transcriber_type}")
    return get_transcriber(transcriber_type=self.transcriber_type)
```

### 4.3 GPT 笔记生成模块

GPT 模块负责将转录文本转换为结构化的 Markdown 笔记，支持多种 GPT 模型。

**主要实现：**
- `GPT`：抽象基类，定义总结接口
- `OpenAICompatibleProvider`：兼容 OpenAI API 的提供者
- `GPTFactory`：工厂类，根据配置创建 GPT 实例
- `prompt.py`：包含生成笔记的提示词模板

**示例代码：**
```python
# 获取 GPT 实例
def _get_gpt(self, model_name: Optional[str], provider_id: Optional[str]) -> GPT:
    """
    根据 provider_id 获取对应的 GPT 实例
    """
    provider = ProviderService.get_provider_by_id(provider_id)
    config = ModelConfig(
        api_key=provider["api_key"],
        base_url=provider["base_url"],
        model_name=model_name,
        provider=provider["type"],
        name=provider["name"],
    )
    return GPTFactory().from_config(config)
```

### 4.4 笔记生成主流程

`NoteGenerator.generate()` 方法实现了笔记生成的完整流程：

1. 解析视频链接并更新任务状态
2. 获取下载器和 GPT 实例
3. 下载音频/视频文件
4. 转录音频为文字
5. 使用 GPT 生成结构化 Markdown 笔记
6. 根据需要插入截图或视频链接
7. 保存结果到数据库和文件系统

**核心代码：**
```python
# 笔记生成主流程
def generate(self, video_url, platform, quality, task_id, model_name, provider_id, ...):
    # 1. 获取下载器与 GPT 实例
    downloader = self._get_downloader(platform)
    gpt = self._get_gpt(model_name, provider_id)

    # 2. 下载音频/视频
    audio_meta = self._download_media(downloader, video_url, quality, ...)

    # 3. 转写文字
    transcript = self._transcribe_audio(audio_meta.file_path, ...)

    # 4. GPT 总结
    markdown = self._summarize_text(audio_meta, transcript, gpt, ...)

    # 5. 截图 & 链接替换
    if _format:
        markdown = self._post_process_markdown(markdown, ...)

    # 6. 保存记录到数据库
    self._save_metadata(video_id=audio_meta.video_id, platform=platform, task_id=task_id)

    return NoteResult(markdown=markdown, transcript=transcript, audio_meta=audio_meta)
```

## 5. 前端核心功能

### 5.1 视频平台选择

前端支持多种视频平台，通过常量定义和组件实现平台选择功能。

```typescript
// 支持的视频平台定义
export const videoPlatforms = [
  { label: '哔哩哔哩', value: 'bilibili', logo: BiliBiliLogo },
  { label: 'YouTube', value: 'youtube', logo: YoutubeLogo },
  { label: '抖音', value: 'douyin', logo: DouyinLogo },
  { label: '快手', value: 'kuaishou', logo: KuaishouLogo },
  { label: '本地视频', value: 'local', logo: LocalLogo },
] as const;

// 笔记格式选项
export const noteFormats = [
  { label: '目录', value: 'toc' },
  { label: '原片跳转', value: 'link' },
  { label: '原片截图', value: 'screenshot' },
  { label: 'AI总结', value: 'summary' },
] as const;

// 笔记风格选项
export const noteStyles = [
  { label: '精简', value: 'minimal' },
  { label: '详细', value: 'detailed' },
  { label: '教程', value: 'tutorial' },
  // ... 更多风格
] as const;
```

### 5.2 API 服务调用

前端通过封装的 API 服务与后端进行交互：

```typescript
// 生成笔记的 API 调用
export const generateNote = async (data: {
  video_url: string
  platform: string
  quality: string
  model_name: string
  provider_id: string
  task_id?: string
  format: Array<string>
  style: string
  extras?: string
  video_understand?: boolean
  video_interval?: number
  grid_size: Array<number>
}) => {
  try {
    const response = await request.post('/generate_note', data)
    toast.success('笔记生成任务已提交！')
    return response
  } catch (e: any) {
    console.error('❌ 请求出错', e)
    throw e
  }
}

// 获取任务状态
export const get_task_status = async (task_id: string) => {
  try {
    return await request.get('/task_status/' + task_id)
  } catch (e) {
    console.error('❌ 请求出错', e)
    toast.error('笔记生成失败，请稍后重试')
    throw e
  }
}
```

## 6. API 接口设计

后端使用 FastAPI 框架提供 RESTful API 接口，主要包括笔记生成、任务状态查询、任务删除等功能。

### 6.1 笔记生成接口

```python
@router.post("/generate_note")
def generate_note(data: VideoRequest, background_tasks: BackgroundTasks):
    try:
        # 提取视频 ID 或创建任务 ID
        task_id = data.task_id or str(uuid.uuid4())
        
        # 使用后台任务异步处理笔记生成
        background_tasks.add_task(
            run_note_task, 
            task_id, 
            data.video_url, 
            data.platform, 
            data.quality, 
            # ... 其他参数
        )
        return R.success({"task_id": task_id})
    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))
```

### 6.2 任务状态查询

提供接口查询笔记生成任务的实时状态，包括解析中、下载中、转录中、总结中等阶段。

## 7. 技术栈

### 7.1 后端技术栈
- **FastAPI**：高性能异步 Web 框架
- **Python**：主要开发语言
- **yt-dlp**：视频下载工具
- **FFmpeg**：音视频处理
- **OpenAI API**：大模型服务（支持多种兼容接口）
- **SQLite**：轻量级数据库存储

### 7.2 前端技术栈
- **React**：前端 UI 框架
- **TypeScript**：类型安全的 JavaScript 超集
- **Tailwind CSS**：实用优先的 CSS 框架
- **Tauri**：跨平台桌面应用框架
- **Vite**：前端构建工具

### 7.3 部署技术栈
- **Docker**：容器化部署
- **Docker Compose**：多容器应用编排
- **Nginx**：反向代理服务器

## 8. 应用部署与配置

### 8.1 Docker 部署

项目提供完整的 Docker 部署配置，支持一键启动整个应用：

```bash
# 克隆仓库
git clone https://github.com/JefferyHcool/BiliNote.git
cd BiliNote
mv .env.example .env

# 启动 Docker 容器
docker compose up --build -d
```

### 8.2 手动部署

**后端部署：**
```bash
cd backend
pip install -r requirements.txt
python main.py
```

**前端部署：**
```bash
cd BillNote_frontend
pnpm install
pnpm build
# 或开发模式
pnpm dev
```

### 8.3 关键环境变量

项目的关键配置通过 `.env` 文件设置，主要包括：
- `TRANSCRIBER_TYPE`：转录器类型
- 各类 API 密钥和基础 URL
- 模型配置参数

## 9. 总结与亮点回顾

BiliNote 项目具有以下技术亮点：

1. **模块化设计**：采用清晰的模块化结构，各功能模块之间通过接口交互，易于扩展和维护
2. **工厂模式应用**：在下载器、转录器、GPT 模型等多处应用工厂模式，支持灵活切换不同实现
3. **异步处理**：利用 FastAPI 的异步特性，提高并发处理能力
4. **多平台支持**：通过统一的抽象接口支持多个视频平台
5. **多模态理解**：支持视频内容的多模态理解，包括音频转写和视频截图分析
6. **桌面化支持**：通过 Tauri 技术将 Web 应用打包为跨平台桌面应用

该项目将人工智能技术与实用工具完美结合，为用户提供了便捷的视频内容笔记生成解决方案，特别适合学习和知识管理场景。