---
title: @cassismilcrip いいね低迷の原因分析と改善策（x-algorithm 準拠）
platform: x
account: cassismilcrip
type: analysis
created_at: 2026-12-17
algorithm_ref: platforms/x/x-algorithm @ 716b683178296a7b109de7c3b16273d7d2ebb040
---

# @cassismilcrip いいね低迷 分析レポート

## サマリー

- 対象: @cassismilcrip（フォロワー 42、フォロー 10、開設 2018-11）
- 直近の投稿 `2132596509929881916`（2026-12-15 07:00 JST）: @_cassis_milk の告知ポスト `2132445510275342354` を引用した 10.066 秒の動画。14 いいね / 2 RT / 0 返信 / 0 引用 / 0 ブックマーク / 545 表示（いいね率 約2.57%）。
- 過去 67 投稿の集計では、2026-11-23 以降 **オリジナル動画の平均いいねが 38.6 → 11.9 に低下**。引用動画（8.0 → 9.1）とテキスト引用（2.1 → 2.9）は低下していない。
- 結論: アカウント単位のリーチ制限や NSFW ラベルによる制裁ではなく、**オリジナル動画の内容・構成（尺・フック・訴求）の変化**が主因と推定。加えて投稿間隔（48時間内の自アカウント競合）とコールドスタート条件の影響が考えられる。
- 重要: 以下の重み・既定値はリポジトリ既定値（`home-mixer/params/param.rs` / `vm-ranker/params.rs`、最終同期 `2026-12-15T16:00:45Z`）であり、本番のフィーチャースイッチ上書きはローカルでは検証できない。`home-mixer/candidate_pipeline/performance_params.json` はテスト用フィクスチャ（多くの値が 0）であり本番既定値ではない。

## 1. データ（67 投稿の集計）

| 形式 | 11/7–11/22 平均いいね | 11/23 以降 平均いいね | 変化 |
| --- | ---: | ---: | ---: |
| オリジナル動画 | 38.6 | 11.9 | −69% |
| 引用動画 | 8.0 | 9.1 | +14% |
| テキスト引用 | 2.1 | 2.9 | +38% |

全体（67 投稿）:

| 形式 | n | 平均いいね |
| --- | ---: | ---: |
| オリジナル動画 | 27 | 29.7 |
| 引用動画 | 11 | 8.9 |
| テキスト引用 | 27 | 2.7 |
| テキストオリジナル | 2 | 2.0 |

オリジナル動画の尺別平均いいね: 40秒未満 21.0（n=8）、40秒以上 33.4（n=19）、70秒以上 43.1（n=8）。

直近投稿 `2132596509929881916` は全 67 投稿中 47 位（上位 30%）、動画 38 本中 18 位、引用動画 11 本中 9 位。

### データの制約

- 表示回数（views）は `TweetResultByRestId` では常に 0 で、信頼できる表示回数は取得できなかった（545 表示は 1 件のみ取得）。
- 各期間のサンプル数が小さい。
- Under the Hood（2026-11 レポート、57 投稿）では投稿ラベル `NSFW_HIGH_RECALL` が 1 件（`2117582632854921232`、2026-11-03）のみ。アカウントレベルのラベルはなし。当該投稿は削除済み。

## 2. アルゴリズムリポジトリに基づく評価

### 2.1 スコア計算（`xai-value-model/scoring.rs`, `vm-ranker/scoring/value_model.rs`, `vm-ranker/params.rs`）

- 既定モードは `weighted`（`rust_home_mixer_value_model_mode = "weighted"`）。スコアは「重み × 予測確率」の総和 + オフセット（`NEGATIVE_SCORES_OFFSET = 0.001`）。
- 重みは**生の件数ではなく予測確率**に掛かる（`xai-value-model/scoring.rs` のコメントが明記）。

既定の正の重み:

| アクション | 既定重み |
| --- | ---: |
| `post_video` | 25.0 |
| `share_via_copy_link` | 20.0 |
| `quote` | 7.0 |
| `reply` | 5.0（相互フォロー著者には `bidirectional_follow_reply_weight_boost = 15.0` 加算で 20.0） |
| `share_via_dm` | 5.0 |
| `follow_author` | 4.0 |
| `share` | 2.118 |
| `retweet` | 1.0 |
| `favorite` | 0.708 |
| `cont_click_dwell_time` | 0.385 |
| `click` | 0.274 |
| `open_link` | 0.2 |
| `photo_expand` | 0.05 |
| `dwell` | 0.05 |
| `quoted_click` | 0.05 |
| `post_unexplored` | 0.015（既定で OON を含む） |
| `cont_dwell_time` | 0.0075 |
| `video_continuation` | 0.005 |

