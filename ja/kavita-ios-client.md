---
id: "kavita-ios-client"
title: "KavitaにiOSアプリはある？iPhone・iPadでKavita漫画サーバーをストリーミング読書＆進捗同期する方法（2026）"
excerpt: "Kavitaには公式iOSアプリがありませんが、マンガカプセル 1.47でKavita OPDSにネイティブ対応！ID・パスワードでの直接ログイン、HTTP Rangeによる大容量CBZの即時ストリーミング、読書進捗のサーバー同期が可能です。"
category: "チュートリアル"
readTime: "5 min read"
date: "2026年12月9日"
tags: ["Kavita", "Komga", "NAS", "OPDS", "CBZ", "iPad", "チュートリアル"]
image: "https://mangacapsule.com/images/blog/komga-ios-client_0.jpg"
author:
  name: "Rainy"
  avatar: "https://mangacapsule.com/images/rainyavatar.jpg"
  role: "Developer"
---

# Kavita に iOS アプリはある？iPhone・iPad で Kavita 漫画サーバーに接続する方法

結論からお伝えすると、**Kavita には公式のネイティブ iOS / iPadOS アプリはありません**。公式が案内しているモバイル利用方法はブラウザの Web リーダーか、OPDS 対応のサードパーティ製リーダーです。ただ、Safari 上の Web 版はオフラインキャッシュや端末内 AI 超解像（Waifu2X）、余白の自動トリミング、見開き分割・半ページシフトといった漫画専用機能がなく、一方で従来の汎用 OPDS アプリには「数百MBのファイルを丸ごとダウンロードし終わるまで1ページ目すら開けない」「読んだ進捗が Kavita に戻らない」という弱点がありました。

**マンガカプセル 1.47** では Kavita 向けの専用最適化を実装し、**ユーザー名・パスワードでの直接ログイン**、**HTTP Range による大容量アーカイブの即時ストリーミング**、そして**Kavita サーバーへの読書進捗の自動書き戻し**に対応しました。

> 補足：マンガカプセルは個人のローカルおよび自宅サーバー向け漫画リーダーであり、漫画データは提供していません。ネットワーク本棚（OPDS / SMB / WebDAV）機能は Pro 版に含まれます。

## 方法1：OPDS で Kavita にネイティブ接続する（1.47 新対応）

Kavita 上でシリーズ（Series）や巻数、読書リストを丁寧に整理している方は、OPDS 接続を使うことで Kavita のライブラリ階層をそのまま iPad 上で閲覧できます。

マンガカプセル（1.47 以降）の本棚サイドバーから **ネットワーク本棚を追加 → OPDS を追加 (Komga / Kavita)** を選び、以下のどちらかで入力してください。

### 入力パターンA：サーバーURL ＋ ユーザー名・パスワード（一番かんたん）
1. **サーバーアドレス**：Kavita のルートURL（例：`http://192.168.1.100:5000` ※5000はデフォルトポート。リバースプロキシやHTTPSドメインをお使いの場合はそのURL）を入力します。
2. **ユーザー名・パスワード**：普段 Web 版 Kavita にログインしているアカウント情報を入力します。
3. 接続をタップすると、アプリが自動で Kavita と認証して OPDS API キーを取得し、本棚をマウントします。

### 入力パターンB：Kavita の OPDS URL をそのまま貼り付ける
1. Web 版 Kavita の設定画面（User Settings → 3rd Party Clients）から **OPDS URL**（`http://アドレス:5000/api/opds/xxxx-api-key`）をコピーします。
2. マンガカプセルの**サーバーアドレス欄**にそのまま貼り付けます。この場合は**ユーザー名とパスワードは空欄のまま**保存して接続できます。

### 1.47 で解消された OPDS 読書の2大ストレス

- **HTTP Range オンデマンド・ストリーミング**：サーバー側でページ単位配信拡張（PSE）が無効な書籍でも、`ZIP / CBZ / EPUB / PDF` であれば中央ディレクトリ索引と現在開いているページ付近だけを HTTP Range で取得します。数百MBの自炊単行本も数秒で開き、本を閉じれば通信もクリーンに中断されます。
- **読書進捗を Kavita サーバーへ自動同期**：iPad や iPhone でページをめくると、現在の既読ページ位置が自動的に Kavita 側へ書き戻されます。あとで PC ブラウザから Kavita を開いたときも続きのページから再開できます。

