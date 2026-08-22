# 使用指南

## 基本用法

```bash
zarkdown input.zkdn -o output.html
```

## 输出格式

支持多种输出格式：

```bash
# HTML（默认）
zarkdown input.zkdn

# PDF
zarkdown input.zkdn -f pdf

# Word
zarkdown input.zkdn -f docx

# LaTeX
zarkdown input.zkdn -f latex
```

## 实时预览（监听模式）

```bash
zarkdown input.zkdn -w
```

保存文件后自动重新转换并刷新浏览器。

## 语法检查

转换前自动扫描语法错误：

```bash
zarkdown input.zkdn
```

如果发现错误，会显示：

```
❌ 发现以下语法错误：

  第 3 行，第 1 列：未闭合的 '?' 起始符 (符号: ?)

共发现 1 个错误，请修正后再试。
```

跳过检查：

```bash
zarkdown input.zkdn --no-check
```

## 示例

创建一个 `hello.zkdn` 文件：

```zkdn
/ 欢迎使用 Zarkdown

?这是粗体? 和 \这是斜体\

*点击这里*(https://github.com)
```

然后转换：

```bash
zarkdown hello.zkdn -w
```

浏览器会自动打开预览。

## 命令行参数

| 参数 | 说明 |
| :--- | :--- |
| `-o, --output` | 输出文件路径 |
| `-w, --watch` | 监听模式，保存即刷新 |
| `-f, --format` | 输出格式：html / pdf / docx / latex |
| `--no-check` | 跳过语法检查 |
| `-h, --help` | 显示帮助信息 |
