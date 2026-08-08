# INFINITAS打鍵カウンタ 説明書
**初めて設定される方は以下のリンクを参照してください。**

1. [打鍵カウンタの設定方法](https://github.com/dj-kata/inf_daken_counter_obsw/wiki/%E6%89%93%E9%8D%B5%E3%82%AB%E3%82%A6%E3%83%B3%E3%82%BF%E3%81%AE%E8%A8%AD%E5%AE%9A%E6%96%B9%E6%B3%95)
2. [利用可能な各ビューについて](https://github.com/dj-kata/inf_daken_counter_obsw/wiki/%E5%90%84%E3%83%93%E3%83%A5%E3%83%BC%E3%81%AEHTML%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)

# 本ツールについて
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

<details>
<summary>基本設定でできること</summary>

# 機能設定タブ
<img width="590" alt="image" src="https://github.com/user-attachments/assets/d578c219-9b15-45c1-989d-5fcb592d1c6e" />

ゲーム画面セクションでは、INFINITASの画面読み取りのための設定ができます。  
`直接取得 / OBS WebSocket経由`の選択については、基本的に直接取得でよいはず。重くなる方はOBS WebSocket経由を選択し、[OBS設定](https://github.com/dj-kata/inf_daken_counter_obsw/wiki/OBS-WebSocket%E8%A8%AD%E5%AE%9A)を行ってください。  
`自動判定せずに常に全モニターを対象にする`チェックボックスについては基本的にチェックしなくてよいはずです。  
`選曲画面から自己ベストを登録する`チェックボックスは基本的にチェックしておいてよいです。(選曲画面でF7を押すと手動登録も可能)

ツイート機能セクションでは、アプリ終了時に以下のようなツイートを行うための設定ができます。  
ツイート自体はメイン画面の```ツール->成果をツイート```からも可能ですが、  
```終了時の自動ツイートを有効にする```にチェックするとアプリ終了時に自動でツイート画面が開くようになります。  
<img width="453" alt="image" src="https://github.com/user-attachments/assets/ae1004aa-90c9-46fa-b474-f898941eb8e9" />

その他セクションでは、自動保存されるリザルト画像の保存先を設定できます。(デフォルト:```inf_daken_counter\results```)  
自動読み込みオフセットでは、プレーログ(```template/today_results.html```)に対して、本アプリ起動時刻の何時間前以降のリザルトを表示するかを設定することができます。  
本機能により、PC再起動などによってアプリを起動し直した場合にもその日のログを全て表示することができます。  

データ表示用portは基本的に変更する必要はないですが、8767(tcp)が他のアプリに使用されている場合は変更してください。  
(表示用HTMLではwebsocket通信によってデータを取得する)

最前面表示はお好みで使ってください。

# 難易度表タブ
<img width="466" alt="image" src="https://github.com/user-attachments/assets/7ad4cae2-c77c-431c-8221-6c273637ba38" />
一部難易度表の設定をここから行います。  
SP☆11、☆12で片手難易度を表示したい場合は`片手難易度表を表示する`にチェックしてください。  
`ツイートのレベル別集計を片手難易度ごとに分ける`にチェックすることで、ツイート機能におけるレベル統計を片手難易度ごとに出すことができます。


# 画像保存タブ
<img width="450" alt="image" src="https://github.com/user-attachments/assets/e18dda8f-96c1-45c2-8612-f075dc8625bb" />

自動保存の条件や、ライバル欄の編集方法を設定できます。
```統計情報を書き込む```にチェックすると、以下のように曲名やBPI等を含む情報ビューが追加されます。  
(ライバル欄の編集に```カット```を指定している場合の例)  
<img width="450" alt="inf_Quakes_SPA_exh_ex2743_bp19_20260404_164547_cut2p" src="https://github.com/user-attachments/assets/ac7a109f-a884-4879-83b0-def541c358bd" />  

# データ登録タブ
<img width="585" alt="image" src="https://github.com/user-attachments/assets/b39fd296-8c80-4a26-a494-24d77cbb755e" />

上部のセクションでは保存済みのリザルト画像からプレーログを登録することができます。  
v2,v3どちらのリザルト画像も読み取り可能です。

打鍵カウンタv2.0.48以前のデータを取り込むことができます。
2024年以前ぐらいのバージョンは曲名識別の精度が甘かったため、古いデータを取り込む場合は注意が必要です。  
`v2以前のログを集計対象とする`にチェックすることで、v2以前のリザルトをプレーログに表示できます。

余計なデータが登録されてしまった場合も、スコアビューワから削除することができます。

# ライバル登録タブ
<img width="450" alt="image" src="https://github.com/user-attachments/assets/1625a256-00fc-4609-ab64-003fc5948cab" />

GoogleドライブのURLを登録することができます。  
ここで指定した名前がスコアビューワ及びライバル表示ビュー(```template\rival.html```)で使われます。

CSV出力セクションでは、本アプリで記録している自己ベスト(csvファイル)の出力先フォルダを指定できます(アプリ終了時に自動出力)。  
Googleドライブ上のフォルダを指定することも可能です。
</details>

# その他
## クレジット表示について
必須ではないですが、配信で使う場合は動画の概要欄に以下を書いてもらえると喜びます。
```
INFINITAS打鍵カウンタ
https://github.com/dj-kata/inf_daken_counter_obsw
```

## ライセンス
Apache License 2.0に準じるものとします。

非営利・営利問わず配信などに使っていただいて問題ありません。

## 連絡先
バグ報告などはGitHubのIssueまたはTwitterへお願いします。  
Twitter: @[cold_planet_](https://x.com/cold_planet_)  
(最近TwitterのDM通知がほとんど来ないため、DMだと気付くのがかなり遅いです)