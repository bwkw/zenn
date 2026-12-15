---
title: "システムが壊れるのは「状態」ではなく「あいだ」だった"
emoji: "⏳"
type: "tech"
topics: ["設計", "アーキテクチャ", "分散システム", "AI", "レビュー"]
published: true
published_at: 2026-12-17 11:00
publication_name: "dress_code"
---

# TL;DR

- 型や単体テストが整うと、ある 1 時点の正しい状態はコーディングエージェントでもかなりの精度で書ける。そのぶん目立つようになってきたのが、**処理と処理の「あいだ」に起きるずれ**。1 リクエスト単位では正しく動くので、単体テストを通り抜ける。
- Pat Helland が書いたように、同時性が成り立つのはトランザクションの内側だけ。画面に表示した値も、通信途中のリクエストも、キューに積んだイベントも、ロックを離れた瞬間にすべて過去のデータになる。
- 実務でよく踏むずれは、**観測と実行・要求と応答・記録と伝播・移行・外部境界**の 5 つの「あいだ」に整理できる。
- 対処の道具はどれも昔からある。版照合（`If-Match` や条件付き `UPDATE`）、冪等キー、Transactional Outbox、Parallel Change（Expand and Contract）、境界での前提の明示。ただ、個別のやり方として覚えるより「どこに時間や境界が挟まっているか」で見渡した方が、設計の抜けに気づきやすい。
- すべての「あいだ」を強いロックや同期処理で閉じる必要はない。取り返しがつかない操作だけ事前に止めて、後から直せるずれは検知と補償で受ける。

![tl;dr](/images/designing-the-gaps-between-states/tldr.png)

# はじめに

