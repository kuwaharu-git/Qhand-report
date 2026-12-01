# ブラウザ完結・サーバー非保持な対面情報受け渡しプロトコル QHand の設計と、連続 QR コード転送の最適化評価

**Design of QHand: A Browser-Based, Server-Blind Face-to-Face Information Handoff Protocol and Optimization of Animated QR Code Transfer**

- **文書種別**: Technical Report (Draft — Phase 1)
- **対象システム**: QHand (`qhand-handoff/v1`, `qhand-handoff/acoustic/v1`, `qhand-handoff/offline/v1`)
- **最終更新日**: 2026-12-02

> [!NOTE]
> 本稿は執筆途中のドラフト（Phase 1）です。第1〜4章、第5.1〜5.3章（ベンチマーク設計）、および第8章（参考文献・固定テストベクトル）は現行の設計・実装に基づいて執筆済みです。第5.4章（実測結果）、第6章の一部（実験データに基づく考察）、第7章（最終結論）は、別途実施中の連続 QR コード転送ベンチマークの測定完了後に更新されます。

---

## 要旨（Abstract）

対面での名刺交換や連絡先・構造化データの受け渡しにおいて、既存のクラウド型サービスは個人情報本文のサーバー保管を前提とし、AirDrop や NFC などの近距離無線方式は OS 依存や専用アプリ導入といった制約を抱える。本稿では、汎用 Web ブラウザとカメラのみで動作し、情報本文および暗号文をサーバーへ一切送信・保存しない対面情報受け渡しプロトコル **QHand** を提案する。QHand は、Web Crypto API による一時 ECDH（P-256）鍵交換、コンテキスト束縛付き HKDF-SHA-256 鍵導出、および AAD 付き AES-256-GCM 認証付き暗号を組み合わせ、短命な Cloudflare Durable Object により初回受信者公開鍵を原子的に固定する。さらに、サーバー非依存の拡張として音響鍵交換方式（`qhand-handoff/acoustic/v1`）および完全オフライン QR 方式（`qhand-handoff/offline/v1`）の設計と、6 桁 SAS（Short Authentication String）による中間者攻撃検証を比較整理する。

一方で、暗号化ペイロードおよび構造化データを QR コードで光学転送する場合、単一シンボルの容量上限を超えるため**連続表示 QR コード（Animated QR）**による分割転送が不可欠となる。しかし光学チャネルでは、QR の物理表示サイズ・1 フレームあたり容量（情報密度）・フレーム切替間隔・符号化方式（誤り訂正レベル、文字モード、消失訂正符号）の間に複雑なトレードオフが存在する。本稿の後半では、サイズ校正・端末間時計同期・失敗時間を含む実効スループット（goodput）指標を備えた自動ベンチマーク実験系を設計し、実用的な対面受け渡しを実現するための最適転送条件を実証的に明らかにする枠組みを提示する。

> **Keywords**: End-to-End Encryption, Web Crypto API, Ephemeral ECDH, QR Code Optical Channel, Animated QR, Goodput Optimization, Durable Objects, Privacy-Preserving Handoff

---

## 目次

