# 安装指南

## 方式一：使用 pip（推荐）

```bash
pip install zarkdown
```

## 方式二：从源码安装

```bash
git clone https://github.com/yangzizhoudiwuxuande/zarkdown.git
cd zarkdown
pip install -e .
```

## 方式三：使用 Homebrew（macOS）

```bash
brew tap yangzizhoudiwuxuande/zarkdown
brew install zarkdown
```

## 验证安装

```bash
zarkdown --help
```

如果显示帮助信息，说明安装成功。

## 依赖

- Python 3.6 或更高版本
- macOS 11.0 或更高版本
- 可选：pandoc（用于导出 PDF/DOCX/LaTeX）

## 更新

```bash
# pip 方式
pip install --upgrade zarkdown

# Homebrew 方式
brew upgrade zarkdown
```

## 卸载

```bash
# pip 方式
pip uninstall zarkdown

# Homebrew 方式
brew uninstall zarkdown
brew untap yangzizhoudiwuxuande/zarkdown
```