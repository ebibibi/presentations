---
marp: true
theme: default
paginate: true
header: "HCCJP 第80回 | Ignite 2026 — AIエージェントの世界観"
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

<!-- _class: lead -->

# AIエージェントは「どこで動かし、誰として管理するか」へ

## 胡田の Microsoft Ignite 2026 注目ポイント

HCCJP 第80回勉強会｜2026年12月11日

胡田 昌彦

---

# 今日の前提

- 対象は **AIエージェント**（Azure Local・Arc・Windows Server・SRE Agent は高添さんパート）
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

- 今日は ③ と ④ が中心。② は1枚だけ
- ポイント：**④ はどの作り方のエージェントにも効く「上の層」**（Microsoft 以外のエージェントも対象）

📎 原文: [Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/) ／ [Microsoft IQ](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/)

---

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

> "Microsoft runs the agent loop and sandbox; you bring the knowledge, reusable skills, and connected tools"
> （harness では、処理ループとサンドボックスは Microsoft が動かす。あなたは知識・スキル・ツールを持ってくる）

- **音声エージェント** 🟢 GA：話しかければ会話。電話の着信・発信も（Teams Phone・Twilio）
- **Computer use**（画面を見て操作）／**ブラウザー自動化** 🟢 GA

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
  - Teams で検索・チャット・@メンション・会議に呼べる＝「同僚として Teams にいる」
- これらは **M365 Resources for Agents** として**雇うと自動で作られる** 🟡 Frontier プレビュー

| 費用（Copilot Credits） | |
|---|---|
| アカウント・メールボックス・OneDrive の維持 | **1エージェント月100クレジット** |
| メール送受信・保存・モデル・ツール | 使った分 |

- **E3/E5 のようなライセンスではない**。前提：テナントに M365 Copilot か E7、**上司にも M365 Copilot**

> "Each Autopilot has its own Microsoft Entra Agent ID and a named manager."
> （Autopilot はそれぞれ自分の Agent ID と、名前の付いた上司を持つ）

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

# Azure Functions Hosted Skills：ロジックが Markdown になる

- `.agent.md` に **自然文の指示＋トリガー＋ツール** を書く → それが1つの関数になる
- キュー・タイマー・HTTP・Blob・Event Grid などのイベントで起動
- 共有する知識は `SKILL.md`。MCP サーバーやサンドボックスでのコード実行も使える
- マネージド ID・監視・ゼロスケールなど Functions の運用機能がそのまま
- 段階：🟡 **プレビュー**。プロジェクトは **Python v2** の関数アプリ

> "In an .agent.md file, you provide natural-language instructions, a trigger configuration, and optional tool bindings."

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

<!-- _class: small -->

# 組織の知識：Microsoft IQ（1枚だけ）

> "Every organization has access to the same frontier models" — 差がつくのはモデルの外側、**会社自身の知恵**

| IQ | 渡すもの | 今回の例 |
|---|---|---|
| **Work IQ** | メール・会議・チャット・文書＝人の働き方 | Retrieve・長時間タスク 🟢 GA、Memory 🟡 |
| **Fabric IQ** | 業務データと意味（指標・関係・ルール） | Copilot から Power BI モデル 🟢 GA |
| **Foundry IQ** | 規程・技術文書などの非構造化知識 | Knowledge graphs 🟡、Serverless 🔵 12月 GA 予定 |
| **Web IQ** | Web・ニュース・天気など外の情報 | 全 Azure 顧客に提供 🟢 |

- **Business plugins**：業務ごとの知識・スキル・ツールをまとめ、どのエージェントにも引き継ぐ
- 「エージェントを作るたびに会社の事情を説明し直さない」ための層

📎 原文: [Introducing the new Microsoft IQ](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/)

---

<!-- _class: lead -->

# 3. 管理する

Agent 365 ／ Entra Agent ID ／ Purview・Defender・Intune・GSA

---

<!-- _class: small -->

# Agent 365：エージェントの台帳と管制塔