## 方法2：NAS の漫画フォルダを SMB / WebDAV で直接マウントする

Komga と同様、Kavita も裏側では NAS（Synology、QNAP、UGREEN、TrueNAS、Unraid など）の共有フォルダを参照しています。「作品名 / 第01巻.cbz」のようにフォルダ階層自体をきれいに整理している場合は、サーバーソフトを経由せず **SMB** または **WebDAV** でフォルダを直接マウントする方法も快適です。

## Kavita OPDS 接続と SMB/WebDAV 直接マウントの比較

| 比較項目 | Kavita OPDS 接続（1.47対応） | SMB / WebDAV フォルダ直結 |
|---|---|---|
| **シリーズ・コレクション整理** | ✅ Kavita のライブラリ階層を維持 | NAS のフォルダ構造そのまま |
| **Kavita Web版との進捗同期** | ✅ 読書進捗をサーバーへ自動書き戻し | ❌ Apple 端末間の iCloud 同期のみ |
| **大容量 ZIP / CBZ の起動速度** | ✅ HTTP Range ストリーミングで即起動 | ✅ ネイティブ・ストリーミングで即起動 |
| **追加ファイルの反映スピード** | Kavita 側のスキャン完了後に反映 | ✅ フォルダ更新ですぐ表示 |
| **サーバー稼働への依存** | Kavita コンテナの稼働が必要 | NAS の基本ファイル共有のみで動作 |

**PC の Web 版 Kavita と iPad を行き来しながら読む方や、Kavita でメタデータを管理している方には「方法1（OPDS）」がベスト**です。Apple 端末（iPhone / iPad / Mac）だけでシンプルに NAS フォルダを読むなら SMB/WebDAV も軽快で、両方同時にサイドバーへ並べて使うこともできます。

## よくある質問（FAQ）

### Kavita 上の一部の本を開くとき、丸ごとダウンロードになることがあるのはなぜですか？
元ファイルの圧縮形式による違いです。**`ZIP / CBZ / EPUB / PDF`** は HTTP Range によるランダムアクセス・ストリーミングに対応していますが、**`RAR / CBR` や `MOBI`** は圧縮構造上ページ単位の途中読み出しができないため、一度端末のキャッシュへ全体をダウンロードしてから展開します。自炊ライブラリは `.cbz` または `.zip` に統一するのが一番快適です（[CBZ・CBR リーダー活用ガイド](/ja/cbz-cbr-reader/) もご参照ください）。

### 外出先から自宅の Kavita サーバーに iPad で安全に接続するには？
ポート開放不要の **Tailscale** や WireGuard で仮想LANを組むのが最も手軽で安全です。接続後は自宅と同じ感覚で Tailscale の仮想IPと `5000` 番ポートを指定するだけでストリーミング読書できます（詳しくは [Tailscale で外出先から自宅NASの漫画を読む方法](/ja/blog/nas-remote-access-manga-tailscale-webdav)）。独自ドメインで外部公開する場合は、APIキー保護のため必ず HTTPS 化してください。

### Komga との併用や、Kavita 本棚を家族から隠すこともできますか？
どちらも可能です。同じ `OPDS (Komga / Kavita)` メニューから OPDS v2（[Komga](/ja/blog/komga-ios-client)）と Kavita を自動判別して接続できます。また 1.47 の [プライバシーモード](/ja/blog/hide-manga-privacy-mode-ipad) を使えば、サイドバーの「⋯ → ディスクを非表示」で Kavita 本棚を普段は完全に隠しておくこともできます。

---

> 📥 [App Store でマンガカプセルをダウンロード](https://apps.apple.com/jp/app/id6737119574)
>
> 🔗 関連ガイド：
> - [マンガカプセル 1.47 アップデート内容](/ja/blog/release-log-1.47)
> - [Komga に iOS クライアントはある？iPad 接続ガイド](/ja/blog/komga-ios-client)
> - [WebDAV・SMB で NAS の漫画をストリーミング設定する方法](/ja/blog/webdav-smb-nas-manga-tutorial)
> - [NAS 漫画リーダー総合ガイド](/ja/nas-manga-reader/)
