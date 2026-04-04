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



## 動作環境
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
### 2.1 OBS側の設定
OBS側で```ツール->WebSocketサーバ設定```を開き、以下の状態にする。
- ```WebSocketサーバーを有効する```にチェックする
- サーバーポート番号(デフォルト:4444)、パスワードを設定する。ポート番号とパスワードは打鍵カウンタに入力するため、控えておくこと。

打鍵カウンタとの連携でしか使わないので、普段使わない長いパスワードにしておくのが良いと思います。

<img width="667" alt="image" src="https://github.com/user-attachments/assets/2e24b115-962b-4970-90ed-7a23cdacd468" />

また、INFINITASのゲーム画面をキャプチャするためのソースを用意しておく。  
ソース一覧の下部にある+をクリックして```ゲームキャプチャ```を選択し、全てデフォルトのままOKをクリックする。  
分かりやすいように、ソース名を変更しておくとよい。(ここではINFINITASと設定した)
<img width="780" alt="image" src="https://github.com/user-attachments/assets/f9d1c4b0-49d6-4e18-ab52-5cb5f3237a92" />  
<img width="630" alt="image" src="https://github.com/user-attachments/assets/50c5fa45-8011-4b98-a4e0-e46a2b7604dc" />

### 2.2 打鍵カウンタの設定
inf_daken_counter内のnotes_counter.exeを起動する。

ファイル→OBS制御設定を開く。  
ポート、パスワードの欄にOBS側と同じもの(2.1節)を入力する。
<img width="1111" height="164" alt="image" src="https://github.com/user-attachments/assets/e9c73473-3437-4f23-be56-16d95ae70eee" />

一度ダイアログ下部のOKをクリックする。  
メイン画面のOBS接続状態が```監視対象ソース未設定```となるので、再度```ファイル->OBS制御設定```を開く。

```新しい制御設定を追加```のセクションにて、  
- アクションは```監視対象ソース指定```を、
- 対象シーンはゲーム画面を置いているシーン名を選択する。(ここでは```打鍵カウンタのテスト```を選択)
- 対象ソースはINFINITASの画面キャプチャに使うものを選択する。(ここでは```INFINITAS```を選択)
のように設定してから```設定を追加```をクリックする。

<img width="900" alt="image" src="https://github.com/user-attachments/assets/8230b5cf-4321-40ad-a31e-ef1ed36f19a1" />  

監視対象ソースの部分に設定したソース名が表示されることを確認し、ダイアログ下部のOKをクリックする。  
<img width="261" height="85" alt="image" src="https://github.com/user-attachments/assets/07a9b4e8-69aa-4980-9ce8-64ae1cecb6e0" />  


<details>
<summary>設定方法</summary>
</details>