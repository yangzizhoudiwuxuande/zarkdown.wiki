# 开发者指南

## 技术栈

- Python 3.6+
- 核心解析器：手写递归解析器（支持嵌套语法）

## 项目结构

```
zarkdown/
├── core.py              # 核心转换引擎
├── pyproject.toml       # 项目配置
├── setup.py             # 安装配置
├── README.md            # 项目说明
└── tests/               # 测试用例
```

## 开发环境搭建

```bash
git clone https://github.com/yangzizhoudiwuxuande/zarkdown.git
cd zarkdown
python -m venv venv
source venv/bin/activate
pip install -e .
```

## 核心模块说明

### `core.py`

包含以下主要函数：

- `zarkdown_to_html(text)`：将 Zarkdown 文本转换为 HTML
- `validate_zarkdown(text)`：检查语法错误
- `escape_text(text)` / `unescape_text(text)`：转义处理

### 解析器

- `_InlineParser`：递归解析行内标记，支持嵌套
- 块级解析：标题、列表、表格、代码块等

## 运行测试

```bash
python -m pytest tests/
```

## 代码风格

- 遵循 PEP 8
- 使用 `black` 格式化代码

## 贡献指南

1. Fork 仓库
2. 创建功能分支
3. 提交变更
4. 创建 Pull Request

请确保：

- [ ] 代码通过所有测试
- [ ] 新功能包含测试用例
- [ ] 文档已更新
