# SQLBot 技术设计文档

> 版本：1.5.0  
> 最后更新：2026-02-03  
> 项目地址：https://github.com/dataease/SQLBot

---

## 目录

1. [项目概述](#1-项目概述)
2. [产品功能](#2-产品功能)
3. [系统架构](#3-系统架构)
4. [技术栈](#4-技术栈)
5. [后端架构设计](#5-后端架构设计)
6. [前端架构设计](#6-前端架构设计)
7. [核心算法：Text-to-SQL](#7-核心算法text-to-sql)
8. [数据模型设计](#8-数据模型设计)
9. [API 设计](#9-api-设计)
10. [安全设计](#10-安全设计)
11. [部署架构](#11-部署架构)
12. [扩展性设计](#12-扩展性设计)

---

## 1. 项目概述

### 1.1 项目简介

SQLBot 是一款基于大语言模型（LLM）和检索增强生成（RAG）技术的智能问数系统，由 DataEase 开源项目组出品。借助 SQLBot，用户可以通过自然语言进行对话式数据分析（ChatBI），快速获取所需的数据信息及可视化图表，并支持进一步开展智能分析。

### 1.2 核心价值

- **开箱即用**：仅需简单配置大模型与数据源，无需复杂开发，即可快速开启智能问数
- **安全可控**：提供工作空间级资源隔离机制，支持细粒度数据权限配置
- **易于集成**：支持 Web 嵌入、弹窗嵌入、MCP 调用等多种集成方式
- **越问越准**：支持自定义提示词、术语库配置，基于用户交互数据持续迭代优化

### 1.3 工作原理

```
用户自然语言提问
        ↓
   数据源选择（RAG）
        ↓
   表结构检索（RAG）
        ↓
   术语匹配（RAG）
        ↓
   SQL 生成（LLM）
        ↓
   SQL 执行与权限过滤
        ↓
   图表配置生成（LLM）
        ↓
   数据可视化展示
        ↓
   智能分析/预测（可选）
```

---

## 2. 产品功能

### 2.1 核心功能模块

#### 2.1.1 智能问数（Chat）

| 功能 | 描述 |
|------|------|
| 自然语言查询 | 用户通过自然语言描述数据需求，系统自动生成 SQL |
| 多轮对话 | 支持上下文理解，可在对话中追问或修改查询条件 |
| 流式响应 | 实时流式返回生成结果，提升用户体验 |
| 推荐问题 | 智能推荐用户可能感兴趣的相关问题 |
| 重新生成 | 对不满意的结果可一键重新生成 |

#### 2.1.2 数据可视化（Chart）

| 图表类型 | 说明 |
|----------|------|
| 表格（Table） | 原始数据展示 |
| 柱状图（Column） | 分类对比 |
| 条形图（Bar） | 横向分类对比 |
| 折线图（Line） | 趋势分析 |
| 饼图（Pie） | 占比分析 |

#### 2.1.3 智能分析（Analysis）

- 基于查询结果进行智能数据分析
- 结合术语库提供领域知识增强
- 支持自定义分析要求

#### 2.1.4 数据预测（Predict）

- 基于历史数据进行趋势预测
- 输出与原数据格式一致的预测结果
- 支持至少 2 个周期的预测

#### 2.1.5 仪表板（Dashboard）

- 可视化仪表板编辑器
- 支持拖拽布局
- 多图表组合展示
- 数据源绑定与刷新

### 2.2 数据管理功能

#### 2.2.1 数据源管理

| 数据源类型 | 支持状态 |
|------------|----------|
| PostgreSQL | ✅ |
| MySQL | ✅ |
| Oracle | ✅ |
| Microsoft SQL Server | ✅ |
| ClickHouse | ✅ |
| AWS Redshift | ✅ |
| Elasticsearch | ✅ |
| 达梦（DM） | ✅ |
| Excel 文件 | ✅ |

#### 2.2.2 元数据管理

- 自动同步表结构和字段元数据
- 字段注释和示例值维护
- 表关系配置
- 推荐问题配置

### 2.3 知识增强功能

#### 2.3.1 术语库（Terminology）

- 业务术语定义与同义词配置
- 术语描述和计算公式
- 数据源特定术语
- Embedding 向量检索

#### 2.3.2 训练数据（Data Training）

- SQL 示例维护
- 问答对配置
- 模型校准逻辑

#### 2.3.3 自定义提示词（Custom Prompt）

- 自定义 SQL 生成规则
- 自定义分析要求
- 业务背景信息补充

### 2.4 系统管理功能

#### 2.4.1 用户与权限

- 用户管理（创建、编辑、删除）
- 角色权限（管理员、空间管理员、普通用户）
- 行级权限控制
- 字段权限控制

#### 2.4.2 工作空间

- 多租户资源隔离
- 工作空间级别的数据源管理
- 成员管理与权限分配

#### 2.4.3 AI 模型配置

- 多模型支持（OpenAI、Azure OpenAI、通义千问等）
- API Key 加密存储
- 默认模型设置
- 参数配置（温度、最大 Token 等）

#### 2.4.4 集成与嵌入

- Web 嵌入（iframe）
- 弹窗嵌入
- MCP（Model Context Protocol）调用
- API Key 认证
- 外观自定义

#### 2.4.5 认证集成

- LDAP
- OAuth2
- OIDC
- SAML2
- CAS

#### 2.4.6 审计日志

- 操作日志记录
- Token 使用统计
- 系统日志查询

---

## 3. 系统架构

### 3.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              客户端层                                    │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │   Web UI    │  │  嵌入页面   │  │  MCP 客户端  │  │  API 客户端  │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                              网关层                                      │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────────────────────────────────────────┐    │
│  │                    Nginx / 反向代理                              │    │
│  └─────────────────────────────────────────────────────────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                              服务层                                      │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────────────────────┐  ┌─────────────────────────────┐      │
│  │     主服务 (Port: 8000)     │  │    MCP 服务 (Port: 8001)     │      │
│  │         FastAPI             │  │        FastAPI-MCP           │      │
│  └─────────────────────────────┘  └─────────────────────────────┘      │
│                                                                         │
│  ┌─────────────────────────────┐  ┌─────────────────────────────┐      │
│  │     G2-SSR (Port: 3000)     │  │    Embedding Model Service   │      │
│  │        Node.js/PM2          │  │     sentence-transformers    │      │
│  └─────────────────────────────┘  └─────────────────────────────┘      │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                    ┌───────────────┼───────────────┐
                    ▼               ▼               ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                              数据层                                      │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │ PostgreSQL  │  │   Redis     │  │  外部数据源  │  │  文件存储   │    │
│  │  (pgvector) │  │   (缓存)    │  │ MySQL/Oracle│  │  Excel/图片 │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                              外部服务                                    │
├─────────────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐    │
│  │   OpenAI    │  │ Azure OpenAI│  │  通义千问   │  │  其他 LLM   │    │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘    │
└─────────────────────────────────────────────────────────────────────────┘
```

### 3.2 服务组件说明

| 组件 | 端口 | 技术栈 | 职责 |
|------|------|--------|------|
| 主服务 | 8000 | FastAPI + Uvicorn | 核心业务逻辑、REST API |
| MCP 服务 | 8001 | FastAPI-MCP | Model Context Protocol 支持 |
| G2-SSR | 3000 | Node.js + PM2 | 图表服务端渲染 |
| PostgreSQL | 5432 | PostgreSQL 17 + pgvector | 主数据库、向量存储 |
| Redis | 6379 | Redis 6+ | 缓存服务（可选） |

### 3.3 模块依赖关系

```
main.py (应用入口)
├── apps/api.py (路由聚合)
│   ├── apps/chat/ (核心对话模块)
│   │   ├── 依赖: template, datasource, ai_model
│   │   └── 提供: 对话管理、SQL生成、图表生成、分析预测
│   │
│   ├── apps/datasource/ (数据源模块)
│   │   ├── 依赖: db, embedding
│   │   └── 提供: 数据源管理、元数据同步、权限控制
│   │
│   ├── apps/template/ (模板模块)
│   │   ├── 依赖: 无
│   │   └── 提供: Prompt 模板、SQL 生成规则
│   │
│   ├── apps/terminology/ (术语模块)
│   │   ├── 依赖: embedding
│   │   └── 提供: 术语管理、向量检索
│   │
│   ├── apps/system/ (系统模块)
│   │   ├── 依赖: db
│   │   └── 提供: 用户、权限、模型配置
│   │
│   └── apps/dashboard/ (仪表板模块)
│       ├── 依赖: chat, datasource
│       └── 提供: 仪表板管理、数据查询
│
├── common/core/ (核心基础设施)
│   ├── config.py (配置管理)
│   ├── db.py (数据库连接)
│   ├── deps.py (依赖注入)
│   └── models.py (基础模型)
│
└── apps/ai_model/ (AI 模型抽象层)
    ├── model_factory.py (LLM 工厂)
    └── embedding.py (Embedding 模型)
```

---

## 4. 技术栈

### 4.1 后端技术栈

| 分类 | 技术 | 版本 | 说明 |
|------|------|------|------|
| 运行时 | Python | 3.11 | 主开发语言 |
| Web 框架 | FastAPI | 0.115.12+ | 高性能异步 Web 框架 |
| ORM | SQLModel | 0.0.21+ | Pydantic + SQLAlchemy |
| 数据库 | PostgreSQL | 17+ | 主数据库 |
| 向量扩展 | pgvector | 0.4.1+ | 向量存储与检索 |
| 缓存 | Redis | 6+ | 缓存服务（可选） |
| AI 框架 | LangChain | 0.3+ | LLM 应用开发框架 |
| 图框架 | LangGraph | 0.3+ | 图结构工作流 |
| Embedding | sentence-transformers | 4.0.2+ | 向量模型 |
| 包管理 | uv | - | 现代 Python 包管理 |
| 数据库迁移 | Alembic | 1.12.1+ | 数据库版本管理 |
| 异步HTTP | httpx | 0.25.1+ | 异步 HTTP 客户端 |
| 数据处理 | pandas | 2.2.3+ | 数据分析库 |
| SQL 解析 | sqlparse, sqlglot | - | SQL 解析与转换 |

### 4.2 前端技术栈

| 分类 | 技术 | 版本 | 说明 |
|------|------|------|------|
| 框架 | Vue.js | 3.5.13 | 渐进式 JavaScript 框架 |
| 语言 | TypeScript | 5.7.2 | 类型安全 |
| 构建工具 | Vite | 6.3.1 | 现代前端构建工具 |
| UI 框架 | Element Plus | 2.10.1+ | Vue 3 组件库 |
| 状态管理 | Pinia | 3.0.2 | Vue 3 状态管理 |
| 路由 | Vue Router | 4.5.0 | 路由管理 |
| 国际化 | Vue I18n | 9.14.4 | 多语言支持 |
| 图表库 | @antv/g2 | 5.3.3 | 数据可视化 |
| 表格 | @antv/s2 | 2.4.3 | 多维表格 |
| 图编辑 | @antv/x6 | 3.1.3 | 图编辑引擎 |
| HTTP | Axios | 1.8.4 | HTTP 客户端 |
| 富文本 | TinyMCE | 7.9.1 | 富文本编辑器 |
| Markdown | markdown-it | 14.1.0 | Markdown 解析 |
| 代码高亮 | highlight.js | 11.11.1 | 语法高亮 |

### 4.3 部署技术栈

| 分类 | 技术 | 说明 |
|------|------|------|
| 容器化 | Docker | 容器运行时 |
| 编排 | Docker Compose | 服务编排 |
| 进程管理 | PM2 | Node.js 进程管理 |
| ASGI 服务器 | Uvicorn | 高性能 ASGI 服务器 |
| 镜像仓库 | 阿里云 ACR / Docker Hub | 镜像存储 |

---

## 5. 后端架构设计

### 5.1 目录结构

```
backend/
├── alembic/                    # 数据库迁移
│   └── versions/               # 迁移版本文件
├── apps/                       # 应用模块
│   ├── ai_model/               # AI 模型抽象
│   │   ├── model_factory.py    # LLM 工厂
│   │   ├── embedding.py        # Embedding 模型
│   │   └── openai/             # OpenAI 实现
│   ├── chat/                   # 对话模块
│   │   ├── api/                # API 接口
│   │   ├── curd/               # CRUD 操作
│   │   ├── models/             # 数据模型
│   │   └── task/               # 任务处理
│   ├── dashboard/              # 仪表板模块
│   ├── data_training/          # 训练数据模块
│   ├── datasource/             # 数据源模块
│   │   ├── api/                # API 接口
│   │   ├── curd/               # CRUD 操作
│   │   ├── embedding/          # 向量化处理
│   │   └── models/             # 数据模型
│   ├── db/                     # 数据库工具
│   ├── mcp/                    # MCP 协议
│   ├── settings/               # 设置模块
│   ├── swagger/                # API 文档
│   ├── system/                 # 系统管理
│   │   ├── api/                # API 接口
│   │   ├── crud/               # CRUD 操作
│   │   ├── middleware/         # 中间件
│   │   ├── models/             # 数据模型
│   │   └── schemas/            # 数据结构
│   ├── template/               # 模板引擎
│   │   ├── filter/             # 权限过滤
│   │   ├── generate_analysis/  # 分析生成
│   │   ├── generate_chart/     # 图表生成
│   │   ├── generate_dynamic/   # 动态 SQL
│   │   ├── generate_guess_question/ # 问题推荐
│   │   ├── generate_predict/   # 预测生成
│   │   ├── generate_sql/       # SQL 生成
│   │   └── select_datasource/  # 数据源选择
│   └── terminology/            # 术语模块
├── common/                     # 公共模块
│   ├── core/                   # 核心组件
│   │   ├── config.py           # 配置管理
│   │   ├── db.py               # 数据库连接
│   │   ├── deps.py             # 依赖注入
│   │   └── models.py           # 基础模型
│   └── utils/                  # 工具函数
├── locales/                    # 国际化
├── templates/                  # Prompt 模板
│   ├── template.yaml           # 主模板
│   └── sql_examples/           # 数据库特定模板
├── scripts/                    # 脚本
├── main.py                     # 应用入口
├── pyproject.toml              # 项目配置
└── alembic.ini                 # 迁移配置
```

### 5.2 分层架构

```
┌─────────────────────────────────────────────────────────────────┐
│                          表现层 (Presentation)                   │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │  FastAPI Router / Middleware / Exception Handler            ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
                                ↓
┌─────────────────────────────────────────────────────────────────┐
│                          业务层 (Business)                       │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │  CRUD Services / Task Processors / Template Generators      ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
                                ↓
┌─────────────────────────────────────────────────────────────────┐
│                          AI 服务层 (AI Service)                  │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │  LLM Factory / Embedding Model / RAG Pipeline               ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
                                ↓
┌─────────────────────────────────────────────────────────────────┐
│                          数据层 (Data Access)                    │
│  ┌─────────────────────────────────────────────────────────────┐│
│  │  SQLModel / SQLAlchemy / Database Drivers                   ││
│  └─────────────────────────────────────────────────────────────┘│
└─────────────────────────────────────────────────────────────────┘
```

### 5.3 核心组件设计

#### 5.3.1 LLM 工厂模式

```python
# apps/ai_model/model_factory.py

class LLMFactory:
    """LLM 模型工厂 - 统一创建和管理 LLM 实例"""
    
    _registry = {
        'openai': OpenAILLM,
        'azure': OpenAIAzureLLM,
        'vllm': OpenAIvLLM,
    }
    
    @classmethod
    @lru_cache(maxsize=32)  # 实例缓存
    def create_llm(cls, config: LLMConfig) -> BaseChatModel:
        """根据配置创建 LLM 实例"""
        llm_class = cls._registry.get(config.type)
        return llm_class(
            api_key=decrypt(config.api_key),
            base_url=config.api_domain,
            model=config.model,
            temperature=config.temperature,
            max_tokens=config.max_tokens,
        )
```

#### 5.3.2 Embedding 模型管理

```python
# apps/ai_model/embedding.py

class EmbeddingModelCache:
    """Embedding 模型缓存 - 单例模式"""
    
    _instance = None
    _lock = threading.Lock()
    
    @classmethod
    def get_model(cls) -> HuggingFaceEmbeddings:
        with cls._lock:
            if cls._instance is None:
                cls._instance = HuggingFaceEmbeddings(
                    model_name="shibing624/text2vec-base-chinese",
                    model_kwargs={'device': settings.EMBEDDING_DEVICE},
                )
            return cls._instance
```

#### 5.3.3 数据库连接管理

```python
# common/core/db.py

class DatabaseManager:
    """数据库连接管理"""
    
    engine = create_engine(
        settings.DATABASE_URL,
        pool_size=20,
        max_overflow=30,
        pool_pre_ping=True,
    )
    
    @contextmanager
    def get_session(self):
        """获取数据库会话"""
        session = Session(self.engine)
        try:
            yield session
            session.commit()
        except Exception:
            session.rollback()
            raise
        finally:
            session.close()
```

### 5.4 中间件设计

| 中间件 | 职责 |
|--------|------|
| CORS Middleware | 跨域资源共享控制 |
| Token Middleware | JWT Token 验证 |
| Response Middleware | 响应格式统一处理 |
| RequestContext Middleware | 请求上下文管理 |

### 5.5 依赖注入

```python
# common/core/deps.py

async def get_current_user(
    token: str = Depends(oauth2_scheme),
    db: Session = Depends(get_db),
) -> User:
    """获取当前用户"""
    payload = jwt.decode(token, settings.SECRET_KEY)
    user = db.get(User, payload['sub'])
    if not user:
        raise HTTPException(status_code=401)
    return user

async def check_permission(
    permission: SqlbotPermission,
    user: User = Depends(get_current_user),
) -> bool:
    """权限检查"""
    # 权限验证逻辑
    pass
```

---

## 6. 前端架构设计

### 6.1 目录结构

```
frontend/src/
├── api/                    # API 接口定义
│   ├── assistant.ts        # 助手 API
│   ├── chat.ts             # 对话 API
│   ├── datasource.ts       # 数据源 API
│   ├── dashboard.ts        # 仪表板 API
│   └── ...
├── assets/                 # 静态资源
│   ├── svg/                # SVG 图标
│   ├── img/                # 图片资源
│   └── ...
├── components/             # 公共组件
│   ├── layout/             # 布局组件
│   │   ├── LayoutDsl.vue   # 主布局
│   │   ├── Menu.vue        # 菜单
│   │   └── ...
│   └── ...
├── entity/                 # 类型定义
├── i18n/                   # 国际化
│   ├── zh-CN.json          # 中文
│   ├── en.json             # 英文
│   └── ko-KR.json          # 韩文
├── router/                 # 路由配置
│   ├── index.ts            # 主路由
│   ├── dynamic.ts          # 动态路由
│   └── watch.ts            # 路由守卫
├── stores/                 # Pinia 状态管理
│   ├── user.ts             # 用户状态
│   ├── chatConfig.ts       # 聊天配置
│   ├── dashboard/          # 仪表板状态
│   └── ...
├── utils/                  # 工具函数
│   ├── request.ts          # HTTP 请求封装
│   ├── useCache.ts         # 缓存工具
│   └── ...
├── views/                  # 页面视图
│   ├── chat/               # 聊天页面
│   ├── dashboard/          # 仪表板页面
│   ├── ds/                 # 数据源页面
│   ├── system/             # 系统管理页面
│   └── ...
├── App.vue                 # 根组件
└── main.ts                 # 入口文件
```

### 6.2 状态管理设计

```typescript
// stores/user.ts
export const useUserStore = defineStore('user', {
  state: () => ({
    token: '',
    uid: '',
    account: '',
    name: '',
    oid: '',
    isAdmin: false,
    isSpaceAdmin: false,
    language: 'zh-CN',
  }),
  
  actions: {
    async login(credentials: LoginForm) {
      const { token, user } = await loginApi(credentials)
      this.setToken(token)
      this.setUserInfo(user)
    },
    
    async logout() {
      await logoutApi()
      this.$reset()
    },
  },
})
```

### 6.3 HTTP 请求封装

```typescript
// utils/request.ts
class HttpService {
  private instance: AxiosInstance
  
  constructor() {
    this.instance = axios.create({
      baseURL: '/api/v1',
      timeout: 30000,
      transformResponse: [(data) => {
        // 处理大数字
        return JSONBigInt.parse(data)
      }],
    })
    
    this.setupInterceptors()
  }
  
  private setupInterceptors() {
    // 请求拦截器
    this.instance.interceptors.request.use((config) => {
      config.headers['X-SQLBOT-TOKEN'] = getToken()
      config.headers['Accept-Language'] = getLanguage()
      return config
    })
    
    // 响应拦截器
    this.instance.interceptors.response.use(
      (response) => response.data,
      (error) => {
        if (error.response?.status === 401) {
          router.push('/login')
        }
        return Promise.reject(error)
      }
    )
  }
  
  // 流式请求（SSE）
  async fetchStream(url: string, data: any, controller?: AbortController) {
    const response = await fetch(url, {
      method: 'POST',
      body: JSON.stringify(data),
      signal: controller?.signal,
    })
    return response.body?.getReader()
  }
}
```

### 6.4 路由设计

```typescript
// router/index.ts
const routes: RouteRecordRaw[] = [
  {
    path: '/login',
    component: () => import('@/views/login/index.vue'),
  },
  {
    path: '/',
    component: LayoutDsl,
    children: [
      {
        path: 'chat',
        component: () => import('@/views/chat/index.vue'),
      },
      {
        path: 'dashboard',
        component: () => import('@/views/dashboard/index.vue'),
      },
      // 系统管理路由
      {
        path: 'system',
        meta: { requiresAdmin: true },
        children: [
          { path: 'user', component: () => import('@/views/system/user/index.vue') },
          { path: 'workspace', component: () => import('@/views/system/workspace/index.vue') },
          // ...
        ],
      },
    ],
  },
]

// 路由守卫
router.beforeEach(async (to, from, next) => {
  const userStore = useUserStore()
  
  // 白名单检查
  if (whiteList.includes(to.path)) {
    return next()
  }
  
  // Token 检查
  if (!userStore.token) {
    return next('/login')
  }
  
  // 权限检查
  if (to.meta.requiresAdmin && !userStore.isAdmin) {
    return next('/401')
  }
  
  next()
})
```

### 6.5 组件设计模式

```vue
<!-- 使用 Composition API + script setup -->
<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { useUserStore } from '@/stores/user'
import { chatApi } from '@/api/chat'

// Props 定义
const props = defineProps<{
  chatId: string
}>()

// Emits 定义
const emit = defineEmits<{
  (e: 'update', data: ChatRecord): void
}>()

// 状态管理
const userStore = useUserStore()

// 响应式数据
const loading = ref(false)
const messages = ref<Message[]>([])

// 计算属性
const isAdmin = computed(() => userStore.isAdmin)

// 生命周期
onMounted(async () => {
  await fetchMessages()
})

// 方法
async function fetchMessages() {
  loading.value = true
  try {
    messages.value = await chatApi.getMessages(props.chatId)
  } finally {
    loading.value = false
  }
}
</script>
```

---

## 7. 核心算法：Text-to-SQL

### 7.1 整体流程

```
┌────────────────────────────────────────────────────────────────────────┐
│                        Text-to-SQL 处理流程                             │
└────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  1. 数据源选择 (select_datasource)                                      │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  • 检查是否指定数据源                                              │  │
│  │  • 如未指定，使用 RAG 检索相关数据源                                │  │
│  │  • 使用 LLM 选择最匹配的数据源                                     │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  2. 表结构检索 (table_embedding)                                        │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  • 获取数据源的所有表结构                                          │  │
│  │  • 计算用户问题的 Embedding                                        │  │
│  │  • 余弦相似度匹配相关表                                            │  │
│  │  • 返回 Top-K 相关表结构                                          │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  3. 术语检索 (terminology_embedding)                                    │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  • 关键词匹配：ILIKE '%word%'                                      │  │
│  │  • Embedding 相似度检索                                            │  │
│  │  • 返回相关术语及其描述/计算公式                                    │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  4. SQL 生成 (generate_sql)                                            │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  • 构建 System Prompt（规则 + 表结构 + 术语 + 示例）                 │  │
│  │  • 构建 User Prompt（问题 + 上下文）                               │  │
│  │  • 调用 LLM 流式生成                                              │  │
│  │  • 解析 JSON 结果                                                 │  │
│  │  • 验证 SQL 语法                                                  │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  5. 权限过滤 (generate_filter)                                         │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  • 获取用户权限规则                                               │  │
│  │  • 使用 LLM 将权限条件注入 SQL                                    │  │
│  │  • 生成带 WHERE 条件的 SQL                                        │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  6. SQL 执行与结果处理                                                  │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  • 连接目标数据源                                                 │  │
│  │  • 执行 SQL 查询                                                  │  │
│  │  • 处理查询结果                                                   │  │
│  │  • 错误处理与重试                                                 │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌────────────────────────────────────────────────────────────────────────┐
│  7. 图表配置生成 (generate_chart)                                       │
│  ┌──────────────────────────────────────────────────────────────────┐  │
│  │  • 根据 SQL 和结果分析字段类型                                     │  │
│  │  • 确定图表类型（table/column/bar/line/pie）                       │  │
│  │  • 生成图表配置 JSON                                              │  │
│  │  • 配置坐标轴、系列、标题                                          │  │
│  └──────────────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────────────┘
```

### 7.2 Prompt 设计

#### 7.2.1 SQL 生成 System Prompt 结构

```yaml
<Instruction>
  角色定义：SQLBOT 智能问数小助手
  任务说明：根据表结构和用户问题生成 SQL
</Instruction>

<Rules>
  规则1：语言要求（使用指定语言回答）
  规则2：只生成查询 SQL，禁止增删改
  规则3：不编造表结构外的内容
  规则4：SQL 必须符合数据库引擎规范
  规则5：JSON 格式返回
  规则6：图表类型选择原则
  规则7：多表查询字段限定
  规则8：数据量限制策略（默认 1000 条）
  规则9：时间格式化规则
  ...
</Rules>

<SQL-Generation-Process>
  步骤1：分析用户问题
  步骤2：生成基础 SQL
  步骤3：验证表名和字段名
  步骤4：应用数据量限制
  步骤5：应用其他规则
  步骤6：验证 SQL 语法
  步骤7：确定图表类型
  步骤8：生成对话标题
  步骤9：返回 JSON 结果
</SQL-Generation-Process>

<Info>
  <db-engine>PostgreSQL 17</db-engine>
  <m-schema>
    # Table: schema.table_name, 表注释
    [
    (field1:type1, 字段注释1),
    (field2:type2, 字段注释2),
    ]
    【Foreign keys】
    table1.field1=table2.field2
  </m-schema>
  <terminologies>
    <terminology>
      <words><word>术语1</word><word>同义词1</word></words>
      <description>术语描述或计算公式</description>
    </terminology>
  </terminologies>
  <sql-examples>
    <example>
      <question>问题示例</question>
      <suggestion-answer>SQL 示例</suggestion-answer>
    </example>
  </sql-examples>
</Info>

<Other-Infos>
  自定义提示词内容
</Other-Infos>
```

#### 7.2.2 数据库特定规则

| 数据库 | 引号规则 | LIMIT 规则 | 其他规则 |
|--------|----------|------------|----------|
| PostgreSQL | 双引号 `"field"` | `LIMIT n` | 表名需加 schema |
| MySQL | 反引号 `` `field` `` | `LIMIT n` | - |
| Oracle | 双引号 `"field"` | `FETCH FIRST n ROWS ONLY` | ROWNUM |
| SQL Server | 方括号 `[field]` | `TOP n` | - |
| ClickHouse | 双引号 `"field"` | `LIMIT n` | - |

### 7.3 RAG 技术应用

#### 7.3.1 表结构向量化

```python
def calc_table_embedding(tables: list[dict], question: str) -> list[dict]:
    """计算表结构与问题的相似度"""
    
    model = EmbeddingModelCache.get_model()
    
    # 获取预计算的表结构 embedding
    table_embeddings = [t.get('embedding') for t in tables]
    
    # 计算问题 embedding
    question_embedding = model.embed_query(question)
    
    # 计算余弦相似度
    for table in tables:
        table['cosine_similarity'] = cosine_similarity(
            question_embedding, 
            table['embedding']
        )
    
    # 按相似度排序，返回 Top-K
    tables.sort(key=lambda x: x['cosine_similarity'], reverse=True)
    return tables[:settings.TABLE_EMBEDDING_COUNT]
```

#### 7.3.2 术语向量化检索

```python
def search_terminology(question: str, ds_id: int) -> list[Terminology]:
    """检索相关术语"""
    
    model = EmbeddingModelCache.get_model()
    question_embedding = model.embed_query(question)
    
    # SQL 查询（使用 pgvector）
    query = """
        SELECT *, (1 - (embedding <=> :embedding)) AS similarity
        FROM terminology
        WHERE similarity > :threshold
          AND (specific_ds = false OR :ds_id = ANY(datasource_ids))
        ORDER BY similarity DESC
        LIMIT :top_count
    """
    
    return db.execute(query, {
        'embedding': question_embedding,
        'threshold': settings.TERMINOLOGY_SIMILARITY_THRESHOLD,
        'ds_id': ds_id,
        'top_count': settings.TERMINOLOGY_TOP_COUNT,
    })
```

### 7.4 图表配置决策逻辑

```
┌─────────────────────────────────────────────────────────────────┐
│                      图表类型决策流程                            │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
                   ┌─────────────────────┐
                   │  分析 SQL 查询字段   │
                   └─────────────────────┘
                              │
              ┌───────────────┼───────────────┐
              ▼               ▼               ▼
        ┌──────────┐   ┌──────────┐   ┌──────────┐
        │ 维度字段 │   │ 指标字段 │   │ 分类字段 │
        │ (X轴)   │   │ (Y轴)    │   │ (Series) │
        └──────────┘   └──────────┘   └──────────┘
                              │
                              ▼
                   ┌─────────────────────┐
                   │  存在分类字段？      │
                   └─────────────────────┘
                              │
              ┌───────YES─────┴─────NO─────┐
              ▼                             ▼
     ┌─────────────────┐         ┌─────────────────────┐
     │ 使用 series 配置│         │  存在多个指标字段？  │
     │ Y轴只能有1个    │         └─────────────────────┘
     └─────────────────┘                    │
                                ┌───YES─────┴─────NO───┐
                                ▼                       ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │ 使用 multi-quota│    │ 直接配置 Y 轴   │
                       │ 配置            │    │ 无 series       │
                       └─────────────────┘    └─────────────────┘
```

---

## 8. 数据模型设计

### 8.1 ER 图

```
┌─────────────────┐       ┌─────────────────┐       ┌─────────────────┐
│   Workspace     │       │      User       │       │   AiModelDetail │
├─────────────────┤       ├─────────────────┤       ├─────────────────┤
│ id (PK)         │       │ id (PK)         │       │ id (PK)         │
│ name            │       │ account         │       │ name            │
│ description     │       │ password        │       │ type            │
│ create_time     │       │ name            │       │ api_key (加密)  │
│ update_time     │       │ role            │       │ api_domain      │
└────────┬────────┘       │ default_oid     │       │ model           │
         │                │ language        │       │ is_default      │
         │                └────────┬────────┘       └─────────────────┘
         │                         │
         └─────────────────────────┼─────────────────────────┐
                                   │                         │
                          ┌────────▼────────┐       ┌────────▼────────┐
                          │  CoreDatasource │       │    Assistant    │
                          ├─────────────────┤       ├─────────────────┤
                          │ id (PK)         │       │ id (PK)         │
                          │ oid (FK)        │◄──────│ oid (FK)        │
                          │ name            │       │ name            │
                          │ type            │       │ ds_id (FK)      │
                          │ configuration   │       │ model_id (FK)   │
                          │ description     │       │ type            │
                          └────────┬────────┘       │ enable          │
                                   │                └─────────────────┘
                  ┌────────────────┼────────────────┐
                  │                │                │
         ┌────────▼────────┐ ┌─────▼─────┐ ┌────────▼────────┐
         │   CoreTable     │ │ CoreField │ │   Terminology   │
         ├─────────────────┤ ├───────────┤ ├─────────────────┤
         │ id (PK)         │ │ id (PK)   │ │ id (PK)         │
         │ ds_id (FK)      │ │ table_id  │ │ oid (FK)        │
         │ table_name      │ │ field_name│ │ word            │
         │ table_comment   │ │ field_type│ │ words (同义词)  │
         │ schema_table    │ │ comment   │ │ description     │
         │ embedding       │ │ sort      │ │ embedding       │
         └─────────────────┘ └───────────┘ └─────────────────┘
                                   │
                          ┌────────▼────────┐
                          │      Chat       │
                          ├─────────────────┤
                          │ id (PK)         │
                          │ oid (FK)        │
                          │ user_id (FK)    │
                          │ ds_id (FK)      │
                          │ brief           │
                          │ create_time     │
                          └────────┬────────┘
                                   │
                          ┌────────▼────────┐
                          │   ChatRecord    │
                          ├─────────────────┤
                          │ id (PK)         │
                          │ chat_id (FK)    │
                          │ question        │
                          │ sql             │
                          │ data (JSONB)    │
                          │ chart (JSONB)   │
                          │ analysis        │
                          │ predict (JSONB) │
                          │ create_time     │
                          └────────┬────────┘
                                   │
                          ┌────────▼────────┐
                          │    ChatLog      │
                          ├─────────────────┤
                          │ id (PK)         │
                          │ record_id (FK)  │
                          │ step            │
                          │ llm_request     │
                          │ llm_response    │
                          │ token_count     │
                          │ duration        │
                          └─────────────────┘
```

### 8.2 核心表结构

#### 8.2.1 用户相关

```sql
-- 用户表
CREATE TABLE per_user (
    id BIGINT PRIMARY KEY,           -- 雪花ID
    account VARCHAR(255) NOT NULL,   -- 账号
    password VARCHAR(255) NOT NULL,  -- 密码（加密）
    name VARCHAR(255),               -- 姓名
    email VARCHAR(255),              -- 邮箱
    phone VARCHAR(50),               -- 电话
    role SMALLINT DEFAULT 0,         -- 角色：0=普通，1=管理员
    default_oid BIGINT,              -- 默认工作空间
    language VARCHAR(20) DEFAULT 'zh-CN',
    enable BOOLEAN DEFAULT TRUE,
    create_time TIMESTAMP,
    update_time TIMESTAMP
);

-- 工作空间表
CREATE TABLE workspace (
    id BIGINT PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    create_time TIMESTAMP,
    update_time TIMESTAMP
);

-- 用户-工作空间关联表
CREATE TABLE user_workspace (
    id BIGINT PRIMARY KEY,
    user_id BIGINT REFERENCES per_user(id),
    workspace_id BIGINT REFERENCES workspace(id),
    role SMALLINT DEFAULT 0,         -- 0=成员，1=管理员
    UNIQUE(user_id, workspace_id)
);
```

#### 8.2.2 数据源相关

```sql
-- 数据源表
CREATE TABLE core_datasource (
    id BIGINT PRIMARY KEY,
    oid BIGINT REFERENCES workspace(id),
    name VARCHAR(255) NOT NULL,
    type VARCHAR(50) NOT NULL,       -- mysql/postgresql/oracle...
    configuration JSONB NOT NULL,    -- 连接配置（加密）
    description TEXT,
    status SMALLINT DEFAULT 1,
    create_time TIMESTAMP,
    update_time TIMESTAMP
);

-- 数据表元数据
CREATE TABLE core_table (
    id BIGINT PRIMARY KEY,
    ds_id BIGINT REFERENCES core_datasource(id),
    table_name VARCHAR(255) NOT NULL,
    table_comment TEXT,
    schema_name VARCHAR(255),
    schema_table TEXT,               -- M-Schema 格式
    embedding TEXT,                  -- 向量（JSON 数组）
    sort INTEGER DEFAULT 0,
    UNIQUE(ds_id, schema_name, table_name)
);

-- 字段元数据
CREATE TABLE core_field (
    id BIGINT PRIMARY KEY,
    table_id BIGINT REFERENCES core_table(id),
    field_name VARCHAR(255) NOT NULL,
    field_type VARCHAR(100),
    field_comment TEXT,
    examples TEXT,                   -- 示例值
    sort INTEGER DEFAULT 0,
    UNIQUE(table_id, field_name)
);
```

#### 8.2.3 对话相关

```sql
-- 对话表
CREATE TABLE chat (
    id BIGINT PRIMARY KEY,
    oid BIGINT REFERENCES workspace(id),
    user_id BIGINT REFERENCES per_user(id),
    ds_id BIGINT REFERENCES core_datasource(id),
    assistant_id BIGINT,
    brief VARCHAR(255),              -- 对话标题
    origin SMALLINT DEFAULT 0,       -- 来源：0=Web，1=嵌入...
    create_time TIMESTAMP,
    update_time TIMESTAMP
);

-- 对话记录表
CREATE TABLE chat_record (
    id BIGINT PRIMARY KEY,
    chat_id BIGINT REFERENCES chat(id),
    question TEXT NOT NULL,          -- 用户问题
    sql TEXT,                        -- 生成的 SQL
    data JSONB,                      -- 查询结果
    chart JSONB,                     -- 图表配置
    analysis TEXT,                   -- 分析结果
    predict JSONB,                   -- 预测结果
    error_message TEXT,              -- 错误信息
    status SMALLINT DEFAULT 0,       -- 0=成功，1=失败
    create_time TIMESTAMP
);

-- 对话日志表（LLM 调用详情）
CREATE TABLE chat_log (
    id BIGINT PRIMARY KEY,
    record_id BIGINT REFERENCES chat_record(id),
    step VARCHAR(50),                -- sql/chart/analysis/predict
    llm_request TEXT,                -- 请求内容
    llm_response TEXT,               -- 响应内容
    input_tokens INTEGER,
    output_tokens INTEGER,
    duration_ms INTEGER,
    create_time TIMESTAMP
);
```

#### 8.2.4 知识增强

```sql
-- 术语表
CREATE TABLE terminology (
    id BIGINT PRIMARY KEY,
    oid BIGINT REFERENCES workspace(id),
    word VARCHAR(255) NOT NULL,      -- 主术语
    words JSONB,                     -- 同义词列表
    description TEXT,                -- 描述/公式
    specific_ds BOOLEAN DEFAULT FALSE,
    datasource_ids BIGINT[],         -- 特定数据源
    embedding TEXT,                  -- 向量
    create_time TIMESTAMP,
    update_time TIMESTAMP
);

-- 训练数据表
CREATE TABLE data_training (
    id BIGINT PRIMARY KEY,
    oid BIGINT REFERENCES workspace(id),
    ds_id BIGINT REFERENCES core_datasource(id),
    question TEXT NOT NULL,          -- 问题
    sql_answer TEXT NOT NULL,        -- SQL 答案
    embedding TEXT,                  -- 向量
    enable BOOLEAN DEFAULT TRUE,
    create_time TIMESTAMP,
    update_time TIMESTAMP
);

-- 自定义提示词表
CREATE TABLE custom_prompt (
    id BIGINT PRIMARY KEY,
    oid BIGINT REFERENCES workspace(id),
    ds_id BIGINT REFERENCES core_datasource(id),
    type VARCHAR(50),                -- sql/analysis/predict
    content TEXT NOT NULL,
    enable BOOLEAN DEFAULT TRUE,
    create_time TIMESTAMP
);
```

### 8.3 ID 生成策略

使用雪花 ID（Snowflake ID）生成全局唯一的 64 位整数 ID：

```python
class SnowflakeBase(SQLModel):
    """雪花 ID 基类"""
    
    id: int = Field(
        default_factory=generate_snowflake_id,
        primary_key=True,
        sa_column_kwargs={
            'type_': BigInteger,
        },
    )
    
    class Config:
        json_encoders = {
            int: lambda v: str(v) if v > 2**53 else v  # JS 大数处理
        }
```

---

## 9. API 设计

### 9.1 API 路由结构

```
/api/v1
├── /login                    # 登录认证
│   ├── POST /                # 登录
│   └── POST /logout          # 登出
│
├── /user                     # 用户管理
│   ├── GET /                 # 用户列表
│   ├── POST /                # 创建用户
│   ├── GET /{id}             # 用户详情
│   ├── PUT /{id}             # 更新用户
│   └── DELETE /{id}          # 删除用户
│
├── /workspace                # 工作空间
│   ├── GET /                 # 工作空间列表
│   ├── POST /                # 创建工作空间
│   ├── GET /{id}             # 工作空间详情
│   ├── PUT /{id}             # 更新工作空间
│   └── DELETE /{id}          # 删除工作空间
│
├── /datasource               # 数据源
│   ├── GET /                 # 数据源列表
│   ├── POST /                # 创建数据源
│   ├── POST /test            # 测试连接
│   ├── GET /{id}             # 数据源详情
│   ├── PUT /{id}             # 更新数据源
│   ├── DELETE /{id}          # 删除数据源
│   ├── POST /{id}/sync       # 同步元数据
│   └── GET /{id}/tables      # 获取表列表
│
├── /chat                     # 对话
│   ├── GET /list             # 对话列表
│   ├── POST /                # 创建对话
│   ├── GET /{id}             # 对话详情
│   ├── DELETE /{id}          # 删除对话
│   ├── POST /question        # 提问（流式）
│   ├── POST /analysis        # 智能分析（流式）
│   ├── POST /predict         # 数据预测（流式）
│   └── POST /recommend       # 推荐问题
│
├── /dashboard                # 仪表板
│   ├── GET /                 # 仪表板列表
│   ├── POST /                # 创建仪表板
│   ├── GET /{id}             # 仪表板详情
│   ├── PUT /{id}             # 更新仪表板
│   └── DELETE /{id}          # 删除仪表板
│
├── /aimodel                  # AI 模型
│   ├── GET /                 # 模型列表
│   ├── POST /                # 添加模型
│   ├── PUT /{id}             # 更新模型
│   ├── DELETE /{id}          # 删除模型
│   └── PUT /{id}/default     # 设为默认
│
├── /terminology              # 术语库
│   ├── GET /                 # 术语列表
│   ├── POST /                # 添加术语
│   ├── PUT /{id}             # 更新术语
│   └── DELETE /{id}          # 删除术语
│
├── /data-training            # 训练数据
│   ├── GET /                 # 训练数据列表
│   ├── POST /                # 添加训练数据
│   ├── PUT /{id}             # 更新训练数据
│   └── DELETE /{id}          # 删除训练数据
│
└── /mcp                      # MCP 协议
    └── POST /query           # MCP 查询
```

### 9.2 请求响应格式

#### 9.2.1 标准响应格式

```json
{
    "code": 0,                // 状态码：0=成功，其他=失败
    "message": "success",     // 状态消息
    "data": {                 // 响应数据
        // ...
    }
}
```

#### 9.2.2 分页响应格式

```json
{
    "code": 0,
    "message": "success",
    "data": {
        "items": [...],       // 数据列表
        "total": 100,         // 总数
        "page": 1,            // 当前页
        "size": 20            // 每页数量
    }
}
```

#### 9.2.3 流式响应格式（SSE）

```
Content-Type: text/event-stream

data: {"type": "sql", "content": "SELECT..."}
data: {"type": "data", "content": [...]}
data: {"type": "chart", "content": {...}}
data: {"type": "done"}
```

### 9.3 认证与鉴权

#### 9.3.1 Token 认证

```
请求头：
X-SQLBOT-TOKEN: <jwt_token>

Token 结构：
{
    "sub": "user_id",
    "oid": "workspace_id",
    "role": "admin",
    "exp": 1735689600
}
```

#### 9.3.2 API Key 认证

```
请求头：
X-SQLBOT-API-KEY: <api_key>
```

#### 9.3.3 权限装饰器

```python
@router.delete("/{id}")
@require_permissions(
    permission=SqlbotPermission(
        type='ds',
        keyExpression="id",
        role=['admin', 'ws_admin']
    )
)
@system_log(LogConfig(
    operation_type=OperationType.DELETE,
    module=OperationModules.DATASOURCE,
))
async def delete_datasource(id: int):
    # ...
```

---

## 10. 安全设计

### 10.1 认证安全

| 安全措施 | 说明 |
|----------|------|
| 密码加密 | bcrypt 算法加密存储 |
| JWT Token | 短期有效的访问令牌 |
| Token 刷新 | 支持 Token 续期 |
| 会话管理 | 支持多端登录控制 |

### 10.2 数据安全

| 安全措施 | 说明 |
|----------|------|
| 敏感信息加密 | API Key、数据库密码使用 AES 加密存储 |
| SQL 注入防护 | 参数化查询、SQL 语法验证 |
| XSS 防护 | 输入过滤、输出转义 |
| CSRF 防护 | Token 验证 |

### 10.3 权限控制

```
权限层级：
┌─────────────────────────────────────────────────────────┐
│                    系统管理员                            │
│  ├── 所有工作空间的完全控制权                            │
│  ├── 系统配置管理                                       │
│  └── 用户管理                                           │
└─────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────┐
│                    工作空间管理员                         │
│  ├── 工作空间内的数据源管理                              │
│  ├── 工作空间内的成员管理                                │
│  ├── 术语库、训练数据管理                                │
│  └── 权限配置                                           │
└─────────────────────────────────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────────────────┐
│                      普通用户                            │
│  ├── 数据查询（受权限约束）                              │
│  ├── 仪表板查看                                         │
│  └── 个人设置                                           │
└─────────────────────────────────────────────────────────┘
```

### 10.4 行级权限控制

```python
# 权限规则定义
{
    "table": "orders",
    "filter": "region = 'EAST' AND department_id IN (1, 2, 3)"
}

# 权限注入流程
原始 SQL:
  SELECT * FROM orders WHERE status = 'active'

注入后 SQL:
  SELECT * FROM orders 
  WHERE status = 'active' 
    AND region = 'EAST' 
    AND department_id IN (1, 2, 3)
```

### 10.5 审计日志

```python
@system_log(LogConfig(
    operation_type=OperationType.CREATE,
    module=OperationModules.DATASOURCE,
    result_id_expr="id"
))
async def create_datasource(data: DatasourceCreate):
    # 自动记录：
    # - 操作用户
    # - 操作类型
    # - 操作模块
    # - 操作时间
    # - 操作结果
    # - 资源 ID
    pass
```

---

## 11. 部署架构

### 11.1 容器化部署

#### 11.1.1 Docker 镜像结构

```dockerfile
# 多阶段构建

# 阶段1: 前端构建
FROM node:18 AS sqlbot-ui-builder
WORKDIR /frontend
COPY frontend/ .
RUN npm install && npm run build

# 阶段2: 后端构建
FROM python:3.11-slim AS sqlbot-builder
WORKDIR /opt/sqlbot/app
COPY backend/ .
COPY --from=sqlbot-ui-builder /frontend/dist ../frontend/dist
RUN pip install uv && uv sync --extra cpu

# 阶段3: SSR 构建
FROM node:18 AS ssr-builder
WORKDIR /g2-ssr
COPY g2-ssr/ .
RUN npm install && npm install -g pm2

# 阶段4: 运行时
FROM sqlbot-python-pg:latest
WORKDIR /opt/sqlbot

# 复制构建产物
COPY --from=sqlbot-builder /opt/sqlbot .
COPY --from=ssr-builder /g2-ssr ./g2-ssr
COPY --from=vector-model /model ./models

# 环境变量
ENV TZ=Asia/Shanghai
ENV POSTGRES_USER=sqlbot
ENV POSTGRES_PASSWORD=sqlbot
ENV POSTGRES_DB=sqlbot

# 端口
EXPOSE 3000 8000 8001 5432

# 启动脚本
CMD ["/opt/sqlbot/start.sh"]
```

#### 11.1.2 启动流程

```bash
#!/bin/bash
# start.sh

# 1. 启动 PostgreSQL
pg_ctl start -D /var/lib/postgresql/data

# 等待数据库就绪
until pg_isready; do
    sleep 1
done

# 2. 启动 G2-SSR
cd /opt/sqlbot/g2-ssr
pm2 start index.js --name g2-ssr

# 3. 启动 MCP 服务
cd /opt/sqlbot/app
uvicorn main:mcp_app --host 0.0.0.0 --port 8001 &

# 4. 启动主服务
uvicorn main:app --host 0.0.0.0 --port 8000 --workers 1
```

### 11.2 Docker Compose 部署

```yaml
# docker-compose.yml
version: '3.8'

services:
  sqlbot:
    image: dataease/sqlbot:latest
    container_name: sqlbot
    restart: unless-stopped
    privileged: true
    ports:
      - "8000:8000"   # Web 服务
      - "8001:8001"   # MCP 服务
    volumes:
      - ./data/sqlbot/excel:/opt/sqlbot/data/excel
      - ./data/sqlbot/file:/opt/sqlbot/data/file
      - ./data/sqlbot/images:/opt/sqlbot/images
      - ./data/sqlbot/logs:/opt/sqlbot/app/logs
      - ./data/postgresql:/var/lib/postgresql/data
    environment:
      - TZ=Asia/Shanghai
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    networks:
      - sqlbot-network

networks:
  sqlbot-network:
    driver: bridge
```

### 11.3 离线安装部署

```bash
# 安装流程

# 1. 解压安装包
tar -xzf sqlbot-offline-installer-v1.5.0.tar.gz
cd sqlbot-offline-installer

# 2. 执行安装脚本
./install.sh

# 3. 配置参数（可选）
vi /opt/sqlbot/.env

# 4. 启动服务
sctl start

# 管理命令
sctl status    # 查看状态
sctl stop      # 停止服务
sctl restart   # 重启服务
sctl logs      # 查看日志
```

### 11.4 数据持久化

| 路径 | 说明 |
|------|------|
| `/var/lib/postgresql/data` | PostgreSQL 数据 |
| `/opt/sqlbot/data/excel` | Excel 文件存储 |
| `/opt/sqlbot/data/file` | 通用文件存储 |
| `/opt/sqlbot/images` | 图片资源 |
| `/opt/sqlbot/app/logs` | 应用日志 |

### 11.5 CI/CD 流程

```yaml
# .github/workflows/build_and_push.yml

name: Build and Push

on:
  workflow_dispatch:
    inputs:
      tag:
        description: 'Image tag'
        required: true

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v3
      
      - name: Login to Registry
        uses: docker/login-action@v3
        with:
          registry: registry.cn-qingdao.aliyuncs.com
          username: ${{ secrets.REGISTRY_USERNAME }}
          password: ${{ secrets.REGISTRY_PASSWORD }}
      
      - name: Build and Push
        uses: docker/build-push-action@v5
        with:
          context: .
          platforms: linux/amd64,linux/arm64
          push: true
          tags: |
            dataease/sqlbot:${{ inputs.tag }}
            dataease/sqlbot:latest
          build-args: |
            BUILD_AT=${{ github.event.head_commit.timestamp }}
            GITHUB_COMMIT=${{ github.sha }}
```

---

## 12. 扩展性设计

### 12.1 多数据源支持

```python
# 数据源适配器接口
class DatasourceAdapter(ABC):
    
    @abstractmethod
    def connect(self, config: dict) -> Connection:
        """建立连接"""
        pass
    
    @abstractmethod
    def execute(self, sql: str) -> list[dict]:
        """执行查询"""
        pass
    
    @abstractmethod
    def get_tables(self) -> list[Table]:
        """获取表列表"""
        pass
    
    @abstractmethod
    def get_fields(self, table: str) -> list[Field]:
        """获取字段列表"""
        pass

# 数据源注册
DATASOURCE_ADAPTERS = {
    'mysql': MySQLAdapter,
    'postgresql': PostgreSQLAdapter,
    'oracle': OracleAdapter,
    'sqlserver': SQLServerAdapter,
    'clickhouse': ClickHouseAdapter,
    'elasticsearch': ElasticsearchAdapter,
    # 可扩展新的数据源类型
}
```

### 12.2 多 LLM 支持

```python
# LLM 适配器接口
class LLMAdapter(ABC):
    
    @abstractmethod
    def chat(self, messages: list[Message]) -> str:
        """同步对话"""
        pass
    
    @abstractmethod
    async def stream(self, messages: list[Message]) -> AsyncIterator[str]:
        """流式对话"""
        pass

# LLM 注册
LLM_ADAPTERS = {
    'openai': OpenAIAdapter,
    'azure': AzureOpenAIAdapter,
    'qwen': QwenAdapter,
    'vllm': VLLMAdapter,
    # 可扩展新的 LLM 类型
}
```

### 12.3 插件机制

```python
# 插件接口
class Plugin(ABC):
    
    @property
    @abstractmethod
    def name(self) -> str:
        """插件名称"""
        pass
    
    @abstractmethod
    def on_load(self):
        """插件加载"""
        pass
    
    @abstractmethod
    def on_unload(self):
        """插件卸载"""
        pass

# 插件管理器
class PluginManager:
    
    def __init__(self):
        self.plugins: dict[str, Plugin] = {}
    
    def register(self, plugin: Plugin):
        self.plugins[plugin.name] = plugin
        plugin.on_load()
    
    def unregister(self, name: str):
        if name in self.plugins:
            self.plugins[name].on_unload()
            del self.plugins[name]
```

### 12.4 MCP 协议支持

```python
# MCP 服务
from fastapi_mcp import MCPServer

mcp_server = MCPServer("sqlbot")

@mcp_server.tool()
async def query(question: str, datasource_id: int) -> dict:
    """通过自然语言查询数据"""
    result = await chat_service.query(question, datasource_id)
    return result
```

### 12.5 嵌入集成

```html
<!-- Web 嵌入 -->
<iframe 
  src="https://sqlbot.example.com/embedded?assistant_id=xxx&token=yyy"
  width="100%"
  height="600px"
  frameborder="0">
</iframe>

<!-- 弹窗嵌入 -->
<script src="https://sqlbot.example.com/embed.js"></script>
<script>
  SQLBot.init({
    assistantId: 'xxx',
    token: 'yyy',
    position: 'bottom-right',
  });
</script>
```

---

## 附录

### A. 配置参数说明

| 参数 | 默认值 | 说明 |
|------|--------|------|
| `DATABASE_URL` | - | PostgreSQL 连接字符串 |
| `REDIS_URL` | - | Redis 连接字符串（可选） |
| `SECRET_KEY` | - | JWT 签名密钥 |
| `TOKEN_EXPIRE_HOURS` | 24 | Token 过期时间（小时） |
| `TABLE_EMBEDDING_ENABLED` | true | 是否启用表结构向量化 |
| `TABLE_EMBEDDING_COUNT` | 10 | 检索的表数量 |
| `EMBEDDING_DEVICE` | cpu | Embedding 模型设备 |
| `CORS_ORIGINS` | * | 允许的跨域来源 |

### B. 错误码说明

| 错误码 | 说明 |
|--------|------|
| 0 | 成功 |
| 401 | 未授权 |
| 403 | 权限不足 |
| 404 | 资源不存在 |
| 500 | 服务器内部错误 |
| 1001 | 数据源连接失败 |
| 1002 | SQL 执行失败 |
| 1003 | LLM 调用失败 |
| 1004 | 图表生成失败 |

### C. 版本历史

| 版本 | 日期 | 主要变更 |
|------|------|----------|
| 1.5.0 | 2026-02 | 当前版本 |
| 1.4.0 | - | MCP 协议支持 |
| 1.3.0 | - | 多工作空间支持 |
| 1.2.0 | - | 行级权限控制 |
| 1.1.0 | - | 术语库功能 |
| 1.0.0 | - | 初始版本 |

---

> 文档编写：SQLBot 技术团队  
> 最后更新：2026-02-03
