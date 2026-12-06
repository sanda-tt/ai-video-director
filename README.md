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

## Agent 快速使用

已安装到 Codex 时，直接复制下面这段，并替换方括号里的内容。

```text
$ai-video-director
把下面的剧本拆成适合小云雀独立生成的多镜头段。保留原台词，标明每镜时长，每个生成段输出一个可直接复制的提示词块。

剧本：[粘贴剧本或填写文件路径]
```

如果只有一句创意，也可以直接提交。已有片段需要修改时，贴上原提示词并写清要改的镜头。使用 Seedance 或其他平台时，把目标平台写进请求。有画幅、时长或必留台词要求时，也可以一并给出。

### 让其他 Agent 从仓库读取

将下面这段发给能够读取网页或本地仓库的 Agent。如果 Agent 无法打开 GitHub，请先克隆仓库，再将链接换成本地 `SKILL.md` 路径。

```text
请先读取 https://github.com/sanda-tt/ai-video-director/blob/main/SKILL.md，按其中的工作流程处理下方任务。根据任务读取 SKILL.md 链接的 references 文件。

任务：把下方创意整理成 Seedance 的逐镜视频提示词，每个生成段独立成块。
素材：[粘贴创意、剧本或原提示词]
```

## 许可证

仓库自编内容采用 [MIT](LICENSE)。[情绪表演参考](references/emotion-performance.md)采用 CC BY 4.0，文件内注明原作和改编内容。
