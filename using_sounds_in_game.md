# 作った音源をHTML+JavaScriptゲームに組み込む実践ガイド（後編：ゲーム実装編）

前編では、自作のWeb Audio API音楽ツール群を使って、著作権フリーの「ループBGM」と「4種類の効果音（SE）」のWAVファイルを作成しました。

本記事（後編）では、**出力したWAVファイルをHTML + JavaScript製のゲームに組み込む具体的な方法**を、実際のシューティングゲーム実装例をベースに解説します。音源作成からゲームへの組み込み・動作確認まで、慣れれば**全体で1時間程度**で完結します。

* **実際のゲームデモ（音付き版）**: [HTML5 シューティングゲーム](https://yabusan2-dot.github.io/shooting-game-firebase/)
* **ゲームのソースコード**: [yabusan2-dot/shooting-game-firebase](https://github.com/yabusan2-dot/shooting-game-firebase)
* **前編（音源制作編）**: [著作権フリーのゲーム音楽・効果音をブラウザだけで作る実践ガイド（前編）](./tips_for_using_music-tools.md)

---

## 1. 全体フロー：ゲーム起動から音声再生までの仕組み

HTML5ゲームで音声を扱う際は、**「事前読み込み（プリロード）」「ユーザー操作を起点としたBGM開始」「DOM複製によるSEの同時発音」**の3つのステップで動かします。

```mermaid
flowchart LR
    A[ページ読み込み<br>audioタグの preload=auto でWAVを事前準備] --> B{ユーザーのキー操作待ち}
    B -->|Sキー押下（ゲーム開始）| C[BGM再生開始<br>bgm.volume = 0.5 / loop]
    B -->|ゲームプレイ中のイベント| D{発生したアクション}
    D -->|弾の発射（連射あり）| E[playSE + cloneNode<br>音量: 0.2（控えめ）]
    D -->|敵の撃破・自機被弾| F[playSE + cloneNode<br>音量: 0.7（迫力重視）]
```

---

## 2. 準備：WAVファイルの配置と役割一覧

作成した5つのWAVファイルを、ゲームの `index.html` と同じフォルダに配置します。

```text
shooting-game-firebase/
├── index.html            # ゲーム本体
├── player.png            # 自機画像
├── enemy.png             # 敵機画像
├── mixed_bgm.wav         # 合成ミキサーで作ったループBGM
├── mlaser_effect.wav     # 自機ビーム発射音
├── elaser_effect.wav     # 敵機ビーム発射音
├── explosion_Multi.wav   # 敵機の爆発音
└── warp_Multi.wav        # 自機の爆発音
```

### 実装する5つの音声データと音量バランス設計表

ゲームの快適さを左右するのが**音量（`volume`: `0.0`〜`1.0`）のバランス**です。すべてを最大音量（`1.0`）にすると音が割れたり、連射音でBGMがかき消されたりするため、以下のように役割ごとに差をつけます。

| HTMLのID | ファイル名 | 役割 | 推奨音量 (`volume`) | 設計の狙い・ポイント |
| :--- | :--- | :--- | :---: | :--- |
| **`bgm`** | `mixed_bgm.wav` | 背景ループ音楽 | **`0.5`** | ベースラインとして心地よく聴こえ、効果音の邪魔をしない基準値です。 |
| **`se-shot`** | `mlaser_effect.wav` | 自機の発射音 | **`0.2`** | 連射する音は小さめに設定し、耳疲れと音割れを防ぎます。 |
| **`se-enemy-shot`** | `elaser_effect.wav` | 敵機の発射音 | **`0.2`** | 自機より低い音程にしつつ、音量控えめで背景に馴染ませます。 |
| **`se-explosion`** | `explosion_Multi.wav` | 敵機の爆発音 | **`0.7`** | 撃破の爽快感を出すため、BGMより少し大きめに設定します。 |
| **`se-myexplosion`** | `warp_Multi.wav` | 自機の爆発音 | **`0.7`** | 被弾・ゲームオーバーの緊張感が直感的に伝わる迫力を持たせます。 |

---

## 3. HTML側で `<audio>` タグをプリロードする

ゲーム中に音が遅れて鳴るのを防ぐため、HTMLの `<body>` 内に `<audio>` タグを記述し、`preload="auto"` で事前に読み込んでおきます。BGM用のタグには `loop` 属性を付けて自動繰り返し再生にします。

```html
<!-- 効果音（SE）の事前読み込み -->
<audio id="se-shot" src="./mlaser_effect.wav" preload="auto"></audio>
<audio id="se-enemy-shot" src="./elaser_effect.wav" preload="auto"></audio>
<audio id="se-explosion" src="./explosion_Multi.wav" preload="auto"></audio>
<audio id="se-myexplosion" src="./warp_Multi.wav" preload="auto"></audio>

<!-- ループBGM（loop属性で自動繰り返し再生） -->
<audio id="bgm" src="./mixed_bgm.wav" loop></audio>
```

---

## 4. JavaScript実装の2つの重要ポイント（比較表付き）

ブラウザ上でゲームの音を鳴らす際、必ずつまずくポイントが2つあります。

### ポイント①：ブラウザの「自動再生制限」を回避してBGMを鳴らす
現在のWebブラウザはセキュリティとユーザー体験保護のため、**「ユーザーが画面をクリックするか、キーを押すまでは音声を自動再生できない」**　というルール（Autoplay Policy）があります。

| 実装パターン | 挙動と結果 | 推奨度 |
| :--- | :--- | :---: |
| **ページ読込直後に `bgm.play()`** | ブラウザにブロックされエラー（`NotAllowedError`）になり、無音のままゲームが始まる。 | ❌ 非推奨 |
| **キー押下（Sキー）を起点に `bgm.play()`** | ユーザーの操作イベント内での再生となるため、確実にBGMがスタートする。 | ⭕ **推奨** |

```javascript
const bgm = document.getElementById('bgm');

function onKeyDown(e) {
  // 日本語入力（IME）の変換中は無視する
  if (e.isComposing) return;

  // Sキーでゲーム開始と同時にBGMを再生
  if (e.code === 'KeyS') {
    bgm.volume = 0.5; // BGMは少し控えめ（0.5）にすると効果音が引き立つ
    bgm.play().catch((err) => {
      console.warn('再生に失敗しました:', err);
    });

    // スタート時の1回だけ反応させたい場合はイベントを解除
    window.removeEventListener('keydown', onKeyDown);
  }
}

window.addEventListener('keydown', onKeyDown);
```

### ポイント②：`cloneNode()` で連射・同時爆発の「音切れ」を防ぐ
効果音（SE）を再生する際、書き方によって連射時の聴こえ方が大きく変わります。

| 再生メソッドの比較 | 連射・同時ヒット時の挙動 | 特徴・向いている用途 |
| :--- | :--- | :--- |
| **`audio.play()` のみ** | 前の音が鳴り終わるまで次の音が無視される。 | 連射すると歯抜けになり、ゲームの手触りが悪くなる。 |
| **`audio.currentTime = 0` ＋ `play()`** | 前の音を強制停止して頭から鳴らし直す。 | 単発のメニュー選択音などには使えるが、爆発音が途中でブツッと切れる。 |
| **`audio.cloneNode()` ＋ `play()`** | **DOM要素を複製して別チャンネルで重ねて鳴らす。** | **連射ビームや複数敵の同時爆発でも音が途切れず重厚に響く（ゲームに最適）。** |

```javascript
// SE再生用の共通ヘルパー関数
function playSE(id, volume = 0.5) {
  const baseAudio = document.getElementById(id);
  if (!baseAudio) return;

  // 要素を複製して同時発音・連射に対応させる
  const sound = baseAudio.cloneNode();
  sound.volume = volume;
  sound.play().catch(() => {});
}
```

---

## 5. ゲームのイベント処理へ組み込む

あとは、ゲームループ内の「弾を撃った瞬間」「敵に当たった瞬間」に、先ほど設計した音量で `playSE()` を呼び出すだけです。

```javascript
// 自機の弾発射（連射する音は小さめにする）
function shootPlayerBullet() {
  playSE('se-shot', 0.2);
}

// 敵機の弾発射
function shootEnemyBullet() {
  playSE('se-enemy-shot', 0.2);
}

// 敵機の撃破（ここぞという音は大きめにする）
function onEnemyDestroyed() {
  playSE('se-explosion', 0.7);
}

// 自機の被弾・ゲームオーバー
function onmyDestroyed() {
  playSE('se-myexplosion', 0.7);
}
```

---

## 6. おわりに

自分でロジックを組んで動かしたゲームに、自分で作った音楽と効果音が乗った瞬間の感動は格別です。

本記事で紹介したツール群とシューティングゲームのコードはすべてGitHubで公開しています。自作ゲームのサウンド制作や、HTML5 + JavaScriptプログラミングの学習教材としてぜひ自由に活用してみてください。

* **Web Audio API 音楽クリエイターツール**: [公開ページ](https://yabusan2-dot.github.io/my-music-tools/) / [GitHub](https://github.com/yabusan2-dot/my-music-tools)
* **HTML5 シューティングゲーム（実装見本）**: [公開ページ](https://yabusan2-dot.github.io/shooting-game-firebase/) / [GitHub](https://github.com/yabusan2-dot/shooting-game-firebase)
