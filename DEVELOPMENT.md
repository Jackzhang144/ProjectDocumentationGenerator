# 项目开发指南

本文档详细介绍了如何参与本项目的团队开发，包括开发环境设置、Git工作流程、代码提交规范等内容。该文档特别为没有团队开发经验的成员编写，提供了详细的步骤指导。

## 项目目标

为这个项目开发一个前端界面，并且添加一些AI相关的功能。项目仓库地址：https://github.com/Jackzhang144/ProjectDocumentationGenerator

## 目录结构

本项目是一个多模块项目，主要包含以下目录：

- `vscode/` - VSCode插件相关代码
- `intellij/` - IntelliJ IDEA插件相关代码
- `server/` - 后端服务相关代码
- `client/` - 前端界面相关代码（计划中）
- `.github/` - GitHub相关配置，包括CI/CD工作流

## 开发环境设置

### 前置要求

1. **Node.js** (推荐使用LTS版本)
2. **Java JDK** (IntelliJ插件开发需要)
3. **IntelliJ IDEA** (用于开发IntelliJ插件)
4. **VSCode** (用于开发VSCode插件)
5. **MongoDB** (后端服务数据库)
6. **Redis** (后端服务缓存)
7. **Vue.js开发环境** (用于前端界面开发)

### 安装依赖

1. 克隆项目到本地：
   ```bash
   git clone https://github.com/Jackzhang144/ProjectDocumentationGenerator
   cd ProjectDocumentationGenerator
   ```

2. 安装各模块依赖：
   ```bash
   # 安装服务端依赖
   cd server
   npm install
   
   # 安装VSCode插件依赖
   cd ../vscode
   npm install
   
   # IntelliJ插件使用Gradle构建，无需额外安装
   
   # 前端界面依赖（创建client目录后）
   # cd ../client
   # npm install
   ```

### 启动开发环境

#### 启动后端服务

