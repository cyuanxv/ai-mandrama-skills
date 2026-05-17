# 贡献指南

欢迎贡献!本仓库面向 AI 漫剧创作者,期待大家把自己踩到的坑沉淀回来。

## 贡献什么

### 1. 新的踩坑(最高价值)

跑通流程时碰到的报错 + 修复方案。提交方式:

- **小问题**(单一命令/参数):直接 PR 加进对应 SKILL.md 的"关键踩坑速查"段
- **大问题**(架构性):先 Issue 描述场景,讨论后再 PR

格式参考已有踩坑(例:"libass 中文字幕方块" → 修复:`drawtext + textfile + STHeiti.ttc`)。

### 2. 新的剧种/题材范例

跑通了"古风"、"科幻"、"校园"等不同题材?把完整复盘做成 `examples/case-study-<剧名>.md` 提交。

格式参考 `examples/case-study-末世招队员第一集.md`,关键章节:
- 项目背景 + 输入素材
- 工具栈
- 制作流程 + 关键决策(风格选型、声线分配、节奏)
- 关键踩坑
- Credit 与时间统计
- 最终交付清单
- 后续优化方向

### 3. 跨平台支持

- Linux 上的字体路径与字幕渲染适配
- Windows 上的 PowerShell 命令模板
- 提交对应 SKILL.md 的 platform-specific section

### 4. Skill description 触发改进

发现"我说了 X 但 Skill 没触发" / "Skill 误触发场景 Y"——提 Issue 给出具体场景,我们调整 description 关键词。

## 不接受什么

- **真人短剧/混剪**(本仓库纯 AI 生成场景)
- **ins 投放 niche / TikTok 投流**(场景不同,请提交到对应 sibling 仓库如 jimeng-multishot-replicate)
- **商业付费配音工具集成**(本仓库定位免费方案)

## 提交流程

```bash
# 1. Fork 仓库
# 2. clone 自己的 fork
git clone https://github.com/<你的用户名>/ai-mandrama-skills.git

# 3. 创建分支
git checkout -b feat/add-<topic>

# 4. 改完后提交
git add .
git commit -m "feat: add <一句话描述>"

# 5. push 到自己的 fork
git push origin feat/add-<topic>

# 6. 在 github 上开 PR
```

## PR 检查清单

- [ ] 改动小且聚焦(每个 PR 一个主题)
- [ ] 不引入新的不必要依赖(优先用 ffmpeg / Python 标准库 / pip 上免费包)
- [ ] 中文 SKILL.md 描述使用大白话 + 表格 + 命令模板(用户是 PM 非程序员)
- [ ] 涉及命令的改动有"踩坑前 → 修复后"对照
- [ ] 真实跑通过(贴出至少一次实际执行的截图或命令日志)

## 风格指南

### Skill 描述写法

参考 `~/.claude/skills/feishu-doc-to-skill/stage3_skillify.md` 的"步骤 2:写 description"——核心是**告诉 Claude 在用户说什么时该想起来用这个 Skill**,不是堆砌"本 Skill 提供 X"。

### 命令模板

- 给完整 bash/python 命令,不要"如何 X 留作练习"
- 关键参数前加注释解释
- 危险操作(`rm -rf` 等)显式说明

### 表格优先于段落

PM 用户更容易扫读表格。优先用 markdown 表格归纳:
```markdown
| 输入 | 参数 | 效果 |
|---|---|---|
| 阳光男主 | YunxiNeural | 小说男主,活泼 |
```

## 反馈渠道

- **Issue**:https://github.com/<你的用户名>/ai-mandrama-skills/issues
- **新踩坑分享**:Discussion 区开"踩坑日记"贴
