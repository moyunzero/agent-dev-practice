# Phase 0 · 08 — Editor Setup

> **状态**：`available`  
> **上游**：[AI Engineering from Scratch · 08-editor-setup](https://github.com/rohitg00/ai-engineering-from-scratch/tree/main/phases/00-setup-and-tooling/08-editor-setup)  
> **长文**：[notes/ai-engineering/p00/08-editor-setup.md](../../../../notes/ai-engineering/p00/08-editor-setup.md)

可跑最小切片：本课 VS Code 用户/工作区设置与扩展推荐列表。完整教案与测验以上游为准。

把 `settings.json` **合并**进编辑器用户设置，不要整文件覆盖已有主题与字体。把 `extensions.json` 复制到项目 `.vscode/extensions.json` 后，打开该文件夹会提示安装推荐扩展。Cursor 等 VS Code 分支沿用同一套 JSON 键；扩展市场若没有某个 Microsoft ID，以本机 `code --list-extensions` 的对等项为准。

## 文件说明

| 路径 | 说明 |
|------|------|
| `code/vscode/settings.json` | 类型检查 basic、保存时 Black、标尺、notebook 滚动、自动保存、终端与 exclude |
| `code/vscode/extensions.json` | 13 个推荐扩展 ID（含 Step 2 八个必要扩展） |

## 推荐顺序

1. 读长文：五层工作台、LSP 回路、五条关键设置、Remote SSH 本机画面 / 远程文件  
2. `code --version`；macOS 若找不到命令，把 `code` 装进 PATH  
3. 安装扩展并用 `code --list-extensions` 对照 `extensions.json`  
4. 合并 `settings.json`；悬停带类型标注的函数；故意乱空格后保存，确认 Black 排回  
5. 打开集成终端并分屏；有远程机再走 SSH 与 Remote SSH，无远程机则按长文书面验收  

## 验收命令

```bash
code --version
code --list-extensions

# 将 code/vscode/extensions.json 复制到项目 .vscode/extensions.json
# 将 code/vscode/settings.json 的键合并进用户 Settings JSON
```

期望：版本命令有输出；扩展列表覆盖推荐 ID 或本机对等 ID；保存 Python 文件时 Black 重排；悬停调用处能看到类型。Remote SSH 连上后，状态栏显示远程主机名。