1. 启动MongoDB和Redis服务
2. 在[server/](file:///Users/jackzhang/Code/IdeaProjects/ProjectDocumentationGenerator/server)目录下运行：
   ```bash
   npm run dev      # 启动开发服务器
   npm run worker   # 启动工作进程
   ```

#### 开发VSCode插件

1. 在VSCode中打开[vscode/](file:///Users/jackzhang/Code/IdeaProjects/ProjectDocumentationGenerator/vscode)目录
2. 按`F5`启动调试实例

#### 开发IntelliJ插件

1. 在IntelliJ IDEA中打开[intellij/](file:///Users/jackzhang/Code/IdeaProjects/ProjectDocumentationGenerator/intellij)目录
2. 运行`Run Plugin`配置启动调试实例

#### 开发前端界面

1. 创建[client/](file:///Users/jackzhang/Code/IdeaProjects/ProjectDocumentationGenerator/client)目录用于前端开发
2. 使用Vue.js框架构建用户界面
3. 与后端API进行集成
4. 实现AI功能的可视化界面

## Git和GitHub工作流程（新手指南）

我们使用GitHub Flow作为主要的Git工作流程。即使你没有团队开发经验，按照以下步骤也能轻松上手。

### Git基础知识

在开始之前，你需要了解几个基本概念：
- **Repository（仓库）**：项目的代码库，包含所有文件和历史记录
- **Branch（分支）**：代码的独立线路，可以并行开发不同功能
- **Commit（提交）**：保存代码更改的快照
- **Pull Request（PR）**：向主分支合并代码的请求
- **Merge（合并）**：将一个分支的更改合并到另一个分支

### 分支策略详解

根据项目当前的分支结构和团队协作方式，我们使用以下分支策略：

- `master` - 主分支，包含稳定代码，只有项目组长可以向此分支合并代码
- `<用户名>` - 每位成员的个人开发分支，例如`Jackzhang144`，成员只能向自己的分支提交代码
- `feature/*` - 功能分支，用于开发新功能，命名如`feature/user-login`

### 详细开发流程

#### 1. 克隆项目到本地

如果你是第一次参与项目开发，需要先克隆项目到本地：

```bash
# 克隆项目
git clone https://github.com/Jackzhang144/ProjectDocumentationGenerator

# 进入项目目录
cd ProjectDocumentationGenerator
```

#### 2. 同步最新代码

在开始开发前，确保你的本地代码是最新的：

```bash
# 切换到你以自己用户名命名的分支
git checkout 你的用户名

# 拉取远程最新代码
git pull origin 你的用户名
```

例如，如果你的用户名是`Jackzhang144`：

```bash
# 切换到你的分支
git checkout Jackzhang144

# 拉取远程最新代码
git pull origin Jackzhang144
```

#### 3. 创建功能分支

为你的新功能创建一个独立的分支：

```bash
# 创建并切换到新功能分支
git checkout -b feature/你的功能名称

# 例如：
git checkout -b feature/user-authentication
```

#### 4. 进行开发工作

现在你可以在功能分支上进行开发工作了。在开发过程中，定期保存你的工作：

```bash
# 查看文件更改状态
git status

# 添加更改的文件到暂存区
git add .

# 或者只添加特定文件
git add 文件名

# 提交更改并添加描述信息
git commit -m "详细描述你做的更改"

# 推送更改到远程仓库
git push origin feature/你的功能名称
```

#### 5. 创建Pull Request

当你完成功能开发后，需要创建Pull Request来合并代码：

1. 打开GitHub项目页面
2. 点击"Pull requests"标签
3. 点击"New pull request"按钮
4. 选择base分支为你的用户名（例如`Jackzhang144`），compare分支为你的功能分支
5. 填写PR标题和详细描述
6. 点击"Create pull request"

**注意**：只有项目组长可以将代码合并到`master`主分支。团队成员完成开发后，需要通知组长进行代码审查和合并。

### 代码审查流程

所有代码在合并到主分支前都需要经过代码审查：

1. 团队成员完成开发后，向自己的分支发起Pull Request
2. 项目组长会收到通知并进行审查
3. 组长可能会提出修改建议
4. 开发者根据审查意见进行修改并推送新提交
5. 审查通过后，由项目组长将代码合并到`master`主分支

**注意**：只有项目组长具有向`master`主分支合并代码的权限，其他成员只能向自己的个人分支提交代码。

### 常用Git命令

以下是一些日常开发中常用的Git命令：

```bash
# 查看当前分支状态
git status

# 查看提交历史
git log --oneline

# 切换分支
git checkout 分支名

# 查看所有分支
git branch -a

# 撤销工作区的更改
git checkout -- 文件名

# 撤销暂存区的更改
git reset HEAD 文件名

# 修改最后一次提交
git commit --amend
```

## 代码提交规范（新手友好版）

### 为什么要规范提交信息？

良好的提交信息可以帮助团队成员：
- 快速理解每次提交的目的
- 方便追踪问题和回滚代码
- 自动生成变更日志

### 提交信息格式

我们使用以下格式编写提交信息：

```
<type>(<scope>): <subject>

<body>

<footer>
```

各部分说明：
- `type`：提交类型（必须）
- `scope`：影响范围（可选）
- `subject`：简短描述（必须）
- `body`：详细描述（可选）
- `footer`：关联问题（可选）

### 提交类型详解

- `feat`: 新功能（例如：添加用户登录功能）
- `fix`: 修复bug（例如：修复登录失败的问题）
- `docs`: 文档更新（例如：更新README文档）
- `style`: 代码格式调整（不影响代码运行，例如：删除空格、格式化代码）
- `refactor`: 代码重构（既不修复错误也不添加功能的代码更改）
- `perf`: 性能优化（提高性能的代码更改）
- `test`: 测试相关（添加或修改测试用例）
- `chore`: 构建过程或辅助工具的变动（例如：更新依赖、配置文件）

### 提交范围

- `vscode`: VSCode插件相关
- `intellij`: IntelliJ插件相关
- `server`: 后端服务相关
- `client`: 前端界面相关
- `ci`: CI/CD相关
- `build`: 构建系统相关

### 提交信息示例

好的提交信息示例：

```
feat(client): 添加用户登录表单

创建登录页面，包含用户名和密码输入框，
以及登录和注册按钮。

Closes #123
```

```
fix(server): 修复API端点错误处理

修复了在代码解析失败时返回500错误的问题，
现在会返回更具体的400错误信息

Fixes #456
```

简单的提交信息示例：

```
docs: 更新开发文档中的Git流程

fix(client): 修复注册表单验证逻辑
```

### 提交代码的完整流程

```bash
# 1. 查看更改的文件
git status

# 2. 添加要提交的文件
git add .
# 或者添加特定文件
git add 文件名

# 3. 提交更改
git commit -m "feat(模块): 简要描述更改"

# 4. 推送到远程仓库
git push origin 分支名
```

## 编码规范

### JavaScript/TypeScript

- 使用TypeScript进行开发
- 遵循ESLint规则
- 使用Prettier进行代码格式化
- 函数和类需要适当的注释

### Java/Kotlin

- 使用Kotlin进行IntelliJ插件开发
- 遵循IntelliJ IDEA插件开发最佳实践
- 使用适当的注释和文档

### Vue.js/前端

- 使用Vue 3 Composition API进行组件开发
- 遵循组件化开发模式
- 使用TypeScript增强代码健壮性
- 确保响应式设计适配不同屏幕尺寸

## 测试

### 单元测试

各模块都有对应的单元测试：

```bash
# VSCode插件测试
cd vscode
npm test

# 服务端测试
cd server
npm test
```

### 集成测试

在进行重大更改后，需要运行集成测试确保各组件协同工作正常。

## GitHub Issues问题跟踪

我们使用GitHub Issues进行问题跟踪，这是团队协作的重要工具。

### 什么是GitHub Issues？

GitHub Issues是GitHub提供的问题跟踪系统，可以用来：
- 报告bug
- 提出新功能建议
- 讨论开发任务
- 跟踪工作进度

### 如何使用Issues？

#### 创建新Issue
1. 进入项目GitHub页面
2. 点击"Issues"标签
3. 点击"New issue"按钮
4. 填写标题和详细描述
5. 选择合适的标签
6. 点击"Submit new issue"

#### Issue标签说明
- `bug`：软件存在的问题
- `enhancement`：功能改进或新增功能
- `help wanted`：需要帮助解决的问题
- `documentation`：文档相关问题
- `good first issue`：适合新手解决的问题
- `question`：疑问或讨论

#### 使用里程碑
里程碑用于组织版本发布，将相关的Issues归类到特定版本中。

### 最佳实践
- 创建Issue时要提供详细的描述
- 及时更新Issue状态
- 在Pull Request中关联相关Issue
- 使用@提及相关人员

## 最佳实践

1. 经常同步你个人分支的更改
2. 小步提交，频繁推送
3. 编写清晰的提交信息
4. 确保代码通过所有测试
5. 添加适当的文档和注释
6. 遵循各平台插件开发指南
7. 前端开发时注意与后端API的兼容性
8. AI功能开发时需要考虑性能和准确性平衡
9. 完成开发后及时通知组长进行代码审查