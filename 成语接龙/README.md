# 🎮 成语接龙 AI 对手

一个基于 LangChain 和 Ollama 的本地 AI 成语接龙游戏程序。

## 功能特性

- 🤖 **AI 对手**：使用 Ollama 本地大语言模型（支持 Gemma3 等）作为智能对手
- 📚 **成语库**：集成 2021 年常用成语词典（4字成语）
- 🔍 **RAG 检索增强**：利用向量化成语库提升 AI 接龙的准确率
- 🎯 **兜底机制**：当 RAG 失败时自动使用本地词典查询，确保游戏流畅进行
- 💬 **交互式终端**：直观的命令行游戏界面

## 环保要求

### 必需
- Python 3.8+
- [Ollama](https://ollama.ai) （需要本地运行，默认端口 11434）
- Ollama 中已安装的模型（如 `gemma3`、`llama2` 等）

### Python 依赖
```bash
pip install langchain langchain-community langchain-huggingface langchain-openai faiss-cpu
```

### 可选
- 向量化模型目录：`models/bge-large-zh-v1.5`（用于 RAG，不存在时自动使用本地兜底模式）

## 文件说明

| 文件 | 说明 |
|------|------|
| `成语接龙.py` | 主程序脚本 |
| `常用成语词典大全2021.txt` | 成语词典库（支持 RAG 检索） |
| `models/bge-large-zh-v1.5/` | 向量化模型目录（可选，用于 RAG） |

## 快速开始

### 1. 启动 Ollama 服务

```bash
# 启动 Ollama（通常会自动运行）
ollama serve

# 在另一个终端拉取模型（如果还没有的话）
ollama pull gemma3
```

### 2. 运行游戏

```bash
python 成语接龙.py
```

### 3. 游戏规则

- 输入一个四字成语，AI 会接他的
- AI 用你的成语最后一个字开头接龙
- 输入 `q`、`quit` 或 `exit` 退出游戏

## 工作流程

```
用户输入成语
    ↓
验证成语（长度、词典）
    ↓
提取最后一个字
    ↓
try: RAG 向量检索 → LLM 生成
except: 本地词典直接查询
    ↓
输出 AI 成语
```

## 配置说明

编辑 `成语接龙.py` 顶部配置：

```python
OLLAMA_MODEL = "gemma3"  # 改成你的模型名字
```

## 示例运行

```
=== 成语接龙（模型：gemma3）===
输入 q 退出游戏

你出：卧虎藏龙
🤖 模型原始输出：龙珠
✅ AI： 龙争虎斗
你出：斗转星移
✅ AI： 移花接木
你出：木秀于林
✅ AI： 林深树茂
...
```

## 常见问题

| 问题 | 解决方案 |
|------|---------|
| `ConnectionError` | 确认 Ollama 运行在 `http://localhost:11434` |
| 模型加载失败 | 运行 `ollama pull gemma3` 拉取模型 |
| RAG 向量库加载失败 | 程序会自动使用本地词典模式，无需手动操作 |
| 成语词典找不到 | 确保 `常用成语词典大全2021.txt` 与脚本在同一目录 |

## 许可

MIT License
