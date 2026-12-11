---
title: "個人（1名体制）で10個の本番サービスを安定運用する Caddy + Docker + Resend + Cloudflare 最小構成"
emoji: "🛠️"
type: "tech"
topics: ["docker", "caddy", "cloudflare", "indiedev", "infrastructure"]
published: false
---

大手企業と中小・スタートアップ双方の現場を経て独立し、現在は1名体制のフルスタック＆AIエンジニアとして、個人サイト・AI SaaS・越境EC・MCPサーバー・オープンソースデモなど **10個以上の本番サービス** を同時に運用しています。

1人体制で複数プロダクトを回すときに一番怖いのは、**「インフラ保守だけで1日が溶けること」** です。
この記事では、複雑なKubernetesや高額マネージドに頼らず、**低コストVPS 2台 ＋ Caddy ＋ Docker ＋ Cloudflare ＋ Resend** で壊れにくく運用している現実解をまとめます。

## 1. リバースプロキシは Nginx ではなく Caddy を選ぶ理由

複数ドメイン・複数プロジェクトを1台に相乗りさせるとき、Caddy の価値は圧倒的です。

```caddyfile
atlas.buildwithneo.cn {
	encode zstd gzip
	header {
		Strict-Transport-Security "max-age=31536000"
		X-Content-Type-Options "nosniff"
		Referrer-Policy "strict-origin-when-cross-origin"
		-Server
	}
	handle /api/geo {
		reverse_proxy neo-site:8080
	}
	handle {
		reverse_proxy aesthetic-atlas:80
	}
}
```

- **Let's Encrypt 証明書の取得・自動更新が完全ゼロ手間**
- **HTTP/2・HTTP/3（QUIC）＋ zstd/gzip 圧縮が標準有効**
- 同一Dockerネットワーク（例：`tact-net`）に各アプリコンテナを繋ぐだけで、ホスト側ポートを汚さず `reverse_proxy <container>:<port>` でルーティング可能

## 2. 独自ドメインメール送受信を「月額0円」で本番運用する

独立開発者にとって、Gmailアドレスではなく `neo@buildwithneo.cn` のような独自ドメインで確実に送受信できることは法人信頼の生命線です。

- **送信（Outbound）**：**Resend 無料枠**（100通/日・3,000通/月）。`send.domain` のSPF/DKIMを検証すれば、日本企業向けでも96%以上の到達率を維持できます。
- **受信（Inbound）**：**Cloudflare Email Routing**（無料）。`neo@buildwithneo.cn` および Catch-all を自分のメインGmailへ転送。送信用の `send.` サブドメインと受信用のルートMXが分離されるため、競合しません。

## 3. 1名体制で絶対に仕込んでおくべき3つの事故予防

1. **Docker のイメージ・ビルドキャッシュ定期掃除**  
   放置すると古いイメージとBuild Cacheだけで10GB以上食いつぶし、ある日ディスク96%でDB書き込みが止まります。定期的に `docker image prune -af` と `journalctl --vacuum-size=200M` を回すだけで劇的に安定します。
2. **バッチ処理には必ず `.DONE` 冪等ロックを入れる**  
   cronで走るメール送信や定期同期スクリプトは、実行完了時に `.DONE` ファイルと `jsonl` ログを残し、万一再起動しても二重送信が絶対に起きない設計にします。
3. **静的SPAは超軽量 `nginx:alpine` に分離**  
   100MB級の画像資産を持つサイトでも、配信専用コンテナを切り出せばメモリ消費はわずか数MBで済み、他APIの負荷に影響しません。

## まとめ

個人開発や中小企業のDX基盤では、「カッコいい最新構成」よりも **「1人で5分で障害切り分けできて、月額数千円で年中無休で回る構成」** が最強です。クラウド基盤設計からWeb・AIアプリ開発まで一気通貫で相談したい企業様がいれば、お気軽にお声がけください。

---

**Neo（個人シニアフルスタック＆AIエンジニア）**  
- 日本語ITスタジオ（Tact Works）：https://tact-works.com  
- 開発実績・事例（BuildWithNeo）：https://buildwithneo.cn/?lang=ja  
- お問い合わせ：neo@buildwithneo.cn
