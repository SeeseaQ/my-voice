# my voice · De-AI Writing (Chinese)

Turn AI-sounding Chinese back into something that sounds like a person — specifically, like me.

**Loads automatically whenever you write or edit Chinese**: Xiaohongshu posts, podcast show notes, resume "About" sections, work messages, diary notes. It reads my style profile first, then applies the de-AI rules: fewer clichés, no formulaic parallelism, concrete details, no sermon-like endings.

[中文 README](./README.md)

---

## Before / After

**Before (AI flavor)**

> 本期《空气凤梨计划》的第三期，我请到了一位能量简直要溢出屏幕的女孩——邱邱。她3岁学舞，大学兼职，毕业两年就做到了街舞校长；她为了更大的世界，仅用3天时间裸辞并决定定居上海。
>
> 这期节目，我们聊了该如何面对父母“超载”的爱？聊聊她从街舞老师转向户外行业、成为门店跑者顾问的经历。

**After (my voice)**

> 《空气凤梨计划》第三期，我请来了邱邱。
>
> 她 3 岁开始学舞，大学时兼职，毕业两年就做到了街舞校长。后来为了更大的世界，她只用 3 天时间裸辞，决定定居上海。
>
> 这期节目里，我们聊了怎么面对父母“超载”的爱，也聊了她从街舞老师转行到户外行业、成为门店跑者顾问的经历。

What changed:

- Dropped the em-dash and the cliché "energy overflowing the screen"
- Broke the "from … to …; from … to …" parallel
- Turned the rhetorical question into a statement
- Merged the repeated "她…她…" into one sentence

---

## What's inside

| File | Purpose |
| --- | --- |
| `SKILL.md` | Playbook: workflow, core rules, fact-safety limits, pre-delivery checklist |
| `references/ai-smell.md` | AI-flavor blacklist: clichés, template sentences, structure & tone issues |
| `references/my-voice.md` | My voice profile: three registers, verbal tics, sample sentences |

## Install

See [docs/一键安装.md](./docs/一键安装.md) or add the `my-voice/` folder to your agent's skills directory:

```bash
git clone https://github.com/SeeseaQ/my-voice.git
cp -r my-voice ~/.claude/skills/my-voice
```

## Directory

```
my-voice/
├── SKILL.md
├── README.md
├── README_EN.md
├── docs/一键安装.md
└── references/
    ├── ai-smell.md
    └── my-voice.md
```
