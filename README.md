# transcribe-skill 🎙️

A [Claude Code](https://claude.com/claude-code) skill for **free, private, on-device audio transcription** on Apple Silicon Macs, powered by [mlx-whisper](https://github.com/ml-explore/mlx-examples/tree/main/whisper).

Record a voice memo on your iPhone → AirDrop it to your Mac → say `/transcribe` in Claude Code → get an accurate transcript, subtitles (SRT), and a meeting summary. **Audio never leaves your machine** — no cloud APIs, no cost, safe for confidential recordings.

日本語の解説は下にあります（[日本語](#日本語)）。

## Why this instead of cloud transcription?

- **Private** — everything runs locally via Apple's MLX framework
- **Free** — no API keys, no per-minute billing
- **Accurate** — `whisper-large-v3-turbo` beats the built-in transcription in Teams and stock phone voice apps
- **Fast** — roughly 1/20 of the recording length on an M-series Mac (80-min meeting → ~4 min)
- **Battle-tested prompts** — includes hallucination detection and the hard-won lesson to never force `--language`

## Requirements

- Apple Silicon Mac (M1 or later)
- [Claude Code](https://claude.com/claude-code)
- Python 3.9+ with `mlx-whisper`: `pip install mlx-whisper`
- `ffmpeg`: `brew install ffmpeg`

The Whisper model (~1.6 GB) downloads automatically on first run.

## Install

```bash
git clone https://github.com/katsu9999/transcribe-skill.git
mkdir -p ~/.claude/skills
cp -r transcribe-skill/skills/transcribe ~/.claude/skills/transcribe
```

Then in any Claude Code session:

```
/transcribe
```

or point it at a file:

```
/transcribe ~/Downloads/meeting.m4a
```

## What the skill does

1. Finds the most recent audio file in `~/Downloads` (or uses the path you give it)
2. Checks duration and estimates processing time
3. Asks about the language — or auto-detects (never force-guesses; wrong language = hallucination loop)
4. Transcribes with `whisper-large-v3-turbo`, loop-protection flags on
5. Runs a repetition-based hallucination check on the output
6. Drops `_transcript.txt` and `_transcript.srt` into Downloads, ready to AirDrop back
7. Summarizes the recording: topics, decisions, open questions, action items

## License

MIT

---

## 日本語

iPhoneのボイスメモをAirDropでMacに送り、Claude Codeで `/transcribe` と打つだけで、高精度な文字起こし・字幕（SRT）・内容サマリーが手に入ります。

- **完全ローカル処理** — 音声はMacの外に出ません（機密録音OK・API課金なし）
- **高精度** — `whisper-large-v3-turbo` はTeamsやスマホ標準の文字起こしより明確に上
- **高速** — M系チップで録音時間の約1/20（80分会議→約4分）
- **事故対策込み** — 言語の決め打ちによるハルシネーションループの検出・回避手順を内蔵

### インストール

```bash
git clone https://github.com/katsu9999/transcribe-skill.git
mkdir -p ~/.claude/skills
cp -r transcribe-skill/skills/transcribe ~/.claude/skills/transcribe
```

あとは Claude Code で `/transcribe` と入力するだけです。

### 必要環境

- Apple Silicon Mac（M1以降）
- Claude Code
- `pip install mlx-whisper`
- `brew install ffmpeg`
