# claudeCLI-Android-static

> **Claude Code CLI 无头 Android 静态分析器**
>
> 纯源码模拟 Android 应用执行 —— 无需设备、无需模拟器、无需 Android SDK。

[![版本](https://img.shields.io/badge/版本-1.0.0-blue)](https://github.com/hjkdcmfhj-lgtm/claudeCLI-Android-static)
[![许可证](https://img.shields.io/badge/许可证-MIT-green)](LICENSE)

## 这是什么？

一个 **Claude Code 自定义技能**，能够对 Android 项目进行深度静态符号执行分析。它完全在无头服务器环境中运行（无需 Android 运行时、无需模拟器、无需物理设备），可检测：

- 🔴 **严重崩溃** —— 资源缺失、空指针路径、Manifest 声明缺失
- 🟠 **高风险逻辑** —— 未处理异常、不安全强制解包、权限-API 不匹配
- 🟡 **中等问题** —— 资源泄漏、生命周期违规、缺失权限
- 🟢 **低警告** —— 代码异味、最佳实践违规
- 🔵 **信息** —— 架构建议

## 为什么需要它？

作为主要在移动端（Termux + AndroidIDE）工作的 Android 开发者，你经常需要在无头服务器上分析代码，而那里：
- ❌ 未安装 Android SDK
- ❌ 无可用模拟器
- ❌ 无物理设备连接
- ✅ 只有源码 + Claude Code CLI

这个技能通过让 Claude Code 充当 Android 源码的**符号执行引擎**，填补了这一空白。

## 功能特性

| 特性 | 描述 |
|------|-------------|
| **Activity 生命周期模拟** | 逐步执行 `onCreate` → `onStart` → `onResume`，完整状态追踪 |
| **Kotlin 空安全分析** | `?.`、`?:`、`!!`、`let`、`run`、`apply`、`takeIf` 的完整真值表 |
| **Jetpack Compose 支持** | 重组图、副作用追踪（`LaunchedEffect`、`DisposableEffect`）、Navigation Compose 验证 |
| **资源交叉引用** | 验证每个 `R.id.xxx`、`R.string.xxx` 是否存在于 `res/` 中 |
| **Manifest-API 一致性** | 检查危险 API 调用与声明权限的匹配 |
| **Gradle 构建分析** | 依赖冲突、minSdk/API 不匹配、缺失模块声明 |
| **ADB 脚本生成** | 自动生成可执行测试脚本，供后续设备验证 |
| **JSON/Markdown 报告** | 机器可解析或人类可读的输出 |

## 安装

### 方法 1：项目级（推荐用于团队项目）

```bash
cd your-android-project/
mkdir -p .claude/skills/
git clone https://github.com/hjkdcmfhj-lgtm/claudeCLI-Android-static.git .claude/skills/android-static
```

### 方法 2：用户级（全局适用于所有项目）

```bash
mkdir -p ~/.claude/skills/
git clone https://github.com/hjkdcmfhj-lgtm/claudeCLI-Android-static.git ~/.claude/skills/android-static
```

### 方法 3：手动下载

下载最新版本并解压到 `.claude/skills/android-static/`。

## 使用

在 Android 项目目录中打开 Claude Code 并调用：

```
/android-static
```

或带参数：

```
# 模拟特定 Activity
/simulate-activity LoginActivity

# 模拟用户点击流程
/simulate-click LoginActivity:btn_login

# 模拟 Composable（Jetpack Compose）
/simulate-compose LoginScreen

# 检查资源一致性
/check-resources

# 完整项目分析，JSON 输出
/full-project --json

# 完整分析 + 生成 ADB 脚本
/full-project --generate-adb
```

## 输出示例

### Markdown 报告

```markdown
# Android 静态模拟报告
**项目**: com.example.app
**范围**: 完整项目

## 执行摘要
- 🔴 严重: 1
- 🟠 高: 2
- 🟡 中: 1

## 模拟路径: 登录 → 主页
[1] LoginActivity.onCreate(Bundle=null)
    ├─ setContentView(R.layout.activity_login) → ✅ 布局存在
    ├─ binding.etUsername = NON_NULL
    └─ viewModel = by viewModels() → NON_NULL

[2] 用户点击 btnLogin
    ├─ 分支 A: username.isEmpty() → 显示吐司 ✅
    ├─ 分支 B: password.isEmpty() → 🔴 R.string.error_password_empty 未找到
    └─ 分支 C: 有效 → startActivity(MainActivity) ✅

### 🔴 CRT-001: 字符串资源缺失
**位置**: LoginActivity.kt:67
**问题**: 引用了 R.string.error_password_empty 但未定义
**修复**: 添加 <string name="error_password_empty">密码不能为空</string>
```

### JSON 报告

```json
{
  "meta": { "version": "1.0.0", "mode": "symbolic_execution" },
  "summary": { "critical": 1, "high": 2, "medium": 1, "low": 0, "info": 0 },
  "findings": [
    {
      "id": "CRT-001",
      "severity": "critical",
      "location": "LoginActivity.kt:67",
      "issue": "字符串资源缺失",
      "fix": "添加字符串资源到 res/values/strings.xml"
    }
  ]
}
```

## 项目结构

```
.claude/skills/android-static/
├── SKILL.md                          # 主技能定义
└── references/
    ├── WORKFLOW-STEPS.md             # 符号执行引擎规则
    ├── KOTLIN-NULL-SAFETY.md         # 空安全操作符真值表
    ├── COMPOSE-ANALYSIS.md           # Jetpack Compose 模拟
    ├── GRADLE-ANALYSIS.md            # 构建脚本验证
    ├── ADB-SCRIPT-GENERATOR.md       # 设备测试脚本生成
    ├── TROUBLESHOOTING.md            # 误报与边界情况
    └── TEMPLATE-EXAMPLES.md          # 报告模板与示例
```

## 环境要求

- 已安装 [Claude Code CLI](https://claude.ai/code)
- Android 源码（Kotlin/Java + XML）
- **无需 Android SDK、模拟器或设备**

## 局限性

- 无法验证像素级 UI 渲染
- 无法测量性能（FPS、内存、启动时间）
- 无法分析原生/JNI 代码
- 无法预测外部 API 响应（网络、数据库）
- 复杂异步时序问题可能产生误报

详见 `references/TROUBLESHOOTING.md` 了解模糊模式的详细处理。

## 贡献

欢迎贡献！特别需要：
- 添加新的 Android API 权限映射
- 改进 Compose 专用分析规则
- 添加其他构建系统支持（Bazel、Buck）
- 翻译成其他语言

## 许可证

MIT 许可证 —— 详见 [LICENSE](LICENSE)。

## 作者

[@hjkdcmfhj-lgtm](https://github.com/hjkdcmfhj-lgtm) —— Android 独立开发者，为移动优先开发工作流构建工具。
