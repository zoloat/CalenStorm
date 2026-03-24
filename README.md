# CalenStorm 🗓️⚡

**あなたのGoogleカレンダーは、ブレインストーミングエンジンだった。**

---

## これは何？

CalenStormは、**Googleカレンダーをデータベースとして使う**AIブレインストーミングシステムです。

MDファイルを1枚AIに渡すだけで、複数のペルソナが1週間かけてお題を議論し、収束させます。

---

## なぜカレンダーなのか

出発点はシンプルな問いでした。

> **スマートフォンのAIアプリで、ちゃんとしたブレインストーミングができないか？**

PCであれば専用DBを立てて、専用UIを作って、専用エンジンを組めばいい。  
でもモバイルアプリにはそんなものはない。

あるのは、Googleカレンダーだけ。

だったらカレンダーをDBとして使えばいい——この発想がCalenStormの出発点です。

カレンダーは単なる予定管理ツールではありませんでした。  
イベントにタイトル・説明・日時・色を持ち、APIで読み書きでき、セッションをまたいで状態が保持される。  
**DBとして使うのに必要な条件を、すでに全部持っていた。**

制約から生まれた設計が、そのままCalenStormのアイデンティティになっています。

---

## 仕組み

Googleカレンダーの**2050年**（未来の空き週）を1セッション分のストレージとして使います。

```
【1週間の構造】
月〜土：各ペルソナがお題について発散（終日イベント＝ペルソナ定義、時間枠イベント＝発言）
日　　：進行統合役が全員の意見を整理し、収束度を判定
```

セッションが途中で終わっても、カレンダーに書き込まれた内容は残ります。  
翌日、別のAIセッションから「続きから」再開できます。

---

## 使い方

**必要なもの：**
- Claude.ai または Gemini（Googleカレンダー連携が有効なもの）
- Googleカレンダー
- このリポジトリの `SETUP.md`

**手順：**

1. `SETUP.md` をAIとのチャットに添付して送る
2. AIの説明を読んで「はい」と答える
3. `Q:` イベントのタイトルにお題を書く
4. 「1巡目を開始してください」と伝える
5. あとはAIにお任せ

**人間がやることはお題を書くだけです。**

---

## 対応AI

| AI | 対応状況 |
|----|---------|
| Claude.ai（モバイル・デスクトップ） | ✅ 動作確認済み |
| Gemini Advanced | ✅ カレンダー連携あり・動作確認済み |
| Gemini（無料版） | △ トークン切れの場合は翌日継続可能 |
| ChatGPT | ❌ カレンダー連携なし |

---

## ペルソナ構成（デフォルト）

| 曜日 | ペルソナ | 役割 |
|------|---------|------|
| 月 | 楽観派 | 可能性・推進力 |
| 火 | 懐疑派 | リスク・反証 |
| 水 | 実務家 | 実装・コスト・現実的制約 |
| 木 | 未来人 | 10年後からの長期視点 |
| 金 | 素人 | 専門知識ゼロの純粋な疑問 |
| 土 | 入替枠 | お題に応じて変更可 |
| 日 | 進行統合役 | 統合・収束判定（必ず最後） |

---

## ライセンス

MIT

---

---

# CalenStorm 🗓️⚡

**Your Google Calendar was a brainstorming engine. You just didn't know it yet.**

---

## What is this?

CalenStorm is an AI-powered brainstorming system that **uses Google Calendar as its database**.

Just hand an AI one Markdown file. Multiple personas will debate your topic over the course of a week and converge on answers.

---

## Why Calendar?

It started with a simple question:

> **Can you run a proper brainstorming session from a smartphone AI app?**

On a PC, you'd set up a dedicated database, build a dedicated UI, wire up a dedicated engine. Fine.  
But on a mobile AI app, none of that exists.

What does exist? Google Calendar.

So — what if Calendar *is* the database?

That single idea is where CalenStorm begins.

It turns out Google Calendar was never *just* a scheduling tool.  
Events carry a title, description, timestamp, and color. They're readable and writable via API. State persists across sessions.  
**Everything you need from a database, Calendar already had.**

A constraint became a design. That design became CalenStorm's identity.

---

## How it works

CalenStorm uses a **week in 2050** (an empty future week) as storage for one session.

```
[Weekly structure]
Mon–Sat : Each persona responds to the topic
          (all-day event = persona definition, timed event = their output)
Sun     : The Facilitator synthesizes all responses and decides: continue or done
```

If a session is interrupted mid-way, everything written to Calendar stays there.  
The next day, a fresh AI session can pick up exactly where it left off.

---

## Usage

**Requirements:**
- Claude.ai or Gemini (with Google Calendar integration enabled)
- Google Calendar
- `SETUP.md` from this repository

**Steps:**

1. Attach `SETUP.md` to your AI chat and send it
2. Read the AI's explanation and reply "yes"
3. Write your topic in the title of the `Q:` calendar event
4. Say "Start round 1"
5. Leave the rest to the AI

**Your only job is to write the topic.**

---

## Supported AI

| AI | Status |
|----|--------|
| Claude.ai (mobile & desktop) | ✅ Confirmed working |
| Gemini Advanced | ✅ Calendar integration available, confirmed working |
| Gemini (free) | △ May hit token limits; resume next day using saved Calendar state |
| ChatGPT | ❌ No Calendar integration |

---

## Default Personas

| Day | Persona | Role |
|-----|---------|------|
| Mon | Optimist | Possibilities, momentum |
| Tue | Skeptic | Risks, counterarguments |
| Wed | Pragmatist | Implementation, cost, constraints |
| Thu | Futurist | Long-term view from 10 years out |
| Fri | Novice | Pure curiosity, zero assumptions |
| Sat | Wildcard | Swappable based on topic |
| Sun | Facilitator | Synthesis and convergence (always last) |

---

## License

MIT
