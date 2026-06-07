---
name: reasonix
description: Reasonix 编程助手。当用户需要写代码、开发项目、生成/修改/调试代码、架构设计、后端/前端/脚本开发、Python/JS/Go/Java 等编程任务时，必须使用本技能。调用 npx reasonix run 执行编程任务。非代码任务不要用。
metadata: {"openclaw": {"requires": {"anyBins": ["npx"]}}}
user-invocable: true
---

# Reasonix 编程助手

当用户提出编程/开发相关请求时，使用本技能。

## 核心命令

```bash
npx reasonix run "<用户的完整编程需求>"
```

- `run` 是非交互模式，直接输出结果，适合后台调用
- 用 `yieldMs=60000` 或 `background=true` 给 Reasonix 足够的运行时间
- 通过 process 工具查看执行结果

## 用法示例

用户说「写一个 FastAPI 用户系统」→

```
exec command="npx reasonix run 用 FastAPI 写一个用户系统，包含注册、登录、JWT 认证" yieldMs=60000
```

用户说「帮我调试这个 Python 报错」→

```
exec command="npx reasonix run 调试这个 Python 报错：<报错信息>" yieldMs=30000
```

## 规则

1. 检测到用户请求中包含编程相关意图时，**必须优先调用本技能**
2. 非编程任务（聊天、文案、总结、日常问答）→ 正常回答，不要调用
3. Reasonix 的输出/报错直接返回给用户
4. 如果 `npx` 未安装，提示用户安装 Node.js
