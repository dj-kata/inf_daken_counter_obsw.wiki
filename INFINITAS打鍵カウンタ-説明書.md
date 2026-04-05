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

<img width="900" alt="image" src="https://github.com/user-attachments/assets/756c6650-4a18-496a-b2be-7b2fce05a220" />  
<img width="700" alt="tmp" src="https://github.com/user-attachments/assets/84ca293c-e186-4fe6-a77c-00fd8dc0152b" />
<img width="450" alt="inf_ディスコルディア_SPA_hard_ex3146_bp48_20260327_190654_cut2p" src="https://github.com/user-attachments/assets/e38e492d-4c6c-4145-b4e9-33f0719bae67" />
<img width="700" alt="image" src="https://github.com/user-attachments/assets/e2fc41c6-035f-4a42-8719-7dd19fd85588" />

# 動作環境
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

<details>
<summary>設定方法</summary>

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

```新しい制御設定を追加```のセクションにて、以下のように選択する。
- アクションは```監視対象ソース指定```を、
- 対象シーンはゲーム画面を置いているシーン名を選択する。(ここでは```打鍵カウンタのテスト```を選択)
- 対象ソースはINFINITASの画面キャプチャに使うものを選択する。(ここでは```INFINITAS```を選択)

<img width="900" alt="image" src="https://github.com/user-attachments/assets/8230b5cf-4321-40ad-a31e-ef1ed36f19a1" />  

選択できたら```設定を追加```をクリックする。  
監視対象ソースの部分に設定したソース名が表示されることを確認し、ダイアログ下部のOKをクリックする。  
<img width="261" alt="image" src="https://github.com/user-attachments/assets/07a9b4e8-69aa-4980-9ce8-64ae1cecb6e0" />  
</details>

<details>
<summary>基本設定でできること</summary>

# 機能設定タブ
<img width="450" alt="image" src="https://github.com/user-attachments/assets/f4b5eab7-7eca-4ca3-833d-fc89f1a4d216" />

ツイート機能セクションでは、アプリ終了時に以下のようなツイートを行うための設定ができる。  
ツイート自体はメイン画面の```ツール->成果をツイート```からも可能ですが、  
```終了時の自動ツイートを有効にする```にチェックするとアプリ終了時に自動でツイート画面が開くようになります。  
<img width="453" alt="image" src="https://github.com/user-attachments/assets/ae1004aa-90c9-46fa-b474-f898941eb8e9" />

その他セクションでは、自動保存されるリザルト画像の保存先を設定できます。(デフォルト:```inf_daken_counter\results```)  
自動読み込みオフセットでは、プレーログ(```template/today_results.html```)に対して、本アプリ起動時刻の何時間前以降のリザルトを表示するかを設定することができます。  
本機能により、PC再起動などによってアプリを起動し直した場合にもその日のログを全て表示することができます。  

データ表示用portは基本的に変更する必要はないですが、8767(tcp)が他のアプリに使用されている場合は変更してください。  
(表示用HTMLではwebsocket通信によってデータを取得する)

# 画像保存タブ
<img width="450" alt="image" src="https://github.com/user-attachments/assets/e18dda8f-96c1-45c2-8612-f075dc8625bb" />

自動保存の条件や、ライバル欄の編集方法を設定できます。
```統計情報を書き込む```にチェックすると、以下のように曲名やBPI等を含む情報ビューが追加されます。  
(ライバル欄の編集に```カット```を指定している場合の例)  
<img width="450" alt="inf_Quakes_SPA_exh_ex2743_bp19_20260404_164547_cut2p" src="https://github.com/user-attachments/assets/ac7a109f-a884-4879-83b0-def541c358bd" />  

# データ登録タブ
<img width="456" alt="image" src="https://github.com/user-attachments/assets/17cee55b-f363-4f1b-a580-b95a8120703c" />

打鍵カウンタv2.0.48以前のデータを取り込むことができます。
2024年以前ぐらいのバージョンは曲名識別の精度が甘かったため、古いデータを取り込む場合は注意が必要です。

余計なデータが登録されてしまった場合も、スコアビューワから削除することができます。