既定で 0 の重み: `video_open`, `vqv`, `quoted_vqv`, `completion`, `profile_click`, `future_time_5m`, `user_video_continuation`, `grok_analyze`。

既定の負の重み:

| アクション | 既定重み |
| --- | ---: |
| `not_dwelled` | −0.02 |
| `block_author` | −31.2 |
| `mute_author` | −58.8 |
| `not_interested` | −61.8 |
| `report` | −234.0 |

### 2.2 各施策の評価

| 施策 | リポジトリ根拠 | 判定 |
| --- | --- | --- |
| 「30秒以上が良い」 | 尺の閾値は `min_video_duration_ms = 10_000`（`vqv` の資格、`xai-value-model/proto.rs:95-99`）と `completion_min_video_duration_ms = 30_000`（`completion` の資格、`xai-value-model/scoring.rs:137-143`）。ただし `vqv_weight` と `completion_weight` は既定 0.0（`vm-ranker/params.rs:32,127-131`）。 | 既定値では根拠なし。本番で当該重みが有効なら >30秒が completion 項の資格を得る。統計相関（≥40秒 33.4 vs <40秒 21.0）は弱い証拠。 |
| 「@_cassis_milk の告知を引用カードにしない」 | `vm-ranker/scoring/content_dedup.rs`: `content_dedup_enabled = true`、`content_dedup_use_md5 = true` が既定。スコア降順で処理し、最初の候補が `orig_post_id`・`quoted_post_id`・メディア ID・md5・`content_media_source_post_ids` を記録。後続候補が共有すると `scores[idx] = None` で**削除**（降格ではない）。引用側メディアも `vm_ranker_debias_payload.rs:72-85` で対象。加えて `author_socialgraph_filter.rs:30-45` は視聴者が引用元をブロック/ミュートしている場合に引用ポストを削除。 | 支持。同じリクエストの候補プールに告知ポストが存在し、かつ高スコアなら引用ポストは消える。 |
| 「引用動画よりオリジナル動画」 | `post_video` 重み 25.0（最大の正の重み。`ServerTweetPostVideo` / `IsPostedVideo` は `phoenix/xrex/data/recsys/constants.py:86-88`）。引用固有の既定重みは `quoted_click` 0.05、`quoted_vqv` 0.0 と小さい。 | 支持。オリジナル動画は dedup / socialgraph のリスクなしで最大のヘッドを得る。 |
| 「投稿時間帯」 | リポジトリに時刻帯ロジックなし。あるのは `AgeFilter` の `MAX_POST_AGE = 48h`（`home-mixer/params/config.rs:41`、`phoenix_candidate_pipeline.rs:489`）と、ビューアのコールドスタート資格（投稿 2 時間以内、`cold_start_max_post_age_secs = 7200`）。 | 根拠なし。時刻ではなく鮮度が重要。 |
| 1日に複数本投稿 | `author_diversity` が既定有効（`decay = 0.5`, `floor = 0.25`、`xai-value-model/scoring.rs:405-435`）。同一リクエスト内の同一著者候補はスコア降順で 1.0, 0.625, 0.4375, 0.34375… に乗算。 | 支持。48時間プール内で同アカウントの 2 本目以降が大きく割引される。少数の強いオリジナル投稿が有利。 |
| OON の不利 | `oon_weight_factor = 0.75` が OON 投稿に適用（`vm-ranker/params.rs:266-269`、`scoring.rs:424-432`）。インネットワークは 1.0。 | 支持。フォロワー 42 では大半が OON で ×0.75。フォロワー増がリーチと重みの両方に効く。 |
| 新規投稿のコールドスタート | `home-mixer/scorers/author_cold_start.rs:285-330`: 著者フォロワー ≤ 50,000、リプライ/RT でない、投稿 2 時間以内、ホーム表示 < 200、非ゼロ順位の 97% 未満、候補言語がビューアに読める言語、の条件で 1 候補をスロット 15–16 に引き上げ（Thompson sampling: `beta_alpha0 = 0.75`, `beta_beta0 = 49.25`, `top_k = 2`）。既定有効（`EnableViewerColdStart = true`）。 | 支持。鮮度の高いオリジナル投稿、かつ日本語テキスト付き（`und` などの textless コードは `readable_by_viewer` で除外）が対象。 |
| NSFW / 削除済み投稿 | 単一投稿のラベルはアカウント単位の制裁ではない（`ApplyNsfwUserLabel` は 1日 >2件ルール）。`nsfw_author_phoenix` は非 RT のみ Phoenix に `SAFETY_BIT_AUTHOR_NSFW` として送られる（`candidate.rs:511-517`）。ソフト NSFW フィルタは既定 `false`（`home-mixer/params/param.rs:1116-1138`）だが本番有効時は OON の `soft_nsfw` / `nsfw_author` を削除（`new_user_soft_nsfw_filter.rs`, `non_nsfw_consumer_soft_nsfw_filter.rs`, `oon_nsfw_simclusters_filter.rs`）。 | 削除は妥当だが、単一ラベルによるアカウント制裁の根拠はない。`SOFT_NSFW` ラベルは回避する。 |
| ウォーターマーク / 静止画 / 低解像度 | `vm_ranker_engagement_labels.rs:18-55` が `VIDEO_HAS_THIRD_PARTY_WATERMARK`, `VIDEO_STATIC_OR_NEAR_STATIC`, `VIDEO_NOT_HIGH_RES`, `NEGATIVE_SENTIMENT`, `PROMOTES_REPLIES/SHARES/CLICKS` を `CandidatePayload` に付与。`PROMOTES_*` は `exclude_ineligible_engagement_heads = true`（既定）で該当ヘッドを 0 にする。動画品質ラベルの下流での使われ方はこの Rust スライスでは未確認。 | 一部支持。`PROMOTES_*` のヘッド無効化と md5 dedup は確認済み。動画品質ラベルの実際のスコア影響はリポジトリ内では未検証。 |
| アクション種別の優先度 | `post_video` 25.0、`share_via_copy_link` 20.0、`quote` 7.0、`reply` 5.0（相互フォローで +15）、`follow_author` 4.0 vs `favorite` 0.708。負の重みは `not_interested` −61.8、`mute` −58.8、`block` −31.2、`report` −234.0。`NegativityDemotion` は既定無効だが、有効時は OON でいいね ≥50 かつ RT/いいね > 0.07 の投稿を ×0.3 に降格（`negativity_demotion.rs`）。 | 支持。返信・引用・共有・動画視聴を促す設計が有利。 |
| OON のリプライ | `oon_retweet_reply_filter.rs:14-27`: OON のリプライと RT は `EnablePhoenixOonReplies`（既定 `false`、`home-mixer/params/param.rs:72-78`）でない限り削除。 | 支持。返信スレッドはインネットワークのフォロワーにしか届かず、OON 配信されない。 |

