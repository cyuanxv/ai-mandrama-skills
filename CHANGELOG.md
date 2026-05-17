# Changelog

## v1.0.0 (2026-05-18)

**首次发布**——基于《末世招队员》第一集端到端制作经验沉淀。

### Skills

- **`ai-mandrama-pipeline`** — 中文 AI 漫剧端到端流水线
  - SOP 9 阶段流程图 + 项目目录结构规范
  - 角色三视图迭代心法(写实 → 二次元 → 治愈系三版迭代经验)
  - image2image 锚定规则(有人物镜头必须 i2i + 三视图作参考)
  - Dreamina CLI 10 项关键踩坑速查
  - 后台 polling + watchdog 无人值守架构(`i2v_polling.py` + `watchdog_v4.sh`)
  - ffmpeg master 5 步拼接 pipeline(176 行完整脚本)
  - drawtext 中文字幕方案(libass 方块修复)
  - 9:16 竖版自动适配

- **`edge-tts-chinese-roleplay`** — 中文 SSML 角色化 TTS
  - macOS `say` 90% 中文 voice 是空音的诊断方法
  - 4 类标配角色声线(Yunxi 男主 / Yunjian 反派 / Yunxia 配角 / Xiaoxiao 旁白)
  - 6 类情绪 rate/pitch 速查表
  - ffmpeg adelay+amix 多段合视频模板
  - ffmpeg 老版 amix `normalize=` 不识别踩坑修复

### Documentation

- `README.md` — 项目主介绍 + 快速开始
- `INSTALL.md` — 详细安装与故障排查(9 类常见问题)
- `examples/case-study-末世招队员第一集.md` — 5 小时端到端实战复盘(Credit/时间/踩坑详单)
- `LICENSE` — MIT
- `.gitignore` — 排除运行时产物、大体积二进制

### 已知限制

- 当前仅在 macOS 上完整测试。Linux/Windows 上字体路径与字幕渲染需要调整(替换 `STHeiti Medium.ttc` 为系统对应中文字体)。
- 视频生成依赖 dreamina maestro VIP 账号,免费版 credit 不够跑 14 段。
- BGM 是 ffmpeg sine 合成的占位 ambient,正式发布前建议在剪映里换专业曲。

### 后续 roadmap

- [ ] Linux 字幕渲染适配(Noto Sans CJK)
- [ ] 字节火山引擎 TTS 接入(商用配音演员替代 edge-tts)
- [ ] 首尾帧素材衔接技巧(SOP 阶段 7,本版跳过)
- [ ] 多集 batch 生产工作流
- [ ] 剪映工程文件(.draft)自动导出
