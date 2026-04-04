INFINITAS打鍵カウンタはbeatmania IIDX INFINITAS向けの支援ツールです。  
INFINITASのプレー画面を自動的に取得し、以下のような機能を提供します。

<details>

<summary>INFINITAS打鍵カウンタの機能</summary>

- リザルト画像を自動的に保存
  - ライバル欄を隠すことも可能
  - Twitter(X)への投稿時にサムネイル上からも曲名などを確認可能とする情報ビューの付加も可能
- プレーログを取得
  - その日のプレーログを一覧表示
  - 月間ノーツ数を表示
  - 曲ごとのプレーログを表示
- 配信向けビュー
  - 配信画面にプレーログ、ノーツ数、現在のオプション等を表示するためのHTMLファイルを同梱
  - 配信画面風のHTMLも同梱
- OBS自動制御
  - 選曲画面、プレー画面、リザルト画面でOBSソースの表示・非表示やシーン切り替えが可能
  - 指定したソースのキャプチャをアプリ終了時に自動保存することも可能
- スコアビューワ機能
  - リザルト一覧を表示可能
  - 曲名検索が可能
  - Googleドライブ上のライバルCSV(打鍵カウンタ及びAC版スコア)との比較も可能
- 自己ベストをcsvファイルへ出力
  - 各ツール(Track Browser, INFINITAS Score Viewer, …)との連携

</details>

<details>
<summary>設定方法</summary>

## 0. 動作環境
下記の環境で確認しています。
```
OS: Windows11 64bit(25H2)
CPU: Intel系(i7-12700F)
GPU: NVIDIA系(RTX5060)
ウイルス対策ソフト: Windows Defender
OBS: 32.0.1
```

注意点
- OBS28.0以降でないと動きません。
- 32bitOSでは動作しません。
- 月間ノーツ数の加算機能はプレー設定(Start->E2)の「判定の数リアルタイム表示」を有効にしないと動きません。
- INFINITAS用PCから配信用PCにキャプチャボード経由で映像を送る構成では動きません。

## 1. ダウンロードとインストール
[最新版のzip](https://github.com/dj-kata/inf_daken_counter_obsw/releases/latest/download/inf_daken_counter.zip)をダウンロードし、好きなフォルダに解凍する。  
OneDriveで管理されているフォルダ(デスクトップ等)では同梱ファイルがロールバックされる等の問題が起きやすいため、  
OneDriveを無効化するか、Dドライブ内などのOneDriveに干渉されないフォルダへインストールすることを推奨します。

<!--
また、[OBSwebsocket](https://github.com/obsproject/obs-websocket/releases)をインストールしておいてください。  
5.0のアルファ版は不安定らしいので、4.9系を推奨します。(2023/3/16時点)  
～～Windows-Installer.exeと書いてあるファイルをダウンロードして実行します。  
インストール後にOBSを再起動すると、メニューバー内ツールの中に**obs-websocket設定**が出てきます。
-->

## 2. 初期設定
inf_daken_counter内のnotes_counter.exeを起動する。

ファイル→OBS制御設定を開き、websocketのパスワードを入力する。
<img width="667" height="624" alt="image" src="https://github.com/user-attachments/assets/2e24b115-962b-4970-90ed-7a23cdacd468" />


左下の再接続ボタンを押す。
新しい制御設定を追加のところでアクション:監視対象ソースを指定する。対象ソースとしてゲーム画面用ソースを選択して設定を追加。OK
HTMLはtemplateフォルダにある。whole_layout.htmlが一番わかりやすい。(今までのHTMLと違い、OBS以外のブラウザで開いても見れる)
</details>