# TOKYO RAIN DRIVE / 東京雨景 — Development Log

**A Chill Taxi Ride Through Rainy Tokyo**

[Play the public Astra contest edition](https://tokyo-rain-astra.rivage2015.chatgpt.site/)

This repository documents how TOKYO RAIN DRIVE was developed through iterative conversation between its creator, Rivage, and AI. It is a **development-transcript repository**, not the game's source-code repository. The publicly playable game is linked above. Game source, if separately published, belongs at its own URL.

## How to read

No software installation or GitHub account is required to read the public Markdown files in a web browser. Begin with [PROMPTS.md](PROMPTS.md) for the chronological index, then open the original Japanese dialogue excerpts in [transcripts/](transcripts/). Each entry is labeled User or Assistant and timestamped. Numbering gaps mark omitted messages. GitHub's CSV preview also opens the [evidence/](evidence/) measurement files; they can be downloaded and read with Excel, Numbers or any text editor.

## Scope and authenticity

- First recovered conversation: 2026-12-13 (Japan Standard Time).
- Most recent recovered development conversation: 2026-12-30.
- 2,523 visible message records retrieved across selected ChatGPT/Work threads and the locally saved Codex Part 14 transcript; 1,886 entries retained in the public extracts.
- 474 entries were excluded for privacy, third-party material or relevance; 163 records had missing/unavailable text; 330 retained entries include link/identifier redactions; a further pass masked remaining local paths and interaction identifiers.
- Some original messages were not exposed in full by the conversation reader or were inaccessible. The index records the recovered scope rather than claiming to be a full account export. Tool calls, private reasoning, chats unrelated to making this game, private links, images and audio are not included.
- Earlier main-game development and the later contest-specific branch are distinct. Historical transcripts describe decisions at the time, not necessarily the current build. An assistant's implementation report is not independent evidence of a real-device test.

## Development stack

| Purpose | Software / technology |
|---|---|
| Primary development | ChatGPT, ChatGPT Work, Codex (including GPT-6.3 Astra in the development workflow), Reffi |
| AI collaboration | Claude, Grok Bot, used for supporting analysis and review |
| Browser game | JavaScript (ES modules), Three.js / WebGL, HTML, CSS, Web Audio |
| Development and tests | Node.js, Git, GitHub, Chrome/browser testing |
| Japanese voice | VOICEVOX:東北きりたん（ノーマル） |
| Promotional video work | Blender, FFmpeg |
| Geographic references | OpenStreetMap; Geospatial Information Authority of Japan (GSI) |
| Deployment | ChatGPT Sites; Cloudflare used for a separate historical demo |

The playable game runs in a compatible web browser; Node.js and the authoring software are not prerequisites to play.

## Voice / third-party rights

Japanese voice of Koharu: **VOICEVOX:東北きりたん（ノーマル）** (Tohoku Kiritan, Normal).

Koharu is an original game character. Her Japanese dialogue is synthesized using VOICEVOX, integrated into the playable game. The voice is credited separately from the original character art. This repository contains **no standalone voice assets, recordings, font binaries, map datasets, or game source/bundled assets**. Publication of these transcript excerpts does not grant rights to third-party assets, software, names or materials referenced in the dialogue. See the [VOICEVOX software terms](https://voicevox.hiroshiba.jp/term/) and [voice library terms](https://zunko.jp/con_ongen_kiyaku.html). Game asset rights are tracked separately; this README is not a blanket license clearance.

Other technology/data sources: [Three.js MIT license](https://github.com/mrdoob/three.js/blob/dev/LICENSE), [OpenStreetMap copyright and ODbL](https://www.openstreetmap.org/copyright), [GSI terms](https://www.gsi.go.jp/kikakuchousei/kikakuchousei40182.html), [Yuji fonts OFL](https://github.com/Kinutafontfactory/Yuji). Geographic data and fonts have their own conditions when redistributed.

---

## 日本語での読み方

ブラウザからこのREADMEを開き、[制作指示・会話の索引](PROMPTS.md)で時系列を確認し、各Markdownをクリックしてください。原文のうち公開対象とした制作会話を話者と日時付きで掲載しています。端末に特別なアプリを入れる必要はありません。CSVはGitHub上で閲覧でき、Excel・Numbers等でも開けます。

2,523件の取得記録から、私的な情報、第三者資料、取得不能な本文などを除き1,886件を掲載。未取得区間があるため、全会話の完全版ではありません。本編と応募版の経緯を区別し、実測資料は当時の記録（再試験ではない）として掲載します。制作に使った主なアプリ・技術は上表のとおりです。

音声クレジット：**VOICEVOX:東北きりたん（ノーマル）**。こはるのイラストはオリジナル。音声はゲーム体験の一部として使用し、ここでは音声素材を単体配布しません。

[制作会話の索引へ](PROMPTS.md) · [計測資料へ](evidence/README.md)
