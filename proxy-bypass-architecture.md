# 閉域・プロキシ環境下におけるNode.js OpenAI SDKの通信確立とアーキテクチャ設計
**〜ネットワーク制約の突破と「環境依存の分離」に関する実践記録〜**

## 1. はじめに：現場に立ちはだかる「プロキシの壁」
企業のセキュリティ環境、教育機関、あるいは公共施設のネットワークなど、外部通信が厳しく制限された環境（プロキシサーバー経由のネットワーク）でモダンな開発を行おうとすると、しばしば想定外の通信エラーに直面する。

今回、訓練施設のPC環境からNode.jsを用いてOpenAI APIを叩こうとした際も、まさにこの壁に突き当たった。ブラウザからは問題なく外部サイトへアクセスできるにもかかわらず、Node.jsのスクリプトを実行するとタイムアウトや接続拒否（`ECONNREFUSED` / `APIConnectionError`）が発生し、APIリクエストが一切届かないのである。

本稿は、ネットワーク専門外のエンジニアがAIとの対話・壁打ちを通じて原因を切り分け、SDKの内部構造（通信レイヤーの差し替え）をハックしてプロキシ環境を突破した実践記録と、環境移行を見据えた設計パターンの備忘録である。

---

## 2. 原因の切り分け：なぜ標準のSDKはプロキシを通れないのか？

当初、「OS（Windows）のインターネットオプションでプロキシが設定されていれば、Node.jsも自動的にその設定を引き継ぐだろう」と考えていた。しかし、ここに大きな落とし穴があった。

* **Node.js標準 `fetch` の仕様:**
  Node.js（v18以降）に標準搭載されている `fetch` API（内部実装は `undici`）は、セキュリティと明示性の観点から、**OSや環境変数（`HTTP_PROXY` / `HTTPS_PROXY`）の設定をデフォルトでは自動認識しない**。
* **発生していた現象:**
  そのため、OpenAIの公式SDKをそのまま初期化すると、リクエストはプロキシサーバーを素通りして直接インターネットへ出ようとし、施設のファイアウォールによって即座に遮断されていた。

```text
[標準の挙動]
Node.js (OpenAI SDK) ──(直接外部へ通信しようとする)──> ❌ ファイアウォールで遮断

[目指すべき挙動]
Node.js (OpenAI SDK) ──> [プロキシサーバー (10.x.x.x:8080)] ──> ✅ 外部 (OpenAI API)
```

---

## 3. 解決策：依存性注入（DI）による通信レイヤーの差し替え

この問題を解決するため、OpenAI公式SDKの設計仕様を確認したところ、コンストラクタにカスタムの `fetch` 関数を注入（Dependency Injection）できるインターフェースが用意されていることが分かった。

これにより、**「AIを呼び出すビジネスロジック」には一切手を加えず、「下回りのHTTP通信エンジン」だけをプロキシ対応版に差し替える**というクリーンな解決策をとることができる。

### 必要なパッケージの導入
```bash
npm install openai https-proxy-agent node-fetch
```

### 実装サンプル（プロキシ環境対応・自動フォールバック版）
実務においては、「プロキシが必須の環境（施設・社内）」と「プロキシが不要な環境（自宅・開発用PC）」を行き来することが多い。コード内にプロキシURLをハードコーディングしてしまうと、環境を移すたびにソースコードの書き換えが必要になる。

そこで、環境変数（`.env`）に `HTTPS_PROXY` が定義されている場合のみプロキシエージェントを有効化し、未定義の場合は標準の通信にフォールバックする設計を採用した。

