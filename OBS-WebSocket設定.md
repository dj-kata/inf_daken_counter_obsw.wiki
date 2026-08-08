**※2.0.11以降で本設定は必須ではなくなりました。**  
ゲーム画面の直接取得が重い場合や、OBSの自動制御機能を使う場合は以下を設定してください。

# 1. OBSの準備
[OBSのインストール](https://obsproject.com/ja/download)も行う。

最近のOBSのバージョンでは標準搭載されているはずですが、  
ツール内に```WebSocketサーバー設定```の項目がない場合は
[OBSwebsocket](https://github.com/obsproject/obs-websocket/releases)をインストールしておいてください。  
アルファ版は不安定らしいので非推奨です。  
～～Windows-Installer.exeと書いてあるファイルをダウンロードして実行します。  
インストール後にOBSを再起動すると、メニューバー内ツールの中に**obs-websocket設定**が出てきます。

# 2. WebSocket設定
## 2.1 OBS側の設定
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

## 2.2 打鍵カウンタの設定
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

メイン画面に接続中と表示されればOK。  
<img width="569" height="420" alt="image" src="https://github.com/user-attachments/assets/53d2bc62-d259-41b1-9976-d0d04c750c8c" />
