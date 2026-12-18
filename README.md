> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

# Claude Demo Investment

**AI (Claude) invests a fictional ¥100,000 in Japanese stocks. A web app where you learn how investing works by reading its decisions every day.**

![version](https://img.shields.io/badge/version-1.7.0-blue)
![Node.js](https://img.shields.io/badge/Node.js-22.13%2B-339933?logo=node.js&logoColor=white)
![tests](https://img.shields.io/badge/tests-41%20passing-brightgreen)
![license](https://img.shields.io/badge/license-MIT-lightgrey)

Every day, Claude looks into **real stock prices and real news**, decides whether to buy, sell, or do nothing, and explains the reasoning in language beginners can follow.
As you watch the "Claude vs. Nikkei" matchup play out, you gradually pick up how news and stock prices are connected and how to think about investing.

*An educational web app where Claude manages a virtual ¥100,000 portfolio of Japanese stocks using real market data and news, and explains every decision for beginner investors.*

<p>
  <img src="docs/screenshot-desktop.png" alt="Home screen opened on a desktop" width="70%">
  <img src="docs/screenshot-mobile.png" alt="Home screen opened on a phone" width="25%">
</p>

## Contents

[Background](#background) ・ [Highlights](#highlights) ・ [Screens](#screens) ・ [Tech stack](#tech-stack) ・ [Architecture](#architecture) ・ [Where we put care](#where-we-put-care) ・ [Code worth a look](#code-worth-a-look) ・ [Getting started](#getting-started) ・ [Changelog](#changelog) ・ [Future plans](#future-plans) ・ [Detailed documentation](#detailed-documentation)

## Background

Once I started studying investing, I began checking the Nikkei chart every day — but I kept struggling with **"why did it go up today?"** and **"how does this news actually relate to stocks?"**

So I built this: let an AI really invest, and have it explain its reasoning every day. That way, the news → stock price connection should start to make sense on its own.
The money is fictional, but the stock prices and the news are real.

## Highlights

- 🥊 **Claude vs. the Nikkei**: A daily scoreboard shows whether "the stocks the AI picked" or "buy the Nikkei and forget about it" is ahead
- 📰 **See how news connects to stock prices**: Claude explains this week's events and schedule, sources included, as a chain of "what happens → where the money moves → how the Nikkei tends to react"
- 🧠 **Read the whole thought process**: Each report follows the order look at the market → research the news → think and decide → forecast
- 🎯 **Forecasts checked against real closing prices**: See in numbers how often Claude's forecasts, up to five days out, turned out right
- 🌏 **See the link to US stocks in numbers**: "If the US was up last night, will the Nikkei be up today?" — worked out from the last 60 days of real data
- 🔰 **Beginner friendly**: Tap a term to see what it means / the glossary grows every day / includes a guide to reading charts

## Screens

| News: events and "how they relate to stocks" | US & AI stocks: the connection to America |
|---|---|
| <img src="docs/screenshot-news.png" alt="News screen"> | <img src="docs/screenshot-uslink.png" alt="US & AI stocks screen"> |
| Items you've read get a "done" mark, and new ones get "NEW" | Sums up "what percentage of the time they normally move in the same direction" in three lines |

| Report: Claude's daily decisions |
|---|
| <img src="docs/screenshot-report.png" alt="Report screen" width="70%"> |
| Read the reasoning in the order look at the market → research the news → think and decide → forecast |

There are also tabs for the trade history, the glossary, and a guide to reading charts. On a phone you switch with the bottom tabs; on a PC, with the sidebar.

## Tech stack

| Category | What we used | Why we picked it |
|---|---|---|
| Backend | Node.js 22 / Express 5 | Write it in the same JavaScript as the frontend |
| Database | `node:sqlite` (built into Node.js) | SQLite with no extra install |
| Frontend | HTML / CSS / JavaScript ＋ Chart.js | Deliberately no framework, so the mechanics stay understandable |
| AI | Claude Code headless mode (`claude -p`) | A JSON Schema pins down the shape of the answer, and web search is available too |
| Stock data | Yahoo Finance (`yahoo-finance2`) | Gets Japanese stocks, US stocks, and indices for free |
| Tests | `node:test` (41 tests) | Built into Node.js, nothing extra needed |

Only **three** external libraries (express, chart.js, yahoo-finance2). The code is roughly 4,300 lines.

## Architecture

```mermaid
flowchart LR
  U[ブラウザ<br>public/] -- 「今日の判断」ボタン --> S[Express サーバー<br>server/index.js]
  S --> R[runner.js<br>処理の司令塔]
  R --> M[market.js<br>株価を取得]
  M --> Y[(Yahoo Finance)]
  R --> N[news.js<br>今週の出来事]
  R --> C[claude.js<br>claude -p を起動]
  N --> C
  C --> W[(Web 検索)]
  R --> P[portfolio.js / orders.js<br>注文チェックと約定]
  R --> F[forecast.js<br>予測の答え合わせ]
  R --> D[(SQLite<br>data/app.db)]
```

The daily flow: **gather stock prices → research the news → Claude decides (returns JSON) → check it against the rules → execute → save → show on screen**

## Where we put care

### 1. We don't take the AI's answer at face value

AI can make up convincing falsehoods or break the rules. So we made sure **every AI answer is checked by the program before it is used.**

- Call `claude -p` with a JSON Schema and accept only JSON in the expected shape. Limit the available tools to web search and browsing only
- On the server side, throw away news items with no source URL, dates outside the range, or duplicates. If the date and the "scheduled / happened" flag disagree, correct it to match the date
- Before executing an order, check that there is enough money, that the stock is one we're allowed to trade, and that it isn't a short sale

### 2. Trading rules that leave no room for cheating
「判断したあとの価格で売買する」のが本物の投資です。過去の価格を見てから売買できてしまうと、成績が実力以上に良く見えてしまいます。

- 判断に使ったデータより後の価格で約定させる
- 取引時間外の注文は「約定待ち」にして、次の取引時間の始値で約定する
- 東証の休場日（振替休日・国民の休日を含む）も自前で計算

### 3. 予測を正しく採点する

- 予測した時点で「何営業日先の、どの日の予測か」を保存し、15:45 以降の確定終値で答え合わせ
- 1〜5営業日先ごとに、上がる/下がるの的中率・平均のズレ・予測幅に収まった率を出す
- 過去の成績を Claude に渡し、外れ方のクセを直させる

### 4. 初心者にわかる画面

- 数字だけでなく「いまは Claude の負け」のような一文で結果を説明
- 青＝Claude、オレンジ＝日経平均の色分けを全画面で統一
- ニュースは「何が起きる → どこにお金が動く → 日経平均はどうなりやすいか」の矢印の流れで書かせる

### 5. 自分のパソコンで動かしても安全に

- `127.0.0.1` でだけ待ち受け、Host ヘッダーの確認（DNS リバインディング対策）、Origin と独自ヘッダーの確認（CSRF 対策）
- ボタンの二重押しで2回実行されないようにロック
- 判断が成功するたびにデータベースを自動バックアップ

## 見てほしいコード

| ファイル | 内容 |
|---|---|
| [`server/claude.js`](server/claude.js) の `askClaude` | `claude -p` を JSON Schema・ツール制限つきで起動し、進み具合を画面に流す |
| [`server/news.js`](server/news.js) の `cleanEvents` | AI が集めたニュースを確かめて、使えるものだけを残す |
| [`server/orders.js`](server/orders.js) / [`server/portfolio.js`](server/portfolio.js) | 注文のチェック、約定待ち、資産の計算 |
| [`server/uslink.js`](server/uslink.js) の `pairNextDay` | 時差と日米の祝日を考えて「昨夜のアメリカ」と「今日の日本」を対応させる |
| [`server/calendar.js`](server/calendar.js) | 東証の休場日の計算（振替休日・国民の休日） |
| [`server/prompt.md`](server/prompt.md) / [`server/news-prompt.md`](server/news-prompt.md) | Claude への指示書 |
| [`test/`](test/) | 売買ルール・休場日・予測の採点・ニュースの選別などのテスト |

## 始め方

> 💡 Claude Code を使うため、Web 上の公開デモはありません。自分のパソコンで動かすアプリです。

必要なもの：Node.js 22.13 以上、[Claude Code](https://docs.claude.com/en/docs/claude-code/overview)（`claude` コマンドにログイン済み）

```bash
git clone https://github.com/ayumu314/claude-demo-invest.git
cd claude-demo-invest
npm install
npm start        # → http://localhost:3000 を開く
```

平日の **15:30（大引け）以降** に「今日の判断をしてもらう」を押すと、2〜5分で Claude のレポートができあがります（1日1回まで）。

```bash
npm test         # テストを実行（41件）
```

## 更新履歴

| 日付 | 内容 |
|---|---|
| 2026-12-05 | ニュースに「済み」「NEW」の印と、表示の切りかえを追加 |
| 2026-12-04 | **v1.7.0**：ニュース（今週の出来事）タブ、対戦スコアボード、米国・AI株タブを初心者向けに改善 |
| 2026-12-03 | 米国株・AI株と日経平均のつながりタブを追加／Tailscale でスマホから開けるように |
| 2026-12-02 | **v1.0.0**：最初の公開。売買・予測と答え合わせ・自動バックアップ・証券アプリ風の UI |

## 今後やりたいこと

- 毎日決まった時刻に自動で判断させる（今は手動ボタン）
- 手数料・税金を計算に入れて、より本物に近づける
- 日経225の銘柄入れ替えに自動で追いつく
- 長く運用したあとの成績を振り返る画面

---

## 詳しい説明

<details>
<summary><b>使い方の詳細</b></summary>

1. 平日の **15:30（大引け）以降** にアプリを開いて「今日の判断をしてもらう」を押す
   - 9:00〜15:30 でも押せます（そのときの価格で約定します）
   - 昼休み・大引け後・休場日に出た注文は、次の取引時間の始値で約定します
   - 土日・祝日は「振り返りモード」になり、売買はしません
2. 2〜5分待つと、Claude がニュースを検索して判断し、レポートができあがります
3. 1日1回まで押せます
4. ニュースは毎日の判断のときに自動で更新されます。ニュースタブの「ニュースを更新」でいつでも更新できます

Claude Code の利用プランの範囲で動きます。運用データはあなたのパソコンの `data/` にだけ保存されます。

</details>

<details>
<summary><b>ルール</b></summary>

| 項目 | 内容 |
|---|---|
| 初期資金 | 100,000円（架空） |
| 売買単位 | 1株から（S株・かぶミニなどの単元未満株ルール） |
| 手数料・税金 | 0円・計算しない |
| 対象 | 日経225構成銘柄 + 1321 / 1330（日経225連動ETF） |
| 禁止 | 空売り・信用取引・レバレッジ |
| 約定価格 | 取引時間中：Claude の判断が終わった時点の最新価格／昼休み・大引け後・休場日：**約定待ち**にして、次の取引時間の寄付（始値）で約定 |
| 比較対象 | 「初日に10万円で日経平均を買っていたら」 |

</details>

<details>
<summary><b>ニュース（今週の出来事）のしくみ</b></summary>

- 今日の前後1週間について、日経平均・S&P500・ナスダック・SOX指数・ドル円を動かしそうな出来事を最大15件まとめます
- 予定は公式の日程（FRB・日銀・米労働統計局・企業の IR など）で確かめるよう Claude に指示しています。時刻はすべて日本時間
- 一番大事な欄は「株への関わり」。「何が起きる → どこにお金が動く → 日経平均や日本株はどうなりやすいか」の流れで書かせています
- 出典 URL がない・範囲外・重複のものはサーバー側で除きます。3時間以内に更新済みなら、毎日の判断の前に調べ直しません
- 「済み」の印は出典 URL か「日付＋見出し」で見分けるので、更新で Claude が文章を書き直しても印が残ります

</details>

<details>
<summary><b>米国株・AI株とのつながりの計算方法</b></summary>

「米国・AI株」タブを開くと、Yahoo Finance から過去約半年の日足を取ってきて、その場で計算します（30分キャッシュ、Claude は使わない）。

- 日本の取引日 D には「D より前の最後のアメリカの取引日」を対応させる（アメリカの取引は日本時間の朝6時に終わるため）。土日や日米どちらかだけの祝日もこのルールで対応できる
- 「同じ向きに動いた割合」は、確定した終値の直近60取引日で数える。0%の日は数えない
- AI株は「AI半導体」「AIデータセンター投資」「AI企業への投資」の3テーマ。テーマと銘柄は `server/nikkei225.js` の `AI_THEMES` で変えられる
- 同じ数字を Claude にも渡し、レポートで「今日はいつもどおりか、珍しいか」を解説させています

</details>

<details>
<summary><b>日経平均の予測と答え合わせ</b></summary>

毎回の判断で、Claude は **次の5取引日の日経平均の終値** を「予測値」と「80%の確率で収まる幅」で予測します。

- 予測時に1〜5営業日先の対象日を保存し、その日の確定終値で答え合わせします。当日分は15:45以降に取得した日足から確定終値として保存します
- 終値を取得できていない対象日は「採点待ち」です。保存した終値で答え合わせするため、古い日足が取得範囲から外れても成績は維持されます
- 成績は1〜5営業日先ごとに、採点数、上がる/下がる方向の的中率、平均のズレ、予測幅に収まった率を表示します

</details>

<details>
<summary><b>今日の値動き（5分ごと）</b></summary>

ホーム画面に、直近の取引日の **日経平均** と **Claude の総資産** の5分ごとの動きを表示します（点線は前日終値）。
Claude のレポートでも、寄付 → 前場 → 後場 → 大引け の流れを解説します。

</details>

<details>
<summary><b>ファイル構成</b></summary>

```
server/
  index.js        … Express の API サーバー
  runner.js       … 処理の流れをまとめる司令塔
  market.js       … Yahoo Finance から株価・指標を取得
  news.js         … 今週の出来事を Claude に調べてもらい、確かめて保存
  news-prompt.md  … ニュース担当への指示書
  claude.js       … `claude -p` を起動して、判断を JSON で受け取る
  prompt.md       … Claude への指示書（ここを書き換えると性格や方針が変わる）
  portfolio.js    … 注文のチェックと約定、資産の計算
  orders.js       … 約定待ちの注文の管理
  forecast.js     … 日経平均予測の答え合わせ・成績計算
  linkdata.js     … 米国株・AI株のデータを集める（画面と Claude の両方で使う）
  uslink.js       … 「昨夜のアメリカ → 今日の日本」の対応づけと割合の計算
  calendar.js     … 東証の休場日・取引時間の判定
  db.js           … SQLite に保存（data/app.db）
public/           … 画面（HTML / CSS / JavaScript）
test/             … テスト（node:test）
scripts/backup.js … 手動バックアップ
```

</details>

<details>
<summary><b>開発用コマンド</b></summary>

```bash
npm test                 # テストを実行（41件）
node server/market.js    # 市場データが取れるか確認
PORT=4000 npm start      # ポートを変える
DATA_DIR=./tmp npm start # 別のDBで試す（本番データを汚さない）
CLAUDE_MODEL=sonnet npm start  # 使うモデルを指定
CLAUDE_EFFORT=xhigh npm start  # 考える深さを指定（既定は high）
```

</details>

<details>
<summary><b>スマホから開く（Tailscale）</b></summary>

自分のスマホだけから開きたいときは [Tailscale](https://tailscale.com/) を使います。

1. Mac とスマホに Tailscale を入れて、同じアカウントでログイン
2. Mac で `tailscale serve --bg 3000` を実行し、表示された `https://〇〇.ts.net` を控える
3. プロジェクト直下に `.env` を作り、そのホスト名を許可する（`.env` は git に入りません）
   ```
   EXTRA_HOSTS=〇〇.ts.net
   ```
4. `npm start` して、スマホのブラウザで `https://〇〇.ts.net` を開く

サーバーは `127.0.0.1` でだけ待ち受けたままなので、同じ Wi-Fi の他人からは開けません。

</details>

<details>
<summary><b>バックアップとリセット</b></summary>

- 毎日の判断が成功するたびに、自動で `data/backups/app-日付-時刻.db` にバックアップを取ります（最新30個を保存）
- 手動で取りたいときは `npm run backup`
- 復元したいときは、サーバーを止めてから `data/app.db*` を消し、バックアップを `data/app.db` という名前でコピーする
- Mac が壊れたときのために、ときどき `data/backups/` を iCloud Drive などにコピーしておくと安心
- `data/app.db*` を削除すると、10万円からやり直しになります

</details>

<details>
<summary><b>わざと単純にしているところ（既知の制限）</b></summary>

- **手数料・税金・スプレッド**: すべて0として計算
- **実行タイミング**: 手動ボタン方式。押す時刻は利用者が決める（毎日同じ時刻に押す運用を推奨）
- **祝日**: 東証の休場日は計算で判定（`server/calendar.js`）。臨時休場には対応していない。保存済みの予測の対象日が臨時休場になると、該当日は採点待ちになる
- **今日の資産の動き**: 「今の持ち株をその日ずっと持っていたら」で計算（当日に売買した日は仮の値）
- **構成銘柄リスト**: 手作業のリストなので、定期入れ替えには自動で追随しない
- **価格データ**: Yahoo Finance の非公式 API（数分遅れ・仕様変更の可能性あり）
- **ニュース**: Claude の Web 検索に頼るため、出典があっても内容の正しさは元の記事しだい
- **ローカル専用**: 認証なし。`127.0.0.1` でだけ待ち受け、Host ヘッダー・Origin・独自ヘッダーで外部サイトからの実行を防ぐ
- **データの鮮度**: 取引日なのに当日のデータが取れない／取引時間中にデータが30分以上古いときは、実行を止める

</details>

## 注意

- これはシミュレーションで、投資の助言ではありません。
- 個人が作った非公式のアプリで、Anthropic とは関係ありません。
- 構成銘柄リスト（`server/nikkei225.js`）は目安です。日経225は年2回入れ替わるので、ときどき公式リストと見比べてください。

## ライセンス

[MIT](LICENSE)


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
