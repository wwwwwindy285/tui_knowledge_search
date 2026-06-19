# Knowledge Search – TUI 知识库搜索系统

## 依赖说明

- Rust 1.70+（cargo）
- 主要 crate：`ratatui`、`crossterm`、`rusqlite`、`notify`、`logos`、`regex`、`serde`、`toml`、`clap`、`walkdir`、`crossbeam-channel`、`thiserror` 等（由 Cargo 自动管理）

## 编译运行方式

```bash
# 重建索引，启动自动监听
cargo run -- --rebuild-index --watch
# 生成知识库统计报告（Markdown）
cargo run --example generate_report
```

## 使用方法

### 快捷键
| 按键 | 功能 |
|------|------|
| `↑` / `↓` | 选择搜索结果 |
| `Tab` | 切换焦点（输入框 ↔ 结果列表） |
| `Enter` | 用系统默认程序打开选中文档 |
| `Ctrl+C` | 清空搜索框 |
| `Ctrl+S` | 导出当前搜索结果（Markdown） |
| `Alt+H` | 显示搜索历史 |
| `?` | 打开帮助页面 |
| `Esc` | 关闭弹窗 / 退出程序 |

### 查询语法
- `keyword`：关键词搜索（如 `rust`）
- `"phrase"`：精确短语（如 `"borrow checker"`）
- `AND` / `OR` / `NOT`：逻辑组合（必须大写）
- `/regex/`：正则表达式（如 `/[0-9]{4}/`）