# ライバル登録タブ
<img width="450" alt="image" src="https://github.com/user-attachments/assets/1625a256-00fc-4609-ab64-003fc5948cab" />

GoogleドライブのURLを登録することができます。  
ここで指定した名前がスコアビューワ及びライバル表示ビュー(```template\rival.html```)で使われます。

CSV出力セクションでは、本アプリで記録している自己ベスト(csvファイル)の出力先フォルダを指定できます(アプリ終了時に自動出力)。  
Googleドライブ上のフォルダを指定することも可能です。
</details>


各HTMLファイルはtemplateフォルダにあります。  
この中のファイルはアップデートにより更新される可能性があるため、カスタマイズしたい場合はフォルダごとコピーすることを推奨します。

各HTMLファイルについて、OBSに設定するための手順は以下となります。

1. ソースの追加 -> ブラウザを選択する。好きな名前を付けてOK。  
![image](https://user-images.githubusercontent.com/61326119/182008724-44d2711d-fb3e-4e32-b1f1-9fa95b8ed751.png)
2. 1.で作成したブラウザソースをダブルクリックする。
3. ローカルファイルのチェックを入れ、設定したいファイルを選択する。
4. 幅、高さをソースに応じた値(後述)に設定する。
5. パラメータがあるものについては、カスタムCSSに記述する。(以下はデフォルトのCSS)
```
body { background-color: rgba(0, 0, 0, 0.0); margin: 0px auto; overflow: hidden; }
```

# 配信画面風ビュー(```whole_layout.html```)
<img width="500" alt="image" src="https://github.com/user-attachments/assets/b2f7c015-c2e2-49ad-a081-0230b25dd4d7" />

- 推奨画面サイズ: 幅```1920```、高さ```1080```  
- 設定可能なカスタムCSS  
```css
:root{
    --color-bg: #000;      /* 基本の背景色 */
    --skip-no-update:1;    /* 1:更新がないログを表示しない、0:全てのログを表示する */
    --enable-flash: 1;     /* 1:時計が指定時刻に光る機能を有効にする */
    --flash-hh: 23;        /* 光る機能の指定時刻(XX)) */
    --flash-mm: 56;        /* 光る機能の指定時刻(YY)) */
}
```
右側の何もない枠部分は透過されているので、OBS上で本HTMLの下に表示したいパーツを設定すると綺麗に表示できます。

# 単曲のプレーログ表示(```history_cursong.html```)
<img width="500" alt="image" src="https://github.com/user-attachments/assets/e7c118af-0b2e-4b74-ba8e-b6229d15db76" />  

- 推奨画面サイズ: なし(レイアウトに合わせて設定してください)  
- 設定可能なカスタムCSS: 特になし

# ライバル欄ビュー(```rival.html```)
<img width="500" alt="image" src="https://github.com/user-attachments/assets/6bc01812-acb6-4f03-8f30-d06a0af47ccd" />

- 推奨画面サイズ: なし(レイアウトに合わせて設定してください)
- 設定可能なカスタムCSS  
```css
:root{
    --enable-header: 1;      /* 1ならヘッダ(曲名などの情報)を表示する */
}
```

# 統計情報ビュー(```today_stats.html```)
<img width="700" alt="tmp" src="https://github.com/user-attachments/assets/84ca293c-e186-4fe6-a77c-00fd8dc0152b" />

- 推奨画面サイズ: 幅```2600```、高さ```2200```(高さはレイアウトに合わせても良さそう)  
- 設定可能なカスタムCSS  
```css
:root{
  --stats-levels: 'sp10,sp11,sp12';     /* 統計情報に表示するフォルダを列挙する。sp10,dp12など */
  --skip-no-update: 1;                  /* 1ならアップデートがないリザルトを表示しない(まだ本体側にバグが残っている) */
  --lv-stats-position: "left";          /* Lv statsの表示位置(left / bottom) */
}
```


# v2.0.48からのバージョンアップに関する注意
OBS表示用HTMLのデータ転送方式が変わっているため、v2のHTMLはv3以降で使えなくなっています。  
templateフォルダ内のものを再設定するようにしてください。
