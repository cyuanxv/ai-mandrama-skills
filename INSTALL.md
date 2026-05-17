# 安装与故障排查

## 前置依赖完整清单

### 1. Claude Code

官方安装见 https://claude.com/claude-code 。本仓库的 skill 自动被 Claude Code 加载,无需任何额外注册步骤——只要 skill 文件夹在 `~/.claude/skills/` 下,description 触发关键词命中,Claude 自动调用。

### 2. Dreamina CLI(必需,如要生图生视频)

**官方安装**:见字节即梦 [dreamina.com](https://dreamina.com) 开发者文档。

**账号**:推荐 **maestro VIP 套餐**——本仓库的命令模板都按 maestro VIP 配置(`seedance2.0fast` 视频模型 / 模型 5.0 生图 / 高并发优先级)。普通用户 credit 不够跑 14 段视频。

**首次登录**:
```bash
dreamina login
# 或 headless:
dreamina login --headless
dreamina login checklogin --device_code=<device_code>
```

**验证**:
```bash
dreamina user_credit          # 看余额
dreamina list_task --gen_status=success | head    # 看任务历史
```

### 3. Python 3.10+

macOS 自带 Python 3.12 即可。检查:
```bash
python3 --version  # 应 ≥ 3.10
```

### 4. edge-tts(免费中文 TTS)

```bash
pip3 install edge-tts
edge-tts --list-voices | grep -E "zh-CN" | head -10
```

**预期输出**(实际可用的中文 voice):
```
zh-CN-XiaoxiaoNeural    Female    News, Novel       Warm
zh-CN-XiaoyiNeural      Female    Cartoon, Novel    Lively
zh-CN-YunjianNeural     Male      Sports, Novel     Passion
zh-CN-YunxiNeural       Male      Novel             Lively, Sunshine
zh-CN-YunxiaNeural      Male      Cartoon, Novel    Cute
zh-CN-YunyangNeural     Male      News              Professional, Reliable
```

### 5. ffmpeg(必需)

**macOS**:
```bash
brew install ffmpeg
```

**重要**:**建议升级到最新版**。本仓库已知 2018 年的 N-92585 老版本会:
- amix 滤镜不识别 `normalize=` 参数 → 报 "Option 'normalize' not found"
- 部分新滤镜功能缺失

**验证**:
```bash
ffmpeg -version | head -1  # 输出版本号
ffmpeg -filters | grep amix  # 应有 amix 滤镜
```

### 6. 系统字体(中文字幕渲染)

macOS 自带 **STHeiti Medium.ttc**(`/System/Library/Fonts/STHeiti Medium.ttc`)——本仓库默认用它渲染中文字幕。

**验证**:
```bash
ls -la "/System/Library/Fonts/STHeiti Medium.ttc"  # 应存在
# 测试 ffmpeg drawtext 能否渲染中文
ffmpeg -f lavfi -i "color=c=black:s=400x200:d=1" \
  -vf "drawtext=fontfile=/System/Library/Fonts/STHeiti\\ Medium.ttc:fontsize=48:fontcolor=white:x=(w-tw)/2:y=(h-th)/2:text='测试中文'" \
  -frames:v 1 /tmp/test_chinese.png 2>&1 | tail -3
open /tmp/test_chinese.png  # 应看到清晰的"测试中文"四字
```

Linux 上需要装中文字体包(`fonts-noto-cjk` 之类)+ 替换 SKILL.md 里的 fontfile 路径。

---

## Skills 安装

### 方案 A:软链(推荐)

```bash
cd ~
git clone https://github.com/cyuanxv/ai-mandrama-skills.git

mkdir -p ~/.claude/skills
ln -s "$(pwd)/ai-mandrama-skills/skills/ai-mandrama-pipeline" ~/.claude/skills/ai-mandrama-pipeline
ln -s "$(pwd)/ai-mandrama-skills/skills/edge-tts-chinese-roleplay" ~/.claude/skills/edge-tts-chinese-roleplay
```

优点:`git pull` 拉新版直接生效。

### 方案 B:复制(简单)

```bash
git clone https://github.com/cyuanxv/ai-mandrama-skills.git /tmp/ai-mandrama-skills
cp -r /tmp/ai-mandrama-skills/skills/* ~/.claude/skills/
```

### 验证已注册

打开 Claude Code,任意目录里输入:
```
我要做 AI 漫剧第一集
```

如果触发了 `ai-mandrama-pipeline`(Claude 主动给出 SOP 9 阶段 / 项目目录结构 / dreamina 命令),说明 skill 已加载。

或者直接看:
```bash
ls -la ~/.claude/skills/ | grep -E "ai-mandrama|edge-tts"
```

---

## 常见故障

### 1. Claude 没触发对应 Skill

- 检查 `~/.claude/skills/<skill-name>/SKILL.md` 文件存在 + frontmatter `name` 字段正确
- 用更具体的触发关键词:"用 Dreamina CLI 做中文漫剧" / "edge-tts 中文角色化配音"
- Skill 描述里的关键词命中是模糊匹配,如果你的表达完全不在 description 里出现,可能漏触发

### 2. dreamina 命令报 `1015 login error`

```bash
dreamina relogin  # 强制重新 OAuth
```

### 3. dreamina image2video 报 `ExceedConcurrencyLimit`

服务端单用户视频任务并发上限 = 1。**修复**:等当前任务完成再提下一个。本仓库 SKILL.md 内的 `i2v_polling.py` 已正确处理这个限制。

### 4. dreamina 5.0 长 prompt 报 `final generation failed`

**审查触发**:"末世废土"+"战术腰带"+"军靴" 这种"危险词"组合 + 长 prompt(>200 字)容易触发。**修复**:
- 缩短 prompt
- 改用 4.6 模型
- 或者用 `image2image` 拿同角色三视图当锚定换装(规避词审查)

### 5. ffmpeg amix 报 `Option 'normalize' not found`

老版 ffmpeg (2018 年 N-92585) amix 不识别 `normalize=` 参数。**修复**:
- 删掉 `normalize=0` 参数(amix 默认 normalize=1)
- 改用 `volume=N` 手动补回自动衰减(N 段输入用 `volume=N`)

或者升级 ffmpeg:
```bash
brew upgrade ffmpeg
```

### 6. ffmpeg 烧字幕,中文变方块 □□□

**原因**:用 `subtitles=` 滤镜(libass)+ ASS 字幕里指定的中文字体在 macOS 的 fontconfig 未注册。

**修复**:改用 `drawtext` 滤镜 + textfile + 直接字体路径(STHeiti Medium.ttc)。详见 `skills/ai-mandrama-pipeline/SKILL.md` 的"中文字幕渲染"段落,内含完整模板。

### 7. edge-tts 生成的 mp3 时长是 0

可能原因:
- 网络问题导致 fetch 失败 → 重试
- voice 名拼错 → `edge-tts --list-voices | grep zh-CN` 校对
- 文本含非常规字符 → 用纯中文 + 标准标点(逗号/句号/感叹号/问号)

### 8. macOS `say -v Reed` 生成空音(0.02s)

**macOS say 中文 voice 实际只有 Tingting (zh_CN) 和 Sinji (zh_HK) 真正能合成**——其他 Reed/Eddy/Sandy/Rocko/Flo/Grandma/Grandpa/Shelley 都是"列得出来但合不出"。**用 edge-tts 替代**(见 skill B)。

### 9. 项目目录结构必须严格遵循吗

不必。SKILL.md 里推荐的 `00_剧本/ 01_分镜表/ ...` 结构是为了让 Claude 自动找到上下游素材。如果你想用别的结构,在跟 Claude 沟通时明确说明即可。

---

## 升级

```bash
cd /path/to/ai-mandrama-skills
git pull
# 如果用方案 A(软链),无需额外操作
# 如果用方案 B(复制),重新 cp -r 一次
```

---

## 卸载

```bash
rm ~/.claude/skills/ai-mandrama-pipeline
rm ~/.claude/skills/edge-tts-chinese-roleplay
```

(软链可以直接 `rm` 链接本身,不影响仓库源文件。)