- **動かす場所ではなく管理の仕組み**（M365 管理センター・Entra・Defender・Purview）。登録 **5,000万超**
- **Microsoft 以外のエージェントも台帳へ**：Salesforce・Amazon・Google・Databricks・Snowflake・Anthropic・OpenAI など。接続すると **Entra Agent ID が自動で付く**（🟡 順次展開、12月に完了予定）

| 機能 | 段階 |
|---|---|
| ツール台帳（どのエージェントが何の MCP・コネクタを使うか） | 🟢 GA |
| プラグイン・スキルの統制 | 🟢 GA |
| ローカル／シャドーエージェントの発見と統制 | 🟡 プレビュー |
| 動的なエージェントリスク | 🟡 プレビュー |
| マルチテナント管理 | 🟡 公開プレビュー |
| Business Analytics（費用・成果） | 🟡 Frontier で展開開始 |
| Action center（持ち主不在・休眠エージェント） | 🔵 12月にプレビュー |

📎 原文: [What's new in Microsoft Agent 365: Ignite 2026](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)

---

# 手元の Claude Code も「管理対象」になる

- Defender と Global Secure Access（GSA）が **60種類以上のローカル AI エージェント**を発見（Claude Code、GitHub Copilot CLI、Codex など）
- 見つけたエージェントに **Entra Agent ID を自動付与** 🟡 プレビュー
- 条件付きアクセスで「**本人**」と「**本人の代わりに動くエージェント**」を区別 🟡 プレビュー

> "Conditional Access can now distinguish between people and local agents acting on their behalf, so separate policies can, for example, block a high-risk agent while the employee keeps working."
> （危険なエージェントだけ止めて、社員本人は仕事を続けられる）

- エージェント ID のライフサイクル管理 🟢 GA（既定で **60日使われないと無効化**）

📎 原文: [Entra at Ignite 2026](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/ai-is-changing-access-see-how-entra-helps-you-stay-ahead-/4556456) ／ [Agent 365](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753)

---

<!-- _class: small -->

# ⚠️ 落とし穴：「ID がある」≠「本人の権限から独立」

| 仕組み | やっていること | やっていないこと |
|---|---|---|
| **発見して Agent ID を付与** | 台帳でエージェントを識別する | トークンの持ち主を変えること |
| **GSA の通信元の判別** | 端末のクライアント情報で「エージェント由来の通信」を分け、書き込みだけ止める等 | 本人のトークンを Agent ID 名義へ変換すること |
| **ローカルエージェントの認証** 🟡 | 本人がブラウザーでサインイン（認可コード＋PKCE） | 本人とは別の権限で動くこと（**委任アクセス**） |

- Claude Code が本人の Azure CLI のログインをそのまま使えば、**権限の主体は本人のまま**（と私は読んでいます。公開資料で自動切替は確認できず）
- 「識別」「通信の制御」「権限の主体」を**分けて**考える

📎 原文: [ローカルエージェントの認証](https://learn.microsoft.com/en-us/entra/agent-id/authenticate-local-agent) ／ [GSA 通信元の分類](https://learn.microsoft.com/en-us/entra/global-secure-access/how-to-configure-web-content-filtering#configure-source-traffic-type-filtering) ／ [Agent ID と条件付きアクセス](https://learn.microsoft.com/en-us/entra/identity/conditional-access/agent-id)

---

<!-- _class: small -->

# データと実行を守る：4製品の分担

| 製品 | 守るもの | 段階 |
|---|---|---|
| **Purview** | 機密情報をエージェントが処理・送信する前に検出・ブロック（Claude Code・Copilot CLI 等も対象） | 🟡 プレビュー |
| **Defender** | ローカルエージェントの処理ループを検査し、悪意ある指示をブロック（Windows） | 🟢 GA |
| **Intune ＋ MXC** | エージェントが触れるファイル・ネットワークの境界を **エージェントの外側で**強制 | Intune の統制 🟡 ／ MXC 🟢（10月から GA） |
| **Global Secure Access** | エージェントの通信の可視化、**MCP Firewall** | 🟡 プレビュー |

> "Those boundaries are enforced outside the agent's control, so the agent cannot grant itself more access."
> （境界はエージェントの手の届かない所で強制されるので、自分で権限を広げられない）

📎 原文: [Agent 365（Security の章）](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753) ／ [Windows at Ignite](https://blogs.windows.com/windowsexperience/2026/11/17/microsoft-ignite-2026-building-windows-for-the-next-era-of-work/)

---

<!-- _class: lead -->

# 4. 動かす場所

Windows Hybrid Intelligence ／ Windows 365 for Agents

---

<!-- _class: small -->

# Windows Hybrid Intelligence：AI もハイブリッドに

> "Hybrid Intelligence on Windows brings together a secure agent platform and intelligent model routing"
> （安全なエージェント実行基盤と、賢いモデルの振り分けを組み合わせる）

| 使い方 | 中身 | 段階 |
|---|---|---|
| GitHub Copilot（アプリ・CLI・VS Code） | **Copilot Fusion** がローカルとクラウドのモデルを振り分け | 🟡 プレビュー |
| Copilot+ PC の Copilot | 開いているファイル等の文脈、ファイル整理などのローカル操作、PC 診断 | 🔵 近日提供予定 |
| Windows administrator protection | 管理者権限は必要な時だけ Windows Hello で | 🟢 GA |

- 注意：ローカルのコーディングモデルは **NVIDIA GPU＋大容量メモリ（MAI Code 1.1 Flash は 96GB）** が前提（11/18 確認）
- 「ローカルモデルが入っている」＝「データが端末から出ない」ではない（振り分けでクラウドも使う）

📎 原文: [Windows at Ignite](https://blogs.windows.com/windowsexperience/2026/11/17/microsoft-ignite-2026-building-windows-for-the-next-era-of-work/) ／ [ローカルとクラウドの協調](https://commandline.microsoft.com/local-models-sandboxed-tools-github-windows/) ／ [導入要件](https://docs.github.com/en/copilot/how-tos/github-copilot-app/add-llm-models#prerequisites)

---

<!-- _class: small -->

# Windows 365 for Agents：エージェントに PC を1台

- API のない業務アプリも、**管理されたクラウド PC 上でエージェントが画面を操作**
- サインインは**専用の agent user**。パスワード無しで、**本人ではなく agent user の権限**で動く
- 本体は今年（"earlier this year"）すでに 🟢 GA。今回は **Copilot Credits の対象**に（AI の費用とまとめて管理）

| 追加された点 | 段階 |
|---|---|
| エージェントの ID でオンプレミスのアプリにアクセス | 🟡 プレビュー |
| 常時稼働エージェント向けの永続クラウド PC | 🟡 Frontier プライベートプレビュー |
| Copilot Studio の Microsoft Copilot harness から利用 | 🔵 12月からプレビュー |
| Foundry エージェントとの直接統合（MCP 自体は提供済み） | 🔵 2027年初めにプレビュー |
| エージェントのクラウド PC に条件付きアクセス | 🟢 GA |

→ エージェントの「居場所」は **クラウドのホスト・社員の PC・クラウド PC** の3つ

📎 原文: [Windows 365 at Ignite 2026](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-365-at-ignite-2026-introducing-new-cloud-pc-capabilities-for-people-agen/4570006) ／ [Entra at Ignite](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/ai-is-changing-access-see-how-entra-helps-you-stay-ahead-/4556456)

---

# まとめ：Microsoft が描いている世界

1. **エージェントは「社員」になる** — ID・メールボックス・上司・組織図上の位置を持つ
2. **居場所は3つ** — クラウド（Foundry・Functions・Runtime）、社員の PC（Windows）、クラウド PC（W365 for Agents）
3. **管理は1か所に集める** — Agent 365 の台帳に、Microsoft 以外・手元の Claude Code まで載る
4. **守りはエージェントの外側で** — egress・MXC・GSA・DLP。「AI にお願いする」ではなく「仕組みで縛る」

> **作ることより「どこで動かし、誰として管理するか」を決めることが、私たちの仕事になる。**

ハイブリッドクラウド研究会らしく言えば：**AI もハイブリッドになった**

---

# 明日からできること

- **自社のエージェントを数える**：Agent 365 / M365 管理センターに何が載っているか
- **手元の AI を見つける**：社員の PC で Claude Code・Copilot CLI が動いていないか
- **「本人の権限で動いている AI」を前提に**、データ保護と書き込み操作の制御を考える
- **発表を読むときは段階を見る**：GA / プレビュー / 予定、そしてテナントへの展開状況
- 詳しい総覧：[Ignite 2026 総まとめ（note・胡田）](https://note.com/ebibibi/n/n9ca73fe82cdd)

---

<!-- _class: small -->

# 📎 原文リンク集

- 全体：[Book of News](https://news.microsoft.com/events/ignite/2026/book-of-news/) ／ [Copilot at Ignite](https://www.microsoft.com/en-us/copilot/blog/2026/11/17/copilot-at-microsoft-ignite-expanding-whats-possible-with-intelligence-built-for-work/)
- 作る：[Foundry Agent Service](https://devblogs.microsoft.com/foundry/whats-new-in-foundry-agent-service-at-ignite-2026/) ／ [Hosted agents](https://devblogs.microsoft.com/foundry/hosted-agents-foundry-agent-service-ignite-2026/) ／ [Functions hosted skills](https://learn.microsoft.com/en-us/azure/azure-functions/functions-hosted-skills) ／ [Copilot SDK](https://commandline.microsoft.com/microsoft-copilot-sdk-2-0-github/)
- 社内アプリ：[Copilot Managed Runtime GA](https://techcommunity.microsoft.com/blog/copilot-managed-runtime-blog/copilot-managed-runtime-is-now-generally-available-with-additional-new-preview-f/4571846) ／ [Copilot Code](https://learn.microsoft.com/en-us/copilot/code/overview) ／ [Runtime の統制](https://learn.microsoft.com/en-us/microsoft-365/admin/manage/apps/governance)
- 知識：[Microsoft IQ](https://azure.microsoft.com/en-us/blog/introducing-the-new-microsoft-iq-putting-your-organizations-intelligence-to-work-in-every-agent/)
- 管理：[Agent 365](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753) ／ [Entra](https://techcommunity.microsoft.com/blog/microsoft-entra-blog/ai-is-changing-access-see-how-entra-helps-you-stay-ahead-/4556456) ／ [ローカルエージェント認証](https://learn.microsoft.com/en-us/entra/agent-id/authenticate-local-agent) ／ [Agent ID と条件付きアクセス](https://learn.microsoft.com/en-us/entra/identity/conditional-access/agent-id) ／ [Security](https://www.microsoft.com/en-us/security/blog/2026/11/17/security-for-the-agentic-era-powered-by-microsoft-perception/)
- 動かす場所：[Windows](https://blogs.windows.com/windowsexperience/2026/11/17/microsoft-ignite-2026-building-windows-for-the-next-era-of-work/) ／ [ローカルとクラウドの協調](https://commandline.microsoft.com/local-models-sandboxed-tools-github-windows/) ／ [Windows 365](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-365-at-ignite-2026-introducing-new-cloud-pc-capabilities-for-people-agen/4570006)

**当日朝に再確認**：BYO-AKS（12月上旬プレビュー予定）と Copilot Code GA（12月予定）の 12/11 時点の状況

補足：Copilot SDK 2.0 は Book of News、Copilot Studio の harness・アプリ作成は Dynamics 365 の Ignite ブログで GA と明記（2026-12-04 確認）

---

<!-- _class: lead -->

# ありがとうございました

Q&A（5分）

胡田 昌彦｜HCCJP 第80回