## 3. 2026-11-23 以降の低下の推定原因

### 推定（順位付き）

| 原因 | 推定寄与 | 確信度 | 根拠 |
| --- | ---: | --- | --- |
| 1. オリジナル動画の内容・構成の変化（尺が短くなった、フックが弱い、配信文脈が薄い、返信を誘うキャプション不足） | 約 50–60% | 中 | スコアは予測確率の重み付き和。継続・滞在の項は非ゼロ（`cont_dwell_time` 0.0075、`cont_click_dwell_time` 0.385、`dwell` 0.05、`video_continuation` 0.005）。`completion` と `vqv` は既定 0 なので 30 秒は絶対条件ではないが、短尺・低継続の動画は不利。`post_video` 25.0 は最大の正のヘッドで、オリジナル動画の伸びしろは大きいが、注意を保持できた場合に限る。 |
| 2. 投稿頻度・タイミング（自アカウント競合とコールドスタート機会の喪失） | 約 20–30% | 中〜低 | author diversity（既定有効、decay 0.5, floor 0.25）が同一リクエスト内の 2/3/4 本目を 0.625/0.4375/0.34375 に割引。コールドスタートは投稿 2 時間以内・ホーム表示 <200・読める言語の投稿のみ。48 時間の `AgeFilter` で伸びない投稿は消える。 |
| 3. OON 検索・オーディエンス飽和のフィードバックループ | 約 10–20% | 低〜中 | OON は ×0.75、インネットワークは 1.0。フォロワー 42 では大半が OON。エンゲージが落ちると予測エンゲージも落ちてリーチが縮む。ただし引用動画は低下しておらず、主因は否定的。 |
| 4. NSFW / ラベル制裁 | 5% 未満 | 低 | 投稿ラベル 1 件（`NSFW_HIGH_RECALL`、11/3）のみでアカウントラベルなし。当該投稿は削除済み。低下は約 3 週間後で、他形式は低下していない。`ApplyNsfwUserLabel` の 1日 >2件ルールは単一投稿からのアカウント汚染を支持しない。 |
| 5. 引用・コンテンツ dedup | 11/23 以降の低下の主因ではない | 低 | 引用動画は低下していない。dedup は個別投稿（例: 12/14 の 10 秒引用動画で告知が同じ候補プールにあり高スコアだった場合）に影響。 |

