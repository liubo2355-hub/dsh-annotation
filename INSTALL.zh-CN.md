# dsh-annotation 完整安装与使用说明

这份文档面向 Windows 上的 DeepSeek Harness 用户，说明如何安装、验证、升级和卸载插件，以及安装后能够获得哪些功能。

## 1. 插件能做什么

在 DeepSeek Harness 的助手回复中选中文字，会出现两个独立按钮：

- **添加到对话**：把原文加入当前输入框，显示 Codex 风格的「N 条引用」气泡；气泡出现后仍可正常输入问题。
- **批注**：只保存原文高亮、蓝色编号和可选批注，不会自动加入对话。

同一段文字可以同时引用和批注，两项内容也可以分别删除。

插件还包含以下界面修复：

- 滚动时复用高亮元素，不再反复创建，避免闪动。
- 原文离开视口后隐藏编号，不会吸附在窗口顶部。
- 原文滚到顶部标题栏或底部输入框下面时隐藏高亮，避免浮层穿透。
- 发送引用后，长引用文本不会直接铺满用户消息气泡。

## 2. 功能范围

| 使用位置 | 只安装本仓库 | 额外条件 |
|---|---:|---|
| 主对话中的助手回复 | ✅ 完整支持 | 无 |
| 输入框引用气泡 | ✅ 完整支持 | 无 |
| 批注、高亮、编号和删除 | ✅ 完整支持 | 无 |
| 右侧栏文本编辑器/Markdown 预览 | ⚠️ 需要兼容层 | 右侧栏插件需要给内容区域添加 `data-dsh-annotation-source` |
| 图片自动转述 | ❌ 不包含 | 这是独立的 image-relay 插件 |

因此，单独安装本仓库可以获得主对话里的完整引用与批注效果；要完全复现作者电脑上的右侧栏效果，还需要兼容版 `DSH-better-sidebar`。

## 3. 安装要求

- Node.js 20 或更高版本。
- 已安装或可通过 `npx` 运行 `@deepseek-ai/dsh`。
- DeepSeek Harness 使用 `web` profile。

先检查环境：

```powershell
node --version
npx --version
```

## 4. 安装当前修复版

当前修复版位于发布分支。下面的命令固定到已经验证过的提交，安装结果最稳定：

```powershell
npx -y --package @deepseek-ai/dsh dsh plugin --profile web add "git+https://github.com/liubo2355-hub/dsh-annotation.git#66a4c2d"
```

PR 合并到 `main` 后，可改用：

```powershell
npx -y --package @deepseek-ai/dsh dsh plugin --profile web add "git+https://github.com/liubo2355-hub/dsh-annotation.git"
```

安装过程中只会写入 DSH 的 `web` profile，不需要修改 DeepSeek Harness 本体源码，也不需要 API Key。

## 5. 打开 DeepSeek Harness

先直接访问：

```text
http://127.0.0.1:3080/
```

如果打不开且服务尚未运行，再执行：

```powershell
npx -y --package @deepseek-ai/dsh dsh web
```

如果终端提示：

```text
EADDRINUSE: address already in use 127.0.0.1:3080
```

说明 Harness 已经在后台运行，不要重复启动，直接打开上述网址即可。

## 6. 使用方法

### 添加到对话

1. 在助手回复中拖动选中文字。
2. 点击「添加到对话」。
3. 输入框顶部出现「1 条引用」。
4. 在输入框继续输入问题并发送。

### 添加批注

1. 选中文字后点击「批注」。
2. 输入说明，也可以留空只做标记。
3. 保存后原文出现高亮和蓝色编号。
4. 点击编号可以修改或删除批注。

### 删除引用

点击输入框中的「N 条引用」气泡，打开引用列表，然后删除指定条目。

## 7. 升级

重新执行安装命令即可更新 Git 版本：

```powershell
npx -y --package @deepseek-ai/dsh dsh plugin --profile web add "git+https://github.com/liubo2355-hub/dsh-annotation.git"
```

更新后重新启动 Harness，并在浏览器中按 `Ctrl+F5` 强制刷新一次。

## 8. 卸载

```powershell
npx -y --package @deepseek-ai/dsh dsh plugin --profile web remove @omdsh-dev/dsh-annotation
```

卸载后重启 Harness。

## 9. 常见问题

### 选中文字后没有按钮

- 确认选中的是助手回复，而不是输入框文字。
- 按 `Ctrl+F5` 刷新页面。
- 确认插件文件可以访问：

  ```text
  http://127.0.0.1:3080/plugins/@omdsh-dev/dsh-annotation/client.js
  ```

### 输入框不能继续输入

当前版本不会在输入框上叠加可交互浮层；如果仍出现问题，请关闭旧标签页，重新打开 Harness。

### 滚动时高亮出现在顶部栏或输入框里

当前版本已经加入顶部栏、输入框和通用遮挡检测。请确认安装的是提交 `66a4c2d` 或更新版本，并执行 `Ctrl+F5`。

### 右侧栏没有「添加到对话/批注」

本插件只识别带有 `data-dsh-annotation-source` 的右侧内容区域。需要同时安装兼容版右侧栏插件；这不是 DeepSeek Harness 核心故障。

## 10. 安全与隐私

- 仓库不包含 API Key。
- 插件不会上传本机配置、Harness 日志或工作区文件。
- 引用内容只在当前浏览器会话中整理，并在发送时交给当前 Harness 会话。
- 插件是浏览器端 bundle，不修改 DeepSeek Harness 核心文件。