1. [はじめに](#1-はじめに)
2. [関連技術と要件定義](#2-関連技術と要件定義)
3. [暗号化 QR 受け渡しプロトコル設計](#3-暗号化-qr-受け渡しプロトコル設計)
4. [連続 QR コード転送の設計と最適化課題](#4-連続-qr-コード転送の設計と最適化課題)
5. [QR 転送効率の検証実験](#5-qr-転送効率の検証実験)
6. [考察](#6-考察)
7. [まとめと今後の課題](#7-まとめと今後の課題)
8. [参考文献・付録](#8-参考文献付録)

---

## 1. はじめに

### 1.1 背景と動機

ビジネスやイベント等の対面環境において、名刺情報・連絡先・Wi-Fi 認証情報・メモといった構造化データをスマートフォン間で即座に共有する需要は高い。しかし、既存のデジタル交換手段にはプライバシー面および導入面で以下の課題が存在する。

1. **クラウド保管に伴うプライバシー・漏洩リスク**: 従来の Web 名刺サービスやメッセージングアプリを介した共有では、送信者の個人情報本文が事業者サーバーを経由・永続化される。アカウント登録やプラットフォーム依存も障壁となる。
2. **平文 QR コードの盗撮・第三者閲覧リスク**: 連絡先を vCard 等でそのまま QR コード化すればサーバーを介さずに共有できるが、画面に表示された QR を周囲の第三者が撮影・読み取りした場合、内容がそのまま露出する。
3. **OS・ハードウェア依存の制約**: AirDrop や Quick Share などの OS 組み込み共有機能は異なるプラットフォーム（iOS / Android）間での相互運用性に制限があり、NFC や BLE による Web からの直接通信もモバイルブラウザ（特に iOS Safari）の API 対応制約を受ける。

こうした背景から、「**専用アプリのインストールやアカウント登録を不要とし、Web ブラウザとカメラだけで完結しつつ、サーバーに本文・暗号文を一切渡さず、かつ画面の第三者撮影に対しても秘匿性を保つ**」対面受け渡し方式の確立が求められる。

### 1.2 問題の構造と本レポートの貢献

上記要件を満たすプロトコルとして、送信者（Sender）と受信者（Receiver）がブラウザ内で一時鍵ペアを生成して公開鍵を交換し、共有鍵で暗号化したペイロードを QR コードとして送信者画面に表示、受信者カメラで読み取る方式（**QHand**）を設計・実装した。

しかし、この方式を実運用へ適用する過程で、暗号プロトコル層とは独立した物理・伝送層の本質的な課題が顕在化する。暗号化メタデータ（送信者公開鍵・IV・認証タグ・セッション識別子）および Base64URL 符号化、さらに日本語を含む名刺・構造化データ本体を収容すると、ペイロード長は容易に単一 QR コードの安定した読み取り上限を超える。結果として複数フレームを循環表示する**連続 QR コード転送**が必要となるが、表示サイズ・1 フレーム容量・切替速度・誤り訂正レベルや符号方式の選定が不適切であれば、カメラの取りこぼしやフォーカス不良による周回待ちが発生し、対面での体験を著しく損なう。

本レポートの主な貢献は以下の 3 点である。

1. **サーバー非保持・ブラウザ完結型プロトコル `qhand-handoff/v1` の体系化**: Web Crypto API と Cloudflare Durable Object の原子的状態管理を組み合わせ、本文・暗号文をサーバーへ一切送らない設計と脅威モデル・安全性境界を明文化する。
2. **鍵交換トランスポートの比較設計**: 通常版（短命サーバー中継）に加え、完全サーバー非依存を実現する音響鍵交換方式（`qhand-handoff/acoustic/v1`）とオフライン QR 方式（`qhand-handoff/offline/v1`）の設計および SAS による MITM 検証機構を整理する。
3. **連続 QR 転送のモデル化と自動ベンチマーク設計**: QR 物理寸法・情報密度・切替間隔・符号方式のトレードオフを定式化し、実効スループット（goodput）に基づく再現可能な実験プロトコルを提示する（実測結果および最適設定は Phase 2 以降で統合予定）。

---

## 2. 関連技術と要件定義

### 2.1 既存手法との比較

対面での短距離データ共有に用いられる主要アプローチと QHand の比較を表 2.1 に示す。

| 手法 | サーバーへの本文保存 | クロスプラットフォーム (iOS/Android) | 専用アプリ不要 (Web 完結) | 第三者撮影に対する秘匿性 | 転送容量・速度の特性 |
| :--- | :---: | :---: | :---: | :---: | :--- |
| クラウド型デジタル名刺 | あり | ○ | ○（閲覧のみ含む） | △（URL 漏洩で閲覧可） | 高速・大容量（ネットワーク依存） |
| 平文 QR（vCard 等） | なし | ○ | ○ | ×（撮影即復号） | 単一 QR は数百 byte〜数 KB 程度 |
| AirDrop / Quick Share | なし | ×（同一 OS 圏中心） | ○（OS 標準） | ○（対面承認あり） | 高速・大容量（BLE + Wi-Fi Direct） |
| 既存 Animated QR（BC-UR 等） | なし | ○ | △（専用ウォレット中心） | △（平文用途が多く暗号は別途） | 噴水符号等により連続転送可能 |
| **QHand（通常版）** | **なし**（公開鍵・状態のみ） | **○** | **○** | **○**（対象 Receiver 向け E2EE） | 連続 QR により最大 25.6 KB（設計上限） |
| **QHand（音響 / オフライン版）** | **なし**（完全サーバー非依存） | **○** | **○**（事前 PWA 導入） | **○**（E2EE + 6 桁 SAS 検証） | 連続 QR により最大 25.6 KB（設計上限） |

### 2.2 脅威モデルと信頼境界（Trust Boundary）

QHand は「暗号化による万能な安全性」を主張せず、守る対象と保証外の範囲（非目標）を明確に分離する。

#### 守る対象（In-Scope Threats）
- **最終 QR の第三者撮影（Shoulder Surfing / 盗撮）**: 送信者画面に表示された暗号化 QR コードを第三者が撮影・読み取りしても、受信者ブラウザ内の非抽出（non-extractable）秘密鍵がなければ復号できない。
- **サーバー運営者・中継インフラによる本文閲覧**: 情報本文も暗号文も API へ送信・保存しないため、サーバー側のログやストレージ侵害から本文は漏洩しない。
- **API 通信の盗聴**: 公開鍵およびセッション制御通信は HTTPS により保護する。
- **受信者公開鍵の後からの差し替え（レースコンディション / 乗っ取り）**: セッションに対して最初に登録された受信者公開鍵のみを原子的に固定し、2 回目以降の登録を拒否する。
- **QR ペイロードの改ざん・別セッション混入・ダウングレード**: AES-GCM 認証タグおよびプロトコル・セッション・種別・アルゴリズム識別子を含む AAD / HKDF コンテキストにより検出する。
- **トークン推測およびセッション再利用**: 256-bit 乱数由来のトークン（サーバー側には SHA-256 ハッシュのみ保存）、URL Fragment による HTTP 送信回避、および短命 TTL（既定 90 秒）と状態遷移管理により防止する。

#### MVP で保証しない範囲（Out-of-Scope / Assumptions）
- Sender または Receiver 端末自体がマルウェア等に侵害されている場合、あるいは悪意あるブラウザ拡張が DOM・メモリへアクセス可能な場合。
- 受信者が復号後に情報を撮影・再配布する行為（DRM 的保護は対象外）。
- 長期鍵・PKI 証明書に基づく法的な本人性証明や否認防止。
- 悪意ある配信元が改変された JavaScript を配信するサプライチェーン攻撃（配信基盤の完全性は前提とする）。
- 通常版における、完全に悪意あるサーバーによる初回公開鍵登録時点での能動的 MITM（この脅威に対しては 3.4 節の音響版・オフライン版における SAS 対面確認が防御を提供する）。
- 医療情報・金融口座認証情報・API 秘密鍵・復旧コード等の高機密データ共有。

### 2.3 要件定義

以上の脅威モデルから、システム全体の設計要件を次のように定める。

- **R1（秘密の端末内完結）**: 秘密鍵・共有秘密・AES 鍵・本文・暗号文をブラウザ外へ送信せず、永続ストレージ（localStorage / IndexedDB / Service Worker Cache）にも秘密鍵やトークン生値を保存しない。
- **R2（標準暗号の厳守）**: 独自暗号を実装せず、Web Crypto API の標準プリミティブのみを用いる。
- **R3（セッション単位の前方秘匿性）**: セッションごとに新規の一時鍵ペアを生成し、同一 AES 鍵の再利用および AES-GCM IV の再利用を構造的に禁止する。
- **R4（実用的な対面転送性能）**: 名刺および一般的な構造化データ（数百 bytes〜十数 KB 規模）を、対面でストレスのない時間内に高い成功率で光学転送できること。

---

## 3. 暗号化 QR 受け渡しプロトコル設計

本章では、QHand の中核である通常版プロトコル `qhand-handoff/v1` のアーキテクチャ・暗号仕様・状態管理を記述し、続いてサーバー非依存型の拡張トランスポート方式と比較する。

### 3.1 システムアーキテクチャとデータ境界

通常版 QHand は、ブラウザ上で動作する Frontend（React + Vite）と、セッション状態および受信者公開鍵のみを一時管理する Backend（Hono + Cloudflare Workers + `HandoffSession` Durable Object）で構成される。図 3.1 に信頼境界（Trust Boundary）とデータフローを示す。

```mermaid
flowchart LR
    subgraph Sender["Sender Browser (Trusted Endpoint)"]
        S_DATA["Plaintext (HandoffEnvelope)"]
        S_KEY["Sender Ephemeral Private Key (non-extractable)"]
        S_CRYPTO["Web Crypto (ECDH + HKDF + AES-GCM)"]
        S_QR["QR Generator (Single / Animated)"]
    end

    subgraph Server["Cloudflare Workers + Durable Object (Minimal Coordinator)"]
        DO_STATE["Session State + Token SHA-256 Hash"]
        DO_PUB["First Receiver Public Key (Immutable)"]
    end

    subgraph Receiver["Receiver Browser (Trusted Endpoint)"]
        R_KEY["Receiver Ephemeral Private Key (non-extractable)"]
        R_CRYPTO["Web Crypto (ECDH + HKDF + AES-GCM)"]
        R_SCAN["QR Scanner + Chunk Collector"]
        R_DATA["Decrypted Data"]
    end

    S_CRYPTO -->|"1. Create Session / Poll State (HTTPS)"| DO_STATE
    S_QR -. "2. Start QR (URL#receiverStartToken)" .-> R_SCAN
    R_CRYPTO -->|"3. Register Receiver Public Key (HTTPS)"| DO_PUB
    DO_PUB -->|"4. Fetch Receiver Public Key (HTTPS)"| S_CRYPTO
    S_QR ==>|"5. Encrypted Payload QR (Optical Channel)"| R_SCAN
    R_SCAN --> R_CRYPTO --> R_DATA

    S_DATA --> S_CRYPTO
    S_KEY -. "Never leaves memory" .-> S_CRYPTO
    R_KEY -. "Never leaves memory" .-> R_CRYPTO
```

**図 3.1: QHand（通常版）のシステム構成と信頼境界**

重要な設計原則として、サーバーは**公開鍵交換とセッション状態同期のための最小限の調整主体**に徹する。Durable Object ストレージが保持するレコードは `sessionId`、`senderTokenHash`、`receiverStartTokenHash`、`receiverPublicKey`、`state`、`createdAt`、`expiresAt`、`completedAt` のみであり、情報本文や暗号文を扱うエンドポイント自体が存在しない。

### 3.2 プロトコルフローとトークン秘匿設計

公開 API のベースパスは `/api/v1/handoff-sessions` であり、1 回の受け渡しは以下のシーケンス（図 3.2）で実行される。

```mermaid
sequenceDiagram
    autonumber
    participant S as Sender Browser
    participant W as Worker / Durable Object
    participant R as Receiver Browser

    S->>W: POST /api/v1/handoff-sessions {protocolVersion: 1}
    W->>W: sessionId, senderToken, receiverStartToken を生成 (各 256-bit 乱数)
    W->>W: Token の SHA-256 ハッシュのみ DO へ保存 (TTL: 既定 90s)
    W-->>S: 201 {sessionId, senderToken, receiverStartToken, expiresAt}

    S->>S: 開始 URL 生成 (https://origin/receive/sessionId#receiverStartToken)
    S-->>R: [光学転送 1] 開始 QR コードを表示・読み取り

    R->>R: Fragment から receiverStartToken を抽出後、URL 履歴から即時除去
    R->>R: 非抽出 ECDH P-256 一時鍵ペア (skR, pkR) を生成
    R->>W: POST /api/v1/handoff-sessions/:id/receiver-key (Bearer receiverStartToken, pkR)
    W->>W: blockConcurrencyWhile() 内で初回 pkR を原子的に固定 (state: receiver_bound)
    W-->>R: 200 {sessionId, state: "receiver_bound", expiresAt}

    loop 1 秒間隔ポーリング
        S->>W: GET /api/v1/handoff-sessions/:id (Bearer senderToken)
        W-->>S: 200 {state: "receiver_bound", receiverPublicKey: pkR}
    end

    S->>S: 非抽出 ECDH P-256 一時鍵ペア (skS, pkS) を生成
    S->>S: ECDH + HKDF-SHA-256 で AES-256-GCM 鍵導出、HandoffEnvelope を暗号化
    S->>W: POST /api/v1/handoff-sessions/:id/presented (state: qr_presented)
    S-->>R: [光学転送 2] 暗号化 Payload QR（単一または連続フレーム）を表示・読み取り

    R->>R: フレーム復元・スキーマ検証・ECDH + HKDF で同一 AES 鍵導出・復号
    R->>W: POST /api/v1/handoff-sessions/:id/complete (state: completed)
    W-->>R: 200 {sessionId, state: "completed", completedAt}
```

**図 3.2: 通常版プロトコル（`qhand-handoff/v1`）のシーケンス**

#### URL Fragment によるトークン漏洩防止
開始 QR に埋め込まれる URL は `https://<frontend-origin>/receive/<sessionId>#<receiverStartToken>` の形式をとる。`receiverStartToken` をクエリパラメータではなく **URL Fragment (`#`)** に格納することで、HTTP リクエスト先サーバー、CDN・リバースプロキシのアクセスログ、および `Referer` ヘッダーへトークン生値が送信されることを防ぐ。受信側ブラウザは Fragment をメモリへ取り込んだ直後に URL から除去し、ブラウザ履歴への残留も抑制する。

#### 原子的状態遷移と短命ライフサイクル
セッション状態は `created` $\to$ `receiver_bound` $\to$ `qr_presented` $\to$ `completed`（および終端状態 `cancelled` / `expired`）と単調に遷移する（図 3.3）。

```mermaid
stateDiagram-v2
    [*] --> created: POST /handoff-sessions
    created --> receiver_bound: POST /receiver-key (初回のみ)
    receiver_bound --> qr_presented: POST /presented
    qr_presented --> completed: POST /complete

    created --> cancelled: POST /cancel
    receiver_bound --> cancelled: POST /cancel
    qr_presented --> cancelled: POST /cancel

    created --> expired: TTL 超過 (Alarm / 評価時)
    receiver_bound --> expired: TTL 超過
    qr_presented --> expired: TTL 超過

    expired --> [*]: Tombstone TTL (5分) 後に完全削除
```

**図 3.3: `HandoffSession` Durable Object の状態遷移**

すべての状態更新は `DurableObjectState.blockConcurrencyWhile()` によって直列化される。これにより、複数の受信者端末が同一セッションへ同時に `POST /receiver-key` を送信した場合でも、最初に到達した 1 件のみが `receiverPublicKey` として固定され、後続リクエストは `409 RECEIVER_ALREADY_BOUND` で確実に拒否される。また、セッション TTL（既定 90 秒、許可範囲 60〜120 秒）の到来時には Durable Object Alarm が発火して `expired` へ遷移させ、5 分間の Tombstone 期間経過後にストレージからレコードを完全削除する。

### 3.3 暗号プリミティブと鍵導出

通常版プロトコル（識別子: `qhand-handoff/v1`、アルゴリズム識別子: `ECDH-P256+HKDF-SHA256+A256GCM`）における暗号処理は、すべてブラウザ標準の Web Crypto API で実行する。

#### 1. 鍵ペア生成と公開鍵表現
Sender および Receiver は、それぞれセッションごとに新規の ECDH（NIST P-256）一時鍵ペアを `extractable = false` で生成する。公開鍵は非圧縮 raw 形式（65 bytes、先頭 `0x04` + 32-byte $x$ 座標 + 32-byte $y$ 座標）としてエクスポートし、パディングなしの Base64URL 文字列でシリアライズする。

#### 2. コンテキスト束縛付き鍵導出（ECDH + HKDF-SHA-256）
共有秘密 $Z \in \{0, 1\}^{256}$ を ECDH により算出した後、そのまま対称鍵としては使用せず、HKDF-SHA-256（RFC 5869）により 256-bit の AES-GCM 鍵 $K_{\text{enc}}$（`extractable = false`）を導出する。

$$
Z = \text{ECDH}_{\text{P-256}}(\text{sk}_{\text{self}}, \text{pk}_{\text{other}})
$$

$$
\text{salt} = \text{SHA-256}\Big(\text{UTF8}\big(\text{"qhand-handoff/v1|1|"} \mathbin{\|} \text{sessionId}\big)\Big)
$$

$$
\text{info} = \text{UTF8}\Big(\text{"qhand-handoff/v1|1|"} \mathbin{\|} \text{sessionId} \mathbin{\|} \text{"|"} \mathbin{\|} \text{contentType} \mathbin{\|} \text{"|"} \mathbin{\|} \text{"ECDH-P256+HKDF-SHA256+A256GCM"}\Big)
$$

$$
K_{\text{enc}} = \text{HKDF-SHA-256}(\text{IKM} = Z,\; \text{salt},\; \text{info},\; L = 32\text{ bytes})
$$

ここで `sessionId` は `s_` に続く 32-byte 乱数の Base64URL（43 文字）、`contentType` は `"business_card"` または `"structured_data"` のいずれかである。`sessionId`、`contentType`、および暗号スイート識別子を KDF コンテキストへ明示的に組み込むことで、異なるセッション間や異なるデータ種別間での鍵の混用を構造的に排除している。

#### 3. 認証付き暗号（AES-256-GCM）
平文は `HandoffEnvelope`（バージョン `v: 1`、種別 `type`、作成時刻 `createdAt`、本体 `data`）の UTF-8 表現とし、`crypto.getRandomValues()` で生成した 96-bit（12 bytes）のランダム IV と、$\text{AAD} = \text{info}$ を用いて AES-256-GCM（認証タグ長 128-bit）で暗号化する。

$$
(\text{CT}, \text{Tag}) = \text{AES-256-GCM-Enc}\big(K_{\text{enc}},\; \text{IV},\; \text{Plaintext},\; \text{AAD} = \text{info}\big)
$$

1 つの AES 鍵は 1 回の受け渡しに対して 1 回のみ暗号化に使用する設計であり、IV 衝突リスクを排除している。復号側では、QR から読み取った `EncryptedHandoffPayload` のスキーマ・固定キー集合・バイト長（公開鍵 65 bytes、IV 12 bytes、暗号文 $\ge 16$ bytes）および現在セッションとの一致を検証した後にのみ復号を実行する。

### 3.4 鍵交換トランスポートの拡張比較（サーバー非依存方式）

通常版は最小限のサーバー中継により「開始 QR 読取 $\to$ 暗号文 QR 読取」の 2 ステップで完了する利便性を備える一方、通信圏外（機内・展示会場の電波混雑環境など）での利用や、サーバー自体を信頼しないゼロトラスト要件には制約が残る。これに対し QHand では、UI・データモデル・連続 QR 基盤を共通化しつつ、以下の 2 つの独立 PWA 方式を別プロトコル識別子で分離設計している。

| 項目 | 通常版 (`/`) | 音響鍵交換版 (`/acoustic/`) | 完全オフライン QR 版 (`/offline/`) |
| :--- | :--- | :--- | :--- |
| プロトコル識別子 | `qhand-handoff/v1` | `qhand-handoff/acoustic/v1` | `qhand-handoff/offline/v1` |
| 通信インフラ要件 | HTTPS（開始・鍵交換時のみ） | 不要（事前 PWA キャッシュ時） | 不要（事前 PWA キャッシュ時） |
| 公開鍵の返送経路 | Durable Object (HTTPS) | 音声変調 (`ggwave` 0.4.0, Audible Fast, 48 kHz) | 受信者画面に表示する応答 QR コード |
| 物理フレーム / 読取回数 | QR 読取 2 回 | QR 読取 2 回 + 90-byte 音響フレーム 1 回 | QR 読取 3 回（開始 $\to$ 応答 $\to$ 暗号文） |
| 鍵導出 salt | `SHA-256(protocol\|1\|sessionId)` | `transcriptHash = SHA-256(CanonicalTranscript)` | `transcriptHash = SHA-256(CanonicalTranscript)` |
| 対面 MITM 検証 | なし（サーバー初回固定に依存） | **6 桁 SAS**（暗号化・復号前に必須確認） | **6 桁 SAS**（暗号化・復号前に必須確認） |
| ブラウザ権限要件 | `camera=(self)` | `camera=(self)`, `microphone=(self)` | `camera=(self)` |

#### Transcript 束縛と 6 桁 SAS（Short Authentication String）
音響版およびオフライン版では、公開チャネル（音または画面）上での公開鍵差し替え（MITM）を検出するため、`protocol`・`sender-role`・`sessionId`・`nonceA`（16 bytes）・`senderPublicKey`・`receiver-role`・`nonceB`（16 bytes）・`receiverPublicKey` を長さ付きバイナリで固定順連結した **Canonical Transcript** の SHA-256 ハッシュ $H_T$ を計算し、ドメイン分離された HKDF により暗号鍵 $K_{\text{enc}}$ と SAS 鍵 $K_{\text{sas}}$ を導出する。

$$
H_T = \text{SHA-256}(\text{CanonicalTranscript})
$$

$$
K_{\text{enc}} = \text{HKDF-SHA-256}(Z,\; \text{salt}=H_T,\; \text{info}=\text{proto} \mathbin{\|} \text{"|encryption|A256GCM"},\; 32)
$$

$$
K_{\text{sas}} = \text{HKDF-SHA-256}(Z,\; \text{salt}=H_T,\; \text{info}=\text{proto} \mathbin{\|} \text{"|sas"},\; 32)
$$

両端末は $\text{HMAC-SHA-256}(K_{\text{sas}}, H_T)$ からモジュロバイアスを排して導出した 6 桁 SAS を画面表示し、対面で一致を目視確認した場合に限り暗号化・暗号文 QR 表示および復号へ進む。音響版の応答フレームは `ggwave` の 140-byte 上限に収めるため JSON を使わず、magic `"QHGR"` (4B) + version (1B) + `nonceB` (16B) + `receiverPublicKey` (65B) + CRC32 (4B) の計 **90 bytes 固定バイナリ**として符号化する。

### 3.5 安全性分析

表 3.1 に主要な脅威に対する QHand の防御機構と設計上の根拠を整理する。

| 脅威カテゴリ | 具体的攻撃シナリオ | 防御機構 | 該当レイヤー |
| :--- | :--- | :--- | :--- |
| 光学チャネル盗聴 | 第三者が暗号化 QR 画面を撮影 | 対象 Receiver 公開鍵に対する一時 ECDH + AES-256-GCM | 暗号層 |
| サーバー侵害・ログ漏洩 | Worker / DO ストレージやログの閲覧 | 本文・暗号文の非送信、Token SHA-256 ハッシュ保存、Fragment 利用 | アーキテクチャ / API |
| 公開鍵差し替え競合 | 複数端末からの `POST /receiver-key` 同時送信 | `blockConcurrencyWhile()` による初回公開鍵の原子的固定 | Durable Object |
| 公開鍵 MITM（サーバー非信頼） | 鍵交換経路での公開鍵すり替え | Canonical Transcript 束縛 + 6 桁 SAS の対面目視確認 | 音響 / オフライン版 |
| 改ざん・セッション跨ぎ | 暗号文のビット反転、別セッション QR の提示 | AES-GCM 128-bit タグ + `sessionId`・`contentType`・`alg` 含有 AAD | 暗号層 |
| リプレイ・期限後再利用 | 過去セッションの再利用 | セッション単位一時鍵、TTL（60〜120 秒）+ Alarm 削除、単調状態遷移 | 暗号層 / DO |
| フロントエンド攻撃・不正入力 | XSS、悪意ある URL リンク、過大 JSON / 構造汚染 | 厳格 CSP、exact-key validation、HTTP/HTTPS 限定 URL 検証、サイズ上限（25,600 bytes） | Frontend / Shared |

---

## 4. 連続 QR コード転送の設計と最適化課題

前章のプロトコルにより、情報本文と暗号文をサーバーから完全に分離できた。しかしその結果、すべての暗号化ペイロードを**スマートフォン画面 $\to$ カメラの光学チャネル**で伝送する必要が生じる。本章では QHand における連続 QR のフレーミング実装を分析し、光学転送効率を左右するパラメータと符号化の理論的トレードオフを定式化する。

### 4.1 暗号化ペイロードとフレーミング設計

通常版 QHand の `EncryptedHandoffPayload` は、次の固定順 JSON としてシリアライズされる（最大復元サイズ 25,600 bytes）。

```json
{
  "v": 1,
  "type": "encrypted_handoff",
  "sessionId": "s_<43 chars>",
  "contentType": "business_card",
  "alg": "ECDH-P256+HKDF-SHA256+A256GCM",
  "senderPublicKey": "<87 chars (65 bytes Base64URL)>",
  "iv": "<16 chars (12 bytes Base64URL)>",
  "ciphertext": "<Base64URL(CT || 16-byte Tag)>"
}
```

この構造において、平文サイズ $P$ bytes に対する暗号化ペイロード全体の UTF-8 バイト長 $L_{\text{payload}}$ は、AES-GCM タグ（16 bytes）、Base64URL 膨張率（$\approx 4/3$）、および JSON 固定メタデータ（約 300 bytes 強）を含め、概ね次式で与えられる。

$$
L_{\text{payload}}(P) \approx C_{\text{meta}} + \left\lceil \frac{4}{3}(P + 16) \right\rceil \quad (C_{\text{meta}} \approx 310\text{ bytes})
$$

たとえば平文 JSON が 1,200 bytes の名刺・構造化データであっても、$L_{\text{payload}}$ は約 1,930 bytes となり、単一フレーム既定上限（800 bytes）を超える。この場合、QHand（`encrypted-handoff-qr.ts`）は文字列を分割し、以下の `EncryptedHandoffQrChunk` JSON（最大 32 フレーム）を循環表示する。

```json
{
  "v": 1,
  "type": "encrypted_handoff_chunk",
  "sessionId": "s_<43 chars>",
  "handoffId": "<22 chars>",
  "index": 0,
  "total": 4,
  "data": "<slice of serialized EncryptedHandoffPayload>"
}
```

現行 QHand の既定チューニング値および実装制約を表 4.1 に示す。

| パラメータ | 現行既定値 | 設定可能範囲（送信側） | 受信側上限 / 仕様 |
| :--- | :---: | :---: | :--- |
| 1 フレーム最大バイト数 (`frameBytes`) | 800 bytes | 256 〜 2,000 bytes | 2,000 bytes（JSON 全体の UTF-8 長） |
| 切替間隔 (`rotationMs`) | 1,200 ms | 100 〜 10,000 ms | 順不同・重複フレーム許容で収集 |
| 最大フレーム数 | 32 枚 | 固定（32 枚） | 復元後ペイロード上限 25,600 bytes |
| QR 生成設定 | `qrcode` 1.5.4 / 幅 320 px | 誤り訂正 M / margin 2 / `#171717` on `#FFFFFF` | 切替ごとに Data URL を生成 |
| QR 読取設定 | `qr-scanner` 1.4.2 | 背面カメラ優先・全映像領域探索 | スキャン上限 10 回/秒 |

### 4.2 光学チャネルとしての QR 転送のトレードオフ

カメラによる連続 QR 読み取りは、送信画面（ディスプレイ解像度・輝度・リフレッシュレート）、空間伝搬（距離・角度・環境光・反射）、および受信カメラ（焦点距離・露光時間・フレームレート・デコーダ処理時間）から成る**非同期・片方向・パケット消失ありの光学チャネル**としてモデル化できる。効率を支配する主要 4 軸は次の通りである。

#### 軸 1: 表示サイズとモジュール物理幅（Physical Size & Module Pitch）
QR バージョンを $v \in \{1, \dots, 40\}$、クワイエットゾーン（余白）を片側 $q$ モジュール（ISO/IEC 18004 標準は $q = 4$）とすると、1 辺の総モジュール数 $M_{\text{outer}}$ および 1 モジュールあたりの物理幅 $w_{\text{mm}}$ は次式で表される。

$$
M_{\text{symbol}}(v) = 21 + 4(v - 1), \qquad M_{\text{outer}}(v, q) = M_{\text{symbol}}(v) + 2q
$$

$$
w_{\text{mm}} = \frac{D_{\text{mm}}}{M_{\text{outer}}(v, q)}
$$

ここで $D_{\text{mm}}$ は余白込みの QR 外寸実寸である。$D_{\text{mm}}$ が小さいほど同じ容量でも $w_{\text{mm}}$ が縮小し、カメラセンサー上の 1 モジュールあたり画素数が不足してデコード成功率が急落する。逆に $D_{\text{mm}}$ を大きくしすぎるとスマートフォン画面幅の制約を超えるほか、至近距離での画角収まりや手ブレ耐性が悪化する。

#### 軸 2: 1 フレーム容量（QR バージョン / 情報密度）
総ペイロードサイズ $S$ に対し、1 フレームの実質データ収容量を $B_{\text{eff}}$ とすると、必要フレーム数 $N = \lceil S / B_{\text{eff}} \rceil$ である。
- $B_{\text{eff}}$ を増やすと総枚数 $N$ とヘッダー重複比率は減少するが、QR バージョン $v$ が上昇してモジュール幅 $w_{\text{mm}}$ が小さくなり、1 フレームあたりの認識確率 $p(B, w_{\text{mm}}, T_{\text{rot}})$ が低下する。
- $B_{\text{eff}}$ を小さくすると 1 枚ごとの認識は極めて安定するが、$N$ が増大してチャンクヘッダーのオーバーヘッド比率が高まり、1 周あたりの所要時間 $N \cdot T_{\text{rot}}$ も延びる。

#### 軸 3: フレーム切替間隔（$T_{\text{rot}}$）とクーポンコレクター的待ち時間
各フレームが切替間隔 $T_{\text{rot}}$ で単純循環（ラウンドロビン）表示され、カメラのスキャン間隔を $T_{\text{scan}}$（例: 100 ms、10 fps）とすると、1 フレームの表示時間中にデコードを試行できる回数はおおよそ $k \approx \lfloor T_{\text{rot}} / T_{\text{scan}} \rfloor$ 回となる。
- $T_{\text{rot}}$ を短くしすぎると、画面更新の遷移フレーム（ティアリング・残像・モーションブラー）や露光タイミングのズレにより 1 表示機会あたりの取得確率 $p_{\text{hit}}$ が低下する。
- 一方、$T_{\text{rot}}$ を長くしすぎると、1 枚でも取りこぼした際に次の出現まで最大 $N \cdot T_{\text{rot}}$ の待ち時間が発生する。単純循環方式で全 $N$ 枚を収集する期待周回数 $E[R]$ は、各フレームが独立確率 $p_{\text{hit}}$ で取得できると仮定すると次式で表される。

$$
E[R] = \sum_{r=0}^{\infty} \Big(1 - \big(1 - (1 - p_{\text{hit}})^r\big)^N\Big)
$$

したがって、実効転送速度（goodput）を最大化するには、$N \cdot T_{\text{rot}}$ の短縮と $p_{\text{hit}}$ の維持のバランス点を見極める必要がある。

#### 軸 4: 符号方式（文字モード・誤り訂正レベル・消失訂正符号）
情報表現と冗長化の設計も、同じモジュール密度で運べる実質データ量と復元安定性に直結する。

| 符号化要素 | 現行方式（QHand MVP） | 代替・最適化候補 | 理論上の影響 |
| :--- | :--- | :--- | :--- |
| **文字エンコードモード** | Byte モード（8 bits/byte）に JSON + Base64URL | **Alphanumeric モード（11 bits / 2 chars = 5.5 bits/char）+ Base45（RFC 9285）**、または純粋バイナリ直接 Byte モード | Base64URL in Byte モードは元データ比 **1.333x** 膨張（＋JSON 冗長）。バイナリ直接 Byte モードなら **1.000x**、Base45 in Alphanumeric モードなら $(3/2) \times (5.5/8) \approx \mathbf{1.031x}$ となり、文字ベースでありながら実質膨張を約 3% に抑制可能（Byte モード JSON 比で大幅なバージョン低減が期待できる）。 |
| **QR 誤り訂正レベル (ECC)** | Level M（復元能力 約 15%） | Level L（約 7%）/ Q（約 25%）/ H（約 30%） | 画面表示 QR は紙面印刷のような物理的汚損が少なく、低 ECC（L）にすることで同一データ量での QR バージョンを下げ、モジュール幅 $w_{\text{mm}}$ を拡大できる可能性がある。ただし反射・グレア・モアレ環境では M/Q が有利になり得るため実測検証が必要。 |
| **フレーム間消失訂正** | 単純循環再送（Round-Robin） | **噴水符号（Fountain Code: LT / RaptorQ 等）** | 単純循環では残り 1 枚の欠落で最大 1 周待つ「末尾遅延（tail latency）」が生じる。噴水符号は任意の $N(1+\varepsilon)$ 個のフレーム受信で復元でき、特定フレーム欠落時の待ち時間を平準化できる一方、符号化オーバーヘッド $\varepsilon$ と小フレーム数（$N \le 10$）での効率低下に注意が必要。 |

---

## 5. QR 転送効率の検証実験

本章では、前章で定式化したトレードオフを実証的に評価するために設計した連続 QR 転送ベンチマーク（設計仕様: `qr-benchmark` / 識別子 `qr-bench/v1`）の実験系・指標・パラメータ空間を記述する。

> [!IMPORTANT]
> **検証進行中（Phase 2 待機）**: 本章の 5.1〜5.3 節は確定した実験プロトコルを記述している。5.4 節の実測データおよびグラフは、自動ベンチマーク実行完了後に追記する。

### 5.1 実験目的と評価指標（Metrics）

本実験の目的は、「容量の最大値」や「切替速度の最大値」を単独で追うのではなく、**表示サイズ・受信端末・撮影距離・総データ量ごとに、高い成功率を維持しつつ失敗試行に要した時間も含めて最も速くデータを完全復元できる条件**を特定することである。全端末に共通する単一の最適値は仮定しない。

#### 主評価指標
1. **光学成功率（Success Rate）** と **Wilson 95% 信頼区間**:
   $$\text{SuccessRate} = \frac{N_{\text{success}}}{N_{\text{valid\_optical}}}$$
   ここで $N_{\text{valid\_optical}} = N_{\text{success}} + N_{\text{read\_fail}}$ とし、通信断やカメラ停止による `invalid_environment`、未実行スキップ（`skipped_unreadable`）、および `unsupported` は分母から除外しつつ件数を併記する。
2. **実効転送速度（Aggregate Goodput, bytes/s）**:
   $$\text{Goodput}_{\text{agg}} = \frac{\sum_{i \in \mathcal{S}_{\text{good}}} \text{payloadBytes}_i}{\sum_{j \in \mathcal{V}_{\text{good}}} T_{\text{trial}, j}}$$
   ここで $\mathcal{S}_{\text{good}}$ は成功かつ計時品質良好な試行集合、$\mathcal{V}_{\text{good}}$ は成功・失敗双方を含む計時品質良好な有効光学試行集合、$T_{\text{trial}, j}$ は表示開始から成功または失敗確定までの経過秒数である。**失敗試行の所要時間も分母に含める**ことで、「高速だが頻繁に失敗する条件」を過大評価しない設計としている。
3. **完了時間（Completion Time: $p_{50}$, $p_{95}$）**:
   PC 基準時刻に換算した「Receiver の復元・SHA-256 照合完了時刻」と「PC の最初の描画呼び出し時刻」の差。成功かつ計時品質良好な試行に対し nearest-rank 法で中央値・95 パーセンタイルを算出する。

#### 補助指標
- 初回有効フレーム取得時間、QR 収集完了時間、実切替間隔（描画ログの $p_{50}/p_{95}$・最大値）、重複読み取り回数、未取得フレーム番号分布、QR 事前生成時間。

### 5.2 実験環境と測定系

#### 測定アーキテクチャ
人手による介入（接続・カメラ許可・端末固定・サイズ変更時の距離再調整）と自動計測（条件切替・反復・不調条件スキップ・記録・集計）を分離した測定系を用いる（図 5.1）。

```mermaid
flowchart LR
    PC["PC /controller (QR Display + Scheduler)"]
    SRV["Control & Logging Server (HTTPS / WSS + JSONL)"]
    PHONE["Smartphone /receiver (Camera + qr-scanner + SHA-256 Verifier)"]

    PC <-->|"Control & Timing Metadata Only (No payload / seed / QR)"| SRV
    SRV <-->|"Control & Progress Metadata Only"| PHONE
    PC ==>|"Optical QR Channel Only (qr-bench/v1 Frames)"| PHONE
```

**図 5.1: 自動ベンチマーク測定系の構成**

データの完全性と実験の正当性を担保するため、制御用 WebSocket 経路には元データ・チャンク・QR 画像・データ生成 seed を一切送信せず、Receiver へは期待ハッシュ・フレーム数・タイムアウト等の検証用メタデータのみを渡す。元データは試行ごとの疑似ランダム bytes とし、反復番号に対応する seed を条件間で揃えることで QR 模様の偶然による偏りを抑制する。

#### 物理サイズ校正と環境記録
PC 画面とスマートフォン画面では同一 CSS px でも実寸・画素密度（DPR）・発光特性が異なる。そのため各サイズブロック開始前に、画面上の 100 CSS px 校正線を定規で実測し、次式により実寸およびモジュール幅を算出・記録する。

$$
\text{mmPerCssPx} = \frac{L_{\text{measured, mm}}}{100}, \qquad D_{\text{mm}} = D_{\text{CSS px}} \times \text{mmPerCssPx}
$$

また、サイズブロックごとに表示側 PC（OS・ブラウザ・モニター・解像度・DPR・zoom・リフレッシュレート）、受信スマートフォン（機種・OS・ブラウザ・`MediaStreamTrack` 実設定・デコーダ方式）、および設置条件（レンズ–画面間距離 cm・角度・照度・反射・画面輝度）を記録し、ズーム変更や画面サイズ変更を検知した場合は自動中断する。

#### 端末間時計同期と計時品質基準
端末間の `Date.now()` には時刻ずれがあるため、各試行の直前および直後に、両端の単調時計 `performance.now()` を用いた 20 回の ping/pong 同期を実施し、最小 RTT サンプルを採用する。

$$
\text{offset} = \frac{(t_2 - t_1) + (t_3 - t_4)}{2}, \qquad \text{RTT} = (t_4 - t_1) - (t_3 - t_2)
$$

$$
t_{\text{Receiver}\to\text{PC}} = t_{\text{Receiver}} - \text{offset}
$$

採用サンプルの $\text{RTT}/2 \le \min(20\text{ ms},\; 0.1 \times T_{\text{rot}})$ かつ前後オフセット差 $\le 10\text{ ms}$（静止 QR は $20\text{ ms}$ 以下）を計時品質基準とし、超過試行は `timing_unreliable` として光学成否のみ保持し時間ランキングから除外する。

#### タイムアウトと異常分離
1 周時間 $T_{\text{cycle}} = N \times T_{\text{rot}}$ に対し、進捗停止判定および総タイムアウトをフレーム数・切替間隔に応じて動的に算出する。

$$
T_{\text{no-progress}} = \max(8000\text{ ms},\; 1.5 \cdot T_{\text{cycle}}), \qquad T_{\text{timeout}} = \max(30000\text{ ms},\; 3 \cdot T_{\text{cycle}} + 5000\text{ ms})
$$

新規フレーム取得時のみ $T_{\text{no-progress}}$ をリセットし、重複読み取りでは延長しない。同一条件・データ量で有効光学試行が連続 3 回失敗した場合は、位置合わせ用 QR によるヘルスチェック（最大 10 秒）を実施し、設置ずれでなければ当該条件の残り反復のみを `skipped_unreadable` としてスキップする。通信断・カメラ停止・非表示化などは `invalid_environment` として光学失敗から厳密に分離し、50 有効試行ごとに 30 秒の冷却休止を挿入して端末のサーマルスロットリング影響を抑える。

### 5.3 実験条件（パラメータ空間）

ベンチマーク MVP では、まず表示サイズ・1 フレーム容量・切替間隔の相互作用を明確化するため、表 5.1 の固定条件および 2 段階探索計画（探索フェーズ $\to$ 確認フェーズ）を採用する。

| 項目 | MVP 基準設定（`qr-bench/v1`） | 拡張検証軸（Stage 2 計画） |
| :--- | :--- | :--- |
| **表示サイズ（外寸）** | 160 / 200 / 240 / 280 / 320 CSS px（実寸 mm 併記） | スマホ実機画面での最終確認 |
| **1 フレーム容量上限** | 400 / 600 / 800 / 1,000 / 1,200 / 1,600 / 2,000 bytes（7 水準） | — |
| **切替間隔 ($T_{\text{rot}}$)** | 100 / 200 / 300 / 500 / 800 / 1,200 / 1,600 ms（7 水準） | — |
| **誤り訂正レベル / 余白** | Level M / 4 モジュール、黒 `#000000` on 白 `#FFFFFF` | **Level L / M / Q / H** の比較、余白 2 vs 4 モジュール |
| **符号化・フレーミング** | JSON + Base64URL、Byte モード単一セグメント、単純循環表示 | **Alphanumeric + Base45**、バイナリ直接符号化、**噴水符号（LT / RaptorQ）** |
| **スキャン設定** | `qr-scanner`、背面カメラ、全映像探索、上限 10 回/秒 | ネイティブ `BarcodeDetector` vs WASM デコーダ比較 |
| **探索フェーズ** | 静止 QR（128 bytes × 3 回）＋複数 QR（8,192 bytes × 49 条件 × 5 回、反復ランダム化） | — |
| **確認フェーズ** | 探索上位 3 条件（成功率 $\ge 80\%$・ハッシュエラーなし）＋基準（800 B / 1,200 ms）を 2,048 / 8,192 / 24,576 bytes × 各 30 回実行 | 成功率 $\ge 95\%$・ハッシュエラーなしを暫定合格基準 |

なお、ベンチマーク MVP（`qr-bench/v1`）と QHand 現行実装では、ヘッダー構造、余白（4 vs 2 モジュール）、描画方式（事前生成 vs 切替時 Data URL 生成）、最大フレーム数（256 vs 32）に差異がある。したがって、本ベンチマークで得られた上位候補は「実験候補」として位置づけ、最終的な QHand 反映前に現行形式・スマホ実機表示での確認試験を実施する境界を明確に設ける。

### 5.4 実験結果（測定完了後に追記予定）

> [!NOTE]
> 以下は Phase 2（ベンチマーク実測完了後）に結果を挿入するための構成枠です。実測データは `data/`、可視化グラフは `figures/` に格納して本節から参照します。

#### 5.4.1 測定環境サマリ
<!-- TODO: 実測に使用した表示 PC・モニター・校正値 mmPerCssPx・受信スマホ機種・カメラ track 設定・距離 cm・照度を表形式で記載 -->

| Run ID | 表示端末 / 校正値 | 受信端末 (OS / Browser) | デコーダ方式 | 撮影距離 | 備考 |
| :--- | :--- | :--- | :--- | :---: | :--- |
| *(TBD)* | *(TBD)* | *(TBD)* | *(TBD)* | *(TBD)* | *(TBD)* |

#### 5.4.2 容量 × 切替間隔の探索結果（8,192 bytes）
<!-- TODO: figures/heatmap_size_xxx.png を挿入し、容量と切替間隔の相互作用（読取崖・goodput ピーク）を記述 -->

#### 5.4.3 確認フェーズ結果（2,048 / 8,192 / 24,576 bytes × 30 試行）
<!-- TODO: 上位候補 + 基準条件 (800B / 1200ms) の成功率 (Wilson 95% CI)、Aggregate Goodput、完了時間 p50/p95 を表形式で比較 -->

| 表示サイズ (mm) | データ量 (bytes) | 条件 (容量 / 間隔) | 有効試行数 | 成功率 [Wilson 95% CI] | Goodput (bytes/s) | 完了時間 $p_{50}$ / $p_{95}$ (s) |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| *(TBD)* | *(TBD)* | 800 B / 1,200 ms (基準) | *(TBD)* | *(TBD)* | *(TBD)* | *(TBD)* |
| *(TBD)* | *(TBD)* | *(上位候補 1)* | *(TBD)* | *(TBD)* | *(TBD)* | *(TBD)* |

#### 5.4.4 符号方式・誤り訂正レベル比較（Stage 2 実施時）
<!-- TODO: ECC L/M/Q/H、Base64URL(Byte) vs Base45(Alphanumeric)、単純循環 vs 噴水符号の比較結果を記載 -->

---

## 6. 考察

### 6.1 最適パラメータと QHand 実運用へのフィードバック（Phase 2 更新予定）

<!-- TODO: 第5.4節の実測結果に基づき、以下を考察する
- 物理モジュール幅 w_mm の実用下限（読み取り成功率が急落する臨界値）
- 現行既定値（800 bytes / 1,200 ms / 320 px）と最適候補の goodput・p95 改善倍率
- QHand の切替時 Data URL 生成を事前レンダリングへ変更した場合のフレームジッタ改善見込み
-->
*(ベンチマーク結果の集計完了後に、現行設定 `800 bytes / 1,200 ms` との定量的比較および推奨チューニング値を追記予定)*

### 6.2 符号化・プロトコル最適化による理論改善幅

現行の QHand（およびベンチマーク MVP）が採用する JSON + Base64URL（Byte モード）+ 単純循環方式に対し、プロトコル互換性を維持しつつ将来バージョン（例: `qhand-handoff/v2`）で検討可能な最適化の理論的インパクトを整理する。

1. **バイナリフレーミング + Base45（Alphanumeric モード）への移行**:
   現行の分割チャンクでは、1 フレームあたり約 130 bytes の JSON メタデータと Base64URL の 33% 膨張が発生する。ヘッダーを固定長バイナリ（例: version + handoffId + index + total で約 20 bytes）に圧縮し、全体を Base45 で符号化して QR の Alphanumeric モードで出力した場合、同等の QR バージョン（モジュール密度）で運べる実質暗号文量は理論上 **約 25〜35% 増加**し、必要フレーム数 $N$ を直接削減できる。
2. **誤り訂正レベル L の選択的適用**:
   ISO/IEC 18004 において、たとえば QR バージョン 15（$77 \times 77$ モジュール）の Byte モード最大容量は Level M で 412 bytes、Level L で 520 bytes（約 +26%）である。スマートフォン画面上のクリーンな表示環境で Level L の認識率が Level M と同等であれば、同一データ量でのモジュール幅 $w_{\text{mm}}$ を拡大するか、フレーム数を約 2 割削減できる。
3. **噴水符号（Fountain Code）の適用境界**:
   名刺等の小容量ペイロード（$N = 1 \sim 3$ 枚）では、噴水符号のヘッダーおよびオーバーヘッド $\varepsilon$（5〜15% 程度）が相対的に大きく、単純循環再送が有利である。一方、画像サムネイルや大規模構造化データなど $N \ge 10$ 枚となる領域では、1 枚の欠落による周回待ちコストが支配的となるため、LT 符号や RaptorQ による末尾遅延（$p_{95}$）削減効果が大きくなる。

### 6.3 妥当性への脅威と制約（Threats to Validity）

本レポートおよび実験設計における限界を明記する。

- **構成概念妥当性**: ベンチマークの「表示開始時刻」は `requestAnimationFrame` の描画呼び出し時刻であり、液晶・有機 EL パネルの実際の光学発光遅延を含まない。また、スキャナーのコールバック時刻には画像取得後のデコード計算時間が含まれる。
- **外的妥当性（PC 表示とスマホ表示の差）**: ベンチマーク MVP は PC モニター表示を固定スマホカメラで撮影するため、実際の対面利用（手持ちスマホ同士、手ブレ、有機 EL の PWM 調光・フリッカー、屋外の環境光反射）とは条件が異なる。最終的な推奨値はスマホ同士の実機確認によって裏付ける必要がある。
- **ブラウザ実装差**: `qr-scanner` が内部で利用するネイティブ `BarcodeDetector` API とフォールバックの WASM デコーダでは処理速度・高密度 QR 耐性が異なるため、端末・OS・ブラウザバージョンごとの層別分析が必要である。

---

## 7. まとめと今後の課題

本稿では、サーバーに本文および暗号文を一切送信・保存しない Web ブラウザ完結型の対面情報受け渡しプロトコル **QHand** の設計と安全性境界を体系化し、暗号化ペイロードの連続 QR 転送における光学的トレードオフと自動ベンチマーク評価手法を定式化した。

*(Phase 2 完了後、ここに実測に基づく最適パラメータの結論と QHand への反映結果を要約追記する)*

今後の課題として以下が挙げられる。
1. **多端末・スマホ間実機ベンチマークの実施**: iOS / Android・Safari / Chrome の組み合わせにおける最適領域の比較と、手持ち状態でのロバスト性評価。
2. **符号化・誤り訂正レベルの系統的評価**: ECC レベル（L/M/Q/H）、Base45（Alphanumeric モード）、および噴水符号（LT / RaptorQ）の実測比較。
3. **音響鍵交換・完全オフライン QR 方式の実機評価**: 騒音環境下での `ggwave` 応答成功率と、3 ステップオフライン QR における総所要時間・UX の定量比較。

---

## 8. 参考文献・付録

### 8.1 参考文献（References）

1. H. Krawczyk and P. Eronen, *"HMAC-based Extract-and-Expand Key Derivation Function (HKDF),"* RFC 5869, IETF, May 2010.
2. M. Dworkin, *"Recommendation for Block Cipher Modes of Operation: Galois/Counter Mode (GCM) and GMAC,"* NIST Special Publication 800-38D, Nov. 2007.
3. National Institute of Standards and Technology, *"Digital Signature Standard (DSS) / Recommended Elliptic Curves for Federal Government Use (P-256),"* FIPS PUB 186-5 / SP 800-186.
4. W3C, *"Web Cryptography API,"* W3C Recommendation. https://www.w3.org/TR/WebCryptoAPI/
5. ISO/IEC 18004, *"Information technology — Automatic identification and data capture techniques — QR Code bar code symbology specification."*
6. P. Faltstrom, F. Ljunggren, and D. van Gulik, *"The Base45 Data Encoding,"* RFC 9285, IETF, Aug. 2022.
7. DENSO WAVE, *"QR Code Version and Information Capacity / Quiet Zone Specification."* https://www.qrcode.com/en/about/version.html
8. M. Luby, *"LT Codes,"* Proc. 43rd Annual IEEE Symposium on Foundations of Computer Science (FOCS), pp. 271–280, 2002.
9. A. Shokrollahi and M. Luby, *"Raptor Codes,"* Foundations and Trends in Communications and Information Theory, vol. 6, no. 3–4, pp. 213–322, 2011.
10. Cloudflare, *"Durable Objects Documentation."* https://developers.cloudflare.com/durable-objects/
11. `node-qrcode` (v1.5.4) — https://github.com/soldair/node-qrcode
12. `qr-scanner` (v1.4.2) — https://github.com/nimiq/qr-scanner
13. `ggwave` (v0.4.0) — https://github.com/ggerganov/ggwave

---

### 8.2 付録 A: 暗号プロトコル固定テストベクトル（`qhand-handoff/v1`）

実装間の相互運用性および暗号仕様の再現性を検証するため、QHand テストスイート（`frontend/src/lib/handoff-crypto.test.ts`）で使用している固定テストベクトルを以下に示す。バイナリ値はすべてパディングなし Base64URL で表記する。

#### 共通鍵ペアおよびセッション情報

| 項目 | 値 |
| :--- | :--- |
| `sessionId` | `s_0123456789abcdefghijklmnopqrstuvwxyzABCDEFG` |
| Sender Public Key (raw 65B) | `BHwBcH1qTvpdXfqD-_S_gAxUPfL-l8EZQmBiPo-hbAigNjrDDA9eaaEaTI8Khj9K0bLWhnE8TenHU-dzzyCxNfI` |
| Sender Private Key (JWK `d`) | `R_DrbeEAH0-Zf4S-IkLmIH5DlWBe0GRvzDq5dmdCtw4` |
| Receiver Public Key (raw 65B) | `BEsY824WncopVscd7k5ZaZ3dsKvDBVNl_kWJrF50F-jjoREg6X6QM4Cl7fo7M_TSZ60aHtQ5iw8FgxedjkW0VWU` |
| Receiver Private Key (JWK `d`) | `HyW21PEn6l_Uk-cKWIbWOoAfLyr4o6pLD1Cneh_ek3M` |
| HKDF `salt` (SHA-256 32B) | `3LDR_X_DwH0iu_KtWQDQspfL0w78z0tW8N3QYsB2ll8` |
| AES-GCM `iv` (12B) | `AAECAwQFBgcICQoL` |

#### ベクトル 1: `contentType = "business_card"`

| 項目 | 値 |
| :--- | :--- |
| HKDF `info` / `AAD` | `qhand-handoff/v1\|1\|s_0123456789abcdefghijklmnopqrstuvwxyzABCDEFG\|business_card\|ECDH-P256+HKDF-SHA256+A256GCM` |
| 導出 AES-256 鍵 (32B) | `Cs-2uaykd98iBVryQoQK9b1p4jr6Zf7NuG5W0ZiRL94` |
| 平文 (UTF-8) | `QHand fixed test vector` |
| 暗号文 + 16B 認証タグ | `QPpgEKHxjIY0-wyOw2ZRPcLu20I7_ivCHW6lpeH8HhPdkingf0wM` |

#### ベクトル 2: `contentType = "structured_data"`

| 項目 | 値 |
| :--- | :--- |
| HKDF `info` / `AAD` | `qhand-handoff/v1\|1\|s_0123456789abcdefghijklmnopqrstuvwxyzABCDEFG\|structured_data\|ECDH-P256+HKDF-SHA256+A256GCM` |
| 導出 AES-256 鍵 (32B) | `Qnotx5qwPKxqkgRW0uA8-i2Ne9B-LQLIhpsfuFr7BUQ` |
| 平文 (UTF-8) | `QHand structured data fixed vector` |
| 暗号文 + 16B 認証タグ | `ZznUc7G4WzUS7xDj0IjY-mfM6cFt80ryL8e81riMhuedzv1lfxZDy-BIDbR13L6D7gg` |
