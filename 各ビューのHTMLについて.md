各HTMLファイルはtemplateフォルダにあります。  
この中のファイルはアップデートにより更新される可能性があるため、カスタマイズしたい場合はフォルダごとコピーすることを推奨します。

各HTMLファイルは直接Chromeなどのブラウザから開いて使うこともできます。

配信・録画をされる場合に、OBSに設定するための手順は以下となります。

1. ソースの追加 -> ブラウザを選択する。好きな名前を付けてOK。  
![image](https://user-images.githubusercontent.com/61326119/182008724-44d2711d-fb3e-4e32-b1f1-9fa95b8ed751.png)
2. 1.で作成したブラウザソースをダブルクリックする。
3. ローカルファイルのチェックを入れ、設定したいファイルを選択する。
4. 幅、高さをソースに応じた値(後述)に設定する。
5. パラメータがあるものについては、カスタムCSSに記述する。(以下はデフォルトのCSS)
```css
body { background-color: rgba(0, 0, 0, 0.0); margin: 0px auto; overflow: hidden; }
```

また、各HTMLについて以下のカスタムプロパティを設定することで、別のPCで動いている打鍵カウンタのデータを別のPCで表示することができます。
```css
root: {
    --websocket-host: "192.168.0.10"; /* 打鍵カウンタが動いているPCのローカルIPアドレスを指定 */
    --websocket-port: 8767; /* (必要に応じて)打鍵カウンタで指定しているwebsocket用port番号を指定 */
}
```


# 配信画面風ビュー(```whole_layout.html```)
<img width="500" alt="image" src="https://github.com/user-attachments/assets/b2f7c015-c2e2-49ad-a081-0230b25dd4d7" />

- 推奨画面サイズ: 幅```1920```、高さ```1080```  
- 設定可能なカスタムCSS  
```css
:root{
    --color-bg: #000;                    /* 基本の背景色 */
    --skip-no-update:1;                  /* 1:更新がないログを表示しない、0:全てのログを表示する */
    --enable-flash: 1;                   /* 1:時計が指定時刻に光る機能を有効にする */
    --flash-hh: 23;                      /* 光る機能の指定時刻(XX)) */
    --flash-mm: 56;                      /* 光る機能の指定時刻(YY)) */
    --show-lane-numbers: 1;              /* 1ならレーン配置を認識できた場合は2136751のような形式で表示する */
}
```
右側の何もない枠部分は透過されているので、OBS上で本HTMLの下に表示したいパーツを設定すると綺麗に表示できます。

# 単曲のプレーログ表示(```history_cursong.html```)
<img width="500" alt="image" src="https://github.com/user-attachments/assets/e7c118af-0b2e-4b74-ba8e-b6229d15db76" />  

- 推奨画面サイズ: なし(レイアウトに合わせて設定してください)  
- 設定可能なカスタムCSS: なし
```css
root:{
    --show-lane-numbers: 1;              /* 1ならレーン配置を認識できた場合は2136751のような形式で表示する */
}
```


# ライバル欄ビュー(```rival.html```)
<img width="500" alt="image" src="https://github.com/user-attachments/assets/6bc01812-acb6-4f03-8f30-d06a0af47ccd" />

- 推奨画面サイズ: なし(レイアウトに合わせて設定してください)
- 設定可能なカスタムCSS  
```css
:root{
    --enable-header: 1;      /* 1ならヘッダ(曲名などの情報)を表示する */
}
```

# プレーログビュー(```today_results.html```)
<img width="700" alt="image" src="https://github.com/user-attachments/assets/dcc092de-e36a-4bd6-a38e-3ab6168ce351" />

- 推奨画面サイズ: 幅```1920```、高さ```1080```(高さはお好みで)  
- 設定可能なカスタムCSS  
```css
:root{
    --show-bp: 1;                        /* 1:ミスカウントを表示、0:表示しない */
    --show-best-delta: 1;                /* 1:自己ベストからの差分を表示、0:表示しない */
    --bpi-min: -15;                      /* BPIでのフィルタ時に用いる最低BPI */
    --filter-mode: all;                  /* 表示対照。all:全て, updates_only:伸びた曲のみ, bpi_only:BPI指定値以上のみ, updates_or_bpi: 更新ありorBPI指定値以上のみ */
    --show-lane-numbers: 1;              /* 1ならレーン配置を認識できた場合は2136751のような形式で表示する */
}
```

# 統計情報ビュー(```today_stats.html```)
<img width="700" alt="image" src="https://github.com/user-attachments/assets/e2bc6f53-25d8-4ef8-a1fc-c46618653530" />

- 推奨画面サイズ: 幅```2600```、高さ```2200```  
- 設定可能なカスタムCSS  
```css
:root {
    --notes-graph-days: 7;                      /* ノーツ数グラフの日数 */
    --show-bp: 1;                               /* 1:BP表示あり */
    --show-best-delta: 1;                       /* 1:スコアやBPの差分表示あり */
    --filter-mode: all;                         /* all,updates_only,bpi_only,updates_or_bpi */
    --stats-levels: sp11,sp12;                  /* Lv統計情報の表示対象(sp11,dp10など。カンマで区切る。) */
    --lv-stats-position: left;                  /* Lv統計情報の表示位置 left/bottom */
    --playlog-page: result;                     /* 右のフレームに表示するコンテンツ(result/receipt) */
    --receipt-top-bpi-count: 10;                /* receiptのTopBPIの曲数 */
    --receipt-sections: bpi,score,lamp,bp;      /* receiptの表示セクション、順番指定も可能 */
    --receipt-hide-zero-pre-score: 1;           /* 1:receiptのscoreでpre_score=0を非表示 */
    --monthly-notes-count: 3;                   /* 月間ノーツ数の表示月数 */
    --period-notes-unit: k;                     /* 月間・年間ノーツ数をキロ単位表示にするかどうか(raw/k) */
    --monthly-notes-label-color: #aaddff;       /* 月間ノーツ数のラベル色 */
    --monthly-notes-value-color: #ffbb77;       /* 月間ノーツ数の数字色 */
    --yearly-notes-label-color: #aaddff;        /* 年間ノーツ数のラベル色 */
    --yearly-notes-value-color: #ff77ff;        /* 年間ノーツ数の数字色 */
}
```
```--playlog-page: receipt;```を設定すると以下のようなレシート表示にもできます。  
この場合は、幅```2000```、高さ```2200```でちょうどいい感じになります。
<img width="600" alt="image" src="https://github.com/user-attachments/assets/db242eab-f756-4084-b87a-78c5256efca4" />
  
# 本日の成果レシートビュー(```today_receipt.html```)
<img width="687" alt="image" src="https://github.com/user-attachments/assets/ce40c142-e9e5-4055-80a0-46ff3431d92f" />

- 推奨画面サイズ: 幅```1500```、高さ```1500```(高さはお好みで)  
- 設定可能なカスタムCSS  
```css
:root{
    --top-bpi-count: 10;              /* TopBPIの曲数 */
    --sections: bpi,score,lamp,bp;    /* 表示するセクション。順番も指定可能 */
    --hide-zero-pre-score: 1;         /* 1:scoreセクションでpre_score=0を非表示 */
}
```

# ノーツ数グラフビュー(```graph.html```)
<img width="435" alt="image" src="https://github.com/user-attachments/assets/af418b49-6299-4272-886c-6d6025a00f5b" />

- 推奨画面サイズ: 幅```500```、高さ```250``` (幅はレイアウトに合わせて設定してください)  
- 設定可能なカスタムCSS: なし

# ランダム配置ビュー(`random_lane.html`)
<img width="375" alt="image" src="https://github.com/user-attachments/assets/443e0c8c-c969-4d2d-9f2b-eb8349cdb2a5" />

- 推奨画面サイズ: 幅```800```、高さ```200```  
- 設定可能なカスタムCSS  
```css
:root{
      --show-when-idle: 0;               /* 0: プレイ中のみ表示    1: 常に表示 */
}
```

# v2.0.48からのバージョンアップに関する注意
OBS表示用HTMLのデータ転送方式が変わっているため、v2のHTMLはv3以降で使えなくなっています。  
templateフォルダ内のものを再設定するようにしてください。
