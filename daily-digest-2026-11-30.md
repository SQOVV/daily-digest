# My Daily Digest - 2026-11-30

> Sources: GitHub Search, GitHub Trending, Hacker News

---

## GitHub 热门开源项目

> 说明：近7天新创建的 GitHub 仓库，按 Star 增长速度排名。适合发现新兴工具、热门框架和有趣的开源项目。

1. ### [trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA)

VIctory (Xbox Series compatibility layer) tuned for NVIDIA RTX cards: Series X at 2560x1440 with DLSS, about 26-30 fps o...

? 9998  |  ?? Rust  |  _GitHub Search_  `compatibility-layer` `directx-12` `dlss` `frame-generation` `nvidia`

2. ### [nexu-io/opengame](https://github.com/nexu-io/opengame)

The Super Game Agent — ship your first $100K game with AI. Unity & Unreal for 20+ coding agents (Claude Code, Codex, Dee...

? 3899  |  ?? TypeScript  |  _GitHub Search_  `agent-skills` `ai-agents` `ai-game-generator` `claude-code` `codex`

3. ### [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm)

Qwen3-0.6B inference (12 KB), bare-metal bootable OS (22 KB), and from-scratch Mini-GPT trainer with live Braille TUI (3...

? 3880  |  ?? Python  |  _GitHub Search_  `assembly` `avx2` `bare-metal` `llm` `machine-learning`

4. ### [Reukix/Reloc](https://github.com/Reukix/Reloc)

iOS accessory-level location simulator(iAP2 / MFi-v3 / NMEA)

? 3745  |  ?? Swift  |  _GitHub Search_  

5. ### [fxceless/victory-fork](https://github.com/fxceless/victory-fork)

Work-in-progress fork of VIctory: getting an Xbox Series title to render and run on a Windows PC. No game files.

? 3398  |  ?? Rust  |  _GitHub Search_  

6. ### [gary23w/f-ck_data_brokers](https://github.com/gary23w/f-ck_data_brokers)

f*ck_data_brokers.py is a free, open-source Python script that sends opt-out and deletion requests to data brokers on yo...

? 2613  |  ?? Python  |  _GitHub Search_  `ccpa` `cli` `data-brokers` `data-deletion` `gdpr`

7. ### [Leaf82770/windows-mica-backdrop-customizer](https://github.com/Leaf82770/windows-mica-backdrop-customizer)

Free Windows 11 desktop app to customize Mica, Acrylic, and system backdrop effects for Win32 applications.

? 1900  |  ?? C#  |  _GitHub Search_  `acrylic` `backdrop` `customization` `desktop` `desktop-app`

8. ### [quartzdev666/windows-pdf-editor](https://github.com/quartzdev666/windows-pdf-editor)

Free open-source Windows PDF editor to merge, split, rotate, crop, reorder and organize PDF pages with a visual interfac...

? 1846  |  ?? Python  |  _GitHub Search_  `desktop-application` `document-editor` `document-management` `gtk` `gtk3`

9. ### [Codelab781/windows-clipboard-sync-manager](https://github.com/Codelab781/windows-clipboard-sync-manager)

Free open-source clipboard manager for Windows with cross-device sync, clipboard history, and text, image & file sharing...

? 1831  |  ?? C#  |  _GitHub Search_  `avalonia` `clipboard` `clipboard-history` `clipboard-manager` `clipboard-sharing`

10. ### [ZigZagBoi1/ScarlettPort](https://github.com/ZigZagBoi1/ScarlettPort)

Native PC port layer for an Xbox Series X|S title: the game's x64 code runs on your CPU and its RDNA2 GPU code is recomp...

? 1769  |  ?? Rust  |  _GitHub Search_  `amd` `compatibility-layer` `d3d12` `directx12` `dxil`

---

## Hacker News 热门讨论

> 说明：Hacker News 社区当前最热的讨论帖，涉及技术趋势、新工具发布和程序员热点话题。

- [Sudoku's Hidden Rule](https://cyrusjavan.com/posts/solving-with-uniqueness/)  ?211  by _multifasciatus_
- [The state of Rust allocators in 2026: stabilised](https://cetra3.github.io/blog/state-of-allocators-2026-finally-stabilised/)  ?83  by _fanf2_
- [Claude and I found a dwarf planet candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate)  ?352  by _nhatcher_
- [Post-quantum encryption adoption](https://radar.cloudflare.com/post-quantum)  ?257  by _mfiguiere_
- [Self-hosted software development factory](https://kudmitry.com/articles/self-hosted-software-development-factory/)  ?181  by _ingve_

---

## Codex 实用 Skills

> 说明：Codex Skills 是可复用的 AI 行为指南，安装后可在对话中直接调用。安装：codex install <skill-name>

| Skill | 能干什么 |
|-------|----------|
| `build-web-apps` | Frontend app builder - Build frontend apps with AI |
| `agent-browser` | Browser automation CLI |
| `figma` | Figma design to code workflow |
| `notion-knowledge-capture` | Capture conversations into structured Notion pages |
| `yeet` | One-click Stage-Commit-Push-PR workflow |
| `gh-fix-ci` | Debug GitHub Actions CI failures |
| `mcp-builder` | Guide for creating high-quality MCP Servers |
| `diagnose` | Structured debugging loop for hard-to-reproduce bugs |
| `codebase-migrate` | Large-scale codebase migration / multi-file refactoring |
| `transcribe` | Transcribe audio to text with speaker diarization |

---

## Codex 学习资料

> 说明：Codex 学习资料汇总。建议从 Karpathy 编码准则开始读，它能帮你写出更简洁、更可靠的代码。

- **Karpathy Coding Guidelines** - Reduce common LLM coding mistakes, emphasizing simplicity and precision
- **Using-Superpowers** - Checklist before starting long tasks
- **AGENTS.md Spec** - Repository-level instruction files guiding AI agent behavior
- **Skill-Creator Workflow** - Encapsulate repeated workflows as reusable Skills

---

## 常用链接

> 说明：日常开发常用工具和社区入口。

- [Codex GitHub](https://github.com/openai/codex)
- [OpenAI Docs](https://platform.openai.com/docs)
- [GitHub Trending](https://github.com/trending)
- [Hacker News](https://news.ycombinator.com)

---

## 常用命令

> 说明：本项目相关命令速查。可将 python digest.py 加到定时任务或 GitHub Actions 实现每日自动生成。

```
# Generate digest
python digest.py

# Start dashboard server
python digest.py --serve

# Open dashboard
http://localhost:8080
```

---

## Notes

> (write your notes here)
