# AI 短剧分镜导演

`ai-video-director` 是一个 Codex Skill，把创意、剧本或已有片段整理成可直接复制到 AI 视频平台的逐镜提示词。它覆盖剧本拆解、分段与接戏、视听设计、表演、对白卡词和提示词审核，内置小云雀与 Seedance 工作流程。

## 安装

将仓库克隆为用户目录下的 `.agents/skills/ai-video-director`。

PowerShell

```powershell
git clone https://github.com/sanda-tt/ai-video-director.git "$HOME/.agents/skills/ai-video-director"
```

macOS / Linux

```bash
git clone https://github.com/sanda-tt/ai-video-director.git ~/.agents/skills/ai-video-director
```

在 Codex 中输入 `$ai-video-director`，然后附上创意、剧本或待修改的提示词。

## 使用示例

> $ai-video-director 把这段剧本拆成小云雀可独立生成的多镜头段。保留原台词，给出每镜时长，在角色看见关键证据时切到近景。

## 许可证

仓库自编内容采用 [MIT](LICENSE)。[情绪表演参考](references/emotion-performance.md)采用 CC BY 4.0，文件内注明原作和改编内容。