### 最も可能性の高いシナリオ

2026-11-23 以降、**オリジナル動画が短くなり、かつ/またはエンゲージしにくい内容になった**（加えて投稿がまとめて行われた、または配信から時間が経ってから投稿された可能性）。その結果、従来アカウントを牽引していたオリジナル動画の平均が引用動画の水準まで低下した。アカウント単位の制限や NSFW 制裁によるものではない。

### 確認方法

- 11/23 前後でオリジナル動画の**表示回数**を比較する:
  - 表示が減って、いいね率が同じ → 配信・OON 要因（#2/#3）。
  - 表示が同じで、いいね率が低下 → 内容要因（#1）。
- 11/23 前後の**48時間内の投稿本数**を確認する: 連投・集中投稿なら #2。
- 11/23 前後の**クリップ尺**を確認する: ≥70 秒から <40 秒へのシフトなら #1。
- **形式の構成比**も確認する: 11/23 以降に引用/テキストの比率が増えていれば、形式別の変化がなくても全体平均は下がる。

## 4. 改善策（優先順位順）

1. **48 時間あたり 1–2 本の強いオリジナル動画**にする。1 日に複数本のクリップを投稿しない（author diversity の割引を回避）。
2. **鮮度の高いオリジナル投稿**（投稿 2 時間以内がコールドスタート資格）にし、日本語のキャプションを付けて読み取れる言語タグを持たせる。テキストなしの `und` 動画のみ投稿は避ける。
3. **48 時間の候補プール内にある投稿は引用しない**（content dedup で低スコア側が削除される）。同じ動画ファイルの再アップロードも避ける（md5 dedup）。視聴者がブロック/ミュートしている著者の引用も避ける。
4. **返信・引用・共有を促すキャプション**を書く（`reply` 5.0、`quote` 7.0、`share_via_copy_link` 20.0 vs `favorite` 0.708）。「いいねして」だけでなく、配信の場面について具体的な問いを書く。「いいね/RT して」の直接的な誘導は `PROMOTES_*` ラベルでヘッドが無効化されるため避ける。
5. **ネガティブ反応を避ける**（`not_interested` −61.8、`mute` −58.8、`block` −31.2、`report` −234.0）。釣り・誤解を招くキャプション・無関係な投稿を避ける。
6. **30 秒以上は未確認のアドバイスとして扱う**: 本番で `completion_weight` / `vqv_weight` が有効な場合のみ意味を持つ。既定では尺は予測滞在・継続を通じてのみ効く。ただし 30–90 秒の高継続クリップは有効。
7. **ウォーターマーク・静止画に近い映像・低解像度を避ける**（`VIDEO_HAS_THIRD_PARTY_WATERMARK`, `VIDEO_STATIC_OR_NEAR_STATIC`, `VIDEO_NOT_HIGH_RES` ラベル）。`SOFT_NSFW` ラベルも回避する。
8. **相互フォローとインネットワークを増やす**: OON は ×0.75、相互フォローの返信重みは 5.0 → 20.0。反応の良い視聴者とフォローを返す。
9. **削除済みの `NSFW_HIGH_RECALL` 投稿は削除のまま**にする。ただし単一ラベルによる継続的なアカウント制裁は期待しない。

### 次の投稿レシピ

1. 配信から 30–90 秒の強い場面を 1 つ選ぶ（告知の引用カードは付けない）。
2. クリーン・高解像度・ウォーターマークなしで書き出す。既存アップロードと同じファイルを使い回さない。
3. 場面についての具体的な問いを含む日本語キャプションを付ける（返信・引用を誘う）。
4. 配信場面から約 2 時間以内に投稿し、48 時間以内は 1 本のオリジナル動画に絞る。
5. コメントに返信し、反応の良い視聴者とフォローを返す。
6. `platforms/x/accounts/cassismilcrip/analytics/` に 2h / 24h / 48h 時点の `いいね`・`表示`・`いいね率`・`返信`・`引用`・`RT`・`ブックマーク` を記録する（48 時間は `AgeFilter` の窓）。

## 5. 制約・未確認事項

- 本番のフィーチャースイッチ上書き（`completion_weight`、`vqv_weight` など）はリポジトリからは検証できない。
- Phoenix モデルの実際の予測確率、および動画品質・ネガティブ感情ラベルの Rust スライス以降の実際の使われ方は未確認。
- 表示回数がほぼ取得できず、いいね率での正規化比較ができていない。
- 期間別サンプル数が小さく、2026-11-23 以降の低下は推定であり実測の因果分解ではない。
- 12 月分の Under the Hood レポートは未公開のため未確認。
