---
name: "rea-video"
repo_url: "https://github.com/JuneYaooo/rea-video"
article_url: ["https://www.reavideo.ai", "https://videomd.github.io/videomd/"]
category: "ai-llm"
tags: ["Agent","Skill","视频逆向","分镜拆解","ffmpeg","VLM","VIDEO.md","AIGC检测","字幕OCR","Remotion","Python"]
language: "Python"
stars: 15534
status: "收藏"
date_added: "2026-12-02"
---

## 一句话
视频制作的**逆向工程工具**——把一条视频逐镜头拆开，判定每一镜是实拍、AI 生成、3D 渲染还是代码模板渲染，再给出可执行的复刻方案；以 **Agent Skill + CLI** 形式交付，产物是给 agent 读的分层 `VIDEO.md` 和给人看的 `report.html`。

## 内容与亮点
- **11 类镜头来源判定**：实拍 / 影视片段 / AI 视频 / 数字人 / 3D 渲染 / 2D 动画 / 定格动画 / 代码模板渲染 / 录屏截图 / 静态图推拉 / 静帧；实拍镜头再判有没有被 AI 加工（换脸、对口型、风格化、换背景），填进 `ai_edits`
- **后期叠加层**：逐句字幕时间轴（可导 SRT / ASS）、颜色描边关键词高亮、花字、章节牌、贴纸 / GIF / 表情包 / 画中画、版式模板，以及哪些音效卡在文字弹出上
- **声音分层**：人声是 TTS 还是真人、BGM 风格 / BPM / 段落、音效的时间点与对应画面事件、切镜是否卡拍；重点是判断**声音是 AI 生成还是现成素材**，不确定就标「待确认」并给确认方法
- **双产物 + 分层阅读**：`VIDEO.md`（卡片 + 概览 + 地图，约 2k token 先读，再按需展开 `video/timeline.md` → `video/shots/<编号>.md`）给 agent，`report.html` / PDF 给人；明确要求「不要读几十万字的 `breakdown.json`」
- **证据优先原则**：每个结论必须带证据，判不了就写「实拍还是 AI 待确认（倾向 AI 70%）」，禁止编一个确定答案
- **VLM 可选不强制**：不配 VLM 靠像素统计、帧率、OCR、元数据也能跑完，只是实拍 / AI / 3D 的区分明显变弱；agent 自己能看图时就是这次的 VLM
- **魔术 / 高光专项**：逐帧找魔术揭秘的变化点并给慢放片段；可按需抓反转、高潮、穿帮
- **工程体量**：988 个文件，`skills/rea-video/SKILL.md` 22 KB + 11 篇 `references/`（taxonomy 16 KB、remake、audio、review、setup 等），一个 Python CLI 承载确定性部分（ffmpeg 抽帧、OCR、ASR、镜头检测），skill 承载判断

## 如何使用
```bash
# 依赖：ffmpeg、Python ≥ 3.10（可选 [ocr] 字幕识别、[asr] 语音识别）
pipx install "rea-video[ocr] @ git+https://github.com/JuneYaooo/rea-video"
rea-video --help
```
```bash
# ① 小格总览图定切点 ② 拆解 ③ 看紧凑摘要
rea-video survey ref.mp4 -o out/ref
rea-video decompose ref.mp4 -o out/ref --env-file .env --vlm --lang zh --ocr-lang zh
rea-video summary out/ref/breakdown.json
```
装 Skill 有两种：仓库带 `.agents/plugins/marketplace.json` / `.claude-plugin` / `.codex-plugin` 三套清单，可直接 `claude plugin marketplace add` / `codex plugin marketplace add`；也可以 `bash scripts/install_skill.sh` 把 `skills/rea-video` 链到各 agent 的技能目录。VLM 走 `GEMINI_API_KEY` 或 `REA_VLM_BASE_URL` / `REA_VLM_API_KEY` / `REA_VLM_MODEL`（可逗号分隔多个模型，前一个失败自动换下一个），密钥只放 `.env`，不要进对话。

## 对我的价值
我不做短视频，拆片本身用不上——**收藏它是因为它是「重流程打包成 agent skill」的范本**：确定性计算（ffmpeg / OCR / ASR / 镜头检测）沉到 CLI，判断与取舍写在 skill 和 `references/` 里，输出再按「agent 读的 / 人读的」拆成两份，且给 agent 一份 2k token 的入口索引控制上下文。这套分层 + 证据优先 + 「待确认」的写法，可以直接搬到我的投研流程（比如把一份年报拆成「确定性抽取 + 判断层 + 分层索引」）。真正要做短视频复刻时，一条 `pipx install` 就能上。

## 实践心得（待实践）
> 用户手动实践后，把踩坑、结论、是否推荐写在这里。未实践前保留「待实践」。