```typescript
import OpenAI from 'openai';
import { HttpsProxyAgent } from 'https-proxy-agent';
import fetch from 'node-fetch';
import dotenv from 'dotenv';

dotenv.config();

// 環境変数からプロキシURLを取得（未設定なら undefined）
const proxyUrl = process.env.HTTPS_PROXY;

// プロキシが設定されている場合のみ、カスタムFetch関数を生成
const customFetch = proxyUrl
  ? (url: any, options: any) => {
      const agent = new HttpsProxyAgent(new URL(proxyUrl));
      return fetch(url, {
        ...options,
        agent: agent,
      });
    }
  : undefined;

// OpenAIクライアントの初期化
// customFetch が undefined の場合は、SDK標準の通信機能がそのまま使われる
const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
  fetch: customFetch as any,
});

async function main() {
  console.log(`通信モード: ${proxyUrl ? `プロキシ経由 (${proxyUrl})` : '直接通信'}`);
  
  const response = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: '疎通テスト：一言で応答してください。' }],
  });

  console.log('応答結果:', response.choices[0].message.content);
}

main();
```

#### `.env` ファイルの設定例
* **プロキシ環境下（施設・社内など）:**
  ```text
  OPENAI_API_KEY=sk-proj-xxxxxxxxxxxx...
  HTTPS_PROXY=http://10.1.1.5:8080
  ```
* **直接通信環境下（自宅・フリーWi-Fiなど）:**
  `HTTPS_PROXY` の行を削除（またはコメントアウト）するだけで、コードを1行も変えずにそのまま動作する。

---

## 4. トラブルシューティング：これだけで解決しない場合のチェックリスト

プロキシ環境はネットワーク管理者の設計によって千差万別であり、上記のコードだけで突破できないケースも存在する。実務で追加の壁に当たった場合は、以下の観点を順に切り分ける必要がある。

1. **認証付きプロキシ（ID / パスワード要求）の場合**
   プロキシサーバーがユーザー認証を求める場合は、URLの形式を以下のように変更する。
   `http://ユーザー名:パスワード@プロキシサーバーIP:ポート番号`
2. **SSLインスペクション（HTTPS復号プロキシ）による証明書エラー**
   セキュリティ監視のため、プロキシサーバーがHTTPS通信を一度復号し、独自の「自己署名証明書（オレオレ証明書）」を挟み込む環境がある。この場合、`UNABLE_TO_VERIFY_LEAF_SIGNATURE` や `SELF_SIGNED_CERT_IN_CHAIN` といったエラーが発生する。
   * **正攻法:** 社内ルート証明書（`.pem` / `.crt`）を入手し、環境変数 `NODE_EXTRA_CA_CERTS=/path/to/cert.pem` を指定する。
   * **一時的な検証回避（本番非推奨）:** `HttpsProxyAgent` のオプションや環境変数 `NODE_TLS_REJECT_UNAUTHORIZED=0` で証明書検証をバイパスする。
3. **プロキシアドレス自体の特定**
   プロキシのIPとポートが不明な場合は、WindowsのPowerShellやコマンドプロンプトから以下のコマンドでOSのレジストリ設定を照会できる。
   ```powershell
   netsh winhttp show proxy
   # またはレジストリからIE/Edgeのプロキシ設定を確認
   Get-ItemProperty -Path 'HKCU:\Software\Microsoft\Windows\CurrentVersion\Internet Settings' | Select-Object ProxyServer, ProxyEnable
   ```

---

## 5. おわりに：未知のインフラ障害と「AIとの協調デバッグ」

ネットワークインフラの専門知識を持たない開発者にとって、プロキシや証明書エラーは「何が起きているのかブラックボックスで見えにくい」厄介な領域である。

しかし今回、発生したエラーログや環境条件をそのままLLM（生成AI）に提示し、「なぜ標準のNode.jsでは通らないのか」「SDKのどの層に介入すべきか」を対話形式で一つずつ切り分けていくことで、短時間で本質的な解決策（DIによるFetchの差し替え）に辿り着くことができた。

AIを単なる「コード生成器」としてではなく、**「未知の領域における壁打ち相手・デバッグの伴走者」** として活用すること。そして、得られた解決策を「環境依存を排除した汎用的な設計」へと昇華させることこそが、現代のエンジニアリングにおける重要なアプローチであると言える。