こんにちは、Dress Code でプロダクトエンジニアをしている [ないとー](https://x.com/_bwkw_) です！

私たちは [DRESS CODE](https://www.dress-code.com/ja) という、人事・情報システム・総務・採用・コーポレートなど複数部門を横断する業務 OS を開発しています。

![事業ドメイン](/images/designing-the-gaps-between-states/business-domain.png)

以前、コーディングエージェントが書く不要な分岐を減らすために、判別共用体で「不正な状態を表現できなくする」話を書きました。型で状態の集合を締め、境界で parse し、単体テストを回す。この土台が揃うと、1 つの機能や 1 つの API の出来はかなり安定します。

https://zenn.dev/dress_code/articles/loose-types-and-dead-branches

それでも、テストは全部通っているのに、結合や本番運用に入ったところで静かに壊れる場面は残ります。最近向き合っていた不具合や設計の見直しを並べてみて、ようやく共通点が見えてきました。壊れていたのはある瞬間の状態ではなく、たいてい **状態と状態の「あいだ」** でした。

- 担当者が確認画面を開いてから承認ボタンを押すまでのあいだに、元の入力が書き換わる
- タイムアウトして再送したリクエストの裏で、実は 1 回目が完了していて処理が二重に走る
- DB を更新した直後にプロセスが落ちて、後段の通知や削除だけが抜ける
- データ構造を切り替えるデプロイのあいだに、旧コードが新データを読む
- 外部サービスから届いた日付のタイムゾーンの前提が、相手と自社で食い違う

どれも 1 リクエスト単体で見れば、ちゃんと動きます。エージェントに渡したコンテキストの中では矛盾がないので、生成されたコードも、そのコードに対して書いた単体テストもきれいに通ります。書く速度が上がったぶん、設計やレビューで目を配る場所が「状態」から「あいだ」に寄ってきている、というのが最近の体感です。

この記事では、よく踏む 5 つの「あいだ」を見取り図にまとめ、それぞれ壊れるコードと防ぐ形、テストでの捕まえ方まで整理してみます。どこまでを仕組みで止めて、どこからを許容するかの線引きも最後に置きます。設計やレビューのときに開ける地図として使ってもらえれば幸いです👋

# 同時性は、トランザクションの内側にしか存在しない

単体では正しいコードどうしを組み合わせたのに、なぜ矛盾が起きるのか。たいていは、システムのあちこちに共通の「いま」が 1 つあると無意識に思っているせいです。

Pat Helland は 2005 年の論文 "Data on the Outside versus Data on the Inside" で、サービスの内側にあるデータと外へ出たデータの違いを整理しています。

https://www.cidrdb.org/cidr2005/papers/P12.pdf

彼の整理はシンプルです。**同時性は、トランザクションの内側にしか存在しません**。データベースのトランザクションの中でロックを握っているあいだだけ、システムははっきりした「いま」を持てます。

ところが、データがロックを離れて外に出た瞬間、その前提は崩れます。API が返してブラウザに表示された JSON も、メッセージキューに積まれたイベントも、外部 SaaS から届いた CSV も、受け手が目にした時点ではすでにロックが外れており、元のデータは変わっているかもしれません。Helland はこれを、メッセージの中身はつねに過去からの便りであり、「いま」ではないと書いています。

コーディングエージェントが「あいだ」を落としやすいのも、この構造の延長にあります。エージェントは渡されたコードや仕様を静的な断面として読み、その断面の中でつじつまの合う実装を書きます。単体テストも同じで、多くは 1 つの断面に入力を渡して出力を確かめる形になります。トランザクションの内側の正しさはかなり上手く検証できても、**トランザクションとトランザクションのあいだに流れる時間**までは、こちらから問いを立てない限り網にかかりません。

実務で繰り返し踏む「あいだ」を並べてみると、だいたい次の 5 つに収まります。

| どの「あいだ」か | 起きるずれ | よくある思い込み | 主な対処 |
| --- | --- | --- | --- |
| **観測と実行のあいだ** | 画面で見た値と、確定時の値が違う | 見た内容をそのまま承認したはず | 版照合（`If-Match` / 条件付き `UPDATE`） |
| **要求と応答のあいだ** | 応答が返らず、実行済みか未実行か分からない | タイムアウト＝失敗した | 冪等キー（`Idempotency-Key`）と再送設計 |
| **記録と伝播のあいだ** | 正本を変えたのに、外部や写しと食い違う | DB 更新の次に呼べば両方そろう | Transactional Outbox / 写しの回収 |
| **移行のあいだ** | 旧コードと新データ、新コードと旧データが同居する | デプロイすれば一斉に A から B へ切り替わる | Parallel Change（Expand and Contract） |
| **外部境界のあいだ** | 相手と自社で時間・表現の前提が食い違う | 日付や文字列は渡せば同じ意味になる | 境界での型変換と前提の必須化 |

ここから 1 つずつ見ていきます。

# 確認したはずの内容が、押したときには変わっている

いちばん身近なのは、**観測してから実行するまでのあいだ**です。セキュリティでは TOCTOU（Time-of-check to time-of-use）、データベースや HTTP の世界では Lost Update（更新の消失）と呼ばれます。

たとえば、申請内容を画面で確認して「承認」ボタンを押す処理。素直に書くとこうなります。

```typescript
// 確認画面で何を見ていたかに関係なく、いま DB にある最新行を承認してしまう
async function approveRequest(requestId: string, approverId: string) {
  await db.query(
    `UPDATE requests
     SET status = 'approved', approver_id = $2
     WHERE id = $1 AND status = 'pending'`,
    [requestId, approverId],
  );
}
```

`status` が `pending` のときだけ `approved` にしているので、単体で見ればきちんとしたコードに見えます。

でも、承認者が確認画面を開いている数分のあいだに、申請者が金額や利用目的を書き換えていたとしたらどうなるか。承認者は書き換わる前の画面を見てボタンを押したのに、DB 上では書き換わった後の内容が承認済みになります。しかも、どちらも合法な操作なのでエラーは 1 つも出ません。画面で見た値と DB の値がすれ違ったことに、誰も気づかないまま進みます。

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#e0f2fe', 'actorBorder': '#0284c7', 'actorTextColor': '#0f172a', 'actorLineColor': '#64748b', 'signalColor': '#3b82f6', 'signalTextColor': '#3b82f6', 'noteBkgColor': '#fef3c7', 'noteBorderColor': '#d97706', 'noteTextColor': '#1e293b'}}}%%
sequenceDiagram
  participant A as 承認者
  participant DB as サーバー / DB
  participant B as 申請者

  A->>DB: 申請を取得（v1: 金額 1万円）
  B->>DB: 内容を更新（v2: 金額 10万円）
  A->>DB: 承認ボタンを押す（v1 を見たつもり）
  Note over DB: 版を照合しないと、v2 がそのまま承認済みになる
```

防ぐ方法は単純で、**「どの版を見て判断したか」を操作の入力に含め、更新条件で一緒に照合する**ことです。HTTP なら RFC 9110 の条件付きリクエスト（`ETag` と `If-Match`）がまさにこの用途に用意されています。

https://httpwg.org/specs/rfc9110.html

```typescript
// 画面で見ていた version を受け取り、一致したときだけ更新する
async function approveRequest(
  requestId: string,
  expectedVersion: number,
  approverId: string,
) {
  const result = await db.query(
    `UPDATE requests
     SET status = 'approved',
         approver_id = $3,
         version = version + 1
     WHERE id = $1
       AND status = 'pending'
       AND version = $2
     RETURNING id, version`,
    [requestId, expectedVersion, approverId],
  );

  if (result.rowCount === 0) {
    // 対象不在や状態遷移済み、version 不一致のいずれもここに落ちる。HTTP なら 412 / 409 等を返して画面を読み直させる
    throw new StaleVersionError(requestId, expectedVersion);
  }
  return result.rows[0];
}
```

ここでうっかりやりがちなのが、`SELECT` で `version` を確認してから別クエリで `UPDATE` してしまう書き方です。確認と更新を 2 文に分けた瞬間に、その 2 文のあいだに別の更新が割り込める穴が空きます。`UPDATE` の `WHERE` 句に `version` を入れて 1 回の原子的操作にしておくのが定石です。

もう 1 つ、確認や承認の周辺で気をつけたいのが、**あいだに起きる操作の意味を混ぜないこと**です。たとえば、承認前に本人が申請を取り下げて直す「引き戻し」と、承認者が不備を指摘して返す「差し戻し」は、結果の状態だけ見ればどちらも「入力中に戻る」に見えます。ただ、履歴や通知まで 1 つに混ぜると、承認者が差し戻した覚えがないのに差し戻し回数が増えている、といった妙な挙動が出ます。同じ状態に戻る操作でも、あいだに誰が何をしたかは別物として持っておく方が後が楽です。

# タイムアウトは、失敗の証明にならない

次は、クライアントがリクエストを送ってからレスポンスを受け取るまでのあいだです。

ネットワーク越しに処理を呼び出してタイムアウトや接続断が起きたとき、呼び出し側には次の 2 つを見分ける手段がありません。

- サーバーに届く前に切れた（処理は動いていない）
- サーバーで処理は終わったが、レスポンスが戻る途中で切れた（処理はもう動いた）

ここで「エラーになったからやり直そう」とそのまま再送すると、決済が二重に走ったり、アカウント発行や通知が 2 通飛んだりします。

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#e0f2fe', 'actorBorder': '#0284c7', 'actorTextColor': '#0f172a', 'actorLineColor': '#64748b', 'signalColor': '#3b82f6', 'signalTextColor': '#3b82f6', 'noteBkgColor': '#fef3c7', 'noteBorderColor': '#d97706', 'noteTextColor': '#1e293b'}}}%%
sequenceDiagram
  participant C as クライアント
  participant S as サーバー

  C->>S: POST /payouts (Idempotency-Key: k1)
  Note over S: 決済を実行し、k1 の結果を保存
  S--xC: 応答が途中で切れる（タイムアウト）
  C->>S: POST /payouts (Idempotency-Key: k1) 再送
  Note over S: 再実行せず、保存済みの k1 の結果を返す
  S-->>C: 200 OK（1回目と同じ結果）
```

このあいだを扱う定番が **冪等キー（`Idempotency-Key`）** です。クライアントが操作ごとに一意なキーを作り、再送するときも同じキーを添えます。サーバー側は「そのキーで何を返したか」を業務データの更新と同じトランザクション内で保存しておき、同じキーが再び来たら処理を実行せず前回の結果を返します。Stripe の設計解説が、ネットワーク断のパターンごとに挙動を整理していて分かりやすいです。

https://stripe.com/blog/idempotency

```typescript
async function createPayout(
  idempotencyKey: string,
  payload: CreatePayoutInput,
) {
  return db.transaction(async (tx) => {
    const existing = await tx.query(
      `SELECT response_body, request_hash
       FROM idempotency_keys
       WHERE key = $1`,
      [idempotencyKey],
    );

    const requestHash = hashPayload(payload);
    if (existing.rowCount > 0) {
      // 同じキーで別内容が来た場合は誤用として止める
      if (existing.rows[0].request_hash !== requestHash) {
        throw new IdempotencyConflictError(idempotencyKey);
      }
      return existing.rows[0].response_body;
    }

    // DB 内の残高移動や、Outbox への支払い指示登録を想定（外部決済 API は tx 外で呼ぶ）
    const payout = await insertPayout(tx, payload);

    await tx.query(
      `INSERT INTO idempotency_keys (key, request_hash, response_body)
       VALUES ($1, $2, $3)`,
      [idempotencyKey, requestHash, payout],
    );
    return payout;
  });
}
```

:::message
同じキーのリクエストが同時に 2 つ飛び込んでくる場面では、上の `SELECT` だけでは両方が素通りします。実運用では `idempotency_keys.key` に一意制約を張り、`INSERT ... ON CONFLICT DO NOTHING` で先に枠を押さえておきます。1 つ目がまだ処理中（結果が未確定）のあいだに 2 つ目が来たら `409 Conflict` 等でリトライを促し、確定後に届いたら保存済みの結果を返す形が定石です。
:::

通信が切れないように頑張るのではなく、**切れる前提で、何度やり直しても同じ結果に着地させる**。ここを押さえておくと、呼び出し側もためらわずにリトライを書けます。

# 正本を消しても、写しはすぐには消えない

3 つ目は、自分のデータベースを更新してから、外部サービスやキュー、別テーブルへ変更を伝えるまでのあいだです。いわゆる **Dual Write（二重書き込み）問題** です。

```typescript
// DB 更新と外部キュー送信が別々の操作になっている
async function deletePersonalId(personId: string) {
  await db.query(`DELETE FROM personal_ids WHERE person_id = $1`, [personId]);
  // ここでプロセスが落ちると、台帳からは消えたのに手続きや送信ファイルの写しだけが残る
  await queue.publish("personal_id.deleted", { personId });
}
```

DB のコミットが通った直後にプロセスが落ちれば、イベントは飛びません。逆にキューへの送信を先にすると、DB のコミットが失敗したときに「起きていない削除」が下流へ伝わります。機微な情報（公的 ID や証明書類の写しなど）を扱うシステムだと、「台帳から消したはずなのに、進行中の手続きや送信待ちファイルに番号が残っている」という一番避けたい事故につながります。

ここを閉じるのが **Transactional Outbox パターン** です。外部へ直接投げるのをやめ、「伝えたい事実」を同じデータベースの `outbox_events` テーブルに**同一トランザクションで**書いておきます。配送は別のワーカーが `outbox_events` を読んで行い、受け手側はイベント ID で重複処理を弾きます。

https://microservices.io/patterns/data/transactional-outbox.html

```typescript
// 正本の更新と配送予定の記録を 1 つのトランザクションに閉じ込める
async function deletePersonalId(personId: string) {
  await db.transaction(async (tx) => {
    await tx.query(`DELETE FROM personal_ids WHERE person_id = $1`, [personId]);
    await tx.query(
      `INSERT INTO outbox_events (id, event_type, payload)
       VALUES ($1, 'personal_id.deleted', $2)`,
      [crypto.randomUUID(), JSON.stringify({ personId })],
    );
  });
}
```

もう 1 つ、伝播のあいだで忘れがちなのが**写しのライフサイクルの終わり**です。Outbox で確実にイベントを届けたとしても、すでに外部連携向けに作った送信ファイルやアーカイブが、再処理されなくなったあとも残り続けることがあります。正本から消す処理を書くときは、「どこに写しが広がっていて、どの条件を満たしたら消し切るか」まで一緒に棚卸ししておくと、取りこぼしが減ります。

# 移行は「A → B」ではなく「A → A+B → B」

4 つ目は、システム自体を書き換えるデプロイやデータ移行のあいだです。

頭の中では、仕様変更やスキーマ変更を「変更前（A）」から「変更後（B）」への切り替わりとして考えがちです。エージェントに移行コードを書かせても、だいたい「A を B に書き換えるコード」を 1 回ぶん出してきます。

ところが本番では、コンテナはローリングデプロイで少しずつ入れ替わりますし、何かあれば切り戻しも起きます。ユーザーが編集中で保存していない下書きや、処理待ちのバッチジョブが旧形式のまま残っていることもあります。現実の移行には、**旧コードが新データを読む瞬間**と、**新コードが旧データを読む瞬間**が必ず挟まります。

Danilo Sato がまとめている **Parallel Change（Expand and Contract パターン）** は、この共存期間をちゃんと設計の段取りに組み込むやり方です。

https://martinfowler.com/bliki/ParallelChange.html

変更を 3 段階に分けます。

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#e0f2fe', 'primaryBorderColor': '#0284c7', 'primaryTextColor': '#0f172a', 'lineColor': '#64748b'}}}%%
flowchart LR
  A["1. Expand<br/>旧を残し新を足す<br/>（読み取りは新旧両対応）"] --> B["2. Migrate<br/>既存データを新形式へ移す<br/>（切り戻し可能な状態を維持）"]
  B --> C["3. Contract<br/>旧経路と移行フラグを消し切る"]
```

最初に新旧どちらも読める状態を作ってから（Expand）、既存データをバックフィルし（Migrate）、切り戻しの心配がなくなってから旧経路と移行フラグを撤去します（Contract）。たとえば、暗号化方式を共有鍵から組織ごとの鍵へ切り替える場面なら、Expand 期に読み取り側で両方の形式を受けられるようにしておきます。

```typescript
// Expand 期: 新旧どちらの形式で保存されたデータも読めるようにしておく
function readPayload(record: StoredRecord): Payload {
  if (record.encryptionVersion === "org-kms-v2") {
    return decryptWithOrgKey(record.orgId, record.ciphertext);
  }
  return decryptWithLegacyKey(record.ciphertext);
}
```

移行スクリプトそのものにも、あいだの罠は潜んでいます。たとえば、指定された組織が存在しないケースと、組織はあるが移行対象が 0 件のケースを同じ成功で返してしまうと、引数のミスに気づけないまま終わった気になります。編集中の下書きがあるデータを無条件に組み替えて、ユーザーが保存した瞬間に壊れるケースもあります。移行でいちばん手間がかかるのは B を作ることではなく、**A+B の期間を壊さず通り抜けて、最後に A をきれいに消し切ること**だったりします。

# 外部境界を越えた瞬間に、暗黙の前提は落ちる

5 つ目は、外部サービスや別システムとデータをやり取りする境界のあいだです。

相手のシステムの中では一貫して正しい値でも、境界を越えて自社へ届いた瞬間に、前提が抜け落ちて意味が変わることがあります。わかりやすいのが**日付・時刻・暦**です。

たとえば、外部の人事 SaaS から JST の 0 時を表す `"2026-04-01T00:00:00+09:00"` が届いたとします。これをうっかり `new Date(raw)` に通して UTC（`2026-03-31T15:00:00.000Z`）のまま日付部分だけ切り出すと、入社日が 1 日ずれて `"2026-03-31"` になります。逆に、オフセットのない `"2026-04-01T00:00:00"` は ECMAScript の仕様上サーバーのローカル TZ で解釈される一方、日付だけの `"2026-04-01"` は UTC として解釈されるため、文字列の形ひとつで解釈が割れます。カレンダー上の日付（入社日や誕生日）と、物理的な瞬間（操作ログの時刻）を同じ `Date` 型で扱ってしまうと、変換を挟むたびにタイムゾーンがずれていきます。

```typescript
// Date に通して UTC の日付部分を切り出すと、JST 0時が前日にずれる
function parseHireDate(raw: string): string {
  return new Date(raw).toISOString().slice(0, 10);
}

// カレンダー日付と瞬間を分け、オフセットや組織 TZ が欠けていれば境界で止める
type CalendarDate = `${number}-${number}-${number}`; // YYYY-MM-DD

function normalizeExternalHireDate(
  raw: string,
  organizationTimeZone: string | undefined,
): CalendarDate {
  if (/^\d{4}-\d{2}-\d{2}$/.test(raw)) {
    return raw as CalendarDate;
  }
  // オフセットのない日時はどの TZ の時刻か決められないため止める
  if (!/(?:Z|[+-]\d{2}:\d{2})$/.test(raw)) {
    throw new AmbiguousDateTimeError(`offset is required: ${raw}`);
  }
  // オフセット付き日時を組織の暦日に落とすには、組織 TZ が要る
  if (!organizationTimeZone) {
    throw new MissingTimeZoneError("organizationTimeZone is required");
  }
  return formatInTimeZone(raw, organizationTimeZone);
}
```

現実の外部連携では、太陽暦以外の暦で記録された誕生日が混ざってきたり、「値がない」ことが空文字・`null`・項目省略のどれかでバラバラに表現されていたりもします。ここで「たぶん JST だろう」「たぶん空欄扱いでいいだろう」と善意のフォールバックを書くと、ずれはエラーにならず静かにデータへ入り込みます。前提が足りないなら、推測で補わず**境界で止めるか、欠落として記録する**方が後から直しやすくなります。時間まわりの思い込みの多さは、有名な Falsehoods programmers believe about time がよくまとめています。

https://infiniteundo.com/post/25326999628/falsehoods-programmers-believe-about-time

# 「あいだ」をテストでどう捕まえるか

エージェントに「テストも書いて」と頼むと、入力 A を渡したら出力 B が返る、という**1 時点の断面テスト**は素早く書いてくれます。ただ、断面のテストをいくら積んでも、ここまで挙げた 5 つのずれはだいたい素通りします。

あいだを捕まえるには、時間のずれや途中の割り込みをテストの中にわざと作ります。

```typescript
// 同じ version で並行に 2 回確定を投げ、片方だけ通ることを確かめる
it("同じ版に対する並行承認は 1 件だけ成功し、もう 1 件は StaleVersionError になる", async () => {
  const req = await createPendingRequest(); // version = 1

  const results = await Promise.allSettled([
    approveRequest(req.id, 1, "approver-a"),
    approveRequest(req.id, 1, "approver-b"),
  ]);

  const fulfilled = results.filter((r) => r.status === "fulfilled");
  const rejected = results.filter((r) => r.status === "rejected");

  expect(fulfilled).toHaveLength(1);
  expect(rejected).toHaveLength(1);
  expect(rejected[0].reason).toBeInstanceOf(StaleVersionError);
});
```

他の「あいだ」も同じ要領でテストに落とせます。

- **観測と実行**: 画面に表示してから保存するあいだに設定や入力を書き換え、古い版の送信が拒否されること
- **要求と応答**: 同じ `Idempotency-Key` で 2 回呼んだとき、副作用が 1 回だけで同じ応答が返ること
- **記録と伝播**: トランザクションがロールバックしたら後処理が走らないこと、同じ Outbox イベントを 2 回消費しても結果が変わらないこと
- **移行**: 旧形式のデータを新コードで読めること、切り替え処理が関係ない写しに触れないこと
- **外部境界**: 組織 TZ が欠けた入力や想定外の暦を渡したとき、黙って別の日付にならず明示的に止まること

さらに、トランザクションの終了と後段ジョブの投入が絡むような複雑な状態遷移だと、テストケースを並べるだけでは割り込みの組み合わせを思いつききれないことがあります。そういう箇所は、実装の前に **TLA+** のようなモデル検査で「途中の状態が壊れないか」を網羅的に確かめておくと、テストで何を押さえるべきかまで見えてきます。

https://lamport.org/tla/tla.html

こうしたテスト自体は、「この処理とこの処理のあいだで設定が変わったらどうなるか検証して」と 1 行渡せば、エージェントに書かせることができます。レビューでコードの細部を追うより、**あいだを壊すテストが入っているか**を見る方が、見落としは減らしやすいと感じています。

# すべての「あいだ」を閉じようとしない

最後に、線引きの話を書きます。ここを決めずに始めると、システム全体がロックと同期処理で身動きが取れなくなります。

Pat Helland は別の講演 "Memories, Guesses, and Apologies" で、現実のビジネスシステムは部分的な知識のもとで推測して動くしかないと語っています。だからこそ、後から間違いが分かったときに謝罪して訂正する仕組みまで、最初から設計に含めておく必要があります。倉庫に在庫が 1 つあると確認して注文を受けた直後に、フォークリフトがその商品を潰してしまうことは現実にも起きます。すべてのずれを事前にゼロにすることはできません。

どこまでを事前に止めて、どこからを事後の訂正で受けるか。私はだいたい次の 3 つで線引きしています。

| 判断の軸 | 事前に止める（ロック・版照合・冪等キー） | 事後の訂正で受ける（検知・補償） |
| --- | --- | --- |
| **取り返しがつくか** | 外部送信、課金、機微情報の開示、労務・契約の確定 | 再計算や再送で後から直せる処理 |
| **ずれの実害** | 1 回のすれ違いで誤承認や二重実行になる | 数分後に揃えば実害がない（キャッシュ・集計など） |
| **起きる頻度** | 複数人が同時編集するフロー、リトライ前提のジョブ、移行 | めったに起きず、起きたときに監査ログから追える場面 |

以前書いた「判断の理由を残して開き直せるようにする」話も、根っこは同じです。すべてのずれを未然に防げないからこそ、起きたあとに原因を辿って直せる余地を残しておきます。

https://zenn.dev/dress_code/articles/decisions-data-and-context

# おわりに

型で状態の集合を締め、単体テストで振る舞いを確かめる。この土台はこれからも変わりませんし、コーディングエージェントのおかげで、そこを固める速度はずいぶん上がりました。

そのぶん、これから設計やレビューで差がつきやすいのは、1 枚のスナップショットのきれいさよりも、**状態と状態の「あいだ」に気づけるかどうか**なのだと思います。

正常系と異常系を一通り見たあとに、「これとこれのあいだに何が起きうるか？」と 1 回だけ立ち止まってみる。それだけで、単体テストの網をすり抜ける壊れ方が案外はっきり見えてきます。日々の設計の参考になれば幸いです👋
