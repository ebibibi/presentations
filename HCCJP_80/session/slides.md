---
marp: true
theme: default
paginate: true
header: "HCCJP 第80回 | Microsoft Ignite 2026 振り返り"
footer: "ハイブリッドクラウド研究会"
style: |
  section, section h1, section h2, section h3, section p, section li, section td, section th, section blockquote {
    font-family: YuGothic, "Yu Gothic", "Hiragino Sans", "Noto Sans CJK JP", sans-serif;
  }
  section code, section pre { font-family: Consolas, "Courier New", monospace; }
  section { font-size: 26px; }
  section.small { font-size: 21px; }
  section.lead { justify-content: center; text-align: center; }
  section blockquote { font-size: 0.85em; color: #444; border-left: 6px solid #0078d4; }
  section h1 { color: #0078d4; }
---

<!-- _header: "" -->
<!-- _footer: "" -->
<!-- _paginate: false -->

![bg](cover.png)

<!--
【13:55〜 待機画面】このページを出したまま配信開始。
・高添さんが Teams 会議に入っているか、音声と画面共有を確認
・YouTube Live が始まっているか、チャットが開いているか確認
-->

---

<!-- _class: lead -->
<!-- _paginate: false -->

![w:160](hcc-logo.png)

# HCCJP 第80回勉強会

## Microsoft Ignite 2026 振り返り
## 基盤とAI、私たちの注目ポイント

**2026年12月11日（金）14:00〜15:30**

ハイブリッドクラウド研究会

<!--
【14:00 オープニング】配信が見えているか、音が出ているかをチャットで確認。
今日は2本立て：前半は高添さんの基盤（Adaptive Cloud）編、後半は胡田の AI エージェント編。
-->

---

![bg right:28% 75%](hcc-logo.png)

# HCCJP とは

**ハイブリッドクラウド研究会**（hybrid cloud community）

- **Azure × ハイブリッドクラウド × 生成AI** のコミュニティ
- 毎月**第2金曜日 14:00〜** オンライン勉強会（YouTube Live）
- 企業・個人問わず、どなたでも参加できます
- **登壇・事例共有・構成相談、歓迎です** 🙌

### 司会：胡田 昌彦
日本ビジネスシステムズ / Microsoft MVP

<!-- ここは30秒。長くしない。 -->

---

<!-- _class: lead -->

# 📺 チャンネル登録をお願いします！

## YouTube「HCCJP」チャンネル

### https://www.youtube.com/@hccjp

毎月の勉強会は**アーカイブを全部公開**しています

🔔 通知をオンにすると、次回のライブも見逃しません

<!-- 【14:02】高評価もお願いします、と一言添えて次へ。 -->

---

# 本日のアジェンダ

| 時刻 | セッション | スピーカー |
|------|-----------|-----------|
| 14:00 | オープニング | 胡田 |
| 14:05 | **Ignite 2026 注目アップデート — Adaptive Cloud 編** | 高添 修 氏 |
| 14:40 | Q&A | 高添 修 氏 |
| 14:45 | **AIエージェントは「どこで動かし、誰として管理するか」へ** | 胡田 昌彦 |
| 15:20 | Q&A | 胡田 昌彦 |
| 15:25 | クロージング・次回告知 | 胡田 |

<!-- 高添さんの Q&A が押しても 14:45 で切り替える。 -->

---

<!-- _class: small -->

# 今日のリンク

| | URL |
|---|---|
| 🗳️ **質問・コメント（FlowAsk）** | https://flowask.ebisuda.net/e/844383 |
| 📺 YouTube Live | https://www.youtube.com/watch?v=zZk_JwX-kWo |
| 📄 Connpass | https://hybridcloud.connpass.com/event/415017/ |
| 🌐 HCCJP 公式サイト | https://www.hccjp.org/ |

**質問は FlowAsk でも YouTube のチャットでも OK です。** FlowAsk は匿名で書けます。

<!-- 【14:03】FlowAsk の URL を YouTube チャットにも貼る。 -->

---

<!-- _class: lead -->

# セッション1

## Ignite 2026 注目アップデート
## Adaptive Cloud 編

### 高添 修 氏（日本マイクロソフト株式会社）

Azure Local / Azure Arc / Windows Server / Azure SRE Agent

<!-- 【14:05】高添さんへ画面共有を切り替える。切り替え後に音声と画面が出ているか必ず確認。 -->

---

<!-- _class: lead -->

# Q&A

## 高添さんへの質問はこちらへ 🙋

FlowAsk・YouTube チャット、どちらからでもどうぞ

<!-- 【14:40〜14:45】14:45 に胡田パートへ切り替える。 -->

<!-- flowask:qa -->

---

<!-- _class: lead -->

# AIエージェントは「どこで動かし、誰として管理するか」へ

## 胡田の Microsoft Ignite 2026 注目ポイント

HCCJP 第80回勉強会｜2026年12月11日

胡田 昌彦

<!-- 【14:45】画面共有を胡田に切り替える。音声と画面を確認。 -->

---

![bg right:28% 70%](ebi-icon.png)

# 自己紹介

## 胡田 昌彦（えびすだ まさひこ）

- 日本ビジネスシステムズ株式会社
- Microsoft MVP（Cloud and Datacenter Management / Microsoft Azure）
- HCCJP 主幹事
- 最近は **AIエージェント（Claude Code）に開発・運用のほぼすべてを任せる** 生活

### 📺 YouTube：https://www.youtube.com/@ebibibi
Windows・Microsoft 365・Azure・生成AI を解説と実演で（「えびすだまさひこ」で検索）

<!-- ここは30秒。 -->

---

# 🎓 Ebi Study：技術を、使える順番で。

- Windows・Microsoft 365・Azure から**生成AI**まで
- 公式情報と日本語の解説動画を、「**次に何を学ぶか**」が見える順番に組み直した学習サイト
- **学習マップと無料動画は登録なしで読めます**

## 👉 https://ebistudy.net/

<!-- 今日の話の土台（Entra・Windows・Azure の基礎）を順番に学び直したい人向け、と一言。 -->

---

# 今日の前提

- 対象は **AIエージェント**
  - Azure Local・Arc・Windows Server・SRE Agent は高添さんパートで
- 発表は**提供段階がバラバラ**。各スライドに書きます
  - 🟢 **GA**（正式提供） / 🟡 **プレビュー** / 🔵 **予定**（時期のみ発表）
- 各スライドの **📎 原文** から、Microsoft の言葉に直接当たれます

<!--
自分も勉強中という前提で話す。「GAと書いてあってもテナントへの展開は順次」も最初に一言。
-->

---

# 結論から：Microsoft の世界観を一言で

> **エージェントを「社員のように」迎え入れる。**
> ID を与え、居場所（PC・クラウドPC・ホスト）を与え、台帳で管理し、成果と費用を測る。

- 作る場所・動かす場所・管理する場所を、**全部 Microsoft の中に用意した**
- 私たちの仕事は「エージェントを自作する」より「**どこで動かし、誰として管理するか**を決める」へ

> "The future of work is people and agent collaboration."（仕事の未来は、人とエージェントの協働だ）

📎 原文: [Copilot at Microsoft Ignite](https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/)

---

<!-- _class: small -->

# 全体地図：4つの層で見る

| 層 | 何をする | 主な製品（今回の発表） |
|---|---|---|
| ① **入口** | 人が AI に仕事を頼む | Copilot（Home・Cowork）、Teams、Windows、Edge |
| ② **文脈** | 会社の事情を AI に渡す | **Microsoft IQ**（Work / Fabric / Foundry / Web IQ） |
| ③ **作る・動かす** | エージェントやアプリを作り、実行する | **Foundry**、Copilot Studio、**Functions Hosted Skills**、**Copilot Managed Runtime**、**Windows**、**Windows 365 for Agents** |
| ④ **管理する** | 台帳・ID・権限・データ保護・費用 | **Agent 365**、**Entra Agent ID**、Purview、Defender、Intune、Global Secure Access |

- 今日は ③ と ④ が中心（② は名前の紹介だけ）
- ポイント：**④ はどの作り方のエージェントにも効く「上の層」**（Microsoft 以外のエージェントも対象）

📎 原文: [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/) ／ [Microsoft IQ](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/)

---

<!-- _class: small -->

# Microsoft 自身の言葉で見る世界観

| 領域 | 公式の一文 | 意味 |
|---|---|---|
| Copilot | "The future of work is people and agent collaboration." | 人とエージェントが一緒に働く |
| Agent 365 | "the observability platform for AI" | AI 全体を見渡す管理基盤 |
| Windows | "we're building Windows to be the OS for hybrid intelligence" | Windows はローカルとクラウドの AI をつなぐ OS へ |
| Security | "**Agents are the new insiders.**" | エージェントは新しい「内部の人」。ミスも乗っ取りもある |

→ 「便利な AI」と「統制される社員としての AI」が**同じ発表の中でセット**になっている

📎 原文: [Agent 365](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753) ／ [Security](https://www.microsoft.com/en-us/security/blog/2026/11/17/security-for-the-agentic-era-powered-by-microsoft-perception/) ／ [Windows](https://blogs.windows.com/windowsexperience/2026/11/17/microsoft-ignite-2026-building-windows-for-the-next-era-of-work/)

---

<!-- _class: lead -->

# 1. 作る

Foundry ／ Functions Hosted Skills ／ Copilot Studio ／ Copilot SDK

---

<!-- _class: small -->

# Foundry：エージェントの作り方は2種類

| | **Prompt agent** | **Hosted agent** |
|---|---|---|
| 作るもの | 設定だけ（モデル・指示・ツール・スキル） | 自分のコード（Agent Framework、LangGraph など）をコンテナに |
| 処理ループを回すのは | **Foundry（Microsoft）** | **自分のコード**（実行基盤は Foundry） |
| モデル | Foundry にデプロイしたモデル | 同じプロジェクトのモデルを呼ぶのが基本 |

**新しいのは Prompt agent の「Copilot harness」** 🟡 プレビュー（作成時に選ぶオプション）
- 選ぶと、ファイル操作・シェル・Web 取得・サブエージェントと作業環境が付く（Claude Code 型）

- 処理ループとサンドボックスは Microsoft、知識・スキル・ツールは自分が持ち込む

- ほかに 🟢 GA：**音声エージェント**（電話の着信・発信も）／**Computer use**・**ブラウザー自動化**

📎 原文: [What's new in Foundry Agent Service at Ignite 2026](https://devblogs.microsoft.com/foundry/whats-new-in-foundry-agent-service-at-ignite-2026/) ／ [Prompt agents](https://learn.microsoft.com/azure/foundry/agents/concepts/prompt-agents) ／ [音声エージェントの電話](https://learn.microsoft.com/azure/foundry/agents/how-to/voice-agent-telephony-channels)

---

<!-- _class: small -->

# Hosted agent が「本番で使える」

| 機能 | 段階 | ひとことで |
|---|---|---|
| IP の共有 | 🟢 GA | 自社 VNet の専用サブネットで動き IP は共有。/24 で**約6万セッション** |
| 送信先の制御 | 🟢 GA | 「このホスト以外にアクセスさせない」をエージェントの**外側**で強制 |
| 長時間ジョブの再開 | 🟢 GA | クラッシュ・再デプロイ後も続きから。アイドル最大4時間 |
| スナップショット | 🟡 プレビュー | コールドスタート短縮 |
| 社内 CA の信頼 | 🟡 プレビュー | 社内証明書の API・MCP サーバーへ安全に接続 |
| Policy で送信統制 | 🟡 プレビュー | サブスクリプション単位で設定を強制 |
| **自社 AKS で実行** | 🔵 12月上旬予定 | 開発体験は Foundry のまま、実行は自社クラスター |

> "A tool list isn't a network boundary."（ツール一覧はネットワーク境界ではない）

📎 原文: [Hosted agents in Foundry Agent Service at Ignite 2026](https://devblogs.microsoft.com/foundry/hosted-agents-foundry-agent-service-ignite-2026/) ／ [ネットワークの仕組み](https://learn.microsoft.com/azure/foundry/agents/concepts/agents-networking-deep-dive)

---

<!-- _class: small -->

# 「Autopilot」とは：自分のアカウントを持つエージェント

- ⚠️ **Windows Autopilot（PC の初期設定）とは別物**。Foundry／Agent 365 での**エージェントの種類の名前**
- 決め手は自律性ではなく **ID**：**エージェント用のユーザー（agent user）を持つかどうか**だけで決まる

| 種類 | ID | M365 の操作（メール・Teams など） |
|---|---|---|
| アシスタント型 | Agent ID ＋ **サインインした本人** | 本人の代わりに、**本人の権限**で |
| 裏方型（バックグラウンド） | Agent ID だけ | **できない**（アプリ権限で Azure 等は操作可） |
| **Autopilot（同僚型）** | Agent ID ＋ **agent user** | **自分として**、自分の権限で |

- なぜ要る？ ①**人がいない**（イベントで起動）と代わりを務める相手がいない ②**グループチャット**では誰の権限で動くか決められない
- 作るのは**雛形（ブループリント）**。管理者が承認 → 各チームが Teams から「**雇う**」。雇うごとに ID と権限は別々、雛形を止めれば全部止まる

📎 原文: [What is an autopilot in Microsoft Foundry?](https://learn.microsoft.com/azure/foundry/agents/concepts/autopilot-overview)

---

<!-- _class: small -->

# エージェントを「同僚」にする

- Hosted agent を **Agent 365 の Autopilot** として公開すると、Entra Agent ID に加えて **エージェント用のユーザー** を持つ（現時点では Hosted agent のみ）
- 持てるもの：**メールアドレス・メールボックス・予定表・OneDrive・Teams 上の存在・組織図上の上司**
  - Teams で検索・チャット・@メンション・会議に呼べる
- これらは **M365 Resources for Agents** として**雇うと自動で作られる** 🟡 Frontier プレビュー

| 費用（Copilot Credits） | |
|---|---|
| アカウント・メールボックス・OneDrive の維持 | **1エージェント月100クレジット** |
| メール送受信・保存・モデル・ツール | 使った分 |

- **E3/E5 のようなライセンスではない**。前提：テナントに M365 Copilot か E7、**上司にも M365 Copilot**

→ 「ツール」ではなく「**上司がいる社員**」として扱う設計

📎 原文: [Foundry Agent Service](https://devblogs.microsoft.com/foundry/whats-new-in-foundry-agent-service-at-ignite-2026/) ／ [Agent 365 と Foundry](https://learn.microsoft.com/azure/foundry/agents/concepts/agent-365-integration) ／ [M365 Resources for Agents](https://learn.microsoft.com/office365/servicedescriptions/office-365-platform-service-description/microsoft-365-resources-for-agents)

---

<!-- _class: small -->

# お金の話：「定額」から「クレジット従量」へ寄ってきた

- 共通通貨は **Copilot Credits**。従量なら **1クレジット＝$0.01**（月100クレジット≒$1）
- 払い方：**従量（Azure サブスク経由）**／前払いパック（月25,000）／1年前払い **P3**（割引）

| 定額（ユーザーライセンス） | 従量（Copilot Credits） |
|---|---|
| Copilot Chat・Office アプリの Copilot | **Cowork・Code・Autopilot** |
| 「Auto」モード（一部モデルは上限付き） | SharePoint／OneDrive の**大量・自動の作業** |
| ＝ **日常の AI 作業** | Work IQ API・Managed Runtime・W365 for Agents・新しいモデル |

- 従量も**ライセンスが前提**＝「定額の上に従量が乗る」二階建て
- **長く・自律的に動くエージェント的な仕事はほぼ全部クレジット**。新機能もこちら側に増えていく
- 管理者は**支出ポリシー**で上限を決める。「**新サービスに自動適用**」が既定でオン
- Microsoft の考え方：従量分は **IT の一括購入より事業部門の予算**向き

📎 原文: [定額と従量（USL と UBB）](https://learn.microsoft.com/copilot/plan/user-subscription-license-usage-based-billing) ／ [従量課金の対象サービス](https://learn.microsoft.com/copilot/plan/usage-based-billing-overview-copilot-credits) ／ [P3 前払い](https://learn.microsoft.com/azure/cost-management-billing/reservations/copilot-credit-p3)

---

# Functions Hosted Skills：処理を Markdown で書く

- `.agent.md` に **自然文の指示＋トリガー＋ツール** を書く → それが1つの関数になる
- キュー・タイマー・HTTP・Blob・Event Grid などのイベントで起動
- マネージド ID・監視・ゼロスケールなど Functions の運用機能がそのまま使える
- 段階：🟡 **プレビュー**。プロジェクトは **Python v2** の関数アプリ

例：共有メールボックスに苦情が届く → 重要度を分類 → 担当キューへ回す

📎 原文: [Azure Functions hosted skills（Learn）](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills) ／ [GitHub: Azure/azure-functions-skills](https://github.com/Azure/azure-functions-skills)

---

<!-- _class: small -->

# Copilot SDK 2.0：Copilot の「処理ループ」を自分のアプリに

- 旧名 **GitHub Copilot SDK**。Ignite で **Microsoft Copilot SDK 2.0** に改名 🟢 GA
- Microsoft 製品を動かす **Copilot harness（エージェントの処理ループ）** を自分のコードから直接使える
- 6言語（TS・Python・Go・.NET・Java・Rust）。ランタイムは Rust 化でメモリ約1/10

| | Foundry Hosted agent | Copilot SDK 2.0 |
|---|---|---|
| 動く場所 | Microsoft が用意する実行環境 | **自分のアプリのプロセスの中** |
| 誰として | エージェントの ID（Agent ID） | **セッションを頼んだユーザー本人** |
| ツール | Foundry のツール・MCP | **開発者が登録したものだけ**（空から始められる） |
| 向いている | 社内エージェントを任せて運用 | **自社製品・SaaS に AI を組み込む** |

- ⚠️ 既定はアプリと同じプロセス＝**サンドボックスではない**（隔離は子プロセスか Foundry 等へ）

> "It gives you direct, programmatic access to the Microsoft Copilot harness powering products across our entire portfolio"

📎 原文: [Microsoft Copilot SDK 2.0](https://commandline.microsoft.com/microsoft-copilot-sdk-2-0-github/) ／ [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/)

---

<!-- _class: small -->

# いつどれを使ってAIエージェントを作る？（胡田の整理）

| こういうとき | 第一候補 | 段階 |
|---|---|---|
| ノーコードで業務部門が作る(※Azure使えない人) | **Copilot Studio** | 🟢 GA（順次展開） |
| 会話するエージェントをノーコードで作る | **Foundry Prompt agent** | 🟢 GA（harness は 🟡） |
| 会話するエージェントを自分のコードで作る | **Foundry Hosted agent** | 🟢 GA |
| それを**同僚**として Teams等で働かせる | Hosted agent を **Autopilot** で公開 | 🟡 Frontier |
| イベントで動く処理の中に AI を入れる | **Functions Hosted Skills** | 🟡 プレビュー |
| 自社アプリに AI を組み込む | **Microsoft Copilot SDK 2.0** | 🟢 GA |
| API の無いアプリを**画面操作**させる | **Windows 365 for Agents** | 🟢 GA |
| **管理する**（どれで作っても） | **Agent 365** | 機能ごとに異なる |

- **実行基盤と管理を自作する時代が終わった。ハーネスの自作も終わりつつある。**

📎 原文: [Foundry](https://devblogs.microsoft.com/foundry/whats-new-in-foundry-agent-service-at-ignite-2026/) ／ [Copilot SDK 2.0](https://news.microsoft.com/events/ignite/2026/book-of-news/) ／ [Copilot Studio](https://www.microsoft.com/en-us/dynamics-365/blog/business-leader/2026/11/17/microsoft-ignite-2026-introducing-dynamics-365-in-copilot/) ／ [Hosted skills](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills)

---

<!-- _class: lead -->

# 2. 社内アプリ

Copilot Code で作り、Copilot Managed Runtime で統制下に置く

---

<!-- _class: small -->

# Copilot Code ＋ Copilot Managed Runtime

| | 役割 | 段階 |
|---|---|---|
| **Copilot Code** | 話すとアプリができる | 🔵「数週間で GA」と発表（12/3 の Learn は Frontier プレビュー） |
| **Managed Runtime** | Microsoft がホスト。Entra 認証・共有・接続ポリシー・監査 | 🟢 **GA**（テナントへ順次展開） |
| ＋ **Fabric** | アプリの**データ保存先**の選択肢に | 🟡 Frontier 公開プレビュー |
| ＋ **Code Agents** | **コードで書いたエージェント**も置ける | 🟡 アーリーアクセス（申込制） |

> "Microsoft Copilot Managed Runtime is generally available and beginning to roll out to tenants."

- **作る場所と動かす場所を分けた**のがミソ。Cowork・Studio・GitHub Copilot・さらに、Claude Codeなど他社ツールで作っても同じ基盤へ展開可能

📎 原文: [Runtime GA](https://techcommunity.microsoft.com/blog/copilot-managed-runtime-blog/copilot-managed-runtime-is-now-generally-available-with-additional-new-preview-f/4571846) ／ [Copilot Code（Learn）](https://learn.microsoft.com/en-us/copilot/code/overview) ／ [既定の統制](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/governance)

---

<!-- _class: small -->

# Managed Runtime：管理者が決める5つ

| | 決めること | 主な設定 |
|---|---|---|
| **① 作る** | 誰にどの入口を許す？ | Cowork・Studio・Copilot Code・CLI/SDK |
| **② 置く** | どの環境で作る？ | **環境ルーティング**（最初から有効）で作成者ごとの環境へ |
| **③ つなぐ** | 何を読み書きさせる？ | 環境グループのコネクタ・MCP 許可リスト |
| **④ 使う** | 誰に共有？費用は？ | 共有範囲・ゲスト可否／費用の払い方（↓） |
| **⑤ 維持する** | 誰が保守し、どう止める？ | アプリ台帳・監査・異動や退職時の引き継ぎ |

- 裏側は **Power Platform**（環境・コネクタ・DLP）。だから費用も **Power Apps** のライセンス
- 使う人ごと：**Power Apps Premium（定額 $20/人）か Copilot Credits（起動＋API 1回 0.1）**。作るだけなら不要
- 利用者は `managedapps.cloud.microsoft` から。管理は **M365 管理センター ＞ アプリ**

<!--
枠組み（作る・置く・つなぐ・使う・維持する）は松尾さんの図を参考にした。
-->

📎 原文: [Day 0 の統制](https://learn.microsoft.com/microsoft-365/copilot-managed-runtime/guidance/admin-playbook/day-zero) ／ [環境ルーティング](https://learn.microsoft.com/power-platform/admin/default-environment-routing-copilot-managed-runtime) ／ [セキュリティと統制](https://learn.microsoft.com/microsoft-365/copilot-managed-runtime/managed-runtime-security-governance)

---

<!-- _class: lead -->

# 3. 管理する

Agent 365 ／ Entra Agent ID ／ Purview・Defender・Intune・Global Secure Access（GSA）

---

<!-- _class: small -->

# Agent 365：エージェントの台帳と管制塔

**どこで作ったエージェントも、1つの台帳に載せて管理する**

（2026年5月の提供開始から、世界の企業が **5,000万超のエージェント**を登録済み）

- 入口は **M365 管理センター**。Entra・Defender・Purview と連携
- **他社製も載る**（Salesforce・Google・OpenAI など）→ 見分けるための **ID（名札）** を自動付与 🟡

| 主な新機能 | 段階 |
|---|---|
| ツール台帳（どのエージェントがどの MCP を使うか） | 🟢 GA |
| プラグイン・スキルの統制 | 🟢 GA |
| エージェントごとの危険度（動的リスク） | 🟡 プレビュー |
| 持ち主不在・休眠エージェントの洗い出し | 🔵 12月にプレビュー |

📎 原文: [What's new in Microsoft Agent 365: Ignite 2026](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)

---

<!-- _class: small -->

# 手元の Claude Code も「管理対象」になる

PC で動く AI エージェントを、会社が **見つけて・名札を付けて・危ない動きを止められる**

| | できること | 段階 |
|---|---|---|
| 見つける | **60種類以上**を検出（Claude Code、Copilot CLI、Codex…）<br>PC は Defender、通信は GSA（Global Secure Access＝通信の関所） | 🟢 Defender<br>🟡 GSA |
| 名札 | 見つけたエージェントに **見分けるための ID** を自動付与<br>（台帳用。サインインには使わないので、これだけでは縛れない） | 🟡 プレビュー |
| 止める | **Defender**：実行中に割り込み、危ない指示・操作を止める<br>**GSA**：エージェントが出した通信だけ止める | 🟡 プレビュー |
| 片付け | **60日使われない**エージェント ID を自動で無効化 | 🟢 GA |

- 条件付きアクセスが効くのは、エージェント自身が **Agent ID で Entra にサインインするときだけ**
- 手元の MCP・スキルの設定は **見えるだけ**。台帳から止められるのはゲートウェイ経由の MCP

📎 原文: [Entra at Ignite 2026](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/ai-is-changing-access-see-how-entra-helps-you-stay-ahead-/4556456) ／ [名札は ID ではない](https://learn.microsoft.com/microsoft-agent-365/admin/connected-platforms#agent-id) ／ [Defender の実行時保護](https://learn.microsoft.com/defender-endpoint/ai-agent-runtime-protection-overview) ／ [台帳から MCP を止める](https://learn.microsoft.com/azure/ai-gateway/agent-365)

---

<!-- _class: small -->

# GSA は「人の通信」と「AI の通信」をどう見分ける？

**通信の中身ではなく、PC の上で「どのプロセスが出した通信か」を見ている**

| どこで | 何を見て判断するか |
|---|---|
| ① PC の **GSA クライアント** | 通信ごとに、出したプロセスの情報を付けてクラウドへ送る |
| ② PC の **Defender** | 動いているプロセスから「Claude Code」「Copilot CLI」などの種類を特定 |
| ③ クラウドの **GSA** | 種類が不明でも、LLM・MCP への通信の振る舞いで判定 |

- 対象は **GSA クライアントを入れた Windows PC だけ**（拠点経由の通信は不可）
- 通信の中身まで見るので **TLS 検査が前提**。どれも 🟡 プレビュー

📎 原文: [AI エージェントの発見（GSA）](https://learn.microsoft.com/entra/global-secure-access/concept-ai-agent-discovery) ／ [通信元の種類で絞る](https://learn.microsoft.com/entra/global-secure-access/how-to-configure-web-content-filtering#configure-source-traffic-type-filtering) ／ [Defender のローカルエージェント発見](https://learn.microsoft.com/defender-endpoint/local-agent-discovery-overview)

---

<!-- _class: small -->

# ⚠️ 落とし穴：ID が付いても、権限は「本人のまま」

| 仕組み | できること | できないこと |
|---|---|---|
| **Agent ID**（台帳の名札） | どのエージェントかを見分ける | 権限の持ち主を変える |
| **GSA**（通信の関所） | エージェント発の通信だけ止める | 本人の権限を減らす |
| **ローカルエージェントの認証** 🟡 | 本人としてサインインし、本人の代わりに動く | **本人より弱い権限に絞る**（Azure なら本人ができることは全部できる） |

- 本人の代わりに動く間、トークンの主体は**本人**。条件付きアクセスも**本人向けのポリシー**で判定
- 例：Claude Code が本人の `az login` を使えば、Azure でできることは**本人と同じ**
- 「見分ける」「通信を止める」「権限を絞る」は**別々に**設計する

📎 原文: [ローカルエージェントの認証](https://learn.microsoft.com/en-us/entra/agent-id/authenticate-local-agent) ／ [GSA 通信元の分類](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-web-content-filtering#configure-source-traffic-type-filtering) ／ [Agent ID と条件付きアクセス](https://learn.microsoft.com/en-us/entra/identity/conditional-access/agent-id)

---

<!-- _class: small -->

# データと実行を守る：4製品の分担

**守りはエージェントの外側に置く** — エージェントが自分で権限を広げられない

| 製品 | 守ること | 段階 |
|---|---|---|
| **Purview**（情報保護） | 機密情報を処理・送信する**前に**検出して止める | 🟡 プレビュー |
| **Defender**（脅威対策） | 悪意ある指示を実行**前に**止める | 🟢 GA（Windows）※ |
| **Intune**（端末管理） | **MXC** で隔離し、触れるファイル・通信先を**外から**縛る | 🟡（MXC は 🟢） |
| **GSA**（通信の関所） | 通信の可視化と **MCP Firewall** | 🟡 プレビュー |

- 対象は **Claude Code・GitHub Copilot CLI など手元のエージェント**も含む
- 「何でもできる」ではなく、**層ごとに見えるものと行えることが違う**。だから**重ねて使う**設計
- ※ Defender は、ブログでは GA、ドキュメントはまだプレビュー表記

📎 原文: [Agent 365（Security の章）](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753) ／ [Windows at Ignite](https://blogs.windows.com/windowsexperience/2026/11/17/microsoft-ignite-2026-building-windows-for-the-next-era-of-work/)

---

<!-- _class: lead -->

# 4. 動かす場所

Windows Hybrid Intelligence ／ Windows 365 for Agents

---

<!-- _class: small -->

# Windows Hybrid Intelligence：AI も「端末＋クラウド」で動く

**タスクごとに、端末のモデルとクラウドのモデルを自動で使い分ける**

| どこで | 今まで | これから | 段階 |
|---|---|---|---|
| GitHub Copilot（アプリ・CLI・VS Code） | 全部クラウドのモデルで処理 | 軽い作業は手元のモデルで処理。**Copilot Fusion** が自動で振り分け（手元の分はクレジット消費なし・オフライン可） | 🟡 プレビュー |
| Copilot+ PC（AI 向け PC）の Copilot | クラウドで答えるだけ | 開いているファイルを読んで答える／ファイル操作や PC 診断を手元で実行 | 🔵 予定 |

- ⚠️ 端末のモデルは重い：MAI Code 1.1 Flash は **NVIDIA GPU＋メモリ 96GB** が前提
- ⚠️ 「端末にモデルがある」≠「データが外に出ない」（クラウドにも振り分ける）

📎 原文: [Windows at Ignite](https://blogs.windows.com/windowsexperience/2026/11/17/microsoft-ignite-2026-building-windows-for-the-next-era-of-work/) ／ [ローカルとクラウドの協調](https://commandline.microsoft.com/local-models-sandboxed-tools-github-windows/) ／ [導入要件](https://docs.github.com/en/copilot/how-tos/github-copilot-app/add-llm-models#prerequisites)

---

<!-- _class: small -->

# Windows 365 for Agents：エージェント専用のクラウド PC

**API の無い業務アプリも、エージェントがクラウド PC の画面を操作して片付ける**

- サインインは**エージェント用のアカウント（agent user）**。動く権限もその ID のもの
- PC は**使うたびにリセット**。Intune・条件付きアクセスで社員の PC と同じく管理
- 本体は 2026年6月に 🟢 GA。今回から **Copilot Credits** で支払える（AI の費用とひとまとめ）

| Ignite で増えたもの | 段階 |
|---|---|
| エージェントの ID で社内（オンプレ）のアプリへ | 🟡 プレビュー |
| 長時間の自動処理向けの常設クラウド PC | 🟡 限定プレビュー |
| Copilot Studio（新しい Copilot harness）から利用 | 🔵 12月からプレビュー |
| Foundry のエージェントに**簡単につなぐ設定** | 🔵 2027年初めにプレビュー |

📎 原文: [Windows 365 at Ignite 2026](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-365-at-ignite-2026-introducing-new-cloud-pc-capabilities-for-people-agen/4570006) ／ [Learn: What's new](https://learn.microsoft.com/windows-365/agents/whats-new) ／ [Entra at Ignite](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/ai-is-changing-access-see-how-entra-helps-you-stay-ahead-/4556456)

---

# まとめ：エージェントを「社員のように」迎える

> **これからの仕事は、作ることより「どこで動かし、誰として管理するか」を決めること**

| | Microsoft が用意したもの |
|---|---|
| 👤 **誰として** | エージェント専用の ID。上司やメールボックスも持てる |
| 📍 **どこで** | クラウド・社員の PC・クラウド PC の3か所 |
| 📋 **管理** | Agent 365 の台帳に集約（他社製・手元の Claude Code も） |
| 🛡️ **守り** | 権限の境界は**エージェントの外側**で強制する |

ハイブリッドクラウド研究会らしく言えば：**AI もハイブリッドになった**

---

# 明日からできること：まず「数えて、見つける」

- **数える**：M365 管理センター ＞ エージェント で社内のエージェント台帳を見る
- **見つける**：社員 PC の Claude Code・Copilot CLI を Defender / GSA で発見 🟡
- **守る**：手元の AI は**本人の権限**で動く前提で、データ保護と書き込み制限を考える
- **段階を見る**：🟢 GA / 🟡 プレビュー / 🔵 予定、自分のテナントに来ているか

📎 原文: [エージェント台帳（Learn）](https://learn.microsoft.com/microsoft-agent-365/admin/agent-registry-overview) ／ 詳しい総覧: [Ignite 2026 総まとめ（note・胡田）](https://note.com/ebibibi/n/n9ca73fe82cdd)

---

<!-- _class: small -->

# 📎 原文リンク集

- 全体：[Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/) ／ [Copilot at Ignite](https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/)
- 作る：[Foundry Agent Service](https://devblogs.microsoft.com/foundry/whats-new-in-foundry-agent-service-at-ignite-2026/) ／ [Hosted agents](https://devblogs.microsoft.com/foundry/hosted-agents-foundry-agent-service-ignite-2026/) ／ [Functions hosted skills](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills) ／ [Copilot SDK](https://commandline.microsoft.com/microsoft-copilot-sdk-2-0-github/)
- 社内アプリ：[Copilot Managed Runtime GA](https://techcommunity.microsoft.com/blog/copilot-managed-runtime-blog/copilot-managed-runtime-is-now-generally-available-with-additional-new-preview-f/4571846) ／ [Copilot Code](https://learn.microsoft.com/en-us/copilot/code/overview) ／ [Runtime の統制](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/governance)
- 知識：[Microsoft IQ](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/)
- 管理：[Agent 365](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753) ／ [Entra](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/ai-is-changing-access-see-how-entra-helps-you-stay-ahead-/4556456) ／ [ローカルエージェント認証](https://learn.microsoft.com/en-us/entra/agent-id/authenticate-local-agent) ／ [Agent ID と条件付きアクセス](https://learn.microsoft.com/en-us/entra/identity/conditional-access/agent-id) ／ [Security](https://www.microsoft.com/en-us/security/blog/2026/11/17/security-for-the-agentic-era-powered-by-microsoft-perception/)
- 動かす場所：[Windows](https://blogs.windows.com/windowsexperience/2026/11/17/microsoft-ignite-2026-building-windows-for-the-next-era-of-work/) ／ [ローカルとクラウドの協調](https://commandline.microsoft.com/local-models-sandboxed-tools-github-windows/) ／ [Windows 365](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-365-at-ignite-2026-introducing-new-cloud-pc-capabilities-for-people-agen/4570006)

<!--
当日朝に再確認：BYO-AKS（12月上旬プレビュー予定）と Copilot Code GA（12月予定）の 12/11 時点の状況
補足：Copilot SDK 2.0 は Book of News、Copilot Studio の harness・アプリ作成は Dynamics 365 の Ignite ブログで GA と明記（2026-12-04 確認）
-->

---

<!-- _class: lead -->

# Q&A

## 胡田への質問はこちらへ 🙋

FlowAsk・YouTube チャット、どちらからでもどうぞ

<!-- 【15:20〜15:25】 -->

<!-- flowask:qa -->

---

![bg right:30% 70%](hcc-logo.png)

# ご参加ありがとうございました！

- 登壇いただいた **高添さん**、ありがとうございました 👏
- HCCJP は **Azure × ハイブリッドクラウド × 生成AI** のコミュニティ
- **登壇者・事例共有 募集中！** 「うちのこの話、してみたい」をぜひ 🙌
- Connpass：https://hybridcloud.connpass.com/
- アーカイブ：https://www.youtube.com/@hccjp

## 次回：第81回（2027年1月・第2金曜 14:00〜）
詳細は Connpass でお知らせします

<!-- 【15:25】アーカイブが YouTube に残ることを伝える。 -->

---

<!-- _class: lead -->
<!-- _paginate: false -->

![w:160](hcc-logo.png)

# 📺 チャンネル登録・高評価をお願いします！

### https://www.youtube.com/@hccjp

また来月、YouTube Live でお会いしましょう 👋